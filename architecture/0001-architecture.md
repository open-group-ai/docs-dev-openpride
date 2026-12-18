# ADR 0001 — OpenPride architecture

Status: accepted (2026-12-05)

## Context
OpenPride is a public, non-adult LGBTQ+ community and lifestyle platform (events, news, community, resources, organizer tools) with an AI concierge. It must run on the existing Grupo Open fleet, stay separate from adult apps and never touch other apps' databases.

## Decision
- **Monorepo** `open-group-ai/openpride` (pnpm workspace, Node 24): `apps/api` (Fastify 5 + TypeScript, bundled by esbuild to self-contained `dist/{main,worker,migrate,seed}.js`), `apps/web` (React SPA served by the API), `packages/shared` (Zod schemas, i18n catalogs pt-PT/en/es).
- **Database**: one PostgreSQL 18 database per environment (`openpride_prod`, `openpride_dev`), peer auth over the unix socket, extensions citext/pg_trgm/pgcrypto. Plain SQL migrations in `apps/api/migrations`, tracked in `schema_migrations`.
- **Processes**: `api` (HTTP + SPA + SSR meta/JSON-LD for shareable pages) and `worker` (outbox mail with backoff/dead-letter, integration health checks, RSS news ingestion + AI summaries, OpenParty sync, cleanup).
- **Auth**: email + password and magic link; server-side sessions in `sessions`; CSRF token + Origin check on mutations; per-route rate limits stored in Postgres.
- **AI**: all model calls go through the fleet In-Apps-Inference gateway (`127.0.0.1:8600`, app ids `openpride` / `openpride-dev`). Agents never hold authority: deterministic code validates, the model only proposes; the member confirms; the server executes, reads back and writes a receipt (`agent_runs`). A deterministic fallback answers when inference is unavailable.
- **Integrations**: OpenParty (public events API, read-only sync of LGBTQ+-tagged events), OpenMedia, RSS news sources. Each has a status row checked every 15 min and shown honestly in `/admin`.
- **Monetization**: feature-flagged (`payments` off). No payment UI is shown until a provider is configured and verified.
- **Content integrity**: no fabricated events/news/metrics. Demo data (`is_demo`) can only be seeded outside production and is filtered from production queries, sitemap and meta.

## Consequences
Single-host deploy with releases + `current` symlink and instant rollback; horizontal scale later requires moving rate limits/sessions out of a single DB only if load demands it.

## Later changes
These superseded parts of the decision above. The original text is kept as the dated record.
- **Hosting**: production and development run on `prod-n-r` as separate units and databases. See the [runbook](../operations/runbook.md).
- **AI**: production calls the shared HTTPS inference endpoint described in the runbook. Loopback port 8600 is only the code default.
- **Auth**: passkeys, linked identities (OpenIdentity, Sign in with Apple, Google, Meta, Instagram) and phone sign-in were added behind configuration flags. Privileged roles are no longer granted from configuration.
