# Database documentation handoff — 2026-12-09

**Project:** ENJOY MMS / University Smart Dining Management System  
**Status:** proposed  
**Owner:** Database engineering  
**Package:** `db/docs/`

## Deliverables produced
- Initial table inventory reconciliation: 50 candidates across 7 proposed schemas.
- Schema overview.
- Logical ERDs: overall and per schema.
- Logical data dictionary with source-supported attributes and explicit TBD items.
- Constraint catalogue and test mapping.
- Index strategy including partial indexes for active pickup codes and open payments.
- Three-role privilege model.
- Transaction/concurrency specification.
- Mermaid lifecycle diagrams.
- Reporting-view contracts, idempotency and audit design.
- Seed, test and migration plans.
- Open-question register.

## Migration blockers
- Business questions Q-001–Q-012 remain unresolved or need repository reconciliation.
- Physical column lists/types/nullability/defaults are not fully specified by Phase 3.
- PostgreSQL version and UUIDv7 support need confirmation.
- Exact status vocabularies and transition matrix need approval.
- FK deletion behaviour needs approval.
- `table_slot_capacity` grain and update semantics need approval.
- Guest payment ledger treatment (Q-010) needs finance decision.
- Existing `/docs/decisions.md` and `/docs/questions.md` were not supplied and must be merged/reconciled.

## Handoff recommendation
Review inventory first, resolve blockers with product/finance/security owners, then approve the physical schema and generate numbered raw-SQL migrations. This package contains documentation only; it does not modify application code or create executable migration files.
