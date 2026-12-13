# AGENTS.md — Master AI Engineering Guide

This repository uses **AGENTS.md** as the single source of truth for **Antigravity**, **Claude Code**, and **Cursor**. Keep this file concise; deep procedures live in `.agents/skills/` and static specs live in `.agents/references/`.

---

## 1. Repository Layout

```text
.
├── frontend/                   # React + TS + Vite (pnpm, Docker + Nginx)
│   └── src/
│       ├── routes/             # TanStack Router (file-based routes)
│       ├── features/<domain>/  # Feature-based modules (api, components, hooks, schemas, types)
│       ├── components/ui/      # shadcn/ui primitives + cn()
│       └── lib/                # openapi-fetch client, query client, auth refresh, theme
├── backend/                    # pnpm workspaces + Turborepo microservice monorepo
│   ├── services/
│   │   ├── api-gateway/        # Single external entrypoint (CORS, Helmet, rate limit, OpenAPI, routing)
│   │   ├── auth-service/       # RS256 asymmetric JWT + HTTP-only Access/Refresh cookies (Prisma)
│   │   ├── audit-service/      # Async RabbitMQ consumer -> append-only audit Postgres schema + admin API
│   │   └── <domain>-service/   # Domain Express microservices (Prisma, OpenAPI, RabbitMQ)
│   └── packages/               # Shared internal packages built with tsup (config, logger, errors, events)
├── docker-compose.yml          # Local orchestration (frontend, gateway, services, Postgres, RabbitMQ)
└── .agents/                    # Rules, skills, role personas, templates, and references
```

---

## 2. Technology Stack & Non-Negotiable Invariants

### Frontend (`frontend/`)
- **Core:** React, TypeScript (`strict: true`), Vite, `pnpm`.
- **Routing & Data:** TanStack Router (file-based `@tanstack/router-plugin` in `src/routes/`), TanStack Query + `openapi-fetch` + `openapi-typescript` generated from backend OpenAPI specs.
- **State & Forms:** React Context + Zustand (client UI state only — never duplicate server cache in Zustand), React Hook Form + Zod.
- **UI & Utilities:** Tailwind CSS + shadcn/ui (CSS variable dark mode), `lucide-react`, `clsx` + `tailwind-merge` + `class-variance-authority` (`cn()`), `sonner`, `date-fns`, `recharts`, `@tanstack/react-table`.
- **Quality & Testing:** Vitest + `@testing-library/react` + `@testing-library/user-event`, ESLint, Prettier, Husky + lint-staged.

### Backend (`backend/`)
- **Core:** Express, TypeScript (`strict: true`), `tsx` (dev), `tsup` (build), `pnpm` workspaces + Turborepo, Docker.
- **Database:** PostgreSQL + Prisma using **database-per-service** or **schema-per-service**. **Never** query or join across another service's schema/database directly.
- **Auth & Security:** Dedicated `auth-service` signs `RS256` JWTs; Access + Refresh tokens are stored in `HttpOnly` cookies. `api-gateway` is the single public entry point (`helmet`, `cors` with `credentials: true`, `express-rate-limit`).
- **Validation & Observability:** Zod validation on all inputs/env, centralized Express error middleware, `pino` + `pino-http` strictly for operational request logs with `x-correlation-id` propagation, OpenAPI/Swagger specs per service.
- **Communication & Audit:** Sync REST/HTTP (passing `x-correlation-id`) when an immediate response is required; async event-driven messaging via **RabbitMQ** (durable exchanges/queues, idempotent consumers, DLQs) for cross-service side effects and immutable audit trails (`services/audit-service` for auth events + key domain mutations).
- **Testing:** Vitest + Supertest against isolated test DB schemas.

---

## 3. Standard Commands

> Adapt exact script names once `frontend/package.json` and `backend/package.json` are initialized.

| Scope | Action | Command |
| :--- | :--- | :--- |
| Root / Infra | Start full local stack | `docker compose up --build` |
| Frontend | Install / Dev / Build | `pnpm --dir frontend install` / `dev` / `build` |
| Frontend | Test / Lint / Format | `pnpm --dir frontend test` / `lint` / `format` |
| Frontend | Sync OpenAPI TS types | `pnpm --dir frontend run generate:api` |
| Backend | Dev all services (Turborepo) | `pnpm --dir backend turbo dev` |
| Backend | Build / Typecheck / Test | `pnpm --dir backend turbo build` / `typecheck` / `test` |
| Backend | Prisma migrate (per service) | `pnpm --dir backend --filter <service> exec prisma migrate dev` |
| Git Hooks | Pre-commit quality gate | Husky + `lint-staged` (ESLint, Prettier, typecheck) |

---

## 4. `.agents/` Routing Index

- **Always-On Rules:** [`.agents/rules/`](./.agents/rules/) (`01-architecture.md` through `07-testing-guidelines.md`)
- **Skills (Progressive / Slash Commands):**
  - Stack: [`react-development`](./.agents/skills/react-development/SKILL.md), [`express-microservice`](./.agents/skills/express-microservice/SKILL.md), [`api-gateway-auth`](./.agents/skills/api-gateway-auth/SKILL.md), [`prisma-database`](./.agents/skills/prisma-database/SKILL.md), [`event-driven-messaging`](./.agents/skills/event-driven-messaging/SKILL.md), [`openapi-contracts`](./.agents/skills/openapi-contracts/SKILL.md), [`docker-monorepo`](./.agents/skills/docker-monorepo/SKILL.md), [`testing-strategy`](./.agents/skills/testing-strategy/SKILL.md)
  - Workflows: [`new-feature`](./.agents/skills/new-feature/SKILL.md), [`bug-fix`](./.agents/skills/bug-fix/SKILL.md), [`database-migration`](./.agents/skills/database-migration/SKILL.md), [`code-review`](./.agents/skills/code-review/SKILL.md)
- **Role Personas:** [`.agents/agents/`](./.agents/agents/) (`frontend-developer`, `backend-developer`, `database-architect`, `devops-docker`, `code-reviewer`, `security-reviewer`)
- **Templates & References:** [`.agents/templates/`](./.agents/templates/) and [`.agents/references/`](./.agents/references/)
