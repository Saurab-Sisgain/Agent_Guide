# Feature Specification Template

## 1. Overview
- **Feature Name:** `<short-name>`
- **Domain / Owner:** `<feature or microservice>`
- **User Story:** As a `<role>`, I want `<capability>` so that `<outcome>`.

## 2. Affected Components
- **Frontend (`frontend/`):**
  - Routes (`src/routes/...`):
  - Feature module (`src/features/<domain>/`):
  - UI components (shadcn/ui, forms, tables, charts):
- **Backend (`backend/`):**
  - API Gateway routes (`/api/v1/...`):
  - Owning Microservice (`services/<name>/`):
  - Shared Packages (`packages/*`):
  - RabbitMQ Events (published / consumed):

## 3. API & Data Contracts
- **OpenAPI Endpoints:** (Method, Path, Auth required, Request/Response Zod schemas)
- **PostgreSQL / Prisma Changes:** (Service schema, new tables/columns/indexes, migration safety notes)
- **Async Events (`v1`):** (Exchange, routing key, payload schema, idempotency key)

## 4. Security & Edge Cases
- Authorization rules (roles/ownership checks):
- Rate limits / validation constraints:
- Error states & loading/empty UI behavior:

## 5. Acceptance Criteria & Verification
- [ ] Backend unit & Supertest integration tests passing
- [ ] OpenAPI spec updated and `frontend/` types regenerated (`openapi-typescript`)
- [ ] Frontend Vitest + RTL tests passing (light & dark mode verified)
- [ ] `pnpm` lint, Prettier, and TypeScript checks pass cleanly
