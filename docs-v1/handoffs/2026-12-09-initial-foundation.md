# Handoff: Initial Backend Foundation

- Date: 2026-12-09
- Requester: Backend Engineer
- Owner: Database Engineer (database deliverables); Backend Engineer (application foundation)
- Goal: Establish the NestJS foundation and agree the first identity persistence contract.
- Status: **Proposed**

## Created by backend
- Repository layout with database-owned directories created as placeholders only.
- NestJS TypeScript application foundation, configuration validation, request ID middleware, structured logging, error envelope, Swagger, health endpoint and module shells.
- Database connection provider shell using the pooled `DATABASE_URL`, SSL required, and no startup query.
- Idempotency interceptor skeleton and ADR-007 proposal.
- Decision log, question log and initial API contract.

## First database-engineer deliverables
1. `db/migrations/0001_init.sql` creating `app_user`, roles, permissions, user-role and role-permission structures, plus the identity-related tables defined by the Final Documentation/data dictionary.
2. Identity status CHECK constraints and agreed enum values, matching the TypeScript/API contract.
3. Required keys, uniqueness, foreign keys, indexes, privileges and integrity constraints for those identity tables.
4. Data dictionary for identity and contracts, plus SQL positive/negative constraint tests.
5. Confirmation or counterproposal for ADR-001 through ADR-007 where database ownership is affected.

## Backend will wait for
- Reviewed and accepted migration(s) and data dictionary before implementing identity persistence.
- Agreed role, permission and status values before wiring authorization guards to database records.
- A development Neon branch and its pooled connection string supplied through local environment configuration; no production database access.
- Accepted cross-role handoff for any schema/API change.

## Acceptance checks
- Migration applies and rolls back (or has a documented forward-only justification) on a Neon development/test branch.
- SQL tests cover valid and invalid identity records and status values.
- Backend identity integration tests will be added after the schema and API contract are accepted.

## Foundation verification note
TypeScript syntax transpilation passed for 26 files. Build, lint, unit and e2e commands are currently blocked because npm dependencies could not be downloaded: npm registry DNS lookup failed with `EAI_AGAIN`. See `docs/initial-foundation-progress.md`. The handoff remains proposed, not verified or closed.
