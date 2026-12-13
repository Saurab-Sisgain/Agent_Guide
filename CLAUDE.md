@AGENTS.md

## Claude Code Entrypoint

This file bridges Claude Code to the project's single source of truth in [AGENTS.md](./AGENTS.md).

### How to Navigate `.agents/`
1. **Rules (Always Follow):** Read the relevant files in [`.agents/rules/`](./.agents/rules/) (`01-architecture.md` through `07-testing-guidelines.md`) before making structural or cross-service changes.
2. **Skills (Task Runbooks):** Before implementing a feature, migration, endpoint, UI module, or review, load the matching `SKILL.md` in [`.agents/skills/`](./.agents/skills/).
3. **Agents (Role Personas):** Adopt the constraints in [`.agents/agents/`](./.agents/agents/) when acting as a specialized developer, architect, or reviewer.
4. **Templates & References:** Use [`.agents/templates/`](./.agents/templates/) for specs/ADRs and [`.agents/references/`](./.agents/references/) for architecture diagrams, OpenAPI conventions, and database ownership maps.

### Reminders for Claude Code
- Keep `AGENTS.md` as the master config; do not duplicate full rule prose into `CLAUDE.md`.
- Always respect `husky` + `lint-staged` (Prettier + ESLint + TypeScript) gates before finishing a task.
