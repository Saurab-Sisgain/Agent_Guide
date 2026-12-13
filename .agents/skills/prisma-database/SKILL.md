---
name: prisma-database
description: >-
  Guides PostgreSQL schema modeling, Prisma Client generation inside a pnpm + Turborepo
  monorepo, service-isolated migrations, transactions, and query optimization. Use when
  defining models, updating schema.prisma, writing seeds, or debugging slow queries.
---

# Prisma & PostgreSQL Skill

Follow [Database Guidelines](../../rules/05-database-guidelines.md) and check [Service Ownership](../../references/database-schemas/service-ownership.md).

## Steps

1. **Respect Per-Service Isolation**
   - Edit only the `prisma/schema.prisma` belonging to the target microservice (`backend/services/<service>/prisma/schema.prisma`).
   - Use either a dedicated database URL per service or PostgreSQL `schemas` (`?schema=<service_name>`) configured per service.
   - Generate the Prisma client to a service-local output path (or per-service dependency) so Turborepo builds never collide across services.

2. **Design Safe Schemas & Indexes**
   - Use explicit `@map` / `@@map` (`snake_case` table/column names in Postgres, `camelCase` fields in Prisma).
   - Add `createdAt DateTime @default(now())`, `updatedAt DateTime @updatedAt`, and `@@index` on foreign keys, status filters, and sort columns.
   - Never expose sensitive columns (`passwordHash`, `refreshTokenHash`) in default query projections.

3. **Write Queries & Transactions Properly**
   - Always use `select` or constrained `include` to avoid over-fetching and N+1 queries:
     - List queries (`GET /<resources>`) must return **minimal summary fields only** with `search`, `page`, and `limit` pagination.
     - Detail queries (`GET /<resources>/:id`) return **complete entity fields** (without `search`/`page`/`limit` unless nested child pagination is specifically needed).
   - Wrap multi-table mutations requiring atomicity in `prisma.$transaction(async (tx) => { ... })`.

4. **Run Migrations & Seeding**
   - Local development: `pnpm --dir backend --filter <service> exec prisma migrate dev --name <descriptive_name>`.
   - Regenerate client after schema edits: `pnpm --dir backend --filter <service> exec prisma generate`.
   - Ensure `prisma/seed.ts` is idempotent (`upsert` instead of blind `create`).

5. **Verify**
   - Run integration tests against an isolated test database/schema and confirm `prisma migrate deploy` succeeds cleanly from a blank Postgres schema.
