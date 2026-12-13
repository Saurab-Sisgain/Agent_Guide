# Database Guidelines (PostgreSQL + Prisma)

## 1. Ownership & Isolation
- Each stateful microservice owns its own `prisma/schema.prisma` and isolated PostgreSQL database (or dedicated Postgres schema in local Docker Compose).
- Cross-service data needs must be resolved via **sync REST APIs** or **async RabbitMQ domain events** (maintaining a local read projection if needed)—never cross-schema joins or foreign keys.
- See [Service Ownership Map](../references/database-schemas/service-ownership.md).

## 2. Prisma Client & Connection Management
- Instantiate a single shared `PrismaClient` per service process (with connection pooling limits tuned for container concurrency) and call `prisma.$disconnect()` during graceful shutdown.
- Never import another service's generated `@prisma/client`. Each service configures its own custom Prisma output path or local client dependency inside `backend/services/<service>/`.

## 3. Migrations & Schema Evolution
- Create migrations via `prisma migrate dev` during development; apply in CI/containers with `prisma migrate deploy`.
- **Never** run `prisma migrate reset` or `prisma db push` against shared/staging/production databases.
- Follow expand-and-contract patterns for breaking column/table changes (add nullable -> backfill -> update code -> drop legacy column in a subsequent deploy) to keep rolling Docker deployments safe.

## 4. Query Safety & Performance
- Always specify `select` or tightly scoped `include` on queries—never return password hashes, refresh token hashes, or internal fields.
- **List vs. Detail Projections:** List queries (`GET /<resources>`) must select only minimal summary fields and filter/paginate via `search`, `page`, and `limit` (bounded max page size); detail queries (`GET /<resources>/:id`) return complete entity fields.
- Wrap multi-step mutations that require atomicity in `prisma.$transaction(...)`.
- Add explicit `@@index` entries for foreign keys, `status`, `createdAt`, and frequent query predicates.
