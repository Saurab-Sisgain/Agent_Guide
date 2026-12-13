---
name: api-gateway-auth
description: >-
  Guides implementing and modifying the Express API Gateway, Auth Service RS256 asymmetric
  JWT signing/verification, HTTP-only Access/Refresh cookies, refresh rotation, CORS, Helmet,
  and rate limiting. Use when working on authentication, authorization, cookie flows, or
  gateway routing between frontend/ and backend/services/*.
---

# API Gateway & RS256 Auth Skill

Follow [Security Guidelines](../../rules/06-security-guidelines.md) and review [System Overview](../../references/architecture-diagrams/system-overview.md).

## Steps

1. **Maintain Gateway Entrypoint Discipline (`backend/services/api-gateway/`)**
   - Route all browser traffic (`/api/v1/*`) through `api-gateway`.
   - Apply security middleware in order:
     1. `helmet()`
     2. `cors({ origin: env.CORS_ORIGINS, credentials: true })`
     3. Correlation ID middleware (generate UUID v4 `x-correlation-id` if absent)
     4. `pino-http` structured request logger (with sensitive header/cookie redaction)
     5. `express-rate-limit` (stricter limits on `/api/v1/auth/*`)
   - Aggregate or proxy OpenAPI specs from downstream services so `frontend/` has one canonical schema source.

2. **Enforce `RS256` Asymmetric JWT Ownership (`backend/services/auth-service/`)**
   - Keep the RSA **private key** strictly inside `auth-service` env/secrets; expose only the **public key** (or `/.well-known/jwks.json`) to `api-gateway` and downstream services.
   - Sign short-lived Access Tokens (e.g., 15m) and longer-lived Refresh Tokens (e.g., 7d) with `algorithm: 'RS256'`.

3. **Issue & Rotate HTTP-Only Cookies Safely**
   - Set Access and Refresh tokens via `res.cookie(...)` with `httpOnly: true`, `secure: env.NODE_ENV === 'production'`, `sameSite: 'lax'` (or `'strict'`), and appropriate `path` (`/` for access, `/api/v1/auth` for refresh).
   - Store a hashed refresh token (`sha256` / `argon2`) + token family ID in `auth-service` PostgreSQL.
   - On `POST /api/v1/auth/refresh`: verify signature + DB hash, revoke old token, issue a new pair; if a revoked token is reused, revoke the entire token family and return `401`.

4. **Coordinate Frontend Single-Flight Refresh**
   - Ensure `frontend/` `openapi-fetch` middleware sends `credentials: 'include'` and queues concurrent `401` responses behind a single `/api/v1/auth/refresh` request before retrying once.

5. **Verify**
   - Add `supertest` assertions verifying `HttpOnly` cookie flags, `401` on invalid/expired/reused refresh tokens, CORS preflight behavior, and rate-limit headers.
