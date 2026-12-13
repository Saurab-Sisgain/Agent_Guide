---
name: docker-monorepo
description: >-
  Guides configuring pnpm workspaces, Turborepo pipelines, tsup builds, multi-stage
  Dockerfiles (frontend Nginx + backend Node Alpine services), docker-compose.yml,
  and Husky + lint-staged + Prettier quality gates. Use when modifying monorepo tooling,
  Dockerfiles, Compose services, or CI/pre-commit scripts.
---

# Docker, pnpm & Turborepo Monorepo Skill

Follow [Architecture Rules](../../rules/01-architecture.md) and [Coding Standards](../../rules/02-coding-standards.md).

## Steps

1. **Backend Monorepo Setup (`backend/`)**
   - Define `backend/pnpm-workspace.yaml` covering `services/*` and `packages/*`.
   - Configure `backend/turbo.json` with dependency-aware tasks:
     - `build`: `dependsOn: ["^build"]`, outputs `["dist/**"]`
     - `dev`: `cache: false`, `persistent: true`
     - `lint`, `typecheck`, `test`: `dependsOn: ["^build"]`
   - Build internal packages (`packages/*`) and services (`services/*`) with **`tsup`**; run local watch mode with **`tsx`**.

2. **Multi-Stage Dockerfiles**
   - **Frontend (`frontend/Dockerfile`):**
     1. Base/deps stage (`node:22-alpine` + `corepack enable pnpm`, `pnpm install --frozen-lockfile`)
     2. Builder stage (`pnpm build` -> `dist/`)
     3. Runtime stage (`nginx:alpine` copying `dist/` + SPA `try_files $uri $uri/ /index.html;` and `/api` proxy if served behind Nginx)
   - **Backend (`backend/services/<name>/Dockerfile`):**
     1. Use `turbo prune <service> --docker` (or focused workspace install) so images stay minimal and cache layers cleanly.
     2. Generate Prisma client during build and compile with `tsup`.
     3. Run as a non-root `node` user in final Alpine stage with `HEALTHCHECK` hitting `/health/live`.

3. **Local Stack Orchestration (`docker-compose.yml`)**
   - Include PostgreSQL (with init script for per-service schemas/databases), RabbitMQ (with management UI + healthcheck), `auth-service`, domain services, `api-gateway`, and `frontend`.
   - Gate dependent services with `depends_on: { condition: service_healthy }`.

4. **Pre-Commit & Quality Gates (`husky` + `lint-staged`)**
   - Run Prettier (`prettier --check`), ESLint, and TypeScript checks on staged files before commit via Husky.

5. **Verify**
   - Run `pnpm --dir backend turbo build typecheck` and `pnpm --dir frontend build`.
   - Validate Compose syntax with `docker compose config` and verify containers reach `healthy` status via `docker compose ps`.
