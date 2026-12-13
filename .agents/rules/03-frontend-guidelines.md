# Frontend Guidelines (React + TypeScript + Vite)

## 1. Feature-Based Directory Layout
```text
frontend/src/
├── routes/                  # TanStack Router file-based routes (@tanstack/router-plugin)
├── features/<domain>/       # Feature modules (api/, components/, hooks/, schemas/, types/)
├── components/
│   ├── ui/                  # shadcn/ui components (owned in-repo)
│   └── common/              # App-wide layout/shared UI (ThemeToggle, ErrorBoundary)
├── stores/                  # Zustand stores (client/UI state only)
├── providers/               # QueryClientProvider, AuthProvider, ThemeProvider
└── lib/                     # api-client.ts (openapi-fetch), utils.ts (cn), env.ts
```
- Cross-feature imports must go through a feature's public `index.ts` or be promoted to `src/components/` / `src/lib/`. Never import deep internals across features.

## 2. Routing, Server State & Typed API Client
- **Routing:** Use **TanStack Router** file-based routing in `src/routes/`. Keep route files thin—delegate business UI and logic to `src/features/<domain>/`. Validate search params with Zod.
- **API Client:** Use **`openapi-fetch`** typed with **`openapi-typescript`** output generated from backend OpenAPI specs. Never hand-roll duplicate DTO interfaces for backend responses.
- **Cookies & Refresh:** All fetch requests must include `credentials: 'include'`. Intercept `401` responses in a single-flight refresh wrapper (`POST /api/v1/auth/refresh`) so concurrent requests queue behind one refresh call and avoid infinite retry loops.
- **TanStack Query:** Manage all server state in TanStack Query with structured query-key factories per feature. Never mirror server data into Zustand or React Context.

## 3. UI, Styling, Forms & Companion Libraries
- **Styling & Theme:** Tailwind CSS + **shadcn/ui** with CSS variables for light/dark mode (`ThemeProvider`). Use `cn()` (`clsx` + `tailwind-merge`) and `class-variance-authority` (`cva`) for component variants.
- **Standard Packages:** Use `lucide-react` for icons, `sonner` for toast notifications, `date-fns` for date formatting, `recharts` for charts, and `@tanstack/react-table` for data tables.
- **Reusable Lazy Table Dropdowns:** Dropdowns, filter selects, and row action selectors inside `@tanstack/react-table` must be built as reusable components (under `src/components/common/` or shared `src/features/<domain>/components/`) and fetch options **only when clicked/opened** (`useQuery({ ..., enabled: isOpen })`), showing a `lucide-react` `Loader2` spinner while loading.
- **Loading States (API Fetching & Mutations):** When fetching API data, always provide explicit loading feedback: use shadcn/ui **`<Skeleton />`** placeholders matching the layout for initial/structural queries (`isPending`), and use **`lucide-react`** spinners (`Loader2` / `LoaderCircle` with `animate-spin`) for submit buttons, inline actions, mutations (`mutation.isPending`), and background refetches (`isFetching` with `placeholderData: keepPreviousData` on paginated tables).
- **Forms:** Use **React Hook Form + Zod** (`@hookform/resolvers/zod`) with accessible error messages and disabled submit states during pending mutations.
- **Component Size Cap:** Keep React components (`.tsx`) at or under **300 lines** and hooks/helpers under **150 lines** (excluding blank lines and comments).
- **Accessibility:** Maintain semantic HTML, keyboard navigation, ARIA labels on icon buttons, and sufficient color contrast in both light and dark themes.
