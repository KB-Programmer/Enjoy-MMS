# API Contract (initial foundation)

Base path: `/api/v1`. Transport: JSON over HTTPS. OpenAPI is served at `/api/docs`.

## Conventions
- Error envelope: `{ "error": { "code": "UPPER_SNAKE_CASE", "message": "...", "details": {} } }`.
- Request IDs are returned in `x-request-id`.
- State-changing endpoints will require `Idempotency-Key` once the storage implementation is accepted.
- Timestamps are ISO 8601 UTC; monetary values are integer RWF.
- Lists will use cursor pagination.

## Foundation endpoints
### GET `/health`
Returns `{ "status": "ok", "timestamp": "<ISO-8601 UTC>" }`. This endpoint reports application process health only; it does not query PostgreSQL.

## Error codes introduced by foundation
- `INTERNAL_SERVER_ERROR` — unexpected server error.
- `VALIDATION_FAILED` — request validation failed.
- `IDEMPOTENCY_KEY_REQUIRED` — a state-changing request lacks the required key (reserved for later enforcement).
