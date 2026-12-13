# Testing Guidelines (Vitest + RTL + Supertest)

## 1. Test Pyramid & Runners
- Use **Vitest** across both `frontend/` and `backend/` for unified configuration, fast watch mode, and TypeScript support.
- Co-locate unit tests (`*.test.ts` / `*.test.tsx`) next to source files or in dedicated `__tests__/` directories per service/feature.

## 2. Frontend Testing (`frontend/`)
- Use **`@testing-library/react`** + **`@testing-library/user-event`** to test user behavior (labels, roles, text, interactions), not internal component state or CSS classes.
- Test Zod schemas, custom hooks, and feature workflows (including loading, error, empty, and form-validation states).
- Mock network calls at the `fetch` / MSW boundary so `openapi-fetch` + TanStack Query behavior is verified realistically.

## 3. Backend Testing (`backend/`)
- **Unit tests:** Test domain services, Zod schemas, `RS256` token helpers, and error mapping without requiring a running database.
- **Integration tests (`Supertest`):** Test Express routes end-to-end (validation -> controller -> service -> Prisma -> PostgreSQL test database/schema) and assert status codes, OpenAPI error shapes, `Set-Cookie` flags, and DB state.
- **Isolation:** Reset or truncate test tables between tests (or wrap per-test transactions) and never point tests at development or production databases.
- **Async messaging:** Test RabbitMQ producers (payload schema + routing key) and consumer handlers (idempotency on duplicate message delivery + DLQ error behavior).

## 4. Verification Before Done
- Every bug fix must include a regression test proving the failure is fixed.
- Before marking work complete, run relevant `vitest`, `tsc --noEmit`, `eslint`, and `prettier --check` commands (aligned with `husky` pre-commit checks).
