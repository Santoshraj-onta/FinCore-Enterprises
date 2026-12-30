# Project Showcase

## Architect-level decisions to explain in an interview
1. Why standard Cash and bank management and General ledger remain the accounting system of record.
2. Why payment dispatch uses an outbox and Azure adapter rather than making external calls inside an X++ transaction.
3. How unique indexes and idempotency protect against duplicate bank messages.
4. How maker-checker and role separation reduce operational risk.
5. How DMF entities support governed bulk data exchange.
6. How batch processing handles volume and operational recovery.
7. How audit and correlation IDs support end-to-end traceability.

## Demonstration flow
1. Create an active bank account registry record.
2. Create a payment instruction with a unique external reference.
3. Submit it and show server-side validation.
4. Validate and approve it using a different user.
5. Run the batch processor to create an outbound work item.
6. Import a statement and reconcile a matching line.
7. Show audit history, role restrictions, and exception reporting.
