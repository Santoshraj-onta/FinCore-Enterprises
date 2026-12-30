# FinCore Enterprise Banking Platform
**Dynamics 365 Finance & Operations | X++ | DMF | Azure integration patterns | Power BI**

An enterprise-style portfolio implementation demonstrating banking operations and financial controls on Dynamics 365 Finance & Operations.

> **Important:** This is a GitHub-ready source starter and reference implementation, not a deployable Microsoft application package. D365 F&O metadata, model descriptors, EDT/table extensions, security artifacts, and environment-specific references must be created/validated in a licensed F&O development environment. The X++ examples are intended to be adapted to the target application's version and compile-tested before deployment.

## Business capabilities
- Bank account registry and operational status controls
- Customer and counterparty reference model
- Payment instruction validation and lifecycle
- Bank statement import/reconciliation design
- Financial dimensions and ledger posting integration points
- Data entities for controlled import/export
- Role-based access and segregation-of-duties design
- Batch processing, audit logging, and exception handling
- Automated unit-test examples and deployment checklist

## Architecture
```mermaid
flowchart LR
  A[Bank operations users] --> B[D365 F&O workspace / forms]
  B --> C[FinCore business services]
  C --> D[(FinCore tables)]
  C --> E[Ledger / Cash and bank]
  F[DMF / Data entities] --> D
  G[Bank API / Azure integration] --> H[Staging + validation]
  H --> C
  D --> I[Financial reporting / Power BI]
  J[Security roles] --> B
  K[Batch framework] --> C
```

## Repository map
| Path | Purpose |
|---|---|
| `src/` | X++ reference implementation |
| `docs/` | Architecture, requirements, data model, security, integration, testing |
| `tests/` | X++ SysTest examples and test scenarios |
| `deploy/` | Build/deployment and environment checklist |
| `samples/` | Sanitized sample CSV data |
| `.github/workflows/` | CI example for repository hygiene |

## Suggested model
- Model: `FinCoreBanking`
- Package: `FinCoreBanking`
- Prefix: `FCB`
- Publisher: `FinCore`
- Layer: custom model in the customer's approved package/layer strategy

## Quick start
1. Create a D365 F&O development environment and a custom model named `FinCoreBanking`.
2. Add the model to the appropriate package and reference the standard application models required by your implementation.
3. Create the tables, EDTs, enums, data entities, menu items, forms, and security artifacts described in `docs/`.
4. Add the X++ classes from `src/` to the model. Resolve any version-specific API differences and compile.
5. Run the test cases in `tests/` and complete the acceptance scenarios in `docs/TEST_STRATEGY.md`.
6. Configure secrets and endpoints outside source control; never commit credentials.
7. Deploy through an approved build/release pipeline after code review and UAT.

## Design principles
- Validate at service boundaries; do not rely on form-only validation.
- Use transactions (`ttsBegin`/`ttsCommit`) for atomic business updates.
- Keep external calls outside database transactions.
- Make integrations idempotent using a unique external reference.
- Log business exceptions without exposing secrets or sensitive payment data.
- Enforce least privilege and segregation of duties.
- Use standard Cash and bank / General ledger functionality for actual accounting; do not create a parallel ledger.

## Scope boundaries
This portfolio project models operational banking workflows around F&O. It does not claim to be a core banking engine, payment network, PCI-certified product, or production-ready bank integration. Real implementations require legal, compliance, security, performance, and product-version reviews.

## License
MIT for this portfolio reference code. Microsoft product names and platform components remain trademarks of their respective owners.
