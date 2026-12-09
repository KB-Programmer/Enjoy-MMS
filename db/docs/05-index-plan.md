# 05 — Index plan

All index names are proposed. Every FK must have an index. Confirm column order and query plans with real workload and `EXPLAIN (ANALYZE, BUFFERS)` before production.

| Table | Proposed index | Query served / reason |
|---|---|---|
| `user_codes` | UNIQUE(code) | Resolve scanned/entered human code |
| `user_roles` | UNIQUE(user_id, role_id); index(role_id) | User authorization and role membership |
| `role_permissions` | UNIQUE(role_id, permission_id); index(permission_id) | Permission resolution |
| `meal_contracts` | index(student/user FK, status); unique(contract_reference) | Student contract lookup and admin review |
| `contract_status_history` | index(contract_id, created_at DESC) | Contract history timeline |
| `dining_tables` | UNIQUE(table_number) | Table lookup |
| `table_reservations` | index(table_id, reservation_date, meal_period_id, time_slot_id, status); index(host_user_id) | Availability and host dashboard |
| `table_slot_capacity` | UNIQUE(capacity-grain key) | Atomic capacity row lookup; grain must be confirmed |
| `reservation_members` | index(reservation_id); index(user_id); index(guest_id) | Roster and member lookup |
| `reservation_invitations` | index(reservation_id, status); index(invited_user_id, status) | Pending invitations |
| `guest_payment_records` | index(guest_id, created_at DESC) | Guest payment history |
| `daily_menus` | UNIQUE(menu_date, meal_period_id) if business rule confirms one menu per period/day | Menu lookup; uniqueness is conditional on confirmation |
| `daily_menu_items` | UNIQUE(daily_menu_id, menu_item_id) if duplicates are disallowed | Menu item retrieval |
| `meal_orders` | index(reservation_member_id); index(owner_student_id); index(owner_guest_id); index(status, created_at) | Student/guest order lookup and kitchen queue |
| `meal_order_items` | index(meal_order_id); index(menu_item_id) | Order details and kitchen aggregation |
| `kitchen_batch_items` | index(kitchen_batch_id); index(menu_item_id) | Preparation quantity aggregation |
| `table_serving_orders` | index(table/reservation FK, status) | Waiter table queue |
| `serving_items` | index(table_serving_order_id); index(menu_item_id) | Delivery progress |
| `serving_confirmations` | index(serving_item_id, created_at); index(actor_user_id) | Item-level delivery audit |
| `addon_availability` | UNIQUE(addon_item_id, availability_date) if one row per item/day | Stock lookup |
| `addon_orders` | index(owner_user_id, created_at DESC); index(status) | Customer/counter queue |
| `addon_order_items` | index(addon_order_id); index(addon_item_id) | Order detail |
| `pickup_codes` | UNIQUE(token); partial index on active/unredeemed, unexpired codes | Fast validation of usable pickup codes |
| `addon_collection_records` | index(pickup_code_id, created_at) | Collection history |
| `subscriptions` | index(student_user_id, status); partial unique index for permitted active subscription arrangement (rule must be confirmed) | Eligibility check |
| `payments` | UNIQUE(payment_reference) where reference is globally unique; index(obligation FK, status) | Payment lookup and verification queue |
| `payments` | Partial index for open/pending payments | Staff payment verification queue |
| `payment_verifications` | index(payment_id, verified_at DESC); index(verifier_user_id) | Verification history |
| `payment_extensions` | index(student_user_id, status) | Manager extension queue |
| `account_ledger_entries` | index(account/subject FK, created_at); index(source payment FK) | Ledger statement and reconciliation |
| `audit_logs` | index(entity_type, entity_id, created_at DESC); index(actor_user_id, created_at DESC) | Audit investigation |
| `notifications` | index(recipient_user_id, status, created_at DESC) | Unread notification feed |
| `idempotency_records` | UNIQUE(actor_id, method, scope, key); index(expires_at) | Idempotent request lookup and cleanup |

## Partial indexes
Required by the database brief:
- Active pickup codes: partial index limited to active, not-yet-used and non-expired rows.
- Open payments: partial index limited to statuses representing pending/open verification.
Exact status literals must be taken from the approved status dictionary; they are not invented here.

## Foreign-key coverage
The final migration review must produce an FK-to-index checklist. A composite index may satisfy an FK lookup only when the FK columns are a usable leading prefix; do not assume an unrelated composite index covers every FK.
