# 09 — Reporting, idempotency and audit

## Reporting views
Reporting schema is proposed for views only. The Phase 3 design requires student, financial, meal, table, staff and issue reports. Exact view names, filters and aggregation definitions were not fully specified, so the following are proposed view contracts requiring approval.

| Proposed view | Purpose | Candidate source tables | Report |
|---|---|---|---|
| `reporting.v_student_activity` | Student contract/subscription/order activity | `app_user`, `student_profiles`, `meal_contracts`, `subscriptions`, `meal_orders` | Student |
| `reporting.v_financial_transactions` | Verified payment and ledger movement | `payments`, `payment_verifications`, `account_ledger_entries`, `guest_payment_records` | Financial |
| `reporting.v_meal_demand` | Ordered and prepared quantities by date/menu item | `daily_menus`, `meal_orders`, `meal_order_items`, `kitchen_batch_items` | Meal |
| `reporting.v_table_utilization` | Reservations, membership and seat utilization | `dining_tables`, `table_reservations`, `reservation_members`, `table_slot_capacity` | Table |
| `reporting.v_staff_activity` | Authorized operational actions | `staff_profiles`, `audit_logs`, serving and collection records | Staff |
| `reporting.v_operational_issues` | Serving and operational issues | `serving_issues`, `kitchen_status_history`, audit/issue sources | Issue |

Views must enforce least disclosure. Waiters must not see financial records; counter staff must not see unnecessary student details. Reporting role should query approved views rather than unrestricted base tables.

## Idempotency
`system.idempotency_records` logical fields:
- `id` UUID primary key
- actor identifier
- HTTP method
- operation scope
- idempotency key
- request fingerprint
- processing/result status
- stored response (format and size limit TBD)
- expiry timestamp
- created/updated timestamps as appropriate

Required uniqueness: `(actor, method, scope, key)`.

Required endpoint categories:
- Waiter serving confirmation
- Payment submission
- Pickup collection
- Other state-changing staff and student operations, especially reservation allocation, meal-order confirmation, extension request/activation and assisted registration where retries could duplicate effects.

Request handling:
1. Begin transaction and claim unique idempotency key.
2. Compare request fingerprint if key already exists.
3. Reject reuse of the same key with a different payload.
4. For a completed matching request, replay stored response.
5. Persist operation result and response atomically with the business write.
6. Expire records according to a defined retention policy (TBD).

## Audit
`system.audit_logs` suggested source fields:
`id`, `actor_user_id`, `action`, `entity_type`, `entity_id`, `old_values`, `new_values`, `ip_address`, `device_information`, `created_at`.

For assisted service, record both:
- the student whose operation is being performed (`acting_for` subject); and
- the staff account that performed it (`actor`).

The agent brief additionally requires device information and old/new values. Exact JSON structure and IP retention policy require approval. Audit logs are append-only for runtime users. Sensitive contractual, financial and operational actions must be traceable.
