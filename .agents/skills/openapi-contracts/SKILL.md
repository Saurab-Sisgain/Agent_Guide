---
name: openapi-contracts
description: >-
  Guides maintaining backend Express OpenAPI/Swagger specifications and generating
  frontend TypeScript types and openapi-fetch clients with openapi-typescript. Use when
  creating or changing API endpoints, request/response schemas, or frontend API hooks.
---

# OpenAPI Contracts & Client Sync Skill

Follow [OpenAPI Conventions](../../references/api-contracts/openapi-conventions.md) to keep `backend/` and `frontend/` strictly contract-synced across separate folders.

## Steps

1. **Update Backend OpenAPI / Swagger Specs First**
   - Define Zod request/response schemas in `backend/services/<service>/src/schemas/` and register them in the service's OpenAPI generator (e.g., `@asteasolutions/zod-to-openapi` or Swagger spec).
   - Ensure every endpoint documents:
     - Path, HTTP method, `operationId` (unique, `camelCase`), tags
     - Request params/query/body schemas
     - Success responses (`200`, `201`, `204`) and standard error responses (`400`, `401`, `403`, `404`, `409`, `422`, `500`)
   - Aggregate or expose the combined OpenAPI JSON at `api-gateway` (e.g., `/api/docs` and `/api/openapi.json`).

2. **Regenerate Frontend Types (`openapi-typescript`)**
   - Run the frontend generation script (e.g., `pnpm --dir frontend run generate:api`) pointing at the exported OpenAPI JSON/YAML spec or running gateway endpoint.
   - Commit the generated `frontend/src/lib/api-schema.d.ts` (or equivalent) alongside backend contract changes so CI stays deterministic.

3. **Consume via `openapi-fetch`**
   - Make API requests through the shared `openapi-fetch` client configured with `credentials: 'include'` and single-flight `401` refresh logic.
   - Never cast responses with `as any` or maintain separate manual response interfaces that diverge from the generated OpenAPI schema.

4. **Verify**
   - Run `pnpm --dir frontend typecheck` immediately after regenerating types to catch every breaking contract change at compile time.
   - Validate the OpenAPI document builds cleanly with no duplicate `operationId` or unresolved `$ref` errors.
