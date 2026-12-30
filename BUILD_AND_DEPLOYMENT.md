# Build and Deployment Guide

1. Provision a supported D365 F&O developer environment.
2. Create the custom model/package and add required model references.
3. Add all AOT artifacts and source files.
4. Synchronize database after table/EDT changes.
5. Build the model and resolve warnings/errors.
6. Execute SysTest and functional test suite.
7. Create deployable package using the approved pipeline.
8. Deploy to sandbox; run smoke, integration, and regression tests.
9. Obtain business/security approvals before production release.

## Environment configuration
Keep endpoints, tenant IDs, certificates, Key Vault references, and secrets in environment-specific secure configuration. Do not commit `.env`, credentials, certificates, or production payloads.
