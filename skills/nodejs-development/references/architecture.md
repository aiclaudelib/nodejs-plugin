# Architecture & Project Structure

## Project Organization: Feature-First (Domain Modules)

Organize code by **feature/domain**, not by technical role. Each module is a self-contained vertical slice.

```
src/
├── modules/
│   ├── users/
│   │   ├── users.controller.ts      # HTTP layer (routes, request/response)
│   │   ├── users.service.ts         # Business logic
│   │   ├── users.repository.ts      # Data access
│   │   ├── users.model.ts           # Entity / domain model
│   │   ├── users.dto.ts             # Input/output DTOs with validation
│   │   ├── users.errors.ts          # Module-specific errors
│   │   ├── users.routes.ts          # Route definitions (if Express)
│   │   ├── users.module.ts          # Module registration (if NestJS)
│   │   └── __tests__/
│   │       ├── users.service.test.ts
│   │       ├── users.controller.test.ts
│   │       └── users.integration.test.ts
│   ├── orders/
│   │   └── ... (same structure)
│   └── auth/
│       └── ... (same structure)
│
├── common/                           # Shared utilities
│   ├── errors/                       # Base error classes
│   │   ├── app-error.ts
│   │   ├── not-found.error.ts
│   │   ├── validation.error.ts
│   │   └── index.ts
│   ├── middleware/                    # Global middleware
│   │   ├── error-handler.middleware.ts
│   │   ├── auth.middleware.ts
│   │   ├── validate.middleware.ts
│   │   ├── rate-limit.middleware.ts
│   │   └── request-logger.middleware.ts
│   ├── guards/                       # Authorization guards
│   ├── interceptors/                 # Response transformers
│   ├── decorators/                   # Custom decorators (NestJS)
│   ├── types/                        # Shared TypeScript types
│   │   ├── express.d.ts             # Express augmentations
│   │   └── common.types.ts
│   └── utils/                        # Pure utility functions
│       ├── pagination.ts
│       ├── slug.ts
│       └── date.ts
│
├── config/                           # Configuration
│   ├── index.ts                      # Aggregated config export
│   ├── database.config.ts
│   ├── auth.config.ts
│   ├── app.config.ts
│   └── env.validation.ts            # Validate env vars at startup
│
├── infrastructure/                   # External concerns
│   ├── database/
│   │   ├── prisma/
│   │   │   ├── schema.prisma
│   │   │   └── migrations/
│   │   ├── connection.ts
│   │   └── seed.ts
│   ├── cache/
│   │   └── redis.client.ts
│   ├── queue/
│   │   └── bull.config.ts
│   ├── mail/
│   │   └── mailer.service.ts
│   └── logging/
│       └── logger.ts                 # Structured logger (pino/winston)
│
├── app.ts                            # Express app setup (middleware, routes)
├── server.ts                         # HTTP server bootstrap
└── main.ts                           # Entry point
```

## The Three-Layer Architecture

Every request flows through exactly three layers:

```
HTTP Request
    │
    ▼
┌─────────────────────┐
│   CONTROLLER LAYER   │  ← Handles HTTP concerns (req/res, status codes)
│   (Thin, no logic)   │  ← Calls service, returns formatted response
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    SERVICE LAYER     │  ← Contains ALL business logic
│   (Framework-free)   │  ← Orchestrates operations, enforces rules
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   REPOSITORY LAYER   │  ← Data access only (queries, mutations)
│   (DB-specific)      │  ← Returns domain models, hides ORM details
└─────────────────────┘
```

### Rules for Each Layer

**Controller** — the thinnest layer:
- Parse and validate request input (delegate to validation middleware)
- Call the appropriate service method
- Format the HTTP response (status code, body structure)
- NEVER contains business logic, DB queries, or calls to other controllers

**Service** — where the logic lives:
- Implements business rules and workflows
- Orchestrates calls to one or more repositories
- Handles transactions when multiple DB operations must be atomic
- Throws domain-specific errors (not HTTP errors)
- Has NO knowledge of HTTP (no req/res objects)
- Should be testable without any framework

**Repository** — data access abstraction:
- Encapsulates all database queries
- Returns domain models (not raw DB rows or ORM entities)
- Maps between DB schema and domain model if they differ
- One repository per aggregate root / main entity
- Enables swapping the database without changing service code

## Example: Express (Layered)

```typescript
// users.controller.ts
import { Router, Request, Response, NextFunction } from 'express';
import { UsersService } from './users.service';
import { CreateUserDto, createUserSchema } from './users.dto';
import { validate } from '@/common/middleware/validate.middleware';

export class UsersController {
  public router = Router();

  constructor(private usersService: UsersService) {
    this.router.post('/', validate(createUserSchema), this.create);
    this.router.get('/:id', this.findOne);
  }

  private create = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const user = await this.usersService.create(req.body as CreateUserDto);
      res.status(201).json({ data: user });
    } catch (error) {
      next(error);
    }
  };

  private findOne = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const user = await this.usersService.findById(req.params.id);
      res.json({ data: user });
    } catch (error) {
      next(error);
    }
  };
}
```

```typescript
// users.service.ts
import { UsersRepository } from './users.repository';
import { CreateUserDto } from './users.dto';
import { NotFoundError } from '@/common/errors';
import { hashPassword } from '@/common/utils/crypto';

export class UsersService {
  constructor(private usersRepository: UsersRepository) {}

  async create(dto: CreateUserDto) {
    const existing = await this.usersRepository.findByEmail(dto.email);
    if (existing) {
      throw new ConflictError('User with this email already exists');
    }

    const hashedPassword = await hashPassword(dto.password);
    return this.usersRepository.create({
      ...dto,
      password: hashedPassword,
    });
  }

  async findById(id: string) {
    const user = await this.usersRepository.findById(id);
    if (!user) {
      throw new NotFoundError('User', id);
    }
    return user;
  }
}
```

```typescript
// users.repository.ts
import { PrismaClient } from '@prisma/client';
import { User } from './users.model';

export class UsersRepository {
  constructor(private prisma: PrismaClient) {}

  async create(data: Omit<User, 'id' | 'createdAt' | 'updatedAt'>): Promise<User> {
    return this.prisma.user.create({ data });
  }

  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { id } });
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { email } });
  }
}
```

## Example: NestJS (Module-Based)

```typescript
// users.module.ts
@Module({
  imports: [PrismaModule],
  controllers: [UsersController],
  providers: [UsersService, UsersRepository],
  exports: [UsersService],
})
export class UsersModule {}
```

NestJS provides dependency injection natively. The same layered pattern applies — controller → service → repository — with decorators handling the wiring.

## Dependency Injection Without a Framework

For Express or Fastify without NestJS, wire dependencies manually at startup:

```typescript
// loaders/container.ts
import { PrismaClient } from '@prisma/client';
import { UsersRepository } from '@/modules/users/users.repository';
import { UsersService } from '@/modules/users/users.service';
import { UsersController } from '@/modules/users/users.controller';

export function createContainer() {
  const prisma = new PrismaClient();

  // Repositories
  const usersRepository = new UsersRepository(prisma);

  // Services
  const usersService = new UsersService(usersRepository);

  // Controllers
  const usersController = new UsersController(usersService);

  return { prisma, usersController /* ... */ };
}
```

```typescript
// app.ts
import express from 'express';
import { createContainer } from './loaders/container';
import { errorHandler } from '@/common/middleware/error-handler.middleware';

const app = express();
const container = createContainer();

app.use(express.json());
app.use('/api/users', container.usersController.router);
app.use(errorHandler);

export default app;
```

For larger projects, consider using `tsyringe`, `awilix`, or `inversify` for automated DI.

## Application Bootstrap Pattern

Split startup into discrete loaders to make it testable and clear:

```typescript
// server.ts
import app from './app';
import { config } from './config';
import { logger } from './infrastructure/logging/logger';
import { connectDatabase } from './infrastructure/database/connection';

async function bootstrap() {
  await connectDatabase();
  logger.info('Database connected');

  const server = app.listen(config.port, () => {
    logger.info(`Server running on port ${config.port}`);
  });

  // Graceful shutdown
  const shutdown = async (signal: string) => {
    logger.info(`${signal} received. Shutting down gracefully...`);
    server.close(async () => {
      await disconnectDatabase();
      process.exit(0);
    });

    // Force exit after 10 seconds
    setTimeout(() => process.exit(1), 10_000);
  };

  process.on('SIGTERM', () => shutdown('SIGTERM'));
  process.on('SIGINT', () => shutdown('SIGINT'));
}

bootstrap().catch((err) => {
  logger.fatal(err, 'Failed to start server');
  process.exit(1);
});
```

## Key Architecture Rules

1. **Dependencies flow inward** — controllers depend on services, services depend on repositories, never the reverse
2. **One module = one domain concept** — users, orders, payments are modules, not "controllers", "services", "models"
3. **Shared code goes to `common/`** — but only truly shared code, not "I might need it later"
4. **Configuration is validated at startup** — fail fast if env vars are missing
5. **Infrastructure is swappable** — business logic never imports directly from Prisma, Redis, etc. — it goes through an abstraction
6. **No circular dependencies** — if module A needs module B and B needs A, extract shared logic to a third module
7. **Use barrel exports (`index.ts`)** only at module boundaries, not inside modules
