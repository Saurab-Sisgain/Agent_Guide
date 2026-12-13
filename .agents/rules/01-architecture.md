# Architecture Rules

## 1. Repository Boundaries
- **`frontend/`**: Standalone `pnpm` package (React + TypeScript + Vite), built as a multi-stage Docker image served by Nginx.
- **`backend/`**: `pnpm` workspaces + **Turborepo** monorepo containing:
  - `backend/services/api-gateway`: Public entry point (`CORS`, `helmet`, `express-rate-limit`, OpenAPI aggregation, reverse proxy/BFF).
  - `backend/services/auth-service`: Owns user credentials, `RS256` key signing, and `HttpOnly` Access/Refresh cookies.
  - `backend/services/audit-service`: Consumes RabbitMQ security/domain events into an append-only `audit` PostgreSQL schema and exposes admin `GET /api/v1/audit-logs` via `api-gateway`.
  - `backend/services/<domain>-service`: Focused Express microservices owning a single bounded domain and database schema.
  - `backend/packages/*`: Shared internal TypeScript packages built via **`tsup`** (`config`, `logger`, `errors`, `events`, `auth`).

## 2. Service & Data Isolation
- **No cross-service database access:** A microservice may only read/write its own PostgreSQL database/schema via its own Prisma client.
- **No direct frontend-to-microservice calls:** Browser traffic must go exclusively through `api-gateway`.
- **No circular service dependencies:** Shared DTOs/utilities live in `backend/packages/*`; services never import code directly from another service folder.

## 3. Sync vs. Async Communication
| Pattern | When to Use | Requirements |
| :--- | :--- | :--- |
| **Sync REST/HTTP** | Immediate read/validation needed to fulfill a request | Internal service URL via env, strict timeout, `x-correlation-id` header propagation |
| **Async Events (RabbitMQ)** | Cross-service side effects, eventual consistency, notifications, audit trails, heavy jobs | Durable topic exchanges, versioned event payloads (`v1`), idempotent consumers, Dead-Letter Queues (DLQs); never call `audit-service` synchronously over HTTP on write paths |

## 4. Docker & Environments
- Services must run identically locally via `docker-compose.yml` (Postgres, RabbitMQ, services, gateway, frontend Nginx) and in Turborepo dev (`pnpm --dir backend turbo dev`).
- See [System Overview](../references/architecture-diagrams/system-overview.md) and [Service Ownership](../references/database-schemas/service-ownership.md).
