# 08 — Lifecycle and state diagrams

> The source contains lifecycle labels but not a complete authoritative status dictionary or every transition actor/write. Diagrams below separate confirmed sequence from values that need confirmation. Exact status literals must be agreed and defined once in the data dictionary.

## Contract lifecycle
```mermaid
stateDiagram-v2
 [*] --> Draft
 Draft --> Pending: Student/Admin submits / insert contract
 Pending --> UnderReview: Admin reviews / append status history
 UnderReview --> Approved: Admin approves / append status history
 UnderReview --> Rejected: Admin rejects / append status history
 Approved --> Active: Manager confirms signature + payment verified / activate by rule
 Active --> Expired: system expiry process / append status history
 Active --> Suspended: authorized admin / append status history
 Active --> Renewed: new contract workflow / link renewal
```
Contract signature method and coverage are unresolved.

## Subscription lifecycle
```mermaid
stateDiagram-v2
 [*] --> Pending
 Pending --> Active: staff verifies required payment / activate subscription
 Active --> Expired: end date reached / transition status
 Active --> Suspended: authorized action / transition status
```
Duration and exact allowed transitions require confirmation.

## Payment submission and verification
```mermaid
stateDiagram-v2
 [*] --> Submitted: student/guest submits reference / insert payment
 Submitted --> UnderReview: staff queue / status update
 UnderReview --> Verified: authorized verifier confirms / insert verification + ledger posting
 UnderReview --> Rejected: verifier rejects / record decision
 Verified --> Verified: immutable terminal verification state
```
A verified payment must not return to pending.

## Extension workflow
```mermaid
stateDiagram-v2
 [*] --> Requested: student requests / insert extension request
 Requested --> Approved: manager approves / record approver
 Requested --> Rejected: manager rejects / record decision
 Approved --> AwaitingPayment: system creates obligation / link payment
 AwaitingPayment --> PaidAndVerified: staff verifies payment / insert verification + ledger
 PaidAndVerified --> Active: system activates extension / update subscription dates or entitlement
```

## Kitchen batch
```mermaid
stateDiagram-v2
 [*] --> Preparing: kitchen starts / create batch state
 Preparing --> PartiallyPrepared: prepared quantity > 0 and < required / write batch item quantities
 Preparing --> Ready: prepared equals required / update batch state
 PartiallyPrepared --> Ready: remaining quantity completed / update batch state
```
Ready-state invariant must be enforced.

## Serving status
```mermaid
stateDiagram-v2
 [*] --> Pending
 Pending --> PartiallyDelivered: waiter confirms some quantity / INSERT serving_confirmation
 PartiallyDelivered --> Delivered: waiter confirms remaining quantity / INSERT serving_confirmation
 Pending --> IssueReported: waiter records issue / INSERT serving_issue
 PartiallyDelivered --> IssueReported: waiter records issue / INSERT serving_issue
```
Confirmations are append-only; corrections are separate issue/correction events.

## Add-on order and pickup code
```mermaid
stateDiagram-v2
 [*] --> Ordered: student submits / insert addon_order
 Ordered --> PaymentPending: payment obligation created / insert payment
 PaymentPending --> ReadyForPickup: payment verified / update order + generate pickup code
 ReadyForPickup --> Collected: counter manager confirms / conditional consume code + insert collection
 ReadyForPickup --> Expired: expiry policy / transition code status
```
Partial collection is unresolved and must not be enabled by assumption.

## Invitation and reservation member
```mermaid
stateDiagram-v2
 [*] --> Invited: host invites / insert invitation
 Invited --> Accepted: invited user accepts / update invitation + insert member
 Invited --> Declined: invited user declines / update invitation
 Invited --> Expired: expiry policy / update invitation
```
Guests are added by the host under the guest workflow; registered invitees must explicitly accept.
