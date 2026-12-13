# Bug Report Template

## Summary
`<Concise description of the unexpected behavior>`

## Environment & Tracing
- **Area:** `frontend/` | `api-gateway` | `auth-service` | `<domain-service>` | `Docker/Compose`
- **Correlation ID (`x-correlation-id`):** `<uuid if backend/gateway>`
- **Route / Endpoint:** `<URL or /api/v1/...>`

## Reproduction Steps
1. ...
2. ...
3. ...

## Expected vs. Actual Behavior
- **Expected:**
- **Actual:** (include HTTP status, OpenAPI error payload, console error, or Pino log snippet — redact any secrets/cookies)

## Root Cause Analysis
- **Root Cause:**
- **Affected Files:**

## Fix & Regression Verification
- [ ] Failing Vitest / RTL / Supertest regression test added first
- [ ] Root cause fixed without breaking OpenAPI contracts or service boundaries
- [ ] Regression test + full affected test, lint, and typecheck suites pass
