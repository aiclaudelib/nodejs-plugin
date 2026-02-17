# Testing

## Testing Strategy

| Test Type | What It Tests | Tools | Speed |
|---|---|---|---|
| **Unit** | Service logic, utils, pure functions | Jest/Vitest + mocks | Fast |
| **Integration** | API endpoints, DB queries, middleware chains | Supertest + test DB | Medium |
| **E2E** | Full user flows across services | Playwright/Cypress (if frontend) | Slow |

**Priority:** Unit > Integration > E2E. Aim for many unit tests, fewer integration tests, and minimal E2E.

## Project Setup (Vitest or Jest)

```typescript
// vitest.config.ts (preferred in 2025+)
import { defineConfig } from 'vitest/config';
import path from 'path';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    include: ['src/**/*.test.ts'],
    coverage: {
      provider: 'v8',
      include: ['src/**/*.ts'],
      exclude: ['src/**/*.test.ts', 'src/**/*.dto.ts', 'src/**/index.ts'],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
    },
  },
});
```

## Unit Tests: Testing Services

Services are the primary unit test target — they contain business logic.

```typescript
// modules/products/tests/products.service.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { ProductsService } from '../products.service';
import { ProductsRepository } from '../products.repository';
import { NotFoundError } from '@/common/errors';

// Create a typed mock of the repository
function createMockRepository(): jest.Mocked<ProductsRepository> {
  return {
    findById: vi.fn(),
    findMany: vi.fn(),
    create: vi.fn(),
    update: vi.fn(),
    softDelete: vi.fn(),
  } as any;
}

describe('ProductsService', () => {
  let service: ProductsService;
  let repo: ReturnType<typeof createMockRepository>;

  beforeEach(() => {
    repo = createMockRepository();
    service = new ProductsService(repo);
  });

  describe('findById', () => {
    it('returns the product when found and active', async () => {
      const product = { id: '1', name: 'Widget', isActive: true };
      repo.findById.mockResolvedValue(product as any);

      const result = await service.findById('1');

      expect(result).toEqual(product);
      expect(repo.findById).toHaveBeenCalledWith('1');
    });

    it('throws NotFoundError when product does not exist', async () => {
      repo.findById.mockResolvedValue(null);

      await expect(service.findById('999')).rejects.toThrow(NotFoundError);
    });

    it('throws NotFoundError when product is inactive', async () => {
      repo.findById.mockResolvedValue({ id: '1', isActive: false } as any);

      await expect(service.findById('1')).rejects.toThrow(NotFoundError);
    });
  });

  describe('create', () => {
    it('creates a product with valid data', async () => {
      const dto = { name: 'Widget', price: 999, categoryId: 'cat-1' };
      const created = { id: 'new-1', ...dto, isActive: true };
      repo.create.mockResolvedValue(created as any);

      const result = await service.create(dto);

      expect(result).toEqual(created);
      expect(repo.create).toHaveBeenCalledWith(dto);
    });
  });

  describe('delete', () => {
    it('soft-deletes an active product', async () => {
      repo.findById.mockResolvedValue({ id: '1', isActive: true } as any);
      repo.softDelete.mockResolvedValue({} as any);

      await service.delete('1');

      expect(repo.softDelete).toHaveBeenCalledWith('1');
    });

    it('throws NotFoundError for non-existent product', async () => {
      repo.findById.mockResolvedValue(null);

      await expect(service.delete('999')).rejects.toThrow(NotFoundError);
      expect(repo.softDelete).not.toHaveBeenCalled();
    });
  });
});
```

## Integration Tests: Testing API Endpoints

```typescript
// modules/products/tests/products.integration.test.ts
import { describe, it, expect, beforeAll, afterAll, beforeEach } from 'vitest';
import request from 'supertest';
import app from '@/app';
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

describe('Products API', () => {
  let testCategory: { id: string };

  beforeAll(async () => {
    // Seed test data
    testCategory = await prisma.category.create({
      data: { name: 'Test Category' },
    });
  });

  afterAll(async () => {
    // Clean up — order matters for foreign keys
    await prisma.product.deleteMany();
    await prisma.category.deleteMany();
    await prisma.$disconnect();
  });

  beforeEach(async () => {
    await prisma.product.deleteMany();
  });

  describe('POST /api/products', () => {
    it('creates a product with valid data', async () => {
      const res = await request(app)
        .post('/api/products')
        .send({
          name: 'Widget',
          price: 999,
          categoryId: testCategory.id,
        })
        .expect(201);

      expect(res.body.data).toMatchObject({
        name: 'Widget',
        price: 999,
      });
      expect(res.body.data.id).toBeDefined();
    });

    it('rejects missing required fields', async () => {
      const res = await request(app)
        .post('/api/products')
        .send({ name: 'Widget' }) // missing price and categoryId
        .expect(400);

      expect(res.body.error.code).toBe('VALIDATION_ERROR');
    });

    it('rejects negative price', async () => {
      await request(app)
        .post('/api/products')
        .send({ name: 'Widget', price: -1, categoryId: testCategory.id })
        .expect(400);
    });
  });

  describe('GET /api/products/:id', () => {
    it('returns 404 for non-existent product', async () => {
      await request(app)
        .get('/api/products/non-existent-id')
        .expect(404);
    });
  });

  describe('GET /api/products', () => {
    it('returns paginated list', async () => {
      // Create test products
      await prisma.product.createMany({
        data: Array.from({ length: 25 }, (_, i) => ({
          name: `Product ${i}`,
          price: 100 * (i + 1),
          categoryId: testCategory.id,
        })),
      });

      const res = await request(app)
        .get('/api/products?page=1&limit=10')
        .expect(200);

      expect(res.body.data).toHaveLength(10);
      expect(res.body.meta.total).toBe(25);
      expect(res.body.meta.totalPages).toBe(3);
    });
  });
});
```

## Test Database Setup

Use a separate database for integration tests:

```bash
# .env.test
DATABASE_URL="postgresql://localhost:5432/myapp_test"
```

```json
// package.json scripts
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:unit": "vitest run --dir src/modules --exclude '**/*.integration.*'",
    "test:integration": "dotenv -e .env.test -- vitest run --include '**/*.integration.*'",
    "test:coverage": "vitest run --coverage",
    "db:test:reset": "dotenv -e .env.test -- prisma migrate reset --force"
  }
}
```

## What to Test, What to Skip

**Always test:**
- Service methods with business logic (branching, error conditions)
- Validation schemas (valid input, invalid input, edge cases)
- Error-handler middleware (mapping errors to correct HTTP responses)
- Utils / helper functions

**Test via integration:**
- Controller → service → repository flow (happy path)
- Auth middleware blocking/allowing requests
- Pagination, filtering, sorting

**Skip:**
- Trivial getters/setters
- ORM model definitions
- Configuration files
- Type-only files (DTOs without logic)

## Testing Rules

1. **Test behavior, not implementation** — check what the function returns/throws, not which internal methods were called
2. **Each test has one reason to fail** — one assertion per behavior (multiple `expect` is fine if testing one behavior)
3. **Tests don't depend on each other** — use `beforeEach` to reset state
4. **Use factories for test data** — don't hardcode objects; use builder functions
5. **Name tests as sentences** — `it('throws NotFoundError when product is inactive')` reads as documentation
6. **Mock at the layer boundary** — service tests mock the repository, not the DB client
