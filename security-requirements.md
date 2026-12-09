# Security Requirements
## Enjoy MMS — Backend

**Status:** Initial security baseline  
**Applies to:** NestJS backend, database, integrations, deployment, and operational processes

## 1. Security objectives
Protect student and staff accounts, personal information, order records, payment records, and administrative functions against unauthorized access, tampering, disclosure, and disruption.

## 2. Identity and authentication
- **SEC-AUTH-01:** Protected endpoints must require a valid authenticated identity.
- **SEC-AUTH-02:** Passwords must never be stored in plaintext or reversibly encrypted; use a modern, configured password-hashing algorithm with per-password salts.
- **SEC-AUTH-03:** Authentication errors must not disclose whether a username or email is registered.
- **SEC-AUTH-04:** Apply rate limits and abuse controls to login, password reset, and other credential-sensitive routes.
- **SEC-AUTH-05:** Token/session expiration, refresh, revocation, and logout behavior must be explicitly defined.
- **SEC-AUTH-06:** Secrets and signing keys must be stored outside source control and rotated when exposure is suspected.

## 3. Authorization and access control
- **SEC-ACL-01:** Enforce least privilege using server-side role/permission checks.
- **SEC-ACL-02:** Do not trust role names, user IDs, ownership claims, or permissions supplied by the client.
- **SEC-ACL-03:** Students may access only their own private orders and payment information unless an approved policy grants otherwise.
- **SEC-ACL-04:** Kitchen, waiter, and counter users may access only the operational actions assigned to their roles.
- **SEC-ACL-05:** Administrative operations must require explicit administrative permission.
- **SEC-ACL-06:** Test both role-level access and resource-level ownership checks.

## 4. Input validation and API protection
- **SEC-API-01:** Validate and transform request DTOs on the server.
- **SEC-API-02:** Reject unexpected fields where practical.
- **SEC-API-03:** Enforce limits on request size, pagination size, string lengths, and quantities.
- **SEC-API-04:** Use parameterized database access; do not build SQL from untrusted strings.
- **SEC-API-05:** Configure CORS for known frontend origins rather than allowing arbitrary origins in production.
- **SEC-API-06:** Apply rate limits to sensitive and resource-intensive endpoints.
- **SEC-API-07:** Avoid returning stack traces, internal paths, secrets, or database details to clients.

## 5. Order and price integrity
- **SEC-ORD-01:** Calculate prices and totals on the server from trusted menu records.
- **SEC-ORD-02:** Verify that menu items are active and available when an order is created.
- **SEC-ORD-03:** Validate every order state transition against an explicit state machine.
- **SEC-ORD-04:** Use database transactions for order creation and other multi-record changes.
- **SEC-ORD-05:** Prevent unauthorized users from modifying another user's order.
- **SEC-ORD-06:** Record significant order changes with actor and timestamp.

## 6. Payment security
- **SEC-PAY-01:** Never mark a payment successful solely because a frontend request claims success.
- **SEC-PAY-02:** Verify payment provider callbacks using the provider's documented signature/authentication mechanism.
- **SEC-PAY-03:** Make callback processing idempotent and protect against replay or duplicate events.
- **SEC-PAY-04:** Store only payment information required for business and reconciliation purposes.
- **SEC-PAY-05:** Never store card security codes or unnecessary sensitive payment credentials.
- **SEC-PAY-06:** Restrict payment status changes to verified provider events or explicitly authorized manual workflows.
- **SEC-PAY-07:** Keep provider secrets out of logs and client bundles.

The provider and payment methods are not yet selected; provider-specific controls must be added after selection.

## 7. Data protection and privacy
- **SEC-DATA-01:** Collect only personal data required for cafeteria operations.
- **SEC-DATA-02:** Restrict access to personal and financial records by role and business need.
- **SEC-DATA-03:** Use TLS for data in transit in deployed environments.
- **SEC-DATA-04:** Protect database backups and stored exports with access controls and encryption appropriate to the environment.
- **SEC-DATA-05:** Define retention and deletion rules for accounts, orders, audit records, and payment references.
- **SEC-DATA-06:** Do not place passwords, tokens, full payment credentials, or unnecessary personal data in logs.

## 8. Audit and monitoring
- **SEC-AUDIT-01:** Record privileged account, role, menu price, order status, and payment-related changes.
- **SEC-AUDIT-02:** Audit events should include actor, action, target, timestamp, and relevant outcome.
- **SEC-AUDIT-03:** Protect audit records against unauthorized alteration or deletion.
- **SEC-AUDIT-04:** Log authentication failures and suspicious access patterns without logging credentials.
- **SEC-AUDIT-05:** Alert operators to repeated authentication failures and unusual privileged activity where monitoring is available.

## 9. Configuration and infrastructure
- **SEC-INFRA-01:** Keep development, staging, and production credentials separate.
- **SEC-INFRA-02:** Do not commit `.env` files, private keys, access tokens, or provider secrets.
- **SEC-INFRA-03:** Run the application with only the operating-system and database privileges it needs.
- **SEC-INFRA-04:** Keep runtime dependencies and the Node.js base image on supported, patched versions.
- **SEC-INFRA-05:** Restrict database network access to trusted application and administrative paths.
- **SEC-INFRA-06:** Back up production data and periodically test restoration.
- **SEC-INFRA-07:** Disable debug features and verbose error output in production.

## 10. Security testing requirements
Before release, test:
1. Unauthenticated access to protected endpoints.
2. Each role attempting actions outside its permissions.
3. Students attempting to access another student's order/payment.
4. Invalid and unexpected request fields.
5. Price tampering and unavailable menu item submission.
6. Invalid and duplicate order status transitions.
7. Forged, invalid, and replayed payment callbacks (if applicable).
8. Rate limiting and error handling on authentication routes.
9. Secret leakage in logs, responses, repository files, and build artifacts.

## 11. Incident response
The project team should define an incident contact, credential-rotation procedure, backup recovery procedure, and process for assessing and communicating any exposure of personal or payment-related data.

## 12. Items requiring confirmation
- Applicable institutional and jurisdictional privacy requirements.
- Authentication/session mechanism and password recovery process.
- Role-permission matrix.
- Payment provider and its security requirements.
- Data retention periods.
- Production hosting and network controls.
- Required security review and release approval process.
