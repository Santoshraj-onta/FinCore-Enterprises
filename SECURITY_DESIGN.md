# Security Design

## Role model
| Role | Duties |
|---|---|
| FCBBankOperationsClerk | Maintain draft instructions; submit; view operational inquiry |
| FCBTreasuryApprover | Approve/reject validated instructions; no bank master maintenance |
| FCBTreasuryManager | Maintain bank registry; manage exceptions; view all instructions |
| FCBIntegrationOperator | Monitor and replay failed integration messages; no approval rights |
| FCBAuditor | Read-only access to status history and reconciliation |

## Controls
- Maker-checker: prevent a submitter from approving their own instruction when policy requires.
- Segregation of duties: separate bank master maintenance from payment approval.
- Legal-entity scoping: use company context and data policies; verify cross-company access.
- Integration identity: dedicated non-interactive identity with minimum privileges.
- Audit: enable database logging only for justified sensitive tables and fields; apply retention policy.
- Sensitive data: mask account numbers; never log tokens, full payloads, or bank credentials.

Create privileges, duties, and roles in the F&O security model. The role matrix is a design specification, not a substitute for actual AOT security artifacts.
