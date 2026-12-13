---
name: react-development
description: >-
  Guides building and refactoring React + TypeScript + Vite features using feature-based folders,
  TanStack Router file-based routing, TanStack Query with openapi-fetch, React Hook Form + Zod,
  Zustand, and Tailwind CSS + shadcn/ui. Use when creating pages, UI components, forms, tables,
  charts, or client state in frontend/.
---

# React Development Skill

Follow [Frontend Guidelines](../../rules/03-frontend-guidelines.md) when building UI features in `frontend/`.

## Steps

1. **Locate or Create the Feature Module (`frontend/src/features/<domain>/`)**
   - Organize domain code into `api/` (TanStack Query options & mutation hooks), `components/`, `schemas/` (Zod), `types/`, and a minimal `index.ts` barrel export.
   - Keep `src/components/ui/` strictly for shadcn/ui primitives and `src/stores/` strictly for client UI state (sidebars, filters, modals).

2. **Add or Update File-Based Routes (`frontend/src/routes/`)**
   - Define routes using `@tanstack/router-plugin` conventions (e.g., `src/routes/_authenticated/orders/index.tsx`).
   - Validate URL search parameters with Zod (`validateSearch`) for pagination, sorting, and filters.
   - Keep route files thin: compose feature components and wire route loaders (`queryClient.ensureQueryData`) rather than embedding business logic in route files.

3. **Connect Server State via `openapi-fetch` + TanStack Query**
   - Use the generated OpenAPI client (`src/lib/api-client.ts` configured with `credentials: 'include'`) inside query key factories:
     ```ts
     export const domainKeys = {
       all: ['domain'] as const,
       list: (filters: ListFilters) => [...domainKeys.all, 'list', filters] as const,
       detail: (id: string) => [...domainKeys.all, 'detail', id] as const,
     };
     ```
   - Invalidate affected query keys in `onSuccess` and surface user feedback with `sonner` (`toast.success` / `toast.error`).

4. **Build Accessible UI, Forms, Tables, Charts & Loading States**
   - Compose shadcn/ui primitives with `cn()` (`clsx` + `tailwind-merge`), `cva` variants, and `lucide-react` icons.
   - Respect light/dark mode CSS variables (`bg-background`, `text-foreground`, `border-border`)—avoid hardcoded hex colors.
   - Handle API loading states explicitly where applicable:
     - Use shadcn/ui **`<Skeleton />`** matching target card/list/table geometry on initial `isPending` loads.
     - Use **`lucide-react` `Loader2`** (`animate-spin`) inside pending mutation buttons, inline actions, and background refetches (`isFetching` alongside `placeholderData: keepPreviousData` on `@tanstack/react-table` pagination).
     ```tsx
     if (isPending) return <FeatureTableSkeleton rows={5} />;

     <Button type="submit" disabled={mutation.isPending}>
       {mutation.isPending && (
         <Loader2 className="mr-2 h-4 w-4 animate-spin" aria-hidden="true" />
       )}
       Save
     </Button>
     ```
   - Implement forms using **React Hook Form** + `zodResolver` with accessible labels and disabled pending buttons.
   - Use **`@tanstack/react-table`** for sortable/paginated tables, **`recharts`** for charts, and **`date-fns`** for date formatting.
   - **Reusable Lazy Dropdowns in Tables:** Build table filter/cell dropdowns as reusable components (`src/components/common/` or shared feature components) and trigger option queries **only when clicked/opened** (`enabled: isOpen`), showing `Loader2` while fetching:
     ```tsx
     const [isOpen, setIsOpen] = useState(false);
     const { data, isPending } = useQuery({
       ...optionKeys.list(),
       enabled: isOpen,
     });

     <Select open={isOpen} onOpenChange={setIsOpen}>
       <SelectTrigger>{/* ... */}</SelectTrigger>
       <SelectContent>
         {isPending ? (
           <div className="flex items-center justify-center p-2">
             <Loader2 className="h-4 w-4 animate-spin" aria-hidden="true" />
           </div>
         ) : (
           data?.items.map((opt) => (
             <SelectItem key={opt.id} value={opt.id}>{opt.label}</SelectItem>
           ))
         )}
       </SelectContent>
     </Select>
     ```
   - Respect line-count limits (**300 lines** max per `.tsx` component, **150 lines** max per hook/function, **500 lines** max per file).

5. **Verify**
   - Run `pnpm --dir frontend typecheck`, `pnpm --dir frontend lint`, and `pnpm --dir frontend test`.
   - Confirm loading, empty, validation-error, and dark-mode states render properly.
