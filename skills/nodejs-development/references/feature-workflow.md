# Adding New Features — Step-by-Step Workflow

This is the most important section. Follow this checklist every time you add new functionality to a Node.js application.

## Before You Code: Understand the Existing Project

Before adding anything, examine the project:

```bash
# 1. Check the project structure
ls -la src/
ls -la src/modules/ 2>/dev/null || ls -la src/

# 2. Read package.json for framework, ORM, test runner, linter
cat package.json | head -60

# 3. Check TypeScript config
cat tsconfig.json

# 4. Look at an existing module as a reference
ls -la src/modules/*/  # or whatever the pattern is

# 5. Check for existing patterns (error handling, validation, etc.)
find src -name "*.error*" -o -name "*.dto*" -o -name "*.middleware*" | head -20

# 6. Check database schema
cat prisma/schema.prisma 2>/dev/null || find . -name "*.entity.ts" | head -10
```

**CRITICAL:** Always match the existing project's patterns. If the project uses Zod, don't introduce Joi. If it uses class-based controllers, don't add functional ones. Consistency is more important than personal preference.

---

## The Feature Workflow (8 Steps)

### Step 1: Define the Data Model

Start with the domain model and database schema.

**If using Prisma:**
```prisma
// Add to prisma/schema.prisma
model Product {
  id          String   @id @default(cuid())
  name        String
  description String?
  price       Int      // Store in cents to avoid floating point
  categoryId  String
  category    Category @relation(fields: [categoryId], references: [id])
  isActive    Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([categoryId])
  @@index([isActive, createdAt])
}
```

Then generate and run the migration:
```bash
npx prisma migrate dev --name add-products
npx prisma generate
```

**If using TypeORM:**
```typescript
// products/products.entity.ts
@Entity('products')
export class ProductEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  name: string;

  @Column({ type: 'int' })
  price: number;

  @ManyToOne(() => CategoryEntity)
  @JoinColumn({ name: 'category_id' })
  category: CategoryEntity;

  @CreateDateColumn()
  createdAt: Date;
}
```

**Domain model** (separate from entity if they differ):
```typescript
// products/products.model.ts
export interface Product {
  id: string;
  name: string;
  description: string | null;
  price: number;
  categoryId: string;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

---

### Step 2: Create DTOs and Validation Schemas

Define what the API accepts and returns. Validate at the boundary.

```typescript
// products/products.dto.ts
import { z } from 'zod';

// Input validation schemas
export const createProductSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().max(2000).optional(),
  price: z.number().int().positive(), // cents
  categoryId: z.string().cuid(),
});

export const updateProductSchema = createProductSchema.partial();

export const productQuerySchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  categoryId: z.string().cuid().optional(),
  search: z.string().max(100).optional(),
  sort: z.enum(['name', 'price', 'createdAt']).default('createdAt'),
  order: z.enum(['asc', 'desc']).default('desc'),
});

// Derived types (never define manually what you can infer)
export type CreateProductDto = z.infer<typeof createProductSchema>;
export type UpdateProductDto = z.infer<typeof updateProductSchema>;
export type ProductQueryDto = z.infer<typeof productQuerySchema>;

// Response DTO (what the API returns — exclude sensitive fields)
export interface ProductResponseDto {
  id: string;
  name: string;
  description: string | null;
  price: number;
  categoryId: string;
  isActive: boolean;
  createdAt: string; // ISO string for JSON
}
```

---

### Step 3: Create the Repository

Data access layer — only database operations, no business logic.

```typescript
// products/products.repository.ts
import { PrismaClient, Prisma } from '@prisma/client';
import { Product } from './products.model';
import { ProductQueryDto, CreateProductDto, UpdateProductDto } from './products.dto';

export class ProductsRepository {
  constructor(private prisma: PrismaClient) {}

  async findMany(query: ProductQueryDto): Promise<{ data: Product[]; total: number }> {
    const where: Prisma.ProductWhereInput = {
      isActive: true,
      ...(query.categoryId && { categoryId: query.categoryId }),
      ...(query.search && {
        name: { contains: query.search, mode: 'insensitive' },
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

  async findById(id: string): Promise<Product | null> {
    return this.prisma.product.findUnique({ where: { id } });
  }

  async create(data: CreateProductDto): Promise<Product> {
    return this.prisma.product.create({ data });
  }

  async update(id: string, data: UpdateProductDto): Promise<Product> {
    return this.prisma.product.update({ where: { id }, data });
  }

  async softDelete(id: string): Promise<Product> {
    return this.prisma.product.update({
      where: { id },
      data: { isActive: false },
    });
  }
}
```

---

### Step 4: Create the Service

Business logic layer. This is where rules and orchestration live.

```typescript
// products/products.service.ts
import { ProductsRepository } from './products.repository';
import { CreateProductDto, UpdateProductDto, ProductQueryDto } from './products.dto';
import { NotFoundError, ConflictError } from '@/common/errors';
import { Product } from './products.model';

export class ProductsService {
  constructor(private productsRepository: ProductsRepository) {}

  async list(query: ProductQueryDto) {
    const { data, total } = await this.productsRepository.findMany(query);
    return {
      data,
      meta: {
        total,
        page: query.page,
        limit: query.limit,
        totalPages: Math.ceil(total / query.limit),
      },
    };
  }

  async findById(id: string): Promise<Product> {
    const product = await this.productsRepository.findById(id);
    if (!product || !product.isActive) {
      throw new NotFoundError('Product', id);
    }
    return product;
  }

  async create(dto: CreateProductDto): Promise<Product> {
    // Business rules go here
    // e.g., check category exists, enforce pricing rules, etc.
    return this.productsRepository.create(dto);
  }

  async update(id: string, dto: UpdateProductDto): Promise<Product> {
    // Ensure exists
    await this.findById(id);
    return this.productsRepository.update(id, dto);
  }

  async delete(id: string): Promise<void> {
    await this.findById(id);
    await this.productsRepository.softDelete(id);
  }
}
```

---

### Step 5: Create the Controller / Routes

The HTTP layer — thin, delegates everything to the service.

**Express style:**
```typescript
// products/products.controller.ts
import { Router, Request, Response, NextFunction } from 'express';
import { ProductsService } from './products.service';
import { createProductSchema, updateProductSchema, productQuerySchema } from './products.dto';
import { validate, validateQuery } from '@/common/middleware/validate.middleware';

export class ProductsController {
  public router = Router();

  constructor(private productsService: ProductsService) {
    this.router.get('/', validateQuery(productQuerySchema), this.list);
    this.router.get('/:id', this.findOne);
    this.router.post('/', validate(createProductSchema), this.create);
    this.router.patch('/:id', validate(updateProductSchema), this.update);
    this.router.delete('/:id', this.delete);
  }

  private list = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const result = await this.productsService.list(req.query as any);
      res.json(result);
    } catch (error) {
      next(error);
    }
  };

  private findOne = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const product = await this.productsService.findById(req.params.id);
      res.json({ data: product });
    } catch (error) {
      next(error);
    }
  };

  private create = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const product = await this.productsService.create(req.body);
      res.status(201).json({ data: product });
    } catch (error) {
      next(error);
    }
  };

  private update = async (req: Request, res: Response, next: NextFunction) => {
    try {
      const product = await this.productsService.update(req.params.id, req.body);
      res.json({ data: product });
    } catch (error) {
      next(error);
    }
  };

  private delete = async (req: Request, res: Response, next: NextFunction) => {
    try {
      await this.productsService.delete(req.params.id);
      res.status(204).send();
    } catch (error) {
      next(error);
    }
  };
}
```

**NestJS style:**
```typescript
// products/products.controller.ts
@Controller('products')
export class ProductsController {
  constructor(private productsService: ProductsService) {}

  @Get()
  list(@Query(new ZodValidationPipe(productQuerySchema)) query: ProductQueryDto) {
    return this.productsService.list(query);
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.productsService.findById(id);
  }

  @Post()
  @HttpCode(HttpStatus.CREATED)
  create(@Body(new ZodValidationPipe(createProductSchema)) dto: CreateProductDto) {
    return this.productsService.create(dto);
  }
}
```

---

### Step 6: Register the Module

Wire the new module into the application.

**Express:**
```typescript
// In app.ts or loaders/container.ts
import { ProductsRepository } from '@/modules/products/products.repository';
import { ProductsService } from '@/modules/products/products.service';
import { ProductsController } from '@/modules/products/products.controller';

// In container
const productsRepository = new ProductsRepository(prisma);
const productsService = new ProductsService(productsRepository);
const productsController = new ProductsController(productsService);

// In app
app.use('/api/products', productsController.router);
```

**NestJS:**
```typescript
// products/products.module.ts
@Module({
  imports: [PrismaModule],
  controllers: [ProductsController],
  providers: [ProductsService, ProductsRepository],
  exports: [ProductsService], // Only export if other modules need it
})
export class ProductsModule {}

// Then import in app.module.ts
@Module({
  imports: [ProductsModule, /* ... */],
})
export class AppModule {}
```

---

### Step 7: Write Tests

Write tests in this priority order:

```typescript
// __tests__/products.service.test.ts
describe('ProductsService', () => {
  let service: ProductsService;
  let repository: jest.Mocked<ProductsRepository>;

  beforeEach(() => {
    repository = {
      findById: jest.fn(),
      findMany: jest.fn(),
      create: jest.fn(),
      update: jest.fn(),
      softDelete: jest.fn(),
    } as any;
    service = new ProductsService(repository);
  });

  describe('findById', () => {
    it('should return product when found', async () => {
      const mockProduct = { id: '1', name: 'Test', isActive: true } as Product;
      repository.findById.mockResolvedValue(mockProduct);

      const result = await service.findById('1');
      expect(result).toEqual(mockProduct);
    });

    it('should throw NotFoundError when product not found', async () => {
      repository.findById.mockResolvedValue(null);

      await expect(service.findById('1')).rejects.toThrow(NotFoundError);
    });

    it('should throw NotFoundError when product is inactive', async () => {
      repository.findById.mockResolvedValue({ id: '1', isActive: false } as Product);

      await expect(service.findById('1')).rejects.toThrow(NotFoundError);
    });
  });
});
```

**Integration test (if applicable):**
```typescript
// __tests__/products.integration.test.ts
describe('Products API', () => {
  it('POST /api/products should create a product', async () => {
    const response = await request(app)
      .post('/api/products')
      .send({ name: 'Widget', price: 999, categoryId: testCategory.id })
      .expect(201);

    expect(response.body.data).toMatchObject({
      name: 'Widget',
      price: 999,
    });
  });

  it('POST /api/products should reject invalid input', async () => {
    await request(app)
      .post('/api/products')
      .send({ name: '' }) // Empty name
      .expect(400);
  });
});
```

---

### Step 8: Final Checklist

Before considering the feature complete:

- [ ] **Data model** — schema/migration created and applied
- [ ] **Validation** — all inputs validated with Zod/Joi schemas
- [ ] **Error handling** — service throws domain errors, controller passes to error middleware
- [ ] **Authorization** — endpoint protected if it should be (auth middleware applied)
- [ ] **Tests** — service unit tests + at least one happy-path integration test
- [ ] **Types** — no `any` types, all function signatures typed
- [ ] **Naming** — consistent with existing codebase conventions
- [ ] **Response format** — matches the project's standard response envelope
- [ ] **Logging** — important operations logged (creation, deletion, errors)
- [ ] **Index/export** — module exported and registered in the app

---

## Adding Non-CRUD Features

### Background Job / Queue Task

```
1. Define the job payload type in the module's types
2. Create a job processor in the module: products/products.jobs.ts
3. Register the processor with Bull/BullMQ in infrastructure/queue/
4. Trigger the job from the service layer
5. Add error handling and retry logic to the processor
6. Test the processor independently with mocked dependencies
```

### Event / Webhook Handler

```
1. Define the event payload type
2. Create an event handler in the module
3. Use the pub/sub pattern (EventEmitter or message queue)
4. Emit events from the service layer, never from controllers
5. Handle failures gracefully (retry, dead-letter queue)
```

### Scheduled Task (Cron)

```
1. Create a scheduled service: products/products.scheduler.ts
2. Use node-cron or the framework's scheduler (NestJS @Cron)
3. The scheduler calls the service — it IS a controller of sorts
4. Add logging for every run (start, end, items processed)
5. Ensure idempotency (safe to run twice)
```
