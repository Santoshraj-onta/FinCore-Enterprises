# Solution Architecture

## 1. Context
FinCore provides an operational control layer for bank-account administration and payment instruction intake inside Dynamics 365 Finance & Operations. Standard F&O Cash and bank management and General ledger remain the systems of record for posted accounting.

## 2. Logical components
- **Presentation:** workspace, inquiry forms, payment instruction form, exception workspace.
- **Domain:** bank account service, payment validation service, statement matching service.
- **Persistence:** bank account registry, payment instruction, statement line, reconciliation match, integration message.
- **Integration:** DMF entities for bulk exchange; an Azure-hosted adapter pattern for external bank APIs.
- **Security:** duty/privilege/role hierarchy, legal-entity scoping, audit.
- **Analytics:** entity exports and Power BI semantic model.

## 3. Payment lifecycle
`Draft -> Submitted -> Validated -> Approved -> Sent -> Settled`
Alternative outcomes: `Rejected`, `Cancelled`, `Failed`.
Only valid transitions are accepted by the domain service. A sent payment is not silently edited; corrections use a controlled reversal/recall process.

## 4. Reliability
- Use a unique `(DataAreaId, ExternalReference)` key to prevent duplicate imports.
- Persist inbound messages to staging before business processing.
- Retry transient network errors with bounded exponential backoff in the integration tier.
- Do not retry business validation failures automatically.
- Store correlation IDs and sanitized response codes.
- Keep network calls outside `ttsBegin`/`ttsCommit`.

## 5. Non-functional targets (to be baselined)
- Auditability: every state transition records user, timestamp, previous state, new state, and reason.
- Security: least privilege, legal-entity boundaries, no secrets in source.
- Performance: batch large imports; avoid row-by-row remote calls.
- Availability: integrations degrade gracefully; failed messages remain replayable.
- Data protection: mask account identifiers in logs and non-authorized inquiry screens.
