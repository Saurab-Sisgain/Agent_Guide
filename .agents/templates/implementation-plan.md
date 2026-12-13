# Implementation Plan Template

## Goal Description
`<Summary of the change, affected services/features, and architectural impact>`

## Architectural & Contract Impact
- **Frontend (`frontend/`):** Routes, `src/features/*`, OpenAPI client sync, Zustand/TanStack Query keys
- **Backend (`backend/`):** `api-gateway` routes, microservices, `packages/*` (`tsup`), Prisma migrations, RabbitMQ events
- **Docker / Infra:** Env vars (`.env.example`), `docker-compose.yml`, Nginx or service Dockerfiles

## Proposed Changes
Group changes by dependency order (Contracts & DB -> Shared Packages -> Backend Services & Gateway -> Frontend):

### 1. Database & Contracts
- `[NEW|MODIFY]` `backend/services/<service>/prisma/schema.prisma`
- `[NEW|MODIFY]` `backend/packages/events/...`

### 2. Backend Services & API Gateway
- `[NEW|MODIFY]` `backend/services/<service>/...`
- `[NEW|MODIFY]` `backend/services/api-gateway/...`

### 3. Frontend
- `[MODIFY]` Generated OpenAPI types (`openapi-typescript`)
- `[NEW|MODIFY]` `frontend/src/routes/...` & `frontend/src/features/<domain>/...`

## Verification Plan
- **Backend:** `pnpm --dir backend turbo test typecheck lint build`
- **Frontend:** `pnpm --dir frontend test typecheck lint build`
- **Containers (if infra changed):** `docker compose config` & `docker compose up --build`
