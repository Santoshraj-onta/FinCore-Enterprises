# Integration Design

## Inbound statement pattern
1. Bank adapter receives statement and validates transport/authentication.
2. Adapter assigns correlation ID and computes payload hash.
3. Adapter writes normalized records to staging through a supported endpoint.
4. F&O DMF/entity or service validates and promotes records.
5. Duplicate external line IDs are rejected or treated as idempotent replay.
6. Operations team reviews exceptions and reprocesses eligible records.

## Outbound payment pattern
1. F&O validates and approves an instruction.
2. A batch process selects approved, unsent instructions.
3. Outbound message is written to an integration outbox with a unique message ID.
4. Azure integration service sends to the bank and records the sanitized response.
5. Acknowledgements update status through a controlled inbound endpoint.

## Security and operations
- Prefer Microsoft Entra ID OAuth 2.0 and managed identity where supported.
- Store secrets in Azure Key Vault, not F&O parameters or Git.
- Use TLS, allowlists, schema validation, correlation IDs, and replay protection.
- Define timeout, retry, dead-letter, reconciliation, and support runbooks.
