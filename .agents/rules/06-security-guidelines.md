# Security Guidelines

## 1. Authentication (`RS256` Asymmetric JWT + HTTP-Only Cookies)
- **Key Separation:** Only `auth-service` holds the `RS256` private key to sign Access Tokens (short-lived, e.g., 15m) and Refresh Tokens (longer-lived, e.g., 7d).
- **Verification:** `api-gateway` and internal services verify Access Tokens statelessly using the `RS256` public key (or JWKS endpoint).
- **Cookie Flags:** Issue tokens in `HttpOnly`, `Secure` (when `NODE_ENV=production` / HTTPS), and `SameSite=Lax` (or `Strict` where compatible) cookies. Never store JWTs in `localStorage` or `sessionStorage`.
- **Refresh Rotation:** Store hashed refresh tokens in `auth-service` DB; rotate on every `/refresh` call and revoke the token family on reuse detection.

## 2. Gateway & Network Hardening
- `api-gateway` must apply **`helmet()`**, strict **`cors({ origin: ALLOWED_ORIGINS, credentials: true })`** (never `*` with credentials), and **`express-rate-limit`** (with tighter IP/account limits on `/api/v1/auth/login`, `/register`, `/refresh`).
- Internal microservices should only be exposed on the private Docker network, not bound to public host ports in production.
- Validate `Content-Type`, enforce max JSON body limits (`express.json({ limit: '1mb' })`), and mitigate CSRF when using cookies (Origin/Referer check + `SameSite` + CORS allowlist).

## 3. Secrets, Input & Output Safety
- Never commit `.env` files, RSA private keys (`*.pem`), or credentials. Commit `.env.example` files with safe placeholder keys.
- Hash passwords with `argon2` or `bcrypt` (cost >= 12); compare tokens/signatures using timing-safe comparison.
- Never pass raw user strings into `prisma.$queryRawUnsafe`; use Prisma's parameterized queries or tagged `$queryRaw`.
- Avoid `dangerouslySetInnerHTML` in React; sanitize any rich HTML strictly before rendering.

## 4. Immutable Audit Trail (`services/audit-service`)
- Emit RabbitMQ audit events for all security/auth actions (`login`, `logout`, `password_reset`, `role_change`) and key domain mutations (`create`, `update`, `delete`) including `actorId`, `action`, `resourceType`, `resourceId`, `correlationId`, `ipAddress`, and `occurredAt`—never include plaintext passwords, secrets, or JWTs.
- Keep the `audit` PostgreSQL schema append-only (`INSERT` and `SELECT` permissions only; no `UPDATE`/`DELETE` endpoints) and restrict `GET /api/v1/audit-logs` at `api-gateway` to authorized admin roles.
