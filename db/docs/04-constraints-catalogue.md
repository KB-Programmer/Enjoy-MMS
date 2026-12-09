# 04 — Constraint catalogue

> Constraint names below are proposed naming patterns, not deployed objects. Exact SQL and `ON DELETE` actions require physical schema approval.

| ID | Table(s) | Constraint / enforcement | Business rule | Test |
|---|---|---|---|---|
| C-001 | All tables | UUID primary key | Stable internal identity; human codes are not PKs | T-001 |
| C-002 | `user_codes` | UNIQUE(code) | Human-facing user code is unique | T-002 |
| C-003 | `reservation_members` | XOR CHECK over `user_id`, `guest_id` | Exactly one registered user OR guest; never both/neither | T-003 |
| C-004 | `meal_orders` | XOR CHECK over student/guest ownership | Exactly one student OR guest owner | T-004 |
| C-005 | `meal_orders` | FK to reservation member | Every meal order belongs to one reservation member | T-005 |
| C-006 | `meal_order_items` | FK and positive quantity CHECK | Selected items are relational rows, not comma-separated text | T-006 |
| C-007 | `dining_tables` / capacity | CHECK capacity >= 0 | Capacity cannot be negative | T-007 |
| C-008 | `table_slot_capacity` | Conditional decrement / transaction guard | Prevent oversubscription; available seats derived from confirmed members | T-008 |
| C-009 | `pickup_codes` | UNIQUE token + single-use state transition | Pickup code is unique and single-use | T-009 |
| C-010 | `pickup_codes` / collection | Conditional UPDATE | Prevent duplicate concurrent redemption | T-010 |
| C-011 | `payments` / `payment_verifications` | State transition guard | Verified payment cannot return to pending | T-011 |
| C-012 | `kitchen_batch_items` | CHECK prepared <= required unless approved partial-preparation model says otherwise | Prepared quantity cannot exceed required quantity | T-012 |
| C-013 | `kitchen_batches` | Transition guard/trigger | Batch cannot be ready unless prepared equals required, or explicitly marked partially prepared | T-013 |
| C-014 | `serving_confirmations` | Append-only privileges/trigger | Waiter confirmations cannot be edited/deleted; corrections are new events | T-014 |
| C-015 | `audit_logs` | Append-only privileges/trigger | Audit evidence cannot be altered by runtime role | T-015 |
| C-016 | `account_ledger_entries` | Append-only privileges/trigger | Ledger corrections use reversal entries, not edits/deletes | T-016 |
| C-017 | Money columns | CHECK amount_rwf >= 0 where negative is invalid | Whole RWF integers; no floating point | T-017 |
| C-018 | All FK columns | FK + supporting index | Referential integrity and efficient joins | T-018 |
| C-019 | `contract_status_history`, `kitchen_status_history` | FK and status-history append policy TBD | Lifecycle history must remain traceable | T-019 |
| C-020 | `addon_collection_records` | FK to pickup/order item and quantity guard | Collection records reflect actual items/quantities; partial collection is unresolved | T-020 |

## Referential actions
The source does not specify `ON DELETE` behaviour for each relationship. Do not default to cascading deletes. Proposed review principles:
- Financial, contract, audit, serving-confirmation and ledger history should be retained; deletion should generally be restricted or represented by status/reversal.
- Master/reference records may be deactivated rather than deleted where historical transactions refer to them.
- Exact `RESTRICT`, `NO ACTION`, `SET NULL` or `CASCADE` choice must be recorded per FK in the approved physical design.

## Trigger inventory
No trigger implementation is specified by the source. Candidate enforcement points requiring engineering decision: append-only protection for audit/ledger/serving confirmations; kitchen-ready transition validation; payment verification state monotonicity. Prefer declarative constraints and conditional writes where possible; use triggers only where cross-row invariants cannot be safely enforced otherwise.
