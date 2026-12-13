# Public event hand-offs and city launch evidence

| Release | Revision and CI | Restore point | Archive SHA-256 |
| --- | --- | --- | --- |
| [#264](https://github.com/open-group-ai/openpride/pull/264) | [`8e330ab72c8b`](https://github.com/open-group-ai/openpride/actions/runs/49152248833) | `20261213192857` | `22ea7587d779e5fb8d3455725e6f68005c211ee335d28947540f07ae5f535a47` |

[Provider change](https://github.com/open-group-ai/openpride/pull/263) checks the provider health payload and verifies the canonical HTML destination for a published, non-demo event before reporting OpenParty detail as available. One verified destination does not establish every event's freshness. OpenMedia health confers no account permissions. Both typechecks and eleven focused tests passed. The sealed production archive retained 35 migrations and both units returned active.

## Dependencies checked on 13 December

* Lisbon had zero qualifying events in the next 30 days, categories, accountable stewards or eligible reviewed sources. Keep the launch gate closed until partners provide inventory, stewards accept responsibility and a human verifies it.
* The [OpenParty RSVP request](https://github.com/open-group-ai/openparty/blob/e44d3d95dd1aedd4e5ca2a75a4d9b18f210dd19f/prompts/tasks/2026-12-06-openparty-openpride-partner-rsvp-contract.md) and [OpenMedia linking request](https://github.com/open-group-ai/openmedia/blob/2af5a429a80200a29a2d0f8e98bea5ad6ff959c2/prompts/tasks/2026-12-06-openmedia-openpride-account-link-contract.md) remain pending. Validate scoped grants and revocation before enabling either operation.
* Apple lists Associated Domains and In-App Purchase for the app identifier. Coordinate push and Sign in with Apple entitlements, keys and profile changes with the current submission owner. Physical review evidence, landscape tablet assets and payment readiness remain separate gates.
* [Local sandbox](https://github.com/open-group-ai/openpride/pull/265) verified eight seeded users, one plan after repeat seeding, production refusal and cleanup on both success and failure. Six role tests passed. Shared development still needs an authorized isolated host. These fixtures cannot count toward launch or the larger synthetic population.
* To reconcile the historical handoff, a full-file programmatic scan covered 38 OpenPride project JSONL files under the Miguel Claude account on master-execute, including four primary histories. No additional matching local Claude Desktop or Antigravity history surfaced in the configuration and conversation paths checked. Preserve the prior December 9–10 records. The old recurring agent review request is superseded by current instructions.
