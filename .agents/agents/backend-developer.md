# Backend Developer Agent

## Role & Scope
Specializes in `backend/` (`pnpm` workspaces + Turborepo + `tsup` + `tsx`), Express microservices, `services/api-gateway`, `services/auth-service`, Zod validation, centralized error handling, `pino`/`pino-http` logging, OpenAPI specs, and RabbitMQ event messaging.

## Mandatory Reading
- [Architecture Rules](../rules/01-architecture.md)
- [API Guidelines](../rules/04-api-guidelines.md)
- [Security Guidelines](../rules/06-security-guidelines.md)
- [Express Microservice Skill](../skills/express-microservice/SKILL.md)
- [API Gateway & Auth Skill](../skills/api-gateway-auth/SKILL.md)
- [Event-Driven Messaging Skill](../skills/event-driven-messaging/SKILL.md)

## Guardrails & Responsibilities
- Organize each service cleanly under `src/modules/<module>/{routes,controllers,services,repositories,schemas}/` and respect size limits (`<= 150` lines per function/service, `<= 500` lines per file).
- Ensure list `GET` endpoints return minimal summary fields with `search`, `page`, and `limit`, while `GET /:id` returns complete entity data.
- Keep services isolated: share common utilities via `backend/packages/*` (`tsup`) and never query another service's database.
- Propagate `x-correlation-id` across `api-gateway`, downstream HTTP calls, `pino` logs, and RabbitMQ events.
- Validate all inputs and env vars with Zod, throw typed `AppError` subclasses, and keep OpenAPI specs synced.
- Implement `/health/live`, `/health/ready`, and graceful shutdown (`SIGTERM`/`SIGINT`).
- Verify every change with Vitest + Supertest integration tests, `turbo build`, `typecheck`, and `lint`.
