---
name: testing-strategy
description: >-
  Guides writing and running unit, component, and API integration tests using Vitest,
  @testing-library/react + @testing-library/user-event (frontend), and Vitest + Supertest
  against isolated PostgreSQL schemas (backend). Use when writing new tests or setting
  up test infrastructure.
---

# Testing Strategy Skill

Follow [Testing Guidelines](../../rules/07-testing-guidelines.md).

## Steps

1. **Frontend Tests (`frontend/` — Vitest + React Testing Library)**
   - Configure Vitest with `jsdom` environment and a setup file registering `@testing-library/jest-dom`.
   - Render components wrapped with test `QueryClientProvider` (`retry: false`), `ThemeProvider`, and router test helpers when needed.
   - Interact via `@testing-library/user-event` (`user.click`, `user.type`) and query by accessible role/label (`getByRole`, `getByLabelText`).
   - Mock HTTP via MSW or `fetch` stubs matching OpenAPI schemas; verify loading skeletons, validation errors, `sonner` toasts, and success UI updates.

2. **Backend Unit Tests (`backend/` — Vitest)**
   - Test Zod request/env/event schemas, domain calculations, `AppError` mapping, `RS256` JWT helpers, and RabbitMQ consumer idempotency with mocked repositories/transports.

3. **Backend API Integration Tests (`backend/` — Vitest + Supertest)**
   - Export Express `app` separately from `server.ts` so Supertest binds ephemeral ports cleanly without side-effect server listeners.
   - Point `DATABASE_URL` to an isolated test schema/database and reset tables between test cases.
   - Verify HTTP status codes, standard error envelopes, `x-correlation-id` propagation, `HttpOnly` cookie attributes, and actual Postgres rows via Prisma.

4. **Verify**
   - Frontend: `pnpm --dir frontend test`
   - Backend: `pnpm --dir backend turbo test` (or `pnpm --dir backend --filter <service> test`)
   - Ensure zero flaky timers, open DB connections, or leaked handles after test exit.
