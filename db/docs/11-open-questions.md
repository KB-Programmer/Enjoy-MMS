# 11 — Open questions and design gaps

No answer below is assumed. Resolve with the named business/technical owner before final DDL.

| ID | Question / gap | Why it blocks or affects database design | Suggested owner | Status |
|---|---|---|---|---|
| Q-001 | Which meal periods does each contract/subscription cover? | Contract meal-plan relation, eligibility checks and reporting | Product owner / cafeteria manager | Open |
| Q-002 | Is subscription duration monthly, six-monthly, or both? | Plan structure, dates, renewals and activation | Product owner / finance | Open |
| Q-003 | When does a guest pay: before meal or at service? | Guest order state, payment timing and collection controls | Finance / cafeteria manager | Open |
| Q-004 | Can other students independently request to join a shared table? | Reservation membership and invitation/approval model | Product owner | Open |
| Q-005 | What is the reservation cancellation deadline? | Reservation transition and seat release | Cafeteria manager | Open |
| Q-006 | Until when can a student modify a meal order? | Order state transitions and kitchen cutoff | Kitchen / product owner | Open |
| Q-007 | Which payment methods are supported? | Payment method reference data and validation | Finance | Open |
| Q-008 | Are staff-issued payment numbers fixed or method-dependent/dynamic? | Payment instruction data model and history | Finance / operations | Open |
| Q-009 | Can a student continue ordering while an extension request is pending? | Eligibility and subscription state logic | Product owner / finance | Open |
| Q-010 | Do guest charges post to the ledger under the guest or a separate receivable? | Relationship between `guest_payment_records` and `account_ledger_entries` | Finance / accountant | Open |
| Q-011 | Is partial add-on collection allowed? | Collection record granularity and pickup-code state machine | Counter manager / product owner | Open |
| Q-012 | Are contract signatures digital, physical or both? | `contract_signatures` evidence fields and workflow | Administration / legal | Open |
| Q-013 | What are the exact PostgreSQL version and UUIDv7 availability on the development branch? | UUID generation expression and feature compatibility | Database engineer / platform | Open |
| Q-014 | Confirm proposed schema boundaries and all physical column definitions. | Schema ownership, types, nullability, defaults and FK design | Database engineer | Open |
| Q-015 | Define exact allowed status values and transition matrix for every lifecycle. | CHECK constraints and TypeScript enum alignment | Backend + database engineer | Open |
| Q-016 | Define `ON DELETE` action for every FK. | Historical integrity and referential behaviour | Database engineer / product owner | Open |
| Q-017 | Confirm exact grain and semantics of `table_slot_capacity`. | Prevent oversubscription without treating seat count as editable truth | Database engineer | Open |
| Q-018 | Confirm payment-to-obligation model for subscriptions, extensions and guest meals. | Prevent ambiguous payment ownership and duplicate ledger posting | Finance + database engineer | Open |
| Q-019 | Confirm whether reporting views require row-level restrictions or separate views per role. | PII and financial data disclosure | Security / product owner | Open |
| Q-020 | Define retention, expiry and cleanup policy for idempotency records and audit data. | Storage, replay safety and compliance | Security / platform | Open |

## Existing question register
The database-agent brief references `/docs/questions.md` Q-001 to Q-012 and `/docs/decisions.md` ADR-001 to ADR-007, but those files were not among the two supplied attachments. Their contents could not be independently reconciled in this package. Import the existing entries before adopting the Q-013+ IDs above; avoid duplicate IDs if the repository already contains them.

## Confirmed decisions carried forward
SD-001 to SD-018: modular monolith; Neon PostgreSQL; NestJS/TypeScript; REST `/api/v1`; student subscription; guest pay-per-meal; manager-approved extension followed by payment and staff verification; manual payment verification; waiter main-meal delivery; counter-manager add-ons; kitchen preparation/readiness; host-based group dining; explicit invitation acceptance; assisted registration; unique user codes; capacity-controlled reservations; traceable financial history; item/quantity serving confirmation.
