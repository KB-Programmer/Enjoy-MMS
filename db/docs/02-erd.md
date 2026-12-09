# 02 — Logical ERD

> Mermaid logical diagrams. These are not physical DDL. Attributes are limited to identifiers and relationship keys needed to communicate the logical model; final columns and FK delete actions require confirmation.

## Overall ERD
```mermaid
erDiagram
  APP_USER ||--o| STUDENT_PROFILES : has
  APP_USER ||--o| STAFF_PROFILES : has
  APP_USER ||--o{ USER_CODES : assigned
  APP_USER ||--o{ USER_ROLES : receives
  ROLES ||--o{ USER_ROLES : assigned
  ROLES ||--o{ ROLE_PERMISSIONS : grants
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : included
  APP_USER ||--o{ MEAL_CONTRACTS : owns
  MEAL_CONTRACTS ||--o{ CONTRACT_STATUS_HISTORY : tracks
  MEAL_CONTRACTS ||--o{ CONTRACT_SIGNATURES : signs
  MEAL_CONTRACTS ||--o{ CONTRACT_MEAL_PLANS : governs
  DINING_TABLES ||--o{ TABLE_RESERVATIONS : booked_for
  MEAL_PERIODS ||--o{ TABLE_RESERVATIONS : scheduled
  TIME_SLOTS ||--o{ TABLE_RESERVATIONS : scheduled
  TABLE_RESERVATIONS ||--o{ RESERVATION_MEMBERS : contains
  TABLE_RESERVATIONS ||--o{ RESERVATION_INVITATIONS : invites
  APP_USER o|--o{ RESERVATION_MEMBERS : registered_member
  GUEST o|--o{ RESERVATION_MEMBERS : guest_member
  GUEST ||--o{ GUEST_PAYMENT_RECORDS : pays
  APP_USER ||--o{ MEAL_ORDERS : student_orders
  GUEST ||--o{ MEAL_ORDERS : guest_orders
  DAILY_MENUS ||--o{ DAILY_MENU_ITEMS : offers
  MENU_ITEMS ||--o{ DAILY_MENU_ITEMS : listed
  MEAL_ORDERS ||--o{ MEAL_ORDER_ITEMS : contains
  MENU_ITEMS ||--o{ MEAL_ORDER_ITEMS : selected
  KITCHEN_BATCHES ||--o{ KITCHEN_BATCH_ITEMS : contains
  KITCHEN_BATCHES ||--o{ KITCHEN_STATUS_HISTORY : tracks
  TABLE_RESERVATIONS ||--o{ TABLE_SERVING_ORDERS : served_for
  TABLE_SERVING_ORDERS ||--o{ SERVING_ITEMS : contains
  SERVING_ITEMS ||--o{ SERVING_CONFIRMATIONS : confirmed
  SERVING_ITEMS ||--o{ SERVING_ISSUES : has_issue
  ADDON_ORDERS ||--o{ ADDON_ORDER_ITEMS : contains
  ADDON_ORDERS ||--o| PICKUP_CODES : generates
  PICKUP_CODES ||--o{ ADDON_COLLECTION_RECORDS : redeemed
  APP_USER ||--o{ SUBSCRIPTIONS : holds
  SUBSCRIPTION_PLANS ||--o{ SUBSCRIPTIONS : defines
  SUBSCRIPTIONS ||--o{ PAYMENTS : obligation
  PAYMENTS ||--o{ PAYMENT_VERIFICATIONS : verified_by
  PAYMENT_EXTENSIONS ||--o{ PAYMENTS : paid_by
  PAYMENTS ||--o{ ACCOUNT_LEDGER_ENTRIES : posts
  APP_USER ||--o{ AUDIT_LOGS : acts
  APP_USER ||--o{ NOTIFICATIONS : receives
```

## Per-schema diagrams

### identity
```mermaid
erDiagram
 APP_USER ||--o| STUDENT_PROFILES : has
 APP_USER ||--o| STAFF_PROFILES : has
 APP_USER ||--o{ USER_CODES : assigned
 APP_USER ||--o{ USER_ROLES : receives
 ROLES ||--o{ USER_ROLES : assigned
 ROLES ||--o{ ROLE_PERMISSIONS : grants
 PERMISSIONS ||--o{ ROLE_PERMISSIONS : included
```

### contracts
```mermaid
erDiagram
 APP_USER ||--o{ MEAL_CONTRACTS : owns
 MEAL_CONTRACTS ||--o{ CONTRACT_STATUS_HISTORY : tracks
 MEAL_CONTRACTS ||--o{ CONTRACT_SIGNATURES : signs
 MEAL_CONTRACTS ||--o{ CONTRACT_MEAL_PLANS : governs
```

### campus
```mermaid
erDiagram
 DINING_TABLES ||--o{ TABLE_RESERVATIONS : booked_for
 MEAL_PERIODS ||--o{ TABLE_RESERVATIONS : scheduled
 TIME_SLOTS ||--o{ TABLE_RESERVATIONS : scheduled
 TABLE_RESERVATIONS ||--o{ RESERVATION_MEMBERS : contains
 TABLE_RESERVATIONS ||--o{ RESERVATION_INVITATIONS : invites
 APP_USER o|--o{ RESERVATION_MEMBERS : registered_member
 GUEST o|--o{ RESERVATION_MEMBERS : guest_member
 GUEST ||--o{ GUEST_PAYMENT_RECORDS : pays
 DINING_TABLES ||--o{ TABLE_SLOT_CAPACITY : capacity_control
```

### ops
```mermaid
erDiagram
 DAILY_MENUS ||--o{ DAILY_MENU_ITEMS : offers
 MENU_ITEMS ||--o{ DAILY_MENU_ITEMS : listed
 MEAL_ORDERS ||--o{ MEAL_ORDER_ITEMS : contains
 MENU_ITEMS ||--o{ MEAL_ORDER_ITEMS : selected
 KITCHEN_BATCHES ||--o{ KITCHEN_BATCH_ITEMS : contains
 KITCHEN_BATCHES ||--o{ KITCHEN_STATUS_HISTORY : tracks
 TABLE_SERVING_ORDERS ||--o{ SERVING_ITEMS : contains
 SERVING_ITEMS ||--o{ SERVING_CONFIRMATIONS : confirmed
 SERVING_ITEMS ||--o{ SERVING_ISSUES : has_issue
```

### addons
```mermaid
erDiagram
 ADDON_ORDERS ||--o{ ADDON_ORDER_ITEMS : contains
 ADDON_ORDERS ||--o| PICKUP_CODES : generates
 PICKUP_CODES ||--o{ ADDON_COLLECTION_RECORDS : redeemed
 ADDON_ITEMS ||--o{ ADDON_AVAILABILITY : available
 ADDON_ITEMS ||--o{ ADDON_ORDER_ITEMS : selected
```

### finance
```mermaid
erDiagram
 SUBSCRIPTION_PLANS ||--o{ SUBSCRIPTIONS : defines
 APP_USER ||--o{ SUBSCRIPTIONS : holds
 SUBSCRIPTIONS ||--o{ PAYMENTS : obligation
 PAYMENT_EXTENSIONS ||--o{ PAYMENTS : paid_by
 PAYMENTS ||--o{ PAYMENT_VERIFICATIONS : verified_by
 PAYMENTS ||--o{ ACCOUNT_LEDGER_ENTRIES : posts
 PAYMENT_METHODS ||--o{ PAYMENT_INSTRUCTIONS : configures
```

### system
```mermaid
erDiagram
 APP_USER ||--o{ AUDIT_LOGS : acts
 APP_USER ||--o{ NOTIFICATIONS : receives
 APP_USER ||--o{ IDEMPOTENCY_RECORDS : acts
```

## Cardinality and optionality caveats
- A reservation member must reference exactly one of a registered user or a guest; this XOR rule is enforced in the constraint catalogue.
- A meal order must belong to exactly one student or guest and to one reservation member; exact FK shape requires physical design review.
- The agent brief names `table_slot_capacity` as a concurrency control row. Seat availability is derived from confirmed membership; the capacity row is not the authoritative seat count.
- Some relationships above are a logical interpretation of table purposes. Confirm exact FK paths, cardinalities and `ON DELETE` behaviour before migration approval.
