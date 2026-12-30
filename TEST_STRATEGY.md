# Test Strategy

## Unit tests
- Amount validation rejects zero and negative values.
- Missing currency, legal entity context, bank account, or external reference is rejected.
- Blocked/inactive bank accounts cannot be used.
- Duplicate external references are rejected.
- Invalid state transitions are rejected.
- Maker-checker rule blocks self-approval when enabled.

## Integration tests
- Replaying the same message is idempotent.
- Invalid schema is quarantined with a correlation ID.
- Bank timeout does not mark a payment as sent.
- Acknowledgement updates the correct instruction.
- Statement line duplicate detection works across batch retries.

## UAT scenarios
1. Clerk creates and submits a valid payment.
2. Approver approves it and the integration outbox is populated.
3. Approver rejects an invalid instruction with a reason.
4. Manager blocks an account and new instructions are prevented.
5. Statement import creates lines; operations matches and resolves exceptions.
6. Auditor can view history but cannot change business records.

## Exit criteria
All critical tests pass, no open severity-1/2 defects, security review approved, reconciliation totals balanced, and business owner signs UAT.
