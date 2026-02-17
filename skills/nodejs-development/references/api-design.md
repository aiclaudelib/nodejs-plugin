# API Design

## REST Conventions

### URL Structure

```
GET    /api/products              → List products (paginated)
GET    /api/products/:id          → Get one product
POST   /api/products              → Create a product
PATCH  /api/products/:id          → Partially update a product
PUT    /api/products/:id          → Fully replace a product (rarely used)
DELETE /api/products/:id          → Delete a product

# Nested resources (when the child only exists in context of the parent)
GET    /api/orders/:orderId/items        → List items for an order
POST   /api/orders/:orderId/items        → Add item to an order

# Actions that don't map to CRUD (use verbs as exception)
POST   /api/orders/:id/cancel            → Cancel an order
POST   /api/auth/login                   → Login
POST   /api/auth/refresh                 → Refresh token
```

**Rules:**
- Plural nouns for resources (`/products`, not `/product`)
- IDs in the path, filters in the query string
- Max 2 levels of nesting (`/orders/:id/items`); beyond that, use a top-level resource with filters
- Use `PATCH` for partial updates (more common), `PUT` for full replacement

### HTTP Status Codes

```
200 OK              → GET success, PATCH/PUT success
201 Created         → POST success (include Location header)
204 No Content      → DELETE success
400 Bad Request     → Validation error, malformed request
401 Unauthorized    → Missing or invalid authentication
403 Forbidden       → Authenticated but insufficient permissions
404 Not Found       → Resource doesn't exist
409 Conflict        → Duplicate resource, business rule violation
422 Unprocessable   → Valid syntax but semantic error
429 Too Many Req    → Rate limited
500 Internal Error  → Bug or unhandled failure
```

## Standard Response Format

Consistent envelope for all responses:

```typescript
// Success (single resource)
{
  "data": {
    "id": "abc-123",
    "name": "Widget",
    "price": 999
  }
}

// Success (list with pagination)
{
  "data": [
    { "id": "abc-123", "name": "Widget" },
    { "id": "def-456", "name": "Gadget" }
  ],
  "meta": {
    "total": 42,
    "page": 1,
    "limit": 20,
    "totalPages": 3
  }
}

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      { "field": "email", "message": "Invalid email format" },
      { "field": "price", "message": "Must be a positive integer" }
    ]
  }
}

// 204 No Content — empty body
```

## Pagination

Offset-based (simpler, good for most cases):
```
GET /api/products?page=2&limit=20
```

Cursor-based (better for large datasets, real-time feeds):
```
GET /api/products?cursor=abc123&limit=20

// Response includes next cursor
{
  "data": [...],
  "meta": {
    "nextCursor": "def456",
    "hasMore": true
  }
}
```

## Filtering and Sorting

```
GET /api/products?categoryId=cat-1&minPrice=1000&maxPrice=5000
GET /api/products?search=widget
GET /api/products?sort=price&order=asc
```

Always validate and whitelist allowed sort fields and filter parameters in the query schema.

## Response Transformation

Map domain models to response DTOs to control what the API exposes:

```typescript
// In the controller or a mapper function
function toProductResponse(product: Product): ProductResponseDto {
  return {
    id: product.id,
    name: product.name,
    description: product.description,
    price: product.price,
    categoryId: product.categoryId,
    isActive: product.isActive,
    createdAt: product.createdAt.toISOString(),
    // Note: password, internal flags, audit fields are excluded
  };
}
```

## Versioning

Prefer URL-based versioning for simplicity:
```
/api/v1/products
/api/v2/products
```

Only create a new version when there are breaking changes. Non-breaking additions (new fields) don't require a new version.

## OpenAPI / Swagger (Optional but Recommended)

For Express with Zod schemas:
```typescript
import { extendZodWithOpenApi } from '@anatine/zod-openapi';
import { z } from 'zod';

extendZodWithOpenApi(z);

const createProductSchema = z.object({
  name: z.string().min(1).openapi({ description: 'Product name', example: 'Widget' }),
  price: z.number().int().positive().openapi({ description: 'Price in cents', example: 999 }),
});
```

For NestJS, use `@nestjs/swagger` which generates OpenAPI from decorators automatically.

## API Design Rules

1. **Consistent response envelope** — always `{ data }` or `{ error }`, never raw arrays or objects
2. **Plural resource names** — `/products`, not `/product`
3. **Use correct HTTP methods and status codes** — don't return 200 for everything
4. **Validate all input** — body, query, params (see validation section)
5. **Paginate all list endpoints** — never return unbounded arrays
6. **Whitelist sortable/filterable fields** — don't expose arbitrary DB access
7. **Transform responses** — never expose raw DB entities, especially with sensitive fields
8. **Idempotent operations** — PUT, DELETE should be safe to retry
