# Database & Data Layer

## ORM Choice (2025 Landscape)

| ORM | Best For | Type Safety | Migrations |
|---|---|---|---|
| **Prisma** | Most projects. Schema-first, great DX, strong types. | Excellent | Built-in |
| **Drizzle** | Performance-critical. SQL-like API, lightweight. | Excellent | Built-in (kit) |
| **TypeORM** | Legacy projects, decorator-based style. | Good | Built-in |
| **Knex** | When you need raw SQL control with a query builder. | Manual | Built-in |

**Default recommendation:** Prisma for new projects. Drizzle if performance is critical or you prefer SQL-like syntax.

## Repository Pattern

Abstract data access behind a repository class. This keeps services decoupled from the ORM.

```typescript
// Interface (optional but valuable for testing and swapping)
export interface IProductsRepository {
  findById(id: string): Promise<Product | null>;
  findMany(query: ProductQueryDto): Promise<{ data: Product[]; total: number }>;
  create(data: CreateProductDto): Promise<Product>;
  update(id: string, data: UpdateProductDto): Promise<Product>;
  softDelete(id: string): Promise<void>;
}
```

```typescript
// Prisma implementation
export class ProductsRepository implements IProductsRepository {
  constructor(private prisma: PrismaClient) {}

  async findById(id: string): Promise<Product | null> {
    return this.prisma.product.findUnique({
      where: { id },
      include: { category: true }, // Only include what the service needs
    });
  }

  async findMany(query: ProductQueryDto) {
    const where: Prisma.ProductWhereInput = {
      isActive: true,
      ...(query.categoryId && { categoryId: query.categoryId }),
      ...(query.search && {
        OR: [
          { name: { contains: query.search, mode: 'insensitive' } },
          { description: { contains: query.search, mode: 'insensitive' } },
        ],
      }),
    };

    const [data, total] = await this.prisma.$transaction([
      this.prisma.product.findMany({
        where,
        orderBy: { [query.sort]: query.order },
        skip: (query.page - 1) * query.limit,
        take: query.limit,
      }),
      this.prisma.product.count({ where }),
    ]);

    return { data, total };
  }

  async create(data: CreateProductDto): Promise<Product> {
    return this.prisma.product.create({ data });
  }

  async update(id: string, data: UpdateProductDto): Promise<Product> {
    return this.prisma.product.update({ where: { id }, data });
  }

  async softDelete(id: string): Promise<void> {
    await this.prisma.product.update({
      where: { id },
      data: { isActive: false, deletedAt: new Date() },
    });
  }
}
```

## Migrations

**Always use migrations in production.** Never use `prisma db push` in production.

```bash
# Create a migration after changing schema.prisma
npx prisma migrate dev --name add-products-table

# Apply migrations in production (CI/CD)
npx prisma migrate deploy

# Reset database (dev only!)
npx prisma migrate reset
```

Migration naming convention: `YYYYMMDD_description` or let Prisma auto-name.

**Rules for migrations:**
- Each migration does ONE thing (add table, add column, add index)
- Never modify a deployed migration — create a new one
- Test migrations against a copy of production data before deploying
- Always have a rollback strategy (manual SQL if ORM doesn't support down migrations)

## Transactions

Use transactions when multiple operations must succeed or fail together:

```typescript
// In the service layer
async transferFunds(fromId: string, toId: string, amount: number): Promise<void> {
  await this.prisma.$transaction(async (tx) => {
    const from = await tx.account.update({
      where: { id: fromId },
      data: { balance: { decrement: amount } },
    });

    if (from.balance < 0) {
      throw new BadRequestError('Insufficient funds');
      // The transaction will be rolled back automatically
    }

    await tx.account.update({
      where: { id: toId },
      data: { balance: { increment: amount } },
    });

    await tx.transaction.create({
      data: { fromId, toId, amount, type: 'TRANSFER' },
    });
  });
}
```

## Soft Delete Pattern

Prefer soft deletes for data that might need recovery:

```prisma
model Product {
  id        String    @id @default(cuid())
  name      String
  isActive  Boolean   @default(true)
  deletedAt DateTime?
  // ...

  @@index([isActive])
}
```

Add a global filter in the repository to exclude soft-deleted records by default.

## Database Indexes

Add indexes for:
- Foreign keys (Prisma adds these automatically)
- Fields used in WHERE clauses
- Fields used in ORDER BY
- Unique constraints
- Composite indexes for queries that filter on multiple columns

```prisma
model Product {
  // ...
  @@index([categoryId, isActive])    // Composite for filtered lists
  @@index([name])                     // For search/sort by name
  @@index([createdAt])                // For date-ordered queries
  @@unique([slug, categoryId])        // Business uniqueness constraint
}
```

## Seeding

```typescript
// infrastructure/database/seed.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  // Upsert to make seeding idempotent
  await prisma.category.upsert({
    where: { slug: 'electronics' },
    update: {},
    create: { name: 'Electronics', slug: 'electronics' },
  });

  console.log('Seed complete');
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect());
```

## Rules

1. **Repository is the only layer that imports the ORM** — services never use `prisma` directly
2. **Migrations are version controlled** — commit them alongside the code that uses them
3. **Use transactions for multi-step writes** — never leave the DB in an inconsistent state
4. **Select only what you need** — avoid `include: { everything: true }`; use explicit selects
5. **Index based on queries** — look at your WHERE and ORDER BY clauses, add indexes for those
6. **Soft delete by default** — use `isActive` or `deletedAt`; hard delete only for GDPR/compliance
7. **Store money as integers (cents)** — never use float/decimal for currency in JavaScript
