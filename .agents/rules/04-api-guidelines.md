# Backend & API Guidelines (Express + Microservices)

## 1. Modular Service Structure
Inside each `backend/services/<service>/src/`:
- `app.ts` (Express wiring, global middleware, module route mounting, error handler) & `server.ts` (startup, `SIGTERM`/`SIGINT` graceful shutdown)
- `config/` (Zod env parsing, DB/RabbitMQ client setup) & `middleware/` (auth, Zod validator, correlation ID, error handler)
- `modules/<module>/` (domain-isolated feature modules) containing subfolders:
  - `routes/` (Express Router + OpenAPI registration + Zod validation middleware)
  - `controllers/` (HTTP request/response translation only)
  - `services/` (business logic, Prisma transactions, RabbitMQ event publishing)
  - `repositories/` (optional Prisma query isolation for complex domains)
  - `schemas/` (Zod request/query/response DTO schemas + OpenAPI metadata)

## 2. API Gateway & Routing
- Expose endpoints under `/api/v1/<resource>` via `services/api-gateway`.
- Inject or propagate `x-correlation-id` (UUID v4) on every incoming request and forward it to downstream HTTP calls and RabbitMQ event headers.
- Every service must implement `GET /health/live` (process alive) and `GET /health/ready` (DB + RabbitMQ reachable) for Docker healthchecks.

## 3. Read Contracts, Validation & Error Handling
- **List `GET /api/v1/<resources>`:** Return **minimal/summary fields only** (tight Prisma `select`, no heavy nested blobs) and support `search`, `page`, and `limit` query parameters.
- **Detail `GET /api/v1/<resources>/:id`:** Return **complete entity data** (without `search`, `page`, `limit` unless nested child pagination is specifically required).
- Validate all `env` variables at startup with Zod (fail fast on missing config).
- Validate every `req.body`, `req.query`, and `req.params` with Zod before reaching controllers.
- Never leak raw stack traces or Prisma internals to clients. Throw typed `AppError` subclasses (`BadRequestError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError`) caught by a single centralized Express error middleware.
- Follow the standard error and pagination formats in [OpenAPI Conventions](../references/api-contracts/openapi-conventions.md).

## 4. Logging, Auditing & OpenAPI Documentation
- Use **`pino`** and **`pino-http`** strictly for operational request/diagnostic JSON logs (never as a substitute for structured business/security audit trails). Include `correlationId`, `service`, and `userId` (when authenticated); redact `password`, `token`, `cookie`, and `authorization` headers.
- Publish immutable security/auth events (`login`, `logout`, `password_reset`, `role_change`) and key domain mutations (`create`, `update`, `delete`) to **RabbitMQ** for `audit-service`.
- Keep **OpenAPI / Swagger** specs updated whenever an endpoint, request body, query param, or response changes so `frontend/` can regenerate `openapi-typescript` types.
