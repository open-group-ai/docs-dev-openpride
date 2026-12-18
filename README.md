# docs-dev-openpride

Engineering documentation for OpenPride (https://openpride.run).

The implementation source of truth is https://github.com/open-group-ai/openpride. This repository holds architecture, product and API decisions, integration contracts, security and privacy records, operations runbooks, release evidence and test traceability.

[December 18 landing, Discover and real news](releases/2026-12-18-landing-discover-news.md)

[December 16 planner, inbox and release gates](releases/2026-12-16-planner.md)

[December 13 discovery release, evidence and provider gates](releases/2026-12-13-trusted-discovery.md)

## Contents

- [Architecture decisions](architecture/0001-architecture.md) and [City Graph, Passport and Concierge workflows](architecture/0002-city-graph-passport-workflows.md)
- [HTTP API v1 routes](api/http-api-v1.md)
- [Operations runbook](operations/runbook.md) and [performance budgets](operations/performance-budgets.md)
- [Release evidence](releases/), one file per release; the latest three are linked above

## Planned documentation

- Open Group integration contracts and the OpenParty and OpenMedia adapters
- Agent and tool registry
- Identity linking, consent and authorization
- News ingestion, provenance and editorial review
- Privacy impact assessment and data inventory
- Moderation, reporting and appeals
- Billing and monetization
- DNS, storage and backups
- Incident and recovery runbooks
- Requirements and test traceability

Do not claim a provider, API, account connection, agent runtime, deployment or production capability is operational until its configuration and end-to-end behavior have been verified. Never store secrets or private member data in documentation.
