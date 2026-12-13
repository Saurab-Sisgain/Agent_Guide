---
name: event-driven-messaging
description: >-
  Guides designing and implementing asynchronous microservice communication with RabbitMQ
  including exchanges, routing keys, versioned event schemas, idempotent consumers, retries,
  and dead-letter queues (DLQs). Use when adding async domain events or background workers.
---

# Event-Driven Messaging (RabbitMQ) Skill

Follow [Architecture Rules](../../rules/01-architecture.md) for deciding between sync REST/HTTP and async RabbitMQ events.

## Steps

1. **Define Versioned Event Contracts (`backend/packages/events/`)**
   - Name events in past tense (`auth.login.succeeded.v1`, `auth.logout.v1`, `auth.password_reset.v1`, `auth.role_changed.v1`, `order.created.v1`) and declare Zod schemas in a shared events package so producers and consumers (including `audit-service`) validate identical payloads.
   - Include standard envelope metadata:
     - `eventId` (UUID v4 for idempotency)
     - `eventType` & `version`
     - `occurredAt` (ISO-8601 UTC timestamp)
     - `correlationId` (propagated from `x-correlation-id`)
     - `data` (domain payload)

2. **Configure Durable Exchanges, Queues & DLQs**
   - Use durable topic exchanges (`app.events`), durable per-consumer queues (`<consumer-service>.<event-purpose>`, e.g., `audit-service.audit-logs` bound to security/auth and domain mutation routing keys), and explicit Dead-Letter Exchanges/Queues (`*.dlq`).
   - Set `persistent: true` on published messages and configure consumer `prefetch` limits to avoid overwhelming service memory/DB pools.

3. **Guarantee Reliability & Idempotency**
   - **Publishing:** When publishing events triggered by DB writes, prefer the transactional outbox pattern (or commit DB first before publishing, handling transient publish failures cleanly).
   - **Consuming:** Validate incoming payloads with Zod. Record processed `eventId` values (in consumer DB or idempotency check) so redelivered messages are safely skipped without duplicate side effects.
   - **Ack/Nack:** `ack` only after processing succeeds; on validation/poison-pill errors `nack(..., false, false)` straight to the DLQ; on transient errors use bounded retry backoff before DLQ routing.

4. **Verify**
   - Unit-test Zod event schemas and consumer handlers for duplicate delivery (`eventId` replay) and malformed payload DLQ routing.
   - Confirm graceful shutdown drains in-flight messages before closing RabbitMQ channels.
