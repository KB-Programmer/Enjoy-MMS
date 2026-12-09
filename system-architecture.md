# System Architecture Document
## Enjoy MMS — Backend

**Status:** Proposed architecture  
**Backend framework:** NestJS

## 1. Architecture goals
- Separate business capabilities into maintainable modules.
- Provide a stable API contract for independently developed frontend clients.
- Enforce security and business rules centrally.
- Preserve consistency for order and payment workflows.
- Make the application testable, observable, and deployable.

## 2. Proposed architecture style
Use a **modular monolith** initially: one NestJS application organized into domain-focused modules. This avoids the operational complexity of microservices while keeping boundaries clear enough for future extraction if scale or team needs justify it.

## 3. High-level context
```text
Student / Staff Frontend Clients
              |
              | HTTPS + JSON
              v
       NestJS REST API
              |
   +----------+-----------+
   |          |           |
 Auth/RBAC  Domain      Validation
            Modules
   |          |
   |     +----+----------------------------------+
   |     | Users | Menu | Orders | Kitchen       |
   |     | Serving | Payments | Reports | Audit  |
   |     +---------------------------------------+
   |                     |
   +---------------------+
                         v
                Persistence Layer
                         |
              Relational Database
             (PostgreSQL proposed)
```

The diagram describes logical responsibilities, not a finalized infrastructure topology.

## 4. NestJS module boundaries

| Module | Responsibility |
|---|---|
| `AuthModule` | Login, credential verification, token/session lifecycle |
| `UsersModule` | User profiles and account administration |
| `RolesModule` or shared authorization | Roles, permissions, guards, policies |
| `MenuModule` | Categories, menu items, pricing, availability |
| `OrdersModule` | Order creation, totals, ownership, lifecycle |
| `KitchenModule` | Kitchen queue and preparation actions |
| `ServingModule` | Handoff, serving, or collection workflow |
| `PaymentsModule` | Payment records, provider integration boundary, verification |
| `ReportsModule` | Authorized operational summaries |
| `AuditModule` | Security and business audit events |
| `HealthModule` | Readiness/liveness and dependency checks |

Shared infrastructure may include configuration, database access, logging, exception handling, DTO validation, and common decorators.

## 5. Request flow
1. A client sends an HTTPS request to a versioned API route.
2. Middleware/interceptors assign or propagate a request correlation ID.
3. Authentication verifies the caller when the route is protected.
4. Guards/policies enforce the required role and resource-level permission.
5. DTO validation checks request shape and constraints.
6. A controller delegates to an application service.
7. The service applies business rules and uses repositories/data access.
8. Database transactions protect multi-step state changes.
9. The API returns a consistent response or normalized error.
10. Important actions are written to the audit trail.

Controllers should remain thin. Business logic belongs in services/domain functions, not in controllers or frontend code.

## 6. Data and transaction principles
- Use database constraints for invariants where practical.
- Calculate order totals on the server using authoritative menu prices.
- Persist order creation and order items atomically.
- Use transactions for coupled payment/order state changes.
- Prevent duplicate processing of provider callbacks using idempotency or unique provider event identifiers.
- Store timestamps consistently (UTC recommended).
- Add indexes for common filters such as order status, creation time, owner, and transaction reference.
- Select a database engine and ORM only after team agreement.

## 7. API design
- Proposed prefix: `/api/v1`.
- REST resources with explicit status transitions.
- JSON request and response bodies.
- DTO-based validation.
- Pagination for collection endpoints.
- OpenAPI/Swagger generated from NestJS decorators.
- Consistent error envelope and HTTP status semantics.

See `api-specification.md` for proposed route shapes.

## 8. Security architecture
- Authentication guard for protected routes.
- Role-based and resource-level authorization.
- Password hashing and secure secret management.
- Rate limits on authentication and sensitive endpoints.
- Server-side price and payment verification.
- Audit events for privileged and financial operations.
- TLS in deployed environments.
- No sensitive values in logs.

See `security-requirements.md`.

## 9. Testing strategy
- Unit tests for services and business rules.
- Integration tests for repositories and database transactions.
- E2E tests for complete student/staff workflows.
- Authorization tests for every role boundary.
- Payment callback signature and replay tests if a provider is integrated.
- Contract tests or shared OpenAPI review with frontend contributors.

## 10. Deployment and operations
The deployment platform is not yet selected. The deployment should provide:
- Environment-based configuration and secret injection.
- Database migrations as a controlled release step.
- Health/readiness checks.
- Structured logs and error monitoring.
- Automated backups and a tested restore procedure.
- Separate development, staging, and production environments.
- A rollback procedure for application releases and migrations.

## 11. Architecture decisions to confirm
- PostgreSQL or another database.
- Prisma, TypeORM, or another persistence approach.
- Token/session strategy.
- Single-tenant or multi-tenant data model.
- Whether real-time kitchen/serving updates are needed (polling, SSE, or WebSockets).
- Payment provider and callback model.
- Hosting, backup, and monitoring services.

## 12. Evolution
Keep module interfaces explicit. Extract a module into a separate service only when there is a demonstrated scaling, reliability, deployment, or ownership need. Do not introduce distributed transactions or microservices prematurely.
