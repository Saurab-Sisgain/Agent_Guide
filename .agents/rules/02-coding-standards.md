# Coding Standards & Tooling Rules

## 1. Package Management & Monorepo Hygiene
- Always use **`pnpm`** across both `frontend/` and `backend/`. Never commit `package-lock.json` or `yarn.lock`.
- Inside `backend/`, reference internal packages with `"workspace:*"` and declare task pipelines (`dev`, `build`, `lint`, `typecheck`, `test`) in `turbo.json`.
- Build backend packages and services with **`tsup`** (ESM + `.d.ts` for shared packages; clean `dist/` bundle for services) and run local dev via **`tsx`**.

## 2. TypeScript Strictness
- Enable `"strict": true`, `"noUncheckedIndexedAccess": true`, and `"isolatedModules": true` in base `tsconfig.json`.
- **Ban `any`:** Use `unknown` + **Zod** runtime parsing at all external boundaries (HTTP requests, query params, env vars, RabbitMQ messages, API responses).
- Use `import type` for type-only imports and path aliases consistently per package.

## 3. Naming & Structure Conventions
- **Directories & non-component files:** `kebab-case` (e.g., `auth-service`, `use-auth.ts`, `error-middleware.ts`).
- **React components:** `PascalCase.tsx` (`LoginForm.tsx`); hooks start with `use` (`useCurrentUser.ts`).
- **Constants & Environment Variables:** `UPPER_SNAKE_CASE`.
- **Line Limits & Decomposition:** Enforce strict size caps (excluding blank lines and comments) via ESLint (`max-lines-per-function` / `max-lines`):
  - **Functions, hooks, services & handlers:** max **150 lines**.
  - **React components (`.tsx`):** max **300 lines** (split larger UIs into focused sub-components and custom hooks).
  - **Files:** max **500 lines**.
- Keep functions focused with shallow nesting and early returns; extract shared backend logic into `backend/packages/*` only when used by 2+ services.

## 4. Formatting, Linting & Git Hooks
- **Prettier + ESLint** are mandatory across `frontend/` and `backend/`. Never disable ESLint rules inline without a short justification comment.
- **Husky + `lint-staged`:** Pre-commit hooks run Prettier, ESLint, and TypeScript checks on staged changes; commits must never bypass hooks (`--no-verify` is forbidden unless explicitly requested by the user).
- Prefer small, atomic commits using Conventional Commits (`feat(auth): ...`, `fix(gateway): ...`).
