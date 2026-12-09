# 07 — Transaction and concurrency specification

The design requires transactions for seat allocation, payment verification, subscription activation, extension activation, meal-order confirmation, serving confirmation and add-on collection. Isolation levels below are engineering recommendations to validate, not confirmed business policy. `READ COMMITTED` plus conditional writes/row locks is generally sufficient for many operations; use `SERIALIZABLE` only where the invariant cannot be guaranteed by a narrow atomic write and retry serialization failures.

| Operation | Suggested isolation | Atomic/locking pattern | Tables touched in one transaction |
|---|---|---|---|
| Seat allocation | READ COMMITTED | Lock capacity row or conditional `UPDATE ... WHERE remaining_capacity > 0`; check affected row count; insert reservation/member in same transaction. Do not check then insert. | `table_slot_capacity`, `table_reservations`, `reservation_members` |
| Payment verification + ledger posting | READ COMMITTED | Lock payment row (`FOR UPDATE`) or conditional status update; insert verification and ledger entry exactly once; reject if already verified. | `payments`, `payment_verifications`, `account_ledger_entries`, optionally subscription/extension |
| Subscription activation | READ COMMITTED | Lock subscription and verified obligation; conditional status transition only after payment verification exists. | `subscriptions`, `payments`, `payment_verifications`, `meal_contracts` |
| Extension activation | READ COMMITTED | Manager approval, successful payment and staff verification must all be present; lock extension request and conditionally activate. | `payment_extensions`, `payments`, `payment_verifications`, `subscriptions`, `account_ledger_entries` |
| Meal-order confirmation | READ COMMITTED | Conditional transition from draft/submitted to confirmed; validate menu/contract eligibility and reservation member; idempotency key prevents duplicate request. | `meal_orders`, `meal_order_items`, `subscriptions`, `meal_contracts`, `daily_menus`, `reservation_members`, `idempotency_records` |
| Serving confirmation | READ COMMITTED | Insert immutable quantity confirmation; enforce remaining quantity with locked/conditional aggregate-safe pattern; idempotency key required. | `serving_items`, `serving_confirmations`, `serving_issues` if correction, `idempotency_records`, `audit_logs` |
| Add-on collection | READ COMMITTED | Conditional update pickup code from active to used; insert collection record in same transaction; payment must be verified. Partial collection only if configured after Q-010/Q-011 decision. | `pickup_codes`, `addon_orders`, `addon_order_items`, `addon_collection_records`, `payments`, `idempotency_records`, `audit_logs` |

## Concurrency requirements
1. Two users racing for the final seat: only one capacity decrement may succeed.
2. Two counter operators redeeming one pickup code: exactly one conditional update succeeds.
3. Two identical idempotency keys: one request creates the result; the other replays the stored response or returns a defined conflict.
4. Double payment verification: only one verification/ledger posting may commit.
5. A transaction must not report success until the database commit is acknowledged by the server.

## Neon connection requirements
- Application uses pooled Neon connection.
- Migrations use direct connection.
- Transaction-mode pooling forbids relying on session state and named prepared statements.
- Confirm the Neon PostgreSQL version and UUIDv7 availability on the development branch before choosing a server-side UUID generation expression.
