# Data Model

## Custom tables (proposed)
| Table | Key fields | Notes |
|---|---|---|
| FCBBankAccountRegistry | BankAccountId, DataAreaId, CurrencyCode, Status | Operational reference; link to standard bank account where appropriate |
| FCBPaymentInstruction | InstructionId, ExternalReference, DataAreaId, Amount, CurrencyCode, Status | Payment request and lifecycle |
| FCBStatementLine | StatementId, ExternalLineId, TransactionDate, Amount, CurrencyCode | Imported bank statement line |
| FCBReconciliationMatch | StatementLineRecId, SourceDocumentRecId, MatchStatus | Match provenance and audit |
| FCBIntegrationMessage | MessageId, CorrelationId, Direction, Status, PayloadHash | Sanitized integration tracking |

## Relationships
- One bank account registry record can be referenced by many payment instructions.
- One statement line can have zero or one active reconciliation match.
- Integration messages may reference the payment instruction or statement batch.
- Use standard F&O ledger and bank tables for accounting and reconciliation where the business process aligns.

## Implementation notes
Create EDTs for identifiers and external references; use enums for statuses; define alternate keys/indexes for idempotency. Add company-specific indexes and relations. Avoid duplicating standard bank account master data without a documented gap analysis.
