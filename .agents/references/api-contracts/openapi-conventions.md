# OpenAPI & API Conventions

All public routes exposed via `backend/services/api-gateway` and internal microservice endpoints follow these contract conventions so `openapi-typescript` generates clean, predictable types for `frontend/`.

---

## 1. Versioning & Correlation Headers
- **Public URL prefix:** `/api/v1/<resource>`
- **Correlation header:** `x-correlation-id` (UUID v4). Generated at `api-gateway` if missing, returned in every HTTP response header, logged by `pino-http`, and forwarded to downstream services and RabbitMQ events.

---

## 2. Standard Error Envelope

Every `4xx` / `5xx` JSON error response across all microservices uses a unified schema:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "correlationId": "c2f8c7a0-6e9a-4d75-b2c8-2d13d92f9c12",
    "details": [
      {
        "path": "body.email",
        "message": "Invalid email address"
      }
    ]
  }
}
```

### Standard Error Codes
| HTTP Status | `error.code` | Typical Cause |
| :--- | :--- | :--- |
| `400` / `422` | `VALIDATION_ERROR` | Zod schema validation failure |
| `401` | `UNAUTHORIZED` | Missing, expired, or invalid `RS256` token / cookie |
| `403` | `FORBIDDEN` | Authenticated user lacks required permission/role |
| `404` | `NOT_FOUND` | Requested resource does not exist |
| `409` | `CONFLICT` | Unique constraint violation or state conflict |
| `429` | `RATE_LIMITED` | `express-rate-limit` threshold exceeded |
| `500` | `INTERNAL_ERROR` | Unhandled server fault (never expose stack traces in response) |

---

## 3. Standard List & Detail Read Contracts

### List Endpoints (`GET /api/v1/<resources>`)
- Accept `search` (optional string), `page` (default `1`), and `limit` (default `20`, max `100`) query parameters.
- Return **minimal/summary fields only** in `data[]` (no heavy nested relations or unnecessary columns) alongside pagination `meta`:

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 142,
    "totalPages": 8
  }
}
```

### Detail Endpoints (`GET /api/v1/<resources>/:id`)
- Return the **complete entity payload** (without `search`, `page`, or `limit` parameters unless a specific endpoint requires paginating nested child items).

---

## 4. OpenAPI Synchronization Workflow
1. Each microservice builds its OpenAPI 3.1/3.0 spec from Zod schemas and serves `/openapi.json` internally.
2. `api-gateway` exposes the aggregated public OpenAPI spec (`/api/openapi.json` and Swagger UI `/api/docs`).
3. `frontend/` runs `openapi-typescript` to regenerate its typed schema module whenever backend endpoints change, consumed through `openapi-fetch`.
