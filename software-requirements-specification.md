# Software Requirements Specification (SRS)
## Enjoy MMS — University Smart Cafeteria Management System

**Document status:** Initial draft  
**Backend framework:** NestJS  
**Audience:** Project owner, backend team, frontend team, testers, and stakeholders

## 1. Purpose
This document defines the proposed software requirements for the Enjoy MMS smart cafeteria system, with emphasis on the backend services and their integration with client applications.

## 2. Scope
The system is intended to support cafeteria operations involving students and cafeteria personnel. The backend provides secure APIs for accounts, menu information, orders, kitchen processing, serving, payments, and administrative oversight.

The backend is not responsible for the visual design or implementation of the frontend clients.

## 3. Stakeholders and user classes
| User class | Expected responsibilities |
|---|---|
| Student | View available menu items, place and track orders, and view relevant payment/order information |
| Administrator | Manage users, menu configuration, operational settings, and reports |
| Kitchen staff | View eligible orders and update preparation progress |
| Waiter | View orders requiring service and update serving/collection progress |
| Counter manager | Handle counter-side payment or order handoff tasks as authorized |

These responsibilities are proposed and must be confirmed with the cafeteria's actual workflow.

## 4. Assumptions and constraints
- NestJS is the selected backend framework.
- The backend will expose an API consumed by separately developed frontend components.
- REST with a versioned prefix is the proposed integration style.
- A relational database such as PostgreSQL is recommended but not yet confirmed.
- The exact payment provider, payment methods, and order-placement model are undecided.
- Role names and permissions are provisional.

## 5. Functional requirements

### 5.1 Authentication and accounts
- **FR-AUTH-01:** The system shall allow an authorized user to authenticate.
- **FR-AUTH-02:** The system shall reject invalid credentials without revealing whether a particular account exists.
- **FR-AUTH-03:** The system shall provide a way to retrieve the authenticated user's profile.
- **FR-AUTH-04:** The system shall allow authorized administrators to manage user accounts and roles.
- **FR-AUTH-05:** Protected operations shall verify the authenticated identity and required permissions.

### 5.2 Menu management
- **FR-MENU-01:** Users shall be able to retrieve menu categories and available items.
- **FR-MENU-02:** Authorized staff shall be able to create, update, activate, deactivate, and categorize menu items.
- **FR-MENU-03:** Menu items shall expose the current price and availability status.
- **FR-MENU-04:** The backend shall validate prices and item availability when an order is submitted.

### 5.3 Orders
- **FR-ORDER-01:** An authenticated student shall be able to submit an order containing one or more valid menu items.
- **FR-ORDER-02:** The backend shall calculate order totals using trusted menu prices.
- **FR-ORDER-03:** A student shall be able to view their own orders.
- **FR-ORDER-04:** Authorized staff shall be able to retrieve orders needed for their assigned workflow.
- **FR-ORDER-05:** The system shall validate every order status transition.
- **FR-ORDER-06:** The system shall record timestamps and the actor for significant order changes.
- **FR-ORDER-07:** Cancellation, editing, and refund rules shall be applied according to approved business policy.

### 5.4 Kitchen workflow
- **FR-KITCHEN-01:** Authorized kitchen staff shall be able to view orders eligible for preparation.
- **FR-KITCHEN-02:** Kitchen staff shall be able to update preparation status within the approved order lifecycle.
- **FR-KITCHEN-03:** Kitchen actions shall be recorded with actor and timestamp.

### 5.5 Serving workflow
- **FR-SERVE-01:** Authorized waiters shall be able to view orders ready for service or collection.
- **FR-SERVE-02:** Authorized waiters shall be able to update service/collection status.
- **FR-SERVE-03:** The system shall prevent invalid or duplicate completion transitions.

### 5.6 Payments
- **FR-PAY-01:** The system shall record payment attempts or payment records associated with an order.
- **FR-PAY-02:** Payment status shall only be changed by an authorized, verified workflow.
- **FR-PAY-03:** The system shall retain a transaction reference where applicable.
- **FR-PAY-04:** The system shall not treat a client-supplied success flag as proof of payment.
- **FR-PAY-05:** Supported payment methods, provider callbacks, refunds, and reconciliation rules require stakeholder approval.

### 5.7 Administration and reporting
- **FR-ADMIN-01:** Authorized administrators shall be able to manage menu and user data.
- **FR-ADMIN-02:** Authorized administrators shall be able to retrieve operational summaries.
- **FR-ADMIN-03:** Sensitive administrative actions shall be auditable.
- **FR-ADMIN-04:** Reports shall enforce access permissions and avoid exposing unnecessary personal data.

### 5.8 System health
- **FR-SYS-01:** The backend shall expose a health endpoint suitable for deployment monitoring.
- **FR-SYS-02:** The backend shall log errors and important operational events without logging secrets or sensitive payment data.

## 6. Non-functional requirements
- **NFR-SEC-01:** All protected endpoints shall enforce authentication and authorization.
- **NFR-SEC-02:** Input shall be validated on the server.
- **NFR-SEC-03:** Passwords shall be stored using an approved password-hashing algorithm.
- **NFR-REL-01:** Order and payment state changes shall be transactionally consistent.
- **NFR-PERF-01:** Common read operations should be paginated and indexed appropriately.
- **NFR-MAINT-01:** Code shall be organized into cohesive NestJS modules.
- **NFR-TEST-01:** Critical business rules shall have automated unit and integration tests.
- **NFR-OBS-01:** Logs shall support troubleshooting and correlate requests without exposing secrets.
- **NFR-API-01:** API changes shall be documented and versioned.

Numeric availability, latency, capacity, and recovery targets are not specified yet and must be agreed with stakeholders.

## 7. Conceptual data entities
The following are candidate entities, not a finalized database schema:
- User and Role
- MenuCategory and MenuItem
- Order and OrderItem
- Payment / PaymentAttempt
- OrderStatusHistory or AuditEvent
- Serving / Collection record (if required by the final workflow)

The team must confirm relationships, fields, retention, and whether separate campus/cafeteria entities are required.

## 8. Acceptance criteria
The initial backend can be considered ready for integrated testing when:
1. Authentication and role-based access checks work for each approved role.
2. Students can retrieve menu data and submit valid orders.
3. The backend calculates totals and rejects unavailable or invalid items.
4. Kitchen and serving staff can perform only permitted state transitions.
5. Payment records cannot be marked successful using an untrusted client request.
6. Administrative operations are protected and auditable.
7. API documentation is available to frontend developers.
8. Critical workflows have automated tests.

## 9. Open decisions
1. Is the system for one university/cafeteria or multiple institutions?
2. Can students pre-order, or do they order only while physically present?
3. Which payment methods are required?
4. Which payment provider(s), if any, will be integrated?
5. What exact permissions belong to each role?
6. What is the approved order status lifecycle?
7. Who can cancel an order, and until what stage?
8. Are refunds and partial payments in scope?
9. Which database and ORM will be used?
10. What are the expected user volume and performance targets?

## 10. Change control
Requirements should be reviewed with stakeholders. Changes to roles, workflows, payment behavior, or API payloads must be communicated to all frontend and backend contributors.
