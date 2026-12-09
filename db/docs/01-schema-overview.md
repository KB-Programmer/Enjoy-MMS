# 01 — Schema overview

## `identity`

| Table | Purpose |
|---|---|
| `app_user` | Main application identity and account record |
| `user_codes` | Unique human-facing identification codes (e.g. student/staff codes) |
| `roles` | Named application roles |
| `permissions` | Atomic permissions |
| `user_roles` | User-to-role assignments |
| `role_permissions` | Role-to-permission assignments |
| `student_profiles` | Student-specific profile data |
| `staff_profiles` | Staff-specific profile data |
## `contracts`

| Table | Purpose |
|---|---|
| `meal_contracts` | Student meal contract records and lifecycle |
| `contract_status_history` | Append-only or controlled history of contract status changes |
| `contract_signatures` | Contract signature evidence; method remains unresolved |
| `contract_meal_plans` | Meals included in a contract; meal-period coverage remains unresolved |
## `campus`

| Table | Purpose |
|---|---|
| `dining_tables` | Physical cafeteria tables and capacities |
| `meal_periods` | Breakfast/lunch/dinner or configured meal periods |
| `time_slots` | Reservation time windows |
| `table_reservations` | Table bookings by host, date, meal period and time slot |
| `reservation_members` | Registered users or guests attached to a reservation |
| `reservation_invitations` | Invitations to registered users; explicit acceptance required |
| `guests` | Guest records without application accounts |
| `guest_payment_records` | Per-meal guest payment records |
| `table_slot_capacity` | Concurrency-control capacity row; available seats remain derived from confirmed membership |
## `ops`

| Table | Purpose |
|---|---|
| `menu_items` | Food catalogue |
| `daily_menus` | Menu for a date and meal period |
| `daily_menu_items` | Items offered in a particular daily menu |
| `meal_orders` | Individual main-meal orders associated with reservation participants |
| `meal_order_items` | Item-level selections in a meal order |
| `kitchen_batches` | Preparation batch and readiness state |
| `kitchen_batch_items` | Required/prepared quantities by food item in a batch |
| `kitchen_status_history` | Kitchen state transition history |
| `table_serving_orders` | Main-meal delivery requirements grouped by table |
| `serving_items` | Individual food delivery quantities |
| `serving_confirmations` | Append-only item/quantity delivery confirmations |
| `serving_issues` | Delivery problems and correction/issue events |
## `addons`

| Table | Purpose |
|---|---|
| `addon_items` | Additional food and drink catalogue |
| `addon_availability` | Daily availability and stock |
| `addon_orders` | Add-on order header |
| `addon_order_items` | Selected add-ons and quantities |
| `pickup_codes` | Unique, unpredictable, single-use collection token |
| `addon_collection_records` | Collection confirmations; partial collection requires a decision |
## `finance`

| Table | Purpose |
|---|---|
| `subscription_plans` | Configurable subscription plan definitions |
| `subscriptions` | Student subscription records; not a prepaid wallet |
| `payment_methods` | Payment method catalogue; supported list unresolved |
| `payment_instructions` | Staff-issued payment numbers/references; behaviour unresolved |
| `payments` | Payment submissions and payment obligations |
| `payment_verifications` | Manual staff verification decisions |
| `payment_extensions` | Extension requests and approvals |
| `account_ledger_entries` | Traceable append-only financial ledger; balances derived |
## `system`

| Table | Purpose |
|---|---|
| `audit_logs` | Append-only sensitive-action audit trail |
| `notifications` | User/system notifications |
| `idempotency_records` | Idempotency key, request fingerprint and stored response records |
## `reporting` (views only)
Proposed grouping for reporting views. No base tables are currently specified for this schema. See `09-reporting-idempotency-audit.md`.

## Naming note
The logical source uses `users` in its illustrative ERD, while the database-agent brief explicitly requires `app_user` to avoid the reserved/common `user` identifier. The documentation uses `identity.app_user`. This is a recorded naming normalization, not a business-rule change.
