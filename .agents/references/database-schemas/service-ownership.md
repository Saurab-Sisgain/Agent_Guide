# Database Service Ownership & Boundary Rules

Each stateful microservice in `backend/services/` owns an isolated PostgreSQL database (or dedicated Postgres schema in local Docker Compose) managed strictly by its own Prisma schema and migrations.

---

## 1. Ownership Matrix *(Update as Services Are Added)*

| Microservice | Postgres Schema / DB | Owned Models (Examples) | External Sharing Mechanism |
| :--- | :--- | :--- | :--- |
| `api-gateway` | None (stateless) | — | Stateless proxy, OpenAPI aggregation, `RS256` verification |
| `auth-service` | `auth` (`auth_db`) | `User`, `RefreshToken`, `Role` | `RS256` JWT claims + `auth.*` RabbitMQ events |
| `audit-service` | `audit` (`audit_db`) | `AuditLog` (append-only), `ProcessedEvent` | Consumes RabbitMQ auth/domain events; admin `GET /api/v1/audit-logs` via Gateway |
| `<domain>-service` | `<domain>` (`<domain>_db`) | Domain entities + `ProcessedEvent` (idempotency) | REST endpoints (via Gateway/internal HTTP) + RabbitMQ events |

---

## 2. Non-Negotiable Isolation Rules
1. **No Cross-Schema Joins or Foreign Keys:** Even when local Docker Compose hosts schemas inside one PostgreSQL container, a service's `DATABASE_URL` and Prisma `schema.prisma` must access only its own schema.
2. **Referencing External Entities:** Store only the foreign service's entity UUID (e.g., `userId String`) without a database-level `FOREIGN KEY` constraint across service boundaries.
3. **Read Projections via RabbitMQ Events:** When a service needs cached display attributes owned by another service (e.g., user display name), subscribe to RabbitMQ domain events (e.g., `user.updated.v1`) and store a local read projection using `ProcessedEvent` idempotency tracking.
4. **Separate Prisma Outputs:** Configure distinct generated client output paths or local Prisma installs per service so Turborepo parallel builds and `tsup` bundles never overwrite another service's Prisma client.
