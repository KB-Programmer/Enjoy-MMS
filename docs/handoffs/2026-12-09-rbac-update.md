# Handoff — application RBAC documentation update

**Status:** Proposed; review required  
**Scope:** Documentation-only update to the ENJOY MMS database engineering package.

## Updated deliverables
- Added `db/docs/12-stakeholders-rbac.md` with all five stakeholder classes, source authorization matrix, proposed permission catalogue, role-to-permission baseline, data scope, assisted-service actor/subject rules, backend enforcement, conceptual API mapping, RBAC model, and authorization test cases.
- Extended `db/docs/06-privilege-model.md` to distinguish human application roles from PostgreSQL connection roles.
- Updated `README.md` and `PACKAGE-MANIFEST.json`.

## Source alignment
The authorization matrix in Phase 3 System Design, Section 15.2, is retained. “Configurable”, “Limited”, “Assisted”, and “Authorized” are not converted into unconditional grants. Financial verification and other sensitive operations require explicit permissions.

## Approval items
Confirm counter-manager financial report scope, payment-verification assignment, administrator delegated operations, staff/student role overlap, and guest authentication before production grants are approved.

No executable SQL migrations or production grants were added.
