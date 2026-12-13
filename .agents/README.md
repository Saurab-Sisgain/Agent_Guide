# `.agents/` Directory Guide

This folder houses the structured rules, progressive skills, role personas, templates, and reference documentation used by **Antigravity**, **Claude Code** (via [`CLAUDE.md`](../CLAUDE.md)), and **Cursor** (via [`.cursor/rules/`](../.cursor/rules/)).

---

## Folder Structure & Discovery Behavior

| Directory | Purpose | How AI Tools Load It |
| :--- | :--- | :--- |
| [`rules/`](./rules/) | Concise architectural, coding, security, DB, API, frontend, and testing guardrails | Auto-discovered by Antigravity; referenced by `AGENTS.md`, `CLAUDE.md`, and `.cursor/rules/` |
| [`skills/`](./skills/) | Self-contained `SKILL.md` runbooks and slash-command workflows | Progressive disclosure (only `name` + `description` loaded upfront; full file loaded on demand) |
| [`agents/`](./agents/) | Specialized developer, architect, DevOps, and reviewer personas | Referenced when delegating tasks or switching hats during review |
| [`templates/`](./templates/) | Boilerplate markdown templates for features, bug reports, plans, and ADRs | Copied/instantiated when planning or documenting new work |
| [`references/`](./references/) | System diagrams, OpenAPI conventions, and DB service ownership specs | Read on demand when working on contracts, boundaries, or schemas |

---

## Authoring & Context-Budget Rules

1. **Keep `AGENTS.md` and `rules/` lean:** Antigravity caps individual rule files at `24 KB` and shares a `20,000`-token aggregate budget across always-on rules. Put step-by-step procedures in `skills/` and bulky schemas/diagrams in `references/`.
2. **Never duplicate rules across `AGENTS.md`, `CLAUDE.md`, and `.cursor/rules/`:** Edit the canonical file in `.agents/rules/` or `AGENTS.md`; bridges only point to it.
3. **Every skill requires valid YAML frontmatter:** Each `.agents/skills/<name>/SKILL.md` must declare lowercase hyphenated `name:` and third-person `description:` stating **what** the skill does and **when** to use it.
4. **Update as the codebase evolves:** Whenever a new microservice, RabbitMQ exchange, or shared package is added, update [`.agents/references/database-schemas/service-ownership.md`](./references/database-schemas/service-ownership.md) and [`AGENTS.md`](../AGENTS.md).
