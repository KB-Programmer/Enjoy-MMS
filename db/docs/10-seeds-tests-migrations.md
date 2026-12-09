# 10 — Seed, test and migration plans

## Seed plan (reference data only)
Seed only stable reference/configuration records. Do not seed personal users or fabricated financial transactions.

| Reference data | Seed approach |
|---|---|
| Roles | Initial role names from approved RBAC model |
| Permissions | Stable permission keys agreed with backend |
| Role-permission mappings | Approved least-privilege mapping |
| Meal periods | Configurable reference rows; exact set/order confirmed by product owner |
| Default contract rules | Configurable placeholders only; coverage/duration unresolved |
| Extension rules | Configurable placeholders only; eligibility unresolved |
| Payment methods | Seed as pending/unconfigured placeholders; actual method list unresolved |
| Other catalogues | No assumed production menu, staff payment numbers or live credentials |

## SQL test plan
Tests should run against a disposable PostgreSQL database using migrations once approved.

| Test ID | Scenario | Expected result |
|---|---|---|
| T-001 | Insert duplicate primary key | Rejected |
| T-002 | Insert duplicate user code | Rejected |
| T-003 | Reservation member has both user and guest, or neither | Rejected |
| T-004 | Meal order has both student and guest, or neither | Rejected |
| T-005 | Meal order references no valid reservation member | Rejected |
| T-006 | Insert invalid/zero item quantity | Rejected according to approved quantity rule |
| T-007 | Set capacity below zero | Rejected |
| T-008 | Concurrent allocation for last seat | Exactly one succeeds |
| T-009 | Duplicate pickup token | Rejected |
| T-010 | Concurrent redemption of one pickup code | Exactly one succeeds |
| T-011 | Move verified payment back to pending | Rejected |
| T-012 | Prepared quantity exceeds required quantity | Rejected |
| T-013 | Mark incomplete kitchen batch ready | Rejected unless explicitly partial-ready rule is approved |
| T-014 | Update/delete serving confirmation as runtime | Rejected |
| T-015 | Update/delete audit log as runtime | Rejected |
| T-016 | Update/delete ledger entry as runtime | Rejected |
| T-017 | Negative amount where prohibited | Rejected |
| T-018 | Insert FK referencing missing row | Rejected |
| T-019 | Invalid lifecycle transition | Rejected by approved transition enforcement |
| T-020 | Collection quantity exceeds ordered/remaining quantity | Rejected |

## Required concurrency scenarios
- Two requests compete for the final reservation seat.
- Two counter operators redeem the same pickup code.
- Two requests use the same idempotency key and same fingerprint.
- Same idempotency key reused with a different fingerprint.
- Two staff members verify the same payment.
- Retry after client timeout when the server committed successfully.

## Migration plan
Migrations are raw SQL, numbered, each executed in one transaction. Proposed dependency order follows Phase 3 §19:
1. `0001_identity_foundation.sql` — identity schema, app_user, roles, permissions, codes and profiles.
2. `0002_contracts.sql` — contract tables and status history.
3. `0003_finance_foundation.sql` — plans, subscriptions, payment methods/instructions, payments, verifications, extensions and ledger.
4. `0004_menu_catalogue.sql` — menu items, daily menus and menu items.
5. `0005_campus_reservations.sql` — dining tables, meal periods, slots, reservations, capacity and membership.
6. `0006_group_dining_guests.sql` — invitations, guests and guest payment records.
7. `0007_meal_orders.sql` — meal orders and line items.
8. `0008_kitchen.sql` — batches, batch items and status history.
9. `0009_serving.sql` — table serving orders, items, confirmations and issues.
10. `0010_addons_pickup.sql` — add-on catalogue, availability, orders, pickup and collection.
11. `0011_system_controls.sql` — audit, notifications and idempotency.
12. `0012_reporting_views.sql` — reporting views and grants.

This ordering is a proposal derived from the implementation sequence; exact dependency ordering may change after FK design and open-question resolution.

## Rollback policy
- Additive schema/table/index migrations may have explicit reverse scripts before data is relied upon.
- Destructive or data-transforming migrations should be treated as forward-only unless a tested data-preserving rollback exists.
- Every migration must document dependencies, lock impact, expected duration, backup/restore plan and rollback/forward-only rationale.
- Do not generate or run migrations until physical schema, statuses, FK actions and open business rules are approved.
