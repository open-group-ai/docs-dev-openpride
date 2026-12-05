# ADR 0002 — City Graph, Pride Passport, Group Plans and Concierge workflows

Status: accepted (2026-12-05) · Task OP-EVO-2026-12-05-01

## Decision
- **City Graph in PostgreSQL** (migration `0002_city_graph.sql`), no graph database: `cities`, `neighborhoods`, `places`, `graph_edges` (rel ∈ located_in, hosted_by, organized_by, part_of, curated_by, relevant_to, supports, partner_of, public_nearby). Public entities only — no member relationships, private addresses or activity.
- **Provenance on every public record** (places, events, organizations, resources): source provider/id, canonical URL, attribution, licence, `trust_status` (source_verified, org_claimed, community_reported, unverified), verified_by/at, last checked, next review. Exposed as a `provenance` block. Verification is a human admin action with recorded evidence; AI never verifies.
- **City quality score** = data completeness + freshness + source confidence. Never uses member identity or behaviour.
- **Launch gating**: production lists only `pilot`/`live`, non-demo cities. Lisboa/Porto are `development` until verified partner inventory exists.
- **Pride Passport**: `passport_entries` + `passport_settings`; private by default; self-reported check-ins are labelled and never inferred; share links are per item, hashed, revocable; retention enforced by the worker.
- **Group Plans**: `plan_items`, `plan_votes`, `plan_invites` (sha256 token hash, expiry, max uses, revocation), member visibility prefs; plans are invisible to non-members (404).
- **Concierge workflows**: typed tool registry (`src/ai/tools.ts`, Zod input/output, scope, provider, capability, `requiresConfirmation`), six workflow definitions (`src/ai/workflowDefs.ts`), durable state in `agent_runs` + `agent_steps` (planning → awaiting_confirmation → executing → verifying → completed/failed/cancelled), idempotency keys, bounded retries/timeouts, worker resume every 60 s, receipts with read-back verification. Unavailable providers return truthful `provider_unavailable` outcomes and keep drafts.
- **Integration capability registry** (`integration_capabilities`): per capability status available/partial/unavailable/not_configured/degraded with last success/error. Health checks never imply write capabilities.

## Consequences
New tables are additive; existing plans/saved items keep working. Universal links are served via `/.well-known/apple-app-site-association` from the API.
