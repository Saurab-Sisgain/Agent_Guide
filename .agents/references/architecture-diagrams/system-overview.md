# System Architecture Overview

This document illustrates the runtime topology, `RS256` HTTP-only cookie auth flow, and sync vs. async microservice communication patterns.

## 1. High-Level Topology

```mermaid
flowchart LR
    Browser["Browser (React + Vite + TanStack Router/Query)"]
    Nginx["frontend/ Nginx Container"]
    GW["backend/services/api-gateway (Helmet, CORS, Rate Limit, OpenAPI)"]
    Auth["services/auth-service (RS256 Signer, Prisma)"]
    Audit["services/audit-service (Append-Only Audit Consumer, Prisma)"]
    DomainA["services/domain-a-service (Prisma)"]
    DomainB["services/domain-b-service (Prisma)"]
    RMQ["RabbitMQ (Topic Exchange + DLQs)"]
    PG[("PostgreSQL (Isolated DB/Schema per Service)")]

    Browser -->|"Static Assets"| Nginx
    Browser -->|"HTTPS + HttpOnly Cookies (/api/v1/*)"| GW
    GW -->|"Sync HTTP + x-correlation-id"| Auth
    GW -->|"Sync HTTP (Admin GET /audit-logs)"| Audit
    GW -->|"Sync HTTP + x-correlation-id"| DomainA
    GW -->|"Sync HTTP + x-correlation-id"| DomainB
    Auth -->|"auth schema"| PG
    Audit -->|"audit schema (append-only)"| PG
    DomainA -->|"domain_a schema"| PG
    DomainB -->|"domain_b schema"| PG
    Auth -->|"Security/Auth Events"| RMQ
    DomainA <-->|"Domain Events (C/U/D)"| RMQ
    DomainB <-->|"Domain Events (C/U/D)"| RMQ
    RMQ -->|"Async Audit Events"| Audit
```

## 2. `RS256` Cookie Auth & Single-Flight Refresh Flow

```mermaid
sequenceDiagram
    participant FE as React App (openapi-fetch)
    participant GW as API Gateway
    participant AUTH as Auth Service
    participant SVC as Domain Service

    FE->>GW: POST /api/v1/auth/login (credentials: include)
    GW->>AUTH: Forward login + x-correlation-id
    AUTH-->>GW: Set-Cookie: access_token + refresh_token (HttpOnly, RS256)
    GW-->>FE: 200 OK + HttpOnly cookies

    FE->>GW: GET /api/v1/orders (cookies attached automatically)
    GW->>GW: Verify RS256 Access Token via Public Key / JWKS
    GW->>SVC: GET /orders + user context + x-correlation-id
    SVC-->>FE: 200 OK (via Gateway)

    Note over FE,AUTH: When Access Token expires (401)
    FE->>GW: Concurrent requests receive 401
    FE->>GW: Single-flight POST /api/v1/auth/refresh
    GW->>AUTH: Verify & rotate Refresh Token in Postgres
    AUTH-->>FE: New HttpOnly access_token + rotated refresh_token
    FE->>GW: Retry queued requests once
```
