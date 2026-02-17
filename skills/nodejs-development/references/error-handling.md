# Error Handling

## Philosophy

Every error in the application falls into one of two categories:

- **Operational errors** — expected failures (invalid input, not found, auth failure, DB timeout). Handle gracefully, return appropriate HTTP status.
- **Programmer errors** — bugs (TypeError, null reference, logic errors). Log, return 500, fix the code.

## Custom Error Class Hierarchy

```typescript
// common/errors/app-error.ts
export class AppError extends Error {
  public readonly statusCode: number;
  public readonly isOperational: boolean;
  public readonly code: string;

  constructor(
    message: string,
    statusCode: number,
    code: string,
    isOperational = true,
  ) {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = isOperational;
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}
```

```typescript
// common/errors/not-found.error.ts
export class NotFoundError extends AppError {
  constructor(resource: string, id?: string) {
    const message = id
      ? `${resource} with id '${id}' not found`
      : `${resource} not found`;
    super(message, 404, 'NOT_FOUND');
  }
}
```

```typescript
// common/errors/validation.error.ts
export class ValidationError extends AppError {
  public readonly errors: Array<{ field: string; message: string }>;

  constructor(errors: Array<{ field: string; message: string }>) {
    super('Validation failed', 400, 'VALIDATION_ERROR');
    this.errors = errors;
  }
}
```

```typescript
// common/errors/index.ts — add more as needed
export { AppError } from './app-error';
export { NotFoundError } from './not-found.error';
export { ValidationError } from './validation.error';

export class ConflictError extends AppError {
  constructor(message: string) {
    super(message, 409, 'CONFLICT');
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = 'Authentication required') {
    super(message, 401, 'UNAUTHORIZED');
  }
}

export class ForbiddenError extends AppError {
  constructor(message = 'Insufficient permissions') {
    super(message, 403, 'FORBIDDEN');
  }
}

export class BadRequestError extends AppError {
  constructor(message: string) {
    super(message, 400, 'BAD_REQUEST');
  }
}
```

## Centralized Error-Handling Middleware

One middleware at the end of the middleware chain handles ALL errors:

```typescript
// common/middleware/error-handler.middleware.ts
import { Request, Response, NextFunction } from 'express';
import { AppError } from '@/common/errors';
import { logger } from '@/infrastructure/logging/logger';
import { ZodError } from 'zod';
import { Prisma } from '@prisma/client';

export function errorHandler(
  err: Error,
  req: Request,
  res: Response,
  _next: NextFunction,
): void {
  // 1. Known application errors
  if (err instanceof AppError) {
    logger.warn({ err, path: req.path }, err.message);
    res.status(err.statusCode).json({
      error: {
        code: err.code,
        message: err.message,
        ...('errors' in err && { details: (err as any).errors }),
      },
    });
    return;
  }

  // 2. Zod validation errors (from middleware)
  if (err instanceof ZodError) {
    const details = err.errors.map((e) => ({
      field: e.path.join('.'),
      message: e.message,
    }));
    res.status(400).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Validation failed',
        details,
      },
    });
    return;
  }

  // 3. Prisma known errors
  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    if (err.code === 'P2002') {
      res.status(409).json({
        error: { code: 'CONFLICT', message: 'Resource already exists' },
      });
      return;
    }
    if (err.code === 'P2025') {
      res.status(404).json({
        error: { code: 'NOT_FOUND', message: 'Resource not found' },
      });
      return;
    }
  }

  // 4. JSON parse errors
  if (err.type === 'entity.parse.failed') {
    res.status(400).json({
      error: { code: 'BAD_REQUEST', message: 'Invalid JSON in request body' },
    });
    return;
  }

  // 5. Unknown / programmer errors — log full stack, return generic message
  logger.error({ err, path: req.path, method: req.method }, 'Unhandled error');
  res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message:
        process.env.NODE_ENV === 'production'
          ? 'An unexpected error occurred'
          : err.message,
    },
  });
}
```

## Async Error Catching

Avoid repetitive try/catch in every controller method:

```typescript
// common/utils/async-handler.ts
import { Request, Response, NextFunction, RequestHandler } from 'express';

export function asyncHandler(
  fn: (req: Request, res: Response, next: NextFunction) => Promise<any>,
): RequestHandler {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
}

// Usage in controller:
this.router.get('/:id', asyncHandler(async (req, res) => {
  const product = await this.productsService.findById(req.params.id);
  res.json({ data: product });
}));
```

Note: Express 5 handles this automatically — async errors are caught and forwarded to error middleware.

## Process-Level Error Handling

```typescript
// In server.ts or main.ts
process.on('unhandledRejection', (reason: Error) => {
  logger.fatal(reason, 'Unhandled Promise Rejection');
  // Let the process crash — a process manager (PM2/Docker) will restart
  process.exit(1);
});

process.on('uncaughtException', (error: Error) => {
  logger.fatal(error, 'Uncaught Exception');
  process.exit(1);
});
```

## Rules

1. **Services throw domain errors** — never throw generic `Error`; always use `AppError` subclasses
2. **Controllers never catch errors directly** — use `asyncHandler` or framework-level error propagation
3. **Never swallow errors** — `catch (e) {}` is forbidden; at minimum log the error
4. **Hide internal details in production** — stack traces and DB error details never reach the client
5. **Consistent error response format** — every error response has the same `{ error: { code, message, details? } }` structure
6. **Log with context** — include request path, method, user ID, and the full error stack
