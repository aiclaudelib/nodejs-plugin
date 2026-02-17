# Security

## Security Middleware Stack

Apply these globally in the correct order:

```typescript
// app.ts
import helmet from 'helmet';
import cors from 'cors';
import rateLimit from 'express-rate-limit';
import express from 'express';

const app = express();

// 1. Security headers (XSS, clickjacking, MIME sniffing, etc.)
app.use(helmet());

// 2. CORS — configure explicitly, never use cors() with no options in production
app.use(cors({
  origin: config.allowedOrigins,  // ['https://myapp.com']
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  credentials: true,
  maxAge: 86400, // 24h preflight cache
}));

// 3. Rate limiting
app.use(rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,                   // 100 requests per window
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: { code: 'RATE_LIMITED', message: 'Too many requests' } },
}));

// 4. Body parsing with size limits
app.use(express.json({ limit: '10kb' }));
app.use(express.urlencoded({ extended: true, limit: '10kb' }));
```

## Authentication: JWT

```typescript
// common/middleware/auth.middleware.ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { UnauthorizedError } from '@/common/errors';
import { config } from '@/config';

export interface AuthPayload {
  userId: string;
  role: string;
}

// Augment Express Request
declare global {
  namespace Express {
    interface Request {
      user?: AuthPayload;
    }
  }
}

export function authenticate(req: Request, _res: Response, next: NextFunction) {
  const header = req.headers.authorization;
  if (!header?.startsWith('Bearer ')) {
    throw new UnauthorizedError('Missing or invalid authorization header');
  }

  const token = header.slice(7);
  try {
    const payload = jwt.verify(token, config.auth.jwtSecret) as AuthPayload;
    req.user = payload;
    next();
  } catch {
    throw new UnauthorizedError('Invalid or expired token');
  }
}

/** Require specific roles */
export function authorize(...allowedRoles: string[]) {
  return (req: Request, _res: Response, next: NextFunction) => {
    if (!req.user) {
      throw new UnauthorizedError();
    }
    if (!allowedRoles.includes(req.user.role)) {
      throw new ForbiddenError();
    }
    next();
  };
}
```

Usage:
```typescript
// Public routes — no auth
router.get('/products', controller.list);

// Authenticated routes
router.post('/products', authenticate, controller.create);

// Admin-only routes
router.delete('/products/:id', authenticate, authorize('admin'), controller.delete);
```

## Token Generation

```typescript
// modules/auth/auth.service.ts
import jwt from 'jsonwebtoken';
import bcrypt from 'bcrypt';

export class AuthService {
  async login(email: string, password: string) {
    const user = await this.usersRepository.findByEmail(email);
    if (!user) {
      throw new UnauthorizedError('Invalid credentials');
    }

    const passwordMatch = await bcrypt.compare(password, user.password);
    if (!passwordMatch) {
      throw new UnauthorizedError('Invalid credentials');
    }

    const accessToken = jwt.sign(
      { userId: user.id, role: user.role },
      config.auth.jwtSecret,
      { expiresIn: '15m' },
    );

    const refreshToken = jwt.sign(
      { userId: user.id },
      config.auth.jwtRefreshSecret,
      { expiresIn: '7d' },
    );

    return { accessToken, refreshToken };
  }
}
```

## Secrets Management

```typescript
// config/env.validation.ts
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  JWT_REFRESH_SECRET: z.string().min(32),
  ALLOWED_ORIGINS: z.string().transform((s) => s.split(',')),
});

// Validate at startup — crash immediately if invalid
export const env = envSchema.parse(process.env);
```

**Rules for secrets:**
- Never commit `.env` files (add to `.gitignore`)
- Use `.env.example` with placeholder values as documentation
- Validate ALL env vars at startup — fail fast
- Use different secrets for each environment (dev, staging, prod)
- Rotate secrets periodically
- In production, use a secrets manager (AWS Secrets Manager, Vault, etc.)

## Input Security

```typescript
// Already handled by validation, but explicitly:
// 1. Parameterized queries — ORMs do this by default, NEVER concatenate SQL
// 2. Limit payload size — express.json({ limit: '10kb' })
// 3. Validate content type — reject requests with unexpected content types
// 4. Sanitize output — escape HTML if rendering user content

// If accepting HTML content (like a rich text editor):
import DOMPurify from 'isomorphic-dompurify';

const sanitizedHtml = DOMPurify.sanitize(userInput, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br', 'ul', 'ol', 'li'],
  ALLOWED_ATTR: ['href'],
});
```

## Security Checklist

- [ ] `helmet()` applied globally
- [ ] CORS configured with explicit origins (not `*` in production)
- [ ] Rate limiting on all endpoints, stricter on auth endpoints
- [ ] Body size limited (`express.json({ limit: '10kb' })`)
- [ ] JWT with short expiration + refresh tokens
- [ ] Passwords hashed with bcrypt (cost factor ≥ 10)
- [ ] All env vars validated at startup
- [ ] No secrets in code or git history
- [ ] SQL injection prevented (parameterized queries / ORM)
- [ ] XSS prevented (sanitize user-generated HTML, escape output)
- [ ] Error messages don't leak internal details in production
- [ ] Dependencies audited (`npm audit`)
- [ ] Use `node:` protocol for built-in imports (`import fs from 'node:fs'`)
