# ENJOY MMS — Database Engineering Documentation

**Project baseline:** University Smart Dining Management System (USDMS) / ENJOY MMS  
**Status:** Proposed documentation baseline — not an approved physical schema  
**Target database:** Neon PostgreSQL  
**Prepared:** 2026-12-09  
**Audience:** Database engineer, backend engineer, technical lead

## Purpose
This package translates the supplied Phase 3 System Design and database-documentation brief into a database-engineering handoff. It documents the logical model, source-supported fields, known integrity rules, operational transaction patterns, security model, tests, and unresolved decisions.

## Important implementation boundary
This is documentation, not executable migrations. No migration SQL is included. The supplied design explicitly describes its ERD as logical rather than a final physical schema. Any field, type, FK target, deletion policy, status value, or business rule not established by the sources is marked **TBD / confirmation required** rather than silently invented.

## Package map
- `db/docs/00-inventory-check.md` — required initial inventory reconciliation
- `db/docs/01-schema-overview.md` — proposed schemas and table purposes
- `db/docs/02-erd.md` — Mermaid ERDs, per schema and overall
- `db/docs/03-data-dictionary.md` — source-supported fields and unresolved physical details
- `db/docs/04-constraints-catalogue.md` — integrity rules and enforcement notes
- `db/docs/05-index-plan.md` — index strategy
- `db/docs/06-privilege-model.md` — database role matrix and boundary from human RBAC
- `db/docs/12-stakeholders-rbac.md` — five user classes, permission catalogue, role matrix, scopes, API enforcement, and authorization tests
- `db/docs/07-transactions-concurrency.md` — transaction and race-condition requirements
- `db/docs/08-states.md` — Mermaid lifecycle diagrams and writes
- `db/docs/09-reporting-idempotency-audit.md` — views, idempotency, audit
- `db/docs/10-seeds-tests-migrations.md` — seed, test, and migration plans
- `db/docs/11-open-questions.md` — unresolved questions and design gaps
- `docs/handoffs/2026-12-09-database-documentation.md` — handoff summary

## Baseline conventions
- Use `snake_case`; use `app_user`, not `user`.
- UUID primary keys; UUIDv7 is proposed but depends on the PostgreSQL version confirmed on the development branch.
- Human-readable codes are separate unique text attributes, never primary keys.
- Money is integer whole Rwandan francs, with `_rwf` suffix; do not use floating point or `numeric` for money.
- Timestamps are `timestamptz`, stored in UTC; presentation uses `Africa/Kigali`.
- Statuses are text with `CHECK` constraints and corresponding TypeScript enums.
- Index every foreign-key column.
- Do not store balances; derive them from append-only ledger entries.
- Do not store comma-separated item lists.
- Do not treat editable seat counts as authoritative.
- Application connection uses the Neon pooled URL; migrations use the direct URL.
- Drizzle is proposed, not accepted; documentation remains raw-SQL-oriented.

## How to use
Review `00-inventory-check.md` first. Then resolve the blocking items in `11-open-questions.md` with the product owner/database engineer before approving physical schema and migrations.

## Human user roles and RBAC
The package documents all five stakeholder classes—Student, Administrator, Kitchen staff, Waiter, and Counter manager—in `db/docs/12-stakeholders-rbac.md`. This is application-level RBAC and is separate from the three PostgreSQL connection roles. Source-defined permissions are preserved; unspecified financial/reporting scope and role-overlap decisions remain open for approval.
