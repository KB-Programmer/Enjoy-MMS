# Open Question Log

No question is resolved. Dates use the project local date, 2026-12-09.

## Q-001
- Date: 2026-12-09
- Owner: Product owner
- Question: Will students use prepaid wallets, monthly subscriptions or hybrid billing?
- Options considered: Prepaid wallet; monthly subscription; hybrid billing.
- Backend recommendation: No recommendation: requires cafeteria policy decision.
- Status: Open — awaiting product owner decision

## Q-002
- Date: 2026-12-09
- Owner: Product owner
- Question: Can a host pay for guests using the host’s own account balance?
- Options considered: Host pays; guest pays separately; configurable per contract.
- Backend recommendation: Recommendation: allow host payment only for explicitly added guests and record the charge against the host account, subject to product approval.
- Status: Open — awaiting product owner decision

## Q-003
- Date: 2026-12-09
- Owner: Product owner
- Question: Which actions can staff perform without student confirmation?
- Options considered: Staff-assisted actions with prior consent; limited actions; per-action confirmation.
- Backend recommendation: Recommendation: permit only explicitly configured actions, record acting staff and student, and require student confirmation for consequential financial or contractual actions unless a documented exception is approved.
- Status: Open — awaiting product owner decision

## Q-004
- Date: 2026-12-09
- Owner: Product owner
- Question: Must waiter and counter devices be identified and logged?
- Options considered: Device ID on every staff action; device logging optional; device registration required.
- Backend recommendation: Recommendation: record a stable device identifier on all waiter and counter state-changing actions.
- Status: Open — awaiting product owner decision

## Q-005
- Date: 2026-12-09
- Owner: Product owner
- Question: Should a separate Cashier role exist?
- Options considered: Separate Cashier role; Admin/manager verifies payments; combined role with scoped permission.
- Backend recommendation: Recommendation: use a dedicated Cashier role with payment-verification permission, pending product approval.
- Status: Open — awaiting product owner decision

## Q-006
- Date: 2026-12-09
- Owner: Product owner (Database Engineer consulted)
- Question: When does a table invitation consume a seat: when sent or accepted?
- Options considered: Reserve seat on invitation; consume seat on acceptance; temporary hold with expiry.
- Backend recommendation: Recommendation: consume capacity on acceptance; optionally apply a short-lived hold only if product rules require it.
- Status: Open — awaiting product owner decision

## Q-007
- Date: 2026-12-09
- Owner: Product owner
- Question: What happens when a student cancels a confirmed meal order?
- Options considered: Cancellation window; manager approval; no cancellation after kitchen preparation; configurable refund/credit.
- Backend recommendation: Recommendation: define a cutoff before preparation; after preparation starts, require staff approval and use ledger reversal/adjustment rather than deleting financial history.
- Status: Open — awaiting product owner decision

## Q-008
- Date: 2026-12-09
- Owner: Product owner
- Question: What exactly does each meal contract arrangement include?
- Options considered: Meals per day; meal periods; fixed meal package; configurable contract terms.
- Backend recommendation: Recommendation: define contract entitlements explicitly by meal period and date range before implementing eligibility checks.
- Status: Open — awaiting product owner decision

## Q-009
- Date: 2026-12-09
- Owner: Product owner
- Question: Who approves meal contracts: Admin, manager or both?
- Options considered: Admin approval; manager approval; sequential dual approval.
- Backend recommendation: Recommendation: retain the documented review and manager-confirmation stages, with explicit permissions assigned to each stage.
- Status: Open — awaiting product owner decision

## Q-010
- Date: 2026-12-09
- Owner: Product owner (Database Engineer consulted)
- Question: How should guest charges appear in the account ledger?
- Options considered: Host account charge; guest receivable/account; cash payment recorded separately.
- Backend recommendation: Recommendation: if the host pays, post the guest meal charge to the host’s ledger with guest and reservation references; confirm schema ownership with database engineer.
- Status: Open — awaiting product owner decision

## Q-011
- Date: 2026-12-09
- Owner: Product owner (Database Engineer consulted)
- Question: Should partial Add-on collection allow multiple pickup confirmations?
- Options considered: One-time full collection; multiple partial collection events; partial collection with supervisor approval.
- Backend recommendation: Recommendation: support append-only collection events and derive collected quantity, while ensuring the pickup code itself is redeemed only once.
- Status: Open — awaiting product owner decision

## Q-012
- Date: 2026-12-09
- Owner: Product owner (Database Engineer consulted)
- Question: What are the exact payment methods supported in the first release?
- Options considered: Cash; bank transfer; MTN Mobile Money; Airtel Money; other approved methods.
- Backend recommendation: Recommendation: start with only methods approved by the cafeteria and represent the method as a controlled value agreed with the database engineer.
- Status: Open — awaiting product owner decision

