---
name: database-migration
description: >-
  Safe PostgreSQL and Prisma migration checklist covering expand-and-contract zero-downtime
  patterns, index safety, backfills, and rollback validation. Use when altering database
  tables/columns or invoked via /database-migration.
---

# Database Migration Workflow

Follow [Database Guidelines](../../rules/05-database-guidelines.md) and [prisma-database](../prisma-database/SKILL.md).

## Steps

1. **Assess Impact & Backward Compatibility**
   - Confirm edits touch only the owning service's `prisma/schema.prisma`.
   - For breaking changes (renames, drops, non-null additions on populated tables), use **expand-and-contract**:
     1. **Expand:** Add new nullable column/table + dual-write in code.
     2. **Backfill:** Run idempotent backfill script in batches.
     3. **Contract:** Switch reads and drop old column in a follow-up migration/deploy.

2. **Generate & Inspect the SQL Migration**
   - Run `pnpm --dir backend --filter <service> exec prisma migrate dev --create-only --name <change_name>`.
   - Inspect the generated `migration.sql` for:
     - Table locks on large tables (consider `CREATE INDEX CONCURRENTLY` outside Prisma transaction via `-- DisableTransaction` if needed).
     - Unintended `DROP TABLE` / `DROP COLUMN` statements.
     - Missing indexes on new foreign keys or query columns.

3. **Apply, Regenerate & Test**
   - Apply locally (`prisma migrate dev`), regenerate client (`prisma generate`), and update `prisma/seed.ts` if required.
   - Verify `prisma migrate deploy` works against a fresh test schema and run the service's Supertest integration suite.

4. **Document Rollback Plan**
   - Note whether reverting the app container is safe against the migrated schema and what manual down-SQL is needed if rollback is required.
