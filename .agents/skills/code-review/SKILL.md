---
name: code-review
description: >-
  Multi-pass code review checklist covering architecture boundaries, TypeScript safety,
  OpenAPI contract sync, RS256/cookie security, React Query/Router patterns, Prisma queries,
  RabbitMQ reliability, and test coverage. Use when reviewing PRs/diffs or invoked via /code-review.
---

# Code Review Skill

Review changes systematically across correctness, security, architecture, and maintainability.

## Review Checklist

1. **Architecture & Boundaries**
   - Are `frontend/` and `backend/` boundaries clean (all browser traffic through `api-gateway`, no cross-service DB joins/imports)?
   - Are shared backend utilities properly placed in `backend/packages/*` and built with `tsup`?

2. **TypeScript, Formatting & Size Limits**
   - Zero `any`, unsafe casts, or unvalidated boundary inputs (`unknown` + Zod used instead)?
   - Are functions/hooks/services `<= 150` lines, React components (`.tsx`) `<= 300` lines, and files `<= 500` lines?
   - Does code comply with ESLint, Prettier, and Husky pre-commit expectations?

3. **Backend, API, DB & Messaging**
   - Are endpoints structured under `service/src/modules/<module>/{routes,controllers,services,schemas}/`?
   - Does list `GET` return **minimal summary fields only** with `search`, `page`, and `limit`, and `GET /:id` return **complete data**?
   - Are `req.body`/`query`/`params` validated with Zod and errors mapped to `AppError`?
   - Are OpenAPI specs updated and `frontend/` types regenerated (`openapi-typescript`)?
   - Are Prisma queries scoped with `select`/`include`, paginated, and free of N+1 loops?
   - Do RabbitMQ consumers handle duplicate `eventId` deliveries idempotently and route poison messages to DLQs?
   - Do auth changes (`login`, `logout`, `password_reset`, `role_change`) and key domain mutations (`create`, `update`, `delete`) emit audit events for `audit-service` without leaking secrets or coupling write paths via sync HTTP?

4. **Security (`RS256` & Cookies)**
   - Is `auth-service` the sole holder of the `RS256` private key?
   - Are tokens strictly in `HttpOnly` cookies (never `localStorage`), with `helmet`, `cors` allowlist, rate limiting, and secret redaction in `pino`?

5. **Frontend (React + TanStack)**
   - Do routes stay thin in `src/routes/` and features stay encapsulated in `src/features/<domain>/`?
   - Is server state kept in TanStack Query (not duplicated in Zustand) with proper query-key invalidation?
   - Are forms built with React Hook Form + Zod, accessible, and dark-mode compatible?
   - Do API fetches and mutations display explicit loading feedback (shadcn/ui `<Skeleton />` for initial fetches, `lucide-react` `Loader2` for buttons/inline actions/background refetches) along with error and empty states?
   - Are table dropdowns implemented as reusable components that fetch options **only on click/open** (`enabled: isOpen`)?

6. **Testing & Verification**
   - Do changes include meaningful Vitest + RTL (`frontend/`) or Vitest + Supertest (`backend/`) tests, and did checks pass?
   - Report findings grouped by severity (`Critical` / `Warning` / `Suggestion`) with concrete file paths and fixes.
