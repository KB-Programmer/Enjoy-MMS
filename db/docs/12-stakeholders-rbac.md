# 12 — Stakeholders, user classes, and application RBAC

## 12.1 Purpose and authority

This document specifies application-level role-based access control (RBAC) for the five stakeholder classes named in the Phase 3 System Design security section. The design uses backend-enforced RBAC. The permissions below preserve the source authorization matrix; additional implementation guidance is labelled as a recommendation and must be reviewed before production grants are approved.

**Important distinction:** `app_migrator`, `app_runtime`, and `app_reporting` are PostgreSQL connection roles documented in `06-privilege-model.md`. They are not human user classes. Human users authenticate to the application and receive one or more application roles. The backend evaluates application permissions for every protected operation.

## 12.2 Stakeholders and user classes

| User class / application role | Expected responsibilities |
|---|---|
| `student` — Student | View available menu items, place and track orders, and view relevant payment/order information belonging to the student. |
| `administrator` — Administrator | Manage users, menu configuration, operational settings, and reports. Manage contracts. May perform only explicitly authorized operational actions. |
| `kitchen_staff` — Kitchen staff | View eligible orders and update meal preparation progress. |
| `waiter` — Waiter | View orders requiring service and update serving/delivery progress, including item-level serving confirmation. |
| `counter_manager` — Counter manager | Handle authorized counter-side payment or order handoff tasks, including add-on collection and pickup-code processing. Payment verification is configurable and must be explicitly granted. |

## 12.3 Source authorization matrix

The following matrix reproduces the permissions stated in Phase 3, Section 15.2. “Assisted” means the administrator may perform the reservation workflow only in an authorized assisted-service context; it is not a general permission to impersonate a student.

| Permission | Student | Waiter | Kitchen staff | Counter manager | Administrator |
|---|---:|---:|---:|---:|---:|
| View own profile | Yes | Yes | Yes | Yes | Yes |
| Manage contracts | No | No | No | No | Yes |
| Reserve tables | Yes | No | No | No | Assisted |
| Confirm main meals | No | Yes | No | No | Authorized |
| Prepare meals | No | No | Yes | No | Authorized |
| Collect add-ons | No | No | No | Yes | Authorized |
| Verify payments | No | No | No | Configurable | Configurable |
| View financial reports | Own | No | No | Limited | Yes |

The source further states that the administrator may configure authorized operational permissions, but sensitive financial actions require explicit permission.

## 12.4 Permission catalogue

Use stable permission keys in the `permissions` table. The following keys are a proposed implementation vocabulary corresponding to source-supported capabilities; final keys and endpoint mapping should be reviewed by the backend/security owner.

| Permission key | Meaning | Intended role assignment |
|---|---|---|
| `profile.read_own` | Read the authenticated user's own profile | All five roles |
| `menu.read_available` | Read currently available menu items | Student; staff only where needed for their workflow |
| `order.create_own` | Place an order for the authenticated student / eligible reservation member | Student |
| `order.read_own` | Read own order and order status | Student |
| `payment.read_own` | Read payment/order financial information belonging to the student | Student |
| `reservation.create_own` | Create a reservation for self / eligible group as host | Student |
| `reservation.create_assisted` | Create a reservation through an authorized assisted-service workflow | Administrator, only when acting for a recorded student |
| `contract.manage` | Create/update/manage meal contracts | Administrator |
| `user.manage` | Manage user accounts and staff/student profiles | Administrator |
| `menu.manage` | Configure menu items, daily menus, and availability | Administrator |
| `settings.manage` | Manage authorized operational settings | Administrator |
| `reports.read_admin` | Read approved administrative reports | Administrator |
| `reports.read_financial` | Read approved financial reports | Administrator with explicit grant |
| `reports.read_own_financial` | Read own financial/payment information | Student |
| `kitchen.orders.read_eligible` | Read orders eligible for kitchen preparation | Kitchen staff |
| `kitchen.preparation.update` | Update preparation progress for eligible kitchen work | Kitchen staff |
| `serving.orders.read_pending` | Read orders requiring service | Waiter |
| `serving.meals.confirm` | Confirm main-meal serving/delivery | Waiter; Administrator only with explicit operational grant |
| `addons.collection.process` | Process add-on pickup and mark collection | Counter manager; Administrator only with explicit operational grant |
| `payments.verify` | Verify a submitted payment | Counter manager or Administrator only when explicitly granted |
| `operations.perform_authorized` | Perform a specifically approved operational action | Administrator only when the individual permission is granted |

Do not grant a broad wildcard permission such as `*` to the administrator role. Administrative authority is composed from named permissions. Sensitive financial operations are separate permissions and must never be inferred from `administrator` alone.

## 12.5 Role-to-permission assignment baseline

| Role | Baseline grants | Explicitly not granted by default |
|---|---|---|
| Student | `profile.read_own`, `menu.read_available`, `order.create_own`, `order.read_own`, `payment.read_own`, `reservation.create_own`, `reports.read_own_financial` | User/staff administration, menu management, kitchen updates, waiter confirmation, add-on collection, payment verification, other students' private records |
| Administrator | `profile.read_own`, `user.manage`, `contract.manage`, `menu.manage`, `settings.manage`, `reports.read_admin` | Payment verification, ledger correction/posting, serving confirmation, meal preparation, add-on collection, or other sensitive operations unless individually granted |
| Kitchen staff | `profile.read_own`, `kitchen.orders.read_eligible`, `kitchen.preparation.update` | Payment data, financial reports, contract management, reservation administration, serving confirmation, add-on collection |
| Waiter | `profile.read_own`, `serving.orders.read_pending`, `serving.meals.confirm` | Kitchen preparation updates, payment verification, financial reports, contract/menu/user administration, add-on collection |
| Counter manager | `profile.read_own`, `addons.collection.process` | Main-meal serving confirmation, kitchen preparation updates, contract/menu/user administration, unrestricted financial reports; `payments.verify` only when explicitly configured |

The student role may see only the student's own financial and order information. The counter manager's “limited” financial reporting scope is not fully defined in the source; do not grant a broad report until the product owner defines which fields and records are visible. Record this as an open question if no approved reporting specification exists.

## 12.6 Data scope and acting-for controls

RBAC answers what an actor may do. Every request must also enforce record-level scope:

- **Student:** queries and mutations must be scoped to the authenticated student's identity and eligible reservation membership. A client-supplied student ID is not proof of ownership.
- **Staff:** staff may access only records needed for their assigned workflow (eligible kitchen orders, pending serving orders, or counter pickup records). Do not expose unrelated personal or payment data.
- **Administrator:** administrative access is limited to granted capabilities and legitimate operational purpose. Access to sensitive financial data/actions requires a separate explicit permission.
- **Assisted service:** when staff performs an operation for a student, persist both the acting staff user and the student whose operation is being performed. Never replace the actor identity with the student identity.
- **Guests:** the source distinguishes guests as diners/payors in workflows, but does not define a separate authenticated guest application role in the five-role stakeholder matrix. Guest identity must not be silently treated as a sixth staff role. Guest-specific authentication/access requirements remain to be confirmed.

## 12.7 Enforcement requirements

1. Authenticate every request before authorization.
2. Enforce permissions in the NestJS backend/service layer for every protected API operation. Hiding a button in the UI is not authorization.
3. Deny by default. Missing role, permission, or record scope means deny.
4. Resolve effective permissions from `roles`, `permissions`, `user_roles`, and `role_permissions`; cache only with a defined invalidation strategy.
5. Check both the permission and record scope on every read and write. For example, `order.read_own` must include an owner predicate in the query.
6. Validate workflow state transitions server-side. A role permission does not allow skipping a required state or approval.
7. Require explicit permission for payment verification and other sensitive financial operations. Record who verified the payment and retain the source-required financial traceability.
8. For assisted operations, store the staff actor and the student subject/beneficiary separately and include both in audit records.
9. Write audit events for sensitive role/permission changes, assisted actions, payment verification, serving confirmation, kitchen status updates, and add-on collection.
10. Do not give human users direct database credentials. The application connects through `app_runtime`; database grants remain a separate defense-in-depth layer.

## 12.8 API authorization mapping — implementation checklist

The route names below are conceptual capability groups, not claims that these exact routes already exist.

| API/service capability | Required permission | Additional scope/state check |
|---|---|---|
| Read own profile | `profile.read_own` | `app_user.id = authenticated_user_id` |
| Browse available menu | `menu.read_available` | Only published/available menu entries |
| Create/read student order | `order.create_own` / `order.read_own` | Order belongs to authenticated student or eligible reservation member |
| Read own payment | `payment.read_own` | Payment/subscription obligation belongs to authenticated student |
| Create reservation | `reservation.create_own` | Student is eligible; capacity and reservation rules pass |
| Assisted reservation | `reservation.create_assisted` | Staff actor recorded; student subject recorded; authorized workflow |
| Manage contract | `contract.manage` | Valid contract lifecycle transition |
| Manage users | `user.manage` | Prevent privilege escalation; audit changes |
| Configure menu | `menu.manage` | Valid menu lifecycle and availability rules |
| Update kitchen progress | `kitchen.preparation.update` | Order/batch is eligible for kitchen action |
| Confirm main meal | `serving.meals.confirm` | Serving item belongs to assigned/pending serving work; idempotent confirmation |
| Collect add-on | `addons.collection.process` | Valid, unused pickup code; atomic single-use collection |
| Verify payment | `payments.verify` | Explicit grant; payment is in a verifiable state; atomic verification and ledger handling |
| Read reports | `reports.read_admin`, `reports.read_financial`, `reports.read_own_financial` | Approved view and row/field scope for the role |

## 12.9 RBAC database model and integrity

The proposed logical relationship is:

```mermaid
erDiagram
    APP_USER ||--o{ USER_ROLES : assigned
    ROLES ||--o{ USER_ROLES : contains
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included
```

Required integrity/security expectations:

- A user-role assignment must reference an existing user and role.
- A role-permission assignment must reference an existing role and permission.
- Prevent duplicate `(user_id, role_id)` and `(role_id, permission_id)` pairs.
- Only an authorized administrator/security operator may change role assignments or permission grants.
- A user must not be able to grant permissions to themselves or elevate their own role.
- Revoking a role/permission must take effect according to the application's documented cache invalidation/session policy.
- Seed the five application roles and approved permission catalogue as reference data. Do not seed an all-powerful default role.
- The source does not specify multi-role assignment policy, staff role overlap, or whether a user can simultaneously be a student and staff member; confirm before enforcing a one-role-per-user constraint.

## 12.10 Authorization tests

At minimum, include positive and negative tests for each role:

| Test | Expected result |
|---|---|
| Student reads own profile/order/payment | Allow only records belonging to that student |
| Student requests another student's order/payment | Deny |
| Student calls kitchen, serving, add-on collection, or payment verification operation | Deny |
| Administrator manages user/menu/contract/settings | Allow when the corresponding permission is granted |
| Administrator verifies payment without `payments.verify` | Deny |
| Administrator confirms a meal or collects an add-on without the explicit operational permission | Deny |
| Kitchen staff reads eligible kitchen work and updates preparation | Allow |
| Kitchen staff reads financial reports or confirms serving | Deny |
| Waiter reads pending serving work and confirms an eligible serving item | Allow |
| Waiter updates kitchen preparation or verifies payment | Deny |
| Counter manager processes a valid unused pickup code | Allow and consume code atomically |
| Counter manager reuses a consumed pickup code | Deny |
| Counter manager verifies payment without explicit configuration | Deny |
| Staff performs assisted student action without recording both actor and student subject | Reject and audit failure where appropriate |
| Any role accesses an out-of-scope record by changing an ID in the request | Deny |

## 12.11 Open decisions

The source does not fully define:
- Which exact financial fields and reports the counter manager may see (“Limited” in Section 15.2).
- The precise set of operational permissions an administrator may configure and whether any are delegated.
- Whether payment verification is assigned to counter manager, administrator, or both in a given deployment (“Configurable” in Section 15.2).
- Whether staff roles may overlap on one account or whether a user may hold both student and staff roles.
- Whether guests receive authenticated accounts or use staff-assisted workflows only.

These are approval items, not defaults. Resolve them with the product owner/security owner before production role grants are finalized.
