# TypeScript Patterns

## tsconfig.json for Node.js

```jsonc
{
  "compilerOptions": {
    // Target and module system
    "target": "ES2022",
    "module": "Node16",              // Or "NodeNext" for latest
    "moduleResolution": "Node16",

    // Strict mode — ALWAYS enable all of these
    "strict": true,
    "noUncheckedIndexedAccess": true,  // Arrays/objects return T | undefined
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,

    // Output
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,

    // Path aliases
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },

    // Interop
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "skipLibCheck": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"]
}
```

## ESM Configuration

For ES Modules (recommended for new projects in 2025+):

```jsonc
// package.json
{
  "type": "module",
  "engines": { "node": ">=20" },
  "scripts": {
    "build": "tsc",
    "start": "node dist/main.js",
    "dev": "tsx watch src/main.ts"
  }
}
```

Use `tsx` for development (fast TypeScript execution without build step).

Import built-in modules with the `node:` protocol:
```typescript
import fs from 'node:fs/promises';
import path from 'node:path';
import { createHash } from 'node:crypto';
```

## Type Patterns

### Use interfaces for shapes, types for unions and computations

```typescript
// Interfaces — for object shapes (extendable, shows better in errors)
interface User {
  id: string;
  email: string;
  name: string;
  role: UserRole;
}

// Types — for unions, intersections, mapped types
type UserRole = 'admin' | 'user' | 'moderator';
type UserWithPosts = User & { posts: Post[] };
type Nullable<T> = T | null;
```

### Infer types from schemas (never duplicate)

```typescript
// BAD — defining the type and schema separately
interface CreateUserInput {
  email: string;
  name: string;
}
const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
});

// GOOD — single source of truth
const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
});
type CreateUserInput = z.infer<typeof createUserSchema>;
```

### Branded types for domain safety

```typescript
// Prevent mixing up user IDs and order IDs
type UserId = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };

function createUserId(id: string): UserId {
  return id as UserId;
}

function getUser(id: UserId): Promise<User> { /* ... */ }
function getOrder(id: OrderId): Promise<Order> { /* ... */ }

// Compiler error: can't pass OrderId where UserId is expected
const orderId = createOrderId('order-1');
getUser(orderId); // ✗ Type error!
```

### Result type for operations that can fail

```typescript
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

// Usage
async function parseConfig(path: string): Result<Config, string> {
  try {
    const content = await fs.readFile(path, 'utf-8');
    return { success: true, data: JSON.parse(content) };
  } catch {
    return { success: false, error: `Failed to read config at ${path}` };
  }
}
```

### Utility types

```typescript
// Pick specific fields
type UserSummary = Pick<User, 'id' | 'name' | 'email'>;

// Omit sensitive fields for API response
type UserResponse = Omit<User, 'password' | 'refreshToken'>;

// Make all fields optional (for PATCH updates)
type UpdateUserDto = Partial<CreateUserDto>;

// Require some fields from a partial
type CreateOrderDto = Required<Pick<Order, 'userId' | 'items'>> &
  Partial<Pick<Order, 'notes' | 'couponCode'>>;

// Record for object maps
type RolePermissions = Record<UserRole, string[]>;

// Extract enum values
const SORT_FIELDS = ['name', 'price', 'createdAt'] as const;
type SortField = typeof SORT_FIELDS[number]; // 'name' | 'price' | 'createdAt'
```

### Type guards

```typescript
function isAppError(error: unknown): error is AppError {
  return error instanceof AppError;
}

function isString(value: unknown): value is string {
  return typeof value === 'string';
}

// Discriminated union
interface SuccessResponse {
  status: 'success';
  data: unknown;
}
interface ErrorResponse {
  status: 'error';
  error: { code: string; message: string };
}
type ApiResponse = SuccessResponse | ErrorResponse;

function isError(response: ApiResponse): response is ErrorResponse {
  return response.status === 'error';
}
```

## Async Patterns

```typescript
// Always use async/await, never raw callbacks
// Good
const user = await usersRepository.findById(id);

// Run independent operations in parallel
const [user, orders, notifications] = await Promise.all([
  usersRepository.findById(userId),
  ordersRepository.findByUserId(userId),
  notificationsService.getUnread(userId),
]);

// Handle partial failures with Promise.allSettled
const results = await Promise.allSettled(
  userIds.map((id) => usersService.sendNotification(id)),
);
const failures = results.filter(
  (r): r is PromiseRejectedResult => r.status === 'rejected',
);
if (failures.length > 0) {
  logger.warn({ failureCount: failures.length }, 'Some notifications failed');
}
```

## Rules

1. **Strict mode always on** — including `noUncheckedIndexedAccess`
2. **Never use `any`** — use `unknown` and narrow with type guards, or use specific types
3. **Infer types from schemas** — single source of truth
4. **Use `node:` protocol** for built-in imports
5. **Use `as const`** for literal arrays and objects used as type sources
6. **Prefer `interface` for object shapes**, `type` for unions and computations
7. **Use `tsx` in dev**, compile with `tsc` for production
8. **Path aliases** — use `@/` for project root imports, configure in both tsconfig and bundler
