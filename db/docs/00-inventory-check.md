# 00 — Initial table inventory check

## Result
The supplied database-agent instructions list 49 named tables across six business schemas plus system? Reconciliation below includes the explicitly required `table_slot_capacity` clarification, producing **50 documented table candidates across 7 proposed schemas**.

| Proposed schema | Table count | Inventory |
|---|---:|---|
| `identity` | 8 | `app_user`, `user_codes`, `roles`, `permissions`, `user_roles`, `role_permissions`, `student_profiles`, `staff_profiles` |
| `contracts` | 4 | `meal_contracts`, `contract_status_history`, `contract_signatures`, `contract_meal_plans` |
| `campus` | 9 | `dining_tables`, `meal_periods`, `time_slots`, `table_reservations`, `reservation_members`, `reservation_invitations`, `guests`, `guest_payment_records`, `table_slot_capacity` |
| `ops` | 12 | `menu_items`, `daily_menus`, `daily_menu_items`, `meal_orders`, `meal_order_items`, `kitchen_batches`, `kitchen_batch_items`, `kitchen_status_history`, `table_serving_orders`, `serving_items`, `serving_confirmations`, `serving_issues` |
| `addons` | 6 | `addon_items`, `addon_availability`, `addon_orders`, `addon_order_items`, `pickup_codes`, `addon_collection_records` |
| `finance` | 8 | `subscription_plans`, `subscriptions`, `payment_methods`, `payment_instructions`, `payments`, `payment_verifications`, `payment_extensions`, `account_ledger_entries` |
| `system` | 3 | `audit_logs`, `notifications`, `idempotency_records` |

**Total: 50 tables.**

## Reconciliation notes
1. `table_slot_capacity` is not in the original section 5 inventory but is explicitly required by the database-agent brief. It is included in `campus` as a clarification, not a change to the business model.
2. The logical ERD in Phase 3 is illustrative and does not show every table in the agent inventory. The inventory in the database-agent brief is used as the documentation checklist.
3. `guest_payment_records` and `account_ledger_entries` are both retained. Their accounting relationship is unresolved under Q-010.
4. The source design calls its ERD logical, not the final physical schema. Field-level definitions that are not explicitly present in the source are not guessed.
5. `reporting` is a proposed schema for views only; it does not add base tables to the 50-table inventory.

## Inventory status
- Tables named in the database-agent inventory: **49**
- Additional explicitly required capacity-control table: **1**
- Total candidates documented: **50**
- Tables omitted: **0**
- Physical column definitions fully settled by source: **No**
- Ready to generate executable migrations: **No — open decisions and physical design details remain.**

## Source references
Phase 3 System Design sections 4–11, 15, 17 and 19; database-documentation agent instructions sections 3–8.
