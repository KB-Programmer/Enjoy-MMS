# Decision Log

Status: **Awaiting database engineer acceptance.** All entries below are proposals, not approved decisions.

## ADR-001 — ORM and migration tool
- Decision: Drizzle ORM, subject to agreement.
- Status: Proposed
- Rationale: TypeScript-friendly SQL-first ORM; raw SQL migrations remain the source of truth until accepted.

## ADR-002 — UUID version and generation
- Decision: UUID v7 generated server-side.
- Status: Proposed

## ADR-003 — User table naming
- Decision: Use `app_user` instead of `user`, because `user` is a PostgreSQL reserved word.
- Status: Proposed

## ADR-004 — Status representation
- Decision: Use PostgreSQL CHECK constraints with matching TypeScript enums.
- Status: Proposed

## ADR-005 — Money representation
- Decision: Store money as integer RWF values; never use floating-point for money.
- Status: Proposed

## ADR-006 — Neon connection strategy
- Decision: Use the pooled Neon connection string for the application and the direct (non-pooled) connection string for migrations.
- Status: Proposed

## ADR-007 — Idempotency storage design
- Decision: Proposed design is a dedicated idempotency record store keyed by authenticated actor, HTTP method, route/resource scope, and `Idempotency-Key`. Persist the request fingerprint, processing/result status, response status and response body, plus creation/expiry timestamps. Enforce uniqueness at the database level and retain completed results for at least 24 hours. Replays with the same key and matching fingerprint return the stored result; reuse with a different fingerprint returns a conflict. Concurrent requests with the same key must not execute the business operation twice. Exact schema, retention mechanism and transaction integration require database engineer review and a cross-role handoff before implementation.
- Status: Proposed
