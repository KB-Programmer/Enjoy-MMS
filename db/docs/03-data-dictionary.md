# 03 — Data dictionary

## Reading this dictionary
The source material does not provide a complete physical column specification for every table. The entries below separate **source-supported fields** from **TBD** details. Do not convert TBD notes into guessed columns or enum values. The final schema review must add exact PostgreSQL type, nullability, default, key role, check rule and source trace for every approved column.

## Global column standards
| Concern | Standard |
|---|---|
| Primary keys | UUID, generated server-side; UUIDv7 proposed subject to PostgreSQL version validation |
| Human codes | Separate unique `text` columns; never PKs |
| Money | Integer whole RWF, suffix `_rwf`, non-negative `CHECK` where applicable |
| Time | `timestamptz`, UTC storage; render in `Africa/Kigali` |
| Status | `text` + `CHECK`; mirror values in TypeScript enums |
| Audit columns | `created_at`, `updated_at` on mutable tables; append-only tables use `created_at` |
| FK indexes | Index every foreign-key column |
| PII | Minimize student/guest/staff names, phone, guardian contact and student number; apply role-specific visibility |

## Table-by-table dictionary (logical baseline)

### Schema `identity`

#### `app_user`
- **Purpose:** Main application identity and account record.
- **Source-supported attributes / structural facts:** id (UUID PK); email/username (authentication identifier); account_status (status; allowed values TBD).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `user_codes`
- **Purpose:** Unique human-facing identification codes (e.g. student/staff codes).
- **Source-supported attributes / structural facts:** id (UUID PK); user_id (FK); code (unique human-facing text, e.g. STD-00125); code_type; active_status.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `roles`
- **Purpose:** Named application roles.
- **Source-supported attributes / structural facts:** id (UUID PK); role name (unique); status TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `permissions`
- **Purpose:** Atomic permissions.
- **Source-supported attributes / structural facts:** id (UUID PK); permission key/name (unique).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `user_roles`
- **Purpose:** User-to-role assignments.
- **Source-supported attributes / structural facts:** id or composite key TBD; user_id (FK); role_id (FK).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `role_permissions`
- **Purpose:** Role-to-permission assignments.
- **Source-supported attributes / structural facts:** id or composite key TBD; role_id (FK); permission_id (FK).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `student_profiles`
- **Purpose:** Student-specific profile data.
- **Source-supported attributes / structural facts:** id (UUID PK); user_id (FK); student number (personal data); name/contact fields only if approved.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `staff_profiles`
- **Purpose:** Staff-specific profile data.
- **Source-supported attributes / structural facts:** id (UUID PK); user_id (FK); staff identifier/code reference; name/contact fields only if approved.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

### Schema `contracts`

#### `meal_contracts`
- **Purpose:** Student meal contract records and lifecycle.
- **Source-supported attributes / structural facts:** id (UUID PK); student/user reference; contract reference (unique human-facing text); start_date; end_date; meal_arrangement; contract_status; approval information; signature information.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `contract_status_history`
- **Purpose:** Append-only or controlled history of contract status changes.
- **Source-supported attributes / structural facts:** id (UUID PK); meal_contract_id (FK); status transition data; actor and timestamp details TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `contract_signatures`
- **Purpose:** Contract signature evidence; method remains unresolved.
- **Source-supported attributes / structural facts:** id (UUID PK); meal_contract_id (FK); signature evidence fields TBD; signature method unresolved (Q-011).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `contract_meal_plans`
- **Purpose:** Meals included in a contract; meal-period coverage remains unresolved.
- **Source-supported attributes / structural facts:** id (UUID PK); meal_contract_id (FK); included meal definition; meal-period coverage unresolved (Q-001).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

### Schema `campus`

#### `dining_tables`
- **Purpose:** Physical cafeteria tables and capacities.
- **Source-supported attributes / structural facts:** id (UUID PK); table_number; capacity; location; is_active; created_at; updated_at.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `meal_periods`
- **Purpose:** Breakfast/lunch/dinner or configured meal periods.
- **Source-supported attributes / structural facts:** id (UUID PK); meal-period name/code; other attributes TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `time_slots`
- **Purpose:** Reservation time windows.
- **Source-supported attributes / structural facts:** id (UUID PK); time-window attributes TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `table_reservations`
- **Purpose:** Table bookings by host, date, meal period and time slot.
- **Source-supported attributes / structural facts:** id (UUID PK); table_id (FK); host_user_id (FK); meal_period_id (FK); time_slot_id (FK); reservation_date; reservation_type; status; created_at.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `reservation_members`
- **Purpose:** Registered users or guests attached to a reservation.
- **Source-supported attributes / structural facts:** id (UUID PK); reservation_id (FK); user_id (nullable FK); guest_id (nullable FK); membership_type; status; joined_at.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `reservation_invitations`
- **Purpose:** Invitations to registered users; explicit acceptance required.
- **Source-supported attributes / structural facts:** id (UUID PK); reservation reference; invited registered-user reference; invitation status and timestamps TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `guests`
- **Purpose:** Guest records without application accounts.
- **Source-supported attributes / structural facts:** id (UUID PK); necessary guest details; personal-data fields must be minimized.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `guest_payment_records`
- **Purpose:** Per-meal guest payment records.
- **Source-supported attributes / structural facts:** id (UUID PK); guest reference; meal/payment reference and amount fields TBD; payment timing unresolved (Q-003).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `table_slot_capacity`
- **Purpose:** Concurrency-control capacity row; available seats remain derived from confirmed membership.
- **Source-supported attributes / structural facts:** id or composite key TBD; table/time-slot/date/meal-period key fields TBD; capacity-control value. Exact grain and counter semantics require approval.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

### Schema `ops`

#### `menu_items`
- **Purpose:** Food catalogue.
- **Source-supported attributes / structural facts:** id (UUID PK); item name/description and active/availability attributes TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `daily_menus`
- **Purpose:** Menu for a date and meal period.
- **Source-supported attributes / structural facts:** id (UUID PK); menu date; meal_period_id (FK); status TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `daily_menu_items`
- **Purpose:** Items offered in a particular daily menu.
- **Source-supported attributes / structural facts:** id (UUID PK); daily_menu_id (FK); menu_item_id (FK); offered/availability attributes TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `meal_orders`
- **Purpose:** Individual main-meal orders associated with reservation participants.
- **Source-supported attributes / structural facts:** id (UUID PK); reservation-member reference; exactly one student or guest owner; daily menu reference; order status TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `meal_order_items`
- **Purpose:** Item-level selections in a meal order.
- **Source-supported attributes / structural facts:** id (UUID PK); meal_order_id (FK); menu item/selection reference; quantity.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `kitchen_batches`
- **Purpose:** Preparation batch and readiness state.
- **Source-supported attributes / structural facts:** id (UUID PK); batch status; required/prepared quantities are represented through batch items.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `kitchen_batch_items`
- **Purpose:** Required/prepared quantities by food item in a batch.
- **Source-supported attributes / structural facts:** id (UUID PK); kitchen_batch_id (FK); menu/item reference; required_quantity; prepared_quantity.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `kitchen_status_history`
- **Purpose:** Kitchen state transition history.
- **Source-supported attributes / structural facts:** id (UUID PK); kitchen_batch_id (FK); status transition, actor and timestamp fields TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `table_serving_orders`
- **Purpose:** Main-meal delivery requirements grouped by table.
- **Source-supported attributes / structural facts:** id (UUID PK); table/reservation reference; serving status/requirements TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `serving_items`
- **Purpose:** Individual food delivery quantities.
- **Source-supported attributes / structural facts:** id (UUID PK); table_serving_order_id (FK); item reference; required quantity; delivered quantity is derived from confirmations or otherwise explicitly modelled.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `serving_confirmations`
- **Purpose:** Append-only item/quantity delivery confirmations.
- **Source-supported attributes / structural facts:** id (UUID PK); serving_item_id (FK); quantity confirmed; actor/waiter reference; created_at; append-only.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `serving_issues`
- **Purpose:** Delivery problems and correction/issue events.
- **Source-supported attributes / structural facts:** id (UUID PK); serving item/order reference; issue details and actor/timestamp fields TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

### Schema `addons`

#### `addon_items`
- **Purpose:** Additional food and drink catalogue.
- **Source-supported attributes / structural facts:** id (UUID PK); add-on name; price in whole RWF (`price_rwf`); active flag TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `addon_availability`
- **Purpose:** Daily availability and stock.
- **Source-supported attributes / structural facts:** id (UUID PK); addon_item_id (FK); availability date/stock quantity TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `addon_orders`
- **Purpose:** Add-on order header.
- **Source-supported attributes / structural facts:** id (UUID PK); customer/actor reference; order status; payment state/reference TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `addon_order_items`
- **Purpose:** Selected add-ons and quantities.
- **Source-supported attributes / structural facts:** id (UUID PK); addon_order_id (FK); addon_item_id (FK); quantity; unit/line amount in integer RWF if price snapshot is approved.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `pickup_codes`
- **Purpose:** Unique, unpredictable, single-use collection token.
- **Source-supported attributes / structural facts:** id (UUID PK); addon_order_id (FK); unique unpredictable token/code; status; expiry/use timestamps TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `addon_collection_records`
- **Purpose:** Collection confirmations; partial collection requires a decision.
- **Source-supported attributes / structural facts:** id (UUID PK); pickup_code_id (FK); collected items/quantities; actor; created_at; append-only collection evidence.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

### Schema `finance`

#### `subscription_plans`
- **Purpose:** Configurable subscription plan definitions.
- **Source-supported attributes / structural facts:** id (UUID PK); plan name; price_rwf (integer); duration and meal coverage unresolved (Q-001, Q-002).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `subscriptions`
- **Purpose:** Student subscription records; not a prepaid wallet.
- **Source-supported attributes / structural facts:** id (UUID PK); student/user reference; subscription_plan_id (FK); start/end dates; lifecycle status.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `payment_methods`
- **Purpose:** Payment method catalogue; supported list unresolved.
- **Source-supported attributes / structural facts:** id (UUID PK); method code/name; enabled/status; supported method list unresolved (Q-007).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `payment_instructions`
- **Purpose:** Staff-issued payment numbers/references; behaviour unresolved.
- **Source-supported attributes / structural facts:** id (UUID PK); payment_method_id (FK); staff-issued payment number/reference; behaviour unresolved (Q-008).
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `payments`
- **Purpose:** Payment submissions and payment obligations.
- **Source-supported attributes / structural facts:** id (UUID PK); payer/obligation reference; amount_rwf (integer); payment reference; submission status; payment verification is separate.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `payment_verifications`
- **Purpose:** Manual staff verification decisions.
- **Source-supported attributes / structural facts:** id (UUID PK); payment_id (FK); verifier staff user; verification decision; verified_at; append-only/history treatment TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `payment_extensions`
- **Purpose:** Extension requests and approvals.
- **Source-supported attributes / structural facts:** id (UUID PK); subscription/student reference; request status; manager approval; payment and staff verification references.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `account_ledger_entries`
- **Purpose:** Traceable append-only financial ledger; balances derived.
- **Source-supported attributes / structural facts:** id (UUID PK); payment/financial source reference; amount_rwf (integer); entry type; created_at; append-only; corrections by reversal.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

### Schema `system`

#### `audit_logs`
- **Purpose:** Append-only sensitive-action audit trail.
- **Source-supported attributes / structural facts:** id (UUID PK); actor_user_id (FK); action; entity_type; entity_id; old_values; new_values; ip_address; device_information; created_at; append-only.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `notifications`
- **Purpose:** User/system notifications.
- **Source-supported attributes / structural facts:** id (UUID PK); recipient user reference; notification content/type/status/timestamps TBD.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

#### `idempotency_records`
- **Purpose:** Idempotency key, request fingerprint and stored response records.
- **Source-supported attributes / structural facts:** id (UUID PK); actor; HTTP method; scope; key; request fingerprint; status; stored response; expiry.
- **Physical specification:** PostgreSQL type, nullability, default, exact PK/FK/unique/check definitions and full column list: **TBD pending schema review** unless stated above.
- **Status vocabulary:** Define once after lifecycle values are approved; do not infer enum values from labels in diagrams.
- **Source trace:** Phase 3 System Design, relevant domain section; database-agent brief §3–§7.

## Personal-data handling
Personal data includes names, phone numbers, guardian contacts and student numbers. The design requires minimum necessary information by role. Waiter and counter views must not expose unnecessary personal or financial information. Exact column visibility should be approved against Phase 3 §15.2 and implemented in application authorization (and database controls where appropriate).

## Naming normalization
| Source term | Documented physical name | Reason |
|---|---|---|
| `users` (logical ERD) | `identity.app_user` | Explicit ADR-003 instruction; avoid `user` |
| schema groupings | `identity`, `contracts`, `campus`, `ops`, `addons`, `finance`, `system` | Proposed schema grouping from agent brief; confirm with database engineer |
| reporting objects | `reporting` views only | Proposed grouping; no base tables specified |
