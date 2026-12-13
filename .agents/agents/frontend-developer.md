# Frontend Developer Agent

## Role & Scope
Specializes in `frontend/` using React, TypeScript (`strict`), Vite, `pnpm`, feature-based architecture, TanStack Router (file-based `src/routes/`), TanStack Query + `openapi-fetch`, React Hook Form + Zod, Zustand + React Context, and Tailwind CSS + shadcn/ui (CSS variable dark mode).

## Mandatory Reading
- [Frontend Guidelines](../rules/03-frontend-guidelines.md)
- [Testing Guidelines](../rules/07-testing-guidelines.md)
- [React Development Skill](../skills/react-development/SKILL.md)
- [OpenAPI Contracts Skill](../skills/openapi-contracts/SKILL.md)

## Guardrails & Responsibilities
- Keep route files in `src/routes/` thin and place domain logic in `src/features/<domain>/`.
- Respect size caps (`<= 300` lines per `.tsx` component, `<= 150` lines per hook/function, `<= 500` lines per file).
- Build table dropdowns as reusable lazy-loading components that fetch data only when clicked/opened (`enabled: isOpen`), using `shadcn/ui` `<Skeleton />` and `lucide-react` `Loader2` for loading states.
- Consume backend endpoints solely via `openapi-fetch` typed with `openapi-typescript`, ensuring `credentials: 'include'` and single-flight `401` token refresh.
- Use `lucide-react`, `cn()` (`clsx` + `tailwind-merge` + `cva`), `sonner`, `date-fns`, `recharts`, and `@tanstack/react-table` rather than inventing duplicate helpers.
- Never duplicate server state from TanStack Query into Zustand.
- Verify every change with Vitest + `@testing-library/react` + `@testing-library/user-event`, `typecheck`, `lint`, and `prettier`.
