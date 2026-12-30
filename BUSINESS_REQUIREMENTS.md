# Business Requirements

## Business goals
1. Maintain an approved registry of operational bank accounts.
2. Capture payment instructions with validation and traceable approvals.
3. Import bank statement lines and support controlled matching.
4. Prevent duplicate external transactions.
5. Provide auditable exception handling and role separation.

## Actors
- Bank Operations Clerk: create and submit instructions, view own operational records.
- Treasury Approver: approve/reject validated instructions.
- Treasury Manager: maintain bank account registry and resolve exceptions.
- Integration Service: stage inbound/outbound messages through a dedicated identity.
- Auditor: read-only access to audit and reconciliation history.

## Core rules
- Inactive or blocked bank accounts cannot be used for new payment instructions.
- Amount must be greater than zero; currency and legal entity are mandatory.
- External reference must be unique within the legal entity.
- Submitted instructions are immutable except through controlled cancellation.
- Approval must be performed by an authorized role distinct from the submitter where policy requires maker-checker.
- Reconciliation matching must preserve source statement line and match provenance.
- All operational status changes require a reason.

## Out of scope
Core deposit processing, real-time gross settlement, card processing, AML decisioning, credit underwriting, and direct production connectivity to a bank.
