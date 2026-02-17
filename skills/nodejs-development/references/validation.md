# Validation

## Principle: Validate at the Boundary

Input is validated the moment it enters the application — in middleware, before it reaches the controller logic. Never trust input from HTTP requests, queue messages, or external APIs.

## Recommended Library: Zod

Zod is TypeScript-first, infers types from schemas, and has zero dependencies.

```typescript
import { z } from 'zod';

// Schema doubles as runtime validator AND TypeScript type source
const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().min(13).max(150).optional(),
  role: z.enum(['user', 'admin']).default('user'),
});

// Infer the type — never define it manually
type CreateUserDto = z.infer<typeof createUserSchema>;
// Results in: { email: string; name: string; age?: number; role: 'user' | 'admin' }
```

## Validation Middleware (Express)

```typescript
// common/middleware/validate.middleware.ts
import { Request, Response, NextFunction } from 'express';
import { ZodSchema, ZodError } from 'zod';

/** Validate request body */
export function validate(schema: ZodSchema) {
  return (req: Request, _res: Response, next: NextFunction) => {
    try {
      req.body = schema.parse(req.body);
      next();
    } catch (error) {
      next(error); // ZodError is caught by the error handler middleware
    }
  };
}

/** Validate query parameters */
export function validateQuery(schema: ZodSchema) {
  return (req: Request, _res: Response, next: NextFunction) => {
    try {
      req.query = schema.parse(req.query) as any;
      next();
    } catch (error) {
      next(error);
    }
  };
}

/** Validate URL parameters */
export function validateParams(schema: ZodSchema) {
  return (req: Request, _res: Response, next: NextFunction) => {
    try {
      req.params = schema.parse(req.params) as any;
      next();
    } catch (error) {
      next(error);
    }
  };
}
```

Usage in routes:
```typescript
router.post('/users', validate(createUserSchema), controller.create);
router.get('/users', validateQuery(listUsersQuerySchema), controller.list);
router.get('/users/:id', validateParams(z.object({ id: z.string().uuid() })), controller.findOne);
```

## Common Schema Patterns

```typescript
// Reusable ID parameter
const idParamSchema = z.object({ id: z.string().cuid() });

// Pagination query (reuse across all list endpoints)
const paginationSchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
});

// Extend for a specific module
const productQuerySchema = paginationSchema.extend({
  categoryId: z.string().cuid().optional(),
  minPrice: z.coerce.number().int().nonnegative().optional(),
  maxPrice: z.coerce.number().int().positive().optional(),
  sort: z.enum(['name', 'price', 'createdAt']).default('createdAt'),
  order: z.enum(['asc', 'desc']).default('desc'),
}).refine(
  (data) => !data.minPrice || !data.maxPrice || data.minPrice <= data.maxPrice,
  { message: 'minPrice must be less than or equal to maxPrice', path: ['minPrice'] }
);

// Update schema — all fields optional
const updateProductSchema = createProductSchema.partial();

// Require at least one field for update
const updateProductSchema = createProductSchema.partial().refine(
  (data) => Object.keys(data).length > 0,
  { message: 'At least one field must be provided' }
);
```

## Sanitization

Zod's `.transform()` handles sanitization inline:

```typescript
const createPostSchema = z.object({
  title: z.string()
    .min(1)
    .max(200)
    .transform((s) => s.trim()),
  email: z.string()
    .email()
    .transform((s) => s.toLowerCase().trim()),
  slug: z.string()
    .optional()
    .transform((s) => s?.replace(/[^a-z0-9-]/gi, '').toLowerCase()),
});
```

## NestJS Validation with Zod

```typescript
// common/pipes/zod-validation.pipe.ts
import { PipeTransform, BadRequestException } from '@nestjs/common';
import { ZodSchema, ZodError } from 'zod';

export class ZodValidationPipe implements PipeTransform {
  constructor(private schema: ZodSchema) {}

  transform(value: unknown) {
    try {
      return this.schema.parse(value);
    } catch (error) {
      if (error instanceof ZodError) {
        throw new BadRequestException({
          code: 'VALIDATION_ERROR',
          message: 'Validation failed',
          details: error.errors.map((e) => ({
            field: e.path.join('.'),
            message: e.message,
          })),
        });
      }
      throw error;
    }
  }
}

// Usage in NestJS controller
@Post()
create(@Body(new ZodValidationPipe(createProductSchema)) dto: CreateProductDto) {
  return this.service.create(dto);
}
```

## Rules

1. **All external input is validated** — body, query, params, headers, uploaded files
2. **Type inference from schemas** — never duplicate types manually: `type Dto = z.infer<typeof schema>`
3. **Validation middleware is separate from controller logic** — controllers receive clean, typed data
4. **Coerce query params** — they arrive as strings; use `z.coerce.number()` etc.
5. **Reuse base schemas** — pagination, sorting, and ID validation should be shared
6. **Sanitize in the schema** — use `.transform()` for trimming, lowercasing, stripping HTML
7. **Specific error messages** — use `.min(1, 'Name is required')` instead of relying on defaults
