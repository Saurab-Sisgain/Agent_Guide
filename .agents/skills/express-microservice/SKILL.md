---
name: express-microservice
description: >-
  Guides scaffolding and implementing Express + TypeScript microservices in the backend/
  pnpm + Turborepo monorepo using tsup, tsx, Zod validation, centralized error middleware,
  pino logging, correlation IDs, OpenAPI specs, and graceful shutdown. Use when creating
  a new microservice or adding endpoints to an existing backend/services/<name> service.
---

# Express Microservice Skill

Follow [API Guidelines](../../rules/04-api-guidelines.md) and [Architecture Rules](../../rules/01-architecture.md).

## Steps

1. **Scaffold or Inspect Service Structure (`backend/services/<name>/`)**
   - Include `package.json` (`"workspace:*"` deps on `backend/packages/*`), `tsconfig.json`, `tsup.config.ts`, `Dockerfile`, `.env.example`, and `prisma/schema.prisma` (if stateful).
   - Standard source layout:
     - `src/config/env.ts` — Zod-validated environment schema (fail fast on boot).
     - `src/app.ts` — Express instance, `pino-http` + `x-correlation-id` middleware, module route mounting, OpenAPI mount, centralized error handler.
     - `src/server.ts` — HTTP listener + `SIGTERM`/`SIGINT` graceful shutdown (close HTTP server, Prisma `$disconnect()`, RabbitMQ channel/connection).
     - `src/config/` & `src/middleware/` — shared service configuration, auth, Zod validation, and error middleware.
     - `src/modules/<module>/` — domain-isolated modules containing `routes/`, `controllers/`, `services/`, `repositories/` (optional), and `schemas/`.

2. **Validate Every Boundary & Enforce Read Contracts with Zod**
   - Parse `req.body`, `req.query`, and `req.params` using shared Express validation middleware before controllers execute.
   - **List `GET`:** Validate `search`, `page`, and `limit` query params and project **minimal summary fields only** in the response schema and Prisma `select`.
   - **Detail `GET /:id`:** Return **complete entity data** (no `search`, `page`, `limit` unless nested child pagination is specifically needed).
   - Attach OpenAPI metadata to Zod schemas inside `modules/<module>/schemas/` so the service serves an up-to-date `/openapi.json` document.
   - Respect file/function size limits (**150 lines** max per function/service/handler, **500 lines** max per file).

3. **Handle Errors Uniformly**
   - Wrap async handlers (or use Express 5 / `express-async-errors`) and throw typed `AppError` subclasses from `packages/errors`.
   - Ensure the centralized error middleware logs unexpected `5xx` errors via `pino` with `correlationId` and returns the standard JSON envelope in [OpenAPI Conventions](../../references/api-contracts/openapi-conventions.md).

4. **Implement Health Checks & Internal HTTP Calls**
   - Expose `GET /health/live` (200 OK) and `GET /health/ready` (verifies Postgres `SELECT 1` and RabbitMQ channel health).
   - For sync inter-service HTTP calls, pass `x-correlation-id`, enforce explicit request timeouts (`AbortSignal.timeout`), and map upstream failures cleanly.

5. **Verify**
   - Run `pnpm --dir backend --filter <service> typecheck`, `build` (`tsup`), `lint`, and `test` (`vitest` + `supertest`).
