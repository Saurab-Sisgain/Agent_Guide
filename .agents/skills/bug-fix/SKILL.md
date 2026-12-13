---
name: bug-fix
description: >-
  Structured debugging and bug-fix workflow from reproduction (using correlation IDs,
  logs, and failing tests) through root-cause fix and regression testing. Use when
  investigating or fixing a bug or invoked via /bug-fix.
---

# Bug Fix Workflow

Use [Bug Report Template](../../templates/bug-report-template.md) to document non-trivial defects.

## Steps

1. **Reproduce & Trace**
   - Capture exact reproduction steps, HTTP status/payload, or React console/UI failure.
   - On backend/gateway issues, trace the request using `x-correlation-id` across `api-gateway`, downstream Express services (`pino` logs), and RabbitMQ DLQs.

2. **Write a Failing Regression Test First**
   - Add a targeted Vitest + `@testing-library/react` test (`frontend/`) or Vitest + `supertest` test (`backend/`) that reproduces the exact bug and fails before any code edit.

3. **Isolate & Fix Root Cause**
   - Check common culprits in this stack:
     - Stale TanStack Query keys or missing cache invalidation.
     - Concurrent `401` refresh race conditions or missing `credentials: 'include'`.
     - Missing Zod validation, swallowed async errors, or stale OpenAPI generated types.
     - Unhandled Prisma transaction conflicts, missing indexes, or non-idempotent RabbitMQ handlers.
   - Fix the underlying cause cleanly rather than patching symptoms.

4. **Verify**
   - Confirm the new regression test passes.
   - Run full affected `typecheck`, `lint`, `prettier --check`, and `test` suites.
