---
name: new-feature
description: >-
  End-to-end feature delivery workflow spanning specification, OpenAPI contract design,
  Prisma database changes, Express microservice/Gateway routes, RabbitMQ events, React
  feature implementation, and tests. Use when implementing a new feature or invoked via /new-feature.
---

# New Feature Workflow

Use [Feature Template](../../templates/feature-template.md) and [Implementation Plan Template](../../templates/implementation-plan.md) when scoping complex features.

## Steps

1. **Clarify Scope & Boundaries**
   - Identify affected frontend features (`frontend/src/features/<domain>/`), backend services (`backend/services/*`), PostgreSQL schemas, and RabbitMQ events.
   - Check [Service Ownership](../../references/database-schemas/service-ownership.md) and [System Overview](../../references/architecture-diagrams/system-overview.md) to ensure no cross-service DB coupling.

2. **Design Contracts First**
   - Define or update backend Zod schemas and OpenAPI endpoints per [OpenAPI Conventions](../../references/api-contracts/openapi-conventions.md).
   - If async side effects are required, define versioned RabbitMQ event schemas in `backend/packages/events/`.

3. **Implement Backend (Database -> Service -> Gateway -> Tests)**
   - Update Prisma schema and generate migration (follow [prisma-database](../prisma-database/SKILL.md)).
   - Implement service logic, controller, validation, error handling, and `pino` logging (follow [express-microservice](../express-microservice/SKILL.md)).
   - Wire routes and auth/rate-limiting in `api-gateway` if exposed publicly (follow [api-gateway-auth](../api-gateway-auth/SKILL.md)).
   - Write Vitest unit tests and Supertest integration tests.

4. **Sync Contracts & Implement Frontend**
   - Regenerate `frontend/` TypeScript types via `openapi-typescript` (follow [openapi-contracts](../openapi-contracts/SKILL.md)).
   - Add TanStack Router route(s), TanStack Query hooks, Zod + React Hook Form UI, shadcn/ui components, and RTL tests (follow [react-development](../react-development/SKILL.md)).

5. **Final Verification**
   - Run `typecheck`, `lint`, `prettier --check`, `test`, and `build` in both `frontend/` and affected `backend/` packages before committing through Husky.
