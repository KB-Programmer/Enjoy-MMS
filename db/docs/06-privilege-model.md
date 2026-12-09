# 06 — Database privilege model

## Roles
| Role | Purpose |
|---|---|
| `app_migrator` | Owns/changes schemas and database objects during controlled deployments |
| `app_runtime` | Application runtime connection; least privilege |
| `app_reporting` | Read-only reporting access, preferably through approved views |

## Baseline permissions
- `app_migrator`: DDL and DML required for migrations/seed maintenance; credentials must not be used by the running application.
- `app_runtime`: SELECT/INSERT/UPDATE only where operationally needed. No DELETE by default. Append-only tables receive INSERT and narrowly scoped SELECT only; no UPDATE/DELETE.
- `app_reporting`: SELECT only on approved reporting views; no direct access to sensitive base tables unless explicitly approved.

## Table permission matrix
Legend: S=SELECT, I=INSERT, U=UPDATE, D=DELETE, —=none. `M` means migration owner privileges (controlled, not an application session).

| Schema | Table | app_migrator | app_runtime | app_reporting |
| `identity` | `app_user` | M | S/I/U | — |
| `identity` | `user_codes` | M | S/I/U | — |
| `identity` | `roles` | M | S/I/U | — |
| `identity` | `permissions` | M | S/I/U | — |
| `identity` | `user_roles` | M | S/I/U | — |
| `identity` | `role_permissions` | M | S/I/U | — |
| `identity` | `student_profiles` | M | S/I/U | — |
| `identity` | `staff_profiles` | M | S/I/U | — |
| `contracts` | `meal_contracts` | M | S/I/U | — |
| `contracts` | `contract_status_history` | M | S/I | — |
| `contracts` | `contract_signatures` | M | S/I/U | — |
| `contracts` | `contract_meal_plans` | M | S/I/U | — |
| `campus` | `dining_tables` | M | S/I/U | — |
| `campus` | `meal_periods` | M | S/I/U | — |
| `campus` | `time_slots` | M | S/I/U | — |
| `campus` | `table_reservations` | M | S/I/U | — |
| `campus` | `reservation_members` | M | S/I/U | — |
| `campus` | `reservation_invitations` | M | S/I/U | — |
| `campus` | `guests` | M | S/I/U | — |
| `campus` | `guest_payment_records` | M | S/I/U | — |
| `campus` | `table_slot_capacity` | M | S/I/U | — |
| `ops` | `menu_items` | M | S/I/U | — |
| `ops` | `daily_menus` | M | S/I/U | — |
| `ops` | `daily_menu_items` | M | S/I/U | — |
| `ops` | `meal_orders` | M | S/I/U | — |
| `ops` | `meal_order_items` | M | S/I/U | — |
| `ops` | `kitchen_batches` | M | S/I/U | — |
| `ops` | `kitchen_batch_items` | M | S/I/U | — |
| `ops` | `kitchen_status_history` | M | S/I | — |
| `ops` | `table_serving_orders` | M | S/I/U | — |
| `ops` | `serving_items` | M | S/I/U | — |
| `ops` | `serving_confirmations` | M | S/I | — |
| `ops` | `serving_issues` | M | S/I/U | — |
| `addons` | `addon_items` | M | S/I/U | — |
| `addons` | `addon_availability` | M | S/I/U | — |
| `addons` | `addon_orders` | M | S/I/U | — |
| `addons` | `addon_order_items` | M | S/I/U | — |
| `addons` | `pickup_codes` | M | S/I/U | — |
| `addons` | `addon_collection_records` | M | S/I | — |
| `finance` | `subscription_plans` | M | S/I/U | — |
| `finance` | `subscriptions` | M | S/I/U | — |
| `finance` | `payment_methods` | M | S/I/U | — |
| `finance` | `payment_instructions` | M | S/I/U | — |
| `finance` | `payments` | M | S/I/U | — |
| `finance` | `payment_verifications` | M | S/I/U | — |
| `finance` | `payment_extensions` | M | S/I/U | — |
| `finance` | `account_ledger_entries` | M | S/I | — |
| `system` | `audit_logs` | M | S/I | — |
| `system` | `notifications` | M | S/I/U | — |
| `system` | `idempotency_records` | M | S/I/U | — |

## Reporting access
`app_reporting` receives SELECT on `reporting` views only. The view definitions must exclude restricted personal and payment fields for staff audiences. The exact view list and row-level scope must be approved before grants are written.

## Important
This matrix is a proposed least-privilege baseline, not final grants. Exact operations should be narrowed per endpoint and table. Avoid broad schema-wide UPDATE/DELETE grants. Database permissions do not replace backend RBAC.


## Application RBAC boundary
The database connection roles above are not the five human stakeholder roles. Application-level RBAC for Student, Administrator, Kitchen staff, Waiter, and Counter manager is specified in `12-stakeholders-rbac.md`. The NestJS backend must enforce those permissions and row-level ownership/workflow scopes. Do not attempt to represent each human role as a separate shared PostgreSQL login. The `app_runtime` connection remains the application's least-privilege database identity.

Sensitive operations such as payment verification require an explicit application permission; administrator status alone does not grant them. Database grants are defense in depth and do not replace backend authorization.
