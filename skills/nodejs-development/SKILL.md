---
name: nodejs-development
description: Can work with Node.js backend development properly. Use when creating new features, modules, APIs, services, or entire Node.js applications. Covers architecture, project structure, error handling, validation, testing, database patterns, security, API design, and TypeScript best practices. Always read this skill before writing any Node.js backend code.
---

# Node.js Development Skill

A complete guide for building production-grade Node.js applications. This skill is organized into focused sections — read the relevant ones before writing code.

## When To Use This Skill

- Creating a new Node.js project or microservice
- Adding a new feature / module / endpoint to an existing project
- Refactoring or restructuring Node.js code
- Setting up error handling, validation, testing, or security
- Working with databases (ORM, migrations, repository pattern)
- Designing REST or GraphQL APIs

## Core Principles

1. **TypeScript first** — always use TypeScript with strict mode
2. **Layered architecture** — separate concerns into controller → service → repository
3. **Modularity** — organize by feature/domain, not by technical role
4. **Explicit error handling** — use custom error classes and centralized handlers
5. **Validation at the boundary** — validate all input before it reaches business logic
6. **Test everything meaningful** — unit tests for logic, integration tests for flows
7. **Security by default** — never trust input, protect secrets, use helmet/cors

---

## Section Reference

Read the sections relevant to your task BEFORE writing code.

### 🏗️ Architecture & Project Structure
**File:** `references/architecture.md`
**Read when:** Starting a new project, adding a new module, or restructuring.
Covers: folder organization, layered architecture, dependency injection, module boundaries.

### 🔄 Adding New Features (Workflow)
**File:** `references/feature-workflow.md`
**Read when:** Adding ANY new functionality — this is the most important section.
Covers: step-by-step checklist from planning to deployment for adding new endpoints, services, background jobs.

### ⚠️ Error Handling
**File:** `references/error-handling.md`
**Read when:** Setting up error handling or adding new error types.
Covers: custom error classes, centralized error middleware, async error catching, operational vs programmer errors.

### ✅ Validation
**File:** `references/validation.md`
**Read when:** Adding input validation to endpoints or services.
Covers: Zod/Joi schemas, validation middleware, DTO patterns, sanitization.

### 🧪 Testing
**File:** `references/testing.md`
**Read when:** Writing tests or setting up testing infrastructure.
Covers: unit tests, integration tests, test structure, mocking, test databases.

### 🗄️ Database & Data Layer
**File:** `references/database.md`
**Read when:** Working with databases, ORM, migrations, or data access patterns.
Covers: repository pattern, Prisma/TypeORM/Drizzle, migrations, transactions, query optimization.

### 🔒 Security
**File:** `references/security.md`
**Read when:** Hardening the application, adding auth, or handling sensitive data.
Covers: authentication (JWT/OAuth), authorization (RBAC), helmet, CORS, rate limiting, secrets management.

### 🌐 API Design
**File:** `references/api-design.md`
**Read when:** Designing REST or GraphQL APIs.
Covers: REST conventions, response formats, pagination, versioning, OpenAPI/Swagger, GraphQL patterns.

### 📘 TypeScript Patterns
**File:** `references/typescript.md`
**Read when:** Configuring TypeScript or applying advanced type patterns.
Covers: tsconfig, strict mode, generics, utility types, branded types, type guards, ESM configuration.

---

## Quick Start: Adding a New Feature

If you're adding a new feature to an existing project, here is the minimum reading order:

1. **Always read:** `references/feature-workflow.md` — the step-by-step checklist
2. **If touching the DB:** `references/database.md`
3. **If adding endpoints:** `references/api-design.md` + `references/validation.md`
4. **If it can fail:** `references/error-handling.md` (hint: it always can)
5. **When done:** `references/testing.md`

## Quick Start: New Project

If you're starting a project from scratch:

1. `references/architecture.md` — set up the project structure
2. `references/typescript.md` — configure TypeScript properly
3. `references/error-handling.md` — set up centralized error handling
4. `references/security.md` — configure security middleware
5. Then follow the feature workflow for each feature
