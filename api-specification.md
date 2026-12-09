# API Specification
## Enjoy MMS — Proposed REST API

**Status:** Draft contract for frontend/backend coordination  
**Base URL:** `/api/v1` (proposed)  
**Content type:** `application/json`

This document proposes endpoint shapes. Exact fields, enums, authentication scheme, and workflows must be confirmed with the team before implementation. It is not a generated OpenAPI file.

## 1. Conventions

### Authentication
Protected routes require the agreed authentication credential. A bearer token is a proposed option; the final mechanism is TBD.

### Response conventions
Successful responses should use a consistent JSON structure. Proposed example:
```json
{
  "data": {},
  "meta": {}
}
```

Errors should be normalized. Proposed example:
```json
{
  "statusCode": 400,
  "code": "VALIDATION_ERROR",
  "message": "Request validation failed",
  "details": []
}
```

### Pagination
Collection endpoints should support `page` and `limit` (or an agreed cursor model) and return pagination metadata.

### Common HTTP statuses
- `200` — successful read or update
- `201` — resource created
- `204` — successful operation with no response body
- `400` — invalid request
- `401` — unauthenticated
- `403` — authenticated but not permitted
- `404` — resource not found or not visible to caller
- `409` — state conflict or duplicate operation
- `422` — semantically invalid operation (if adopted by team)
- `429` — rate limit exceeded
- `500` — unexpected server error

## 2. Authentication and users

| Method | Route | Purpose | Access |
|---|---|---|---|
| POST | `/auth/login` | Authenticate user | Public, rate-limited |
| POST | `/auth/logout` | End session / revoke credential | Authenticated |
| POST | `/auth/refresh` | Refresh credentials, if supported | Authenticated/session |
| GET | `/users/me` | Get current user's profile | Authenticated |
| PATCH | `/users/me` | Update permitted profile fields | Authenticated |
| GET | `/users` | List users | Admin |
| POST | `/users` | Create user | Admin |
| GET | `/users/:id` | Get user details | Admin or permitted owner |
| PATCH | `/users/:id` | Update user | Admin |
| PATCH | `/users/:id/role` | Change role | Admin, tightly audited |

## 3. Menu

| Method | Route | Purpose | Access |
|---|---|---|---|
| GET | `/menu/categories` | List categories | Authenticated or public per policy |
| GET | `/menu/items` | List/filter menu items | Authenticated or public per policy |
| GET | `/menu/items/:id` | Get item details | Authenticated or public per policy |
| POST | `/menu/categories` | Create category | Admin |
| PATCH | `/menu/categories/:id` | Update category | Admin |
| POST | `/menu/items` | Create item | Admin |
| PATCH | `/menu/items/:id` | Update item | Admin |
| PATCH | `/menu/items/:id/availability` | Change availability | Authorized staff/admin |

## 4. Orders

| Method | Route | Purpose | Access |
|---|---|---|---|
| POST | `/orders` | Create order | Student |
| GET | `/orders` | List caller's orders; staff filters by permission | Role-dependent |
| GET | `/orders/:id` | Get order details | Owner or authorized staff |
| POST | `/orders/:id/cancel` | Request cancellation | Owner or authorized staff, policy-dependent |
| GET | `/orders/:id/history` | View status history | Owner or authorized staff |

Proposed order creation payload:
```json
{
  "items": [
    { "menuItemId": "item-id", "quantity": 2 }
  ],
  "notes": "Optional preparation note"
}
```

The backend must load current prices and availability from trusted storage. A client must not submit an authoritative total or override item prices.

## 5. Kitchen workflow

| Method | Route | Purpose | Access |
|---|---|---|---|
| GET | `/kitchen/orders` | Retrieve preparation queue | Kitchen |
| PATCH | `/kitchen/orders/:id/status` | Update preparation status | Kitchen |

## 6. Serving workflow

| Method | Route | Purpose | Access |
|---|---|---|---|
| GET | `/serving/orders` | Retrieve orders ready for service/collection | Waiter |
| PATCH | `/serving/orders/:id/status` | Update serving/collection status | Waiter |

The exact status values and transition rules must be defined by stakeholders.

## 7. Payments

| Method | Route | Purpose | Access |
|---|---|---|---|
| POST | `/orders/:id/payments` | Initiate or record a payment attempt | Student / authorized counter |
| GET | `/orders/:id/payments` | View payment records | Owner or authorized staff |
| GET | `/payments/:id` | Get payment details | Owner or authorized staff |
| POST | `/payments/webhooks/:provider` | Receive provider event | Provider-authenticated callback |

Webhook routes must verify provider authenticity, reject invalid/replayed events, and be idempotent. Do not implement a provider-specific contract until the provider is selected.

## 8. Administration and reporting

| Method | Route | Purpose | Access |
|---|---|---|---|
| GET | `/admin/reports/summary` | Operational summary | Admin |
| GET | `/admin/reports/orders` | Order report | Admin |
| GET | `/admin/audit-events` | Review audit events | Admin / designated auditor |

## 9. Health

| Method | Route | Purpose | Access |
|---|---|---|---|
| GET | `/health` | Application health | Monitoring |
| GET | `/health/ready` | Readiness including required dependencies | Monitoring |

## 10. Proposed domain enums (TBD)
Candidate roles:
`STUDENT`, `ADMIN`, `KITCHEN`, `WAITER`, `COUNTER`

Candidate order lifecycle (illustrative only):
`PENDING`, `CONFIRMED`, `PREPARING`, `READY`, `SERVED`, `CANCELLED`

Candidate payment states (illustrative only):
`PENDING`, `SUCCEEDED`, `FAILED`, `CANCELLED`, `REFUNDED`

These values are not approved requirements. The team must define legal transitions, who may trigger them, and how payment state interacts with order state.

## 11. API contract decisions
Confirm:
- Authentication and refresh/logout behavior.
- Exact response envelope and error format.
- IDs and timestamp formats.
- Pagination and filtering conventions.
- Menu image upload strategy.
- Order placement and cancellation rules.
- Staff queue filtering.
- Payment provider, callback authentication, and refunds.
- Whether live updates are required.
- Whether API routes need campus/cafeteria scoping.

## 12. Documentation maintenance
The implemented OpenAPI specification should become the source of truth. Update this draft whenever an approved contract change affects frontend integration.
