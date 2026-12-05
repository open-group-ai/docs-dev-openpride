# Release 2026-12-05 — first production release (main 5c52b73)

| | |
|---|---|
| Tasks | OP-2026-12-05-01 (baseline) · OP-EVO-2026-12-05-01 (City Graph / Passport / Plans / Workflows) |
| PR | https://github.com/open-group-ai/openpride/pull/1 (develop → main, merge commit `5c52b73`) |
| Develop head | `6438b14` (deployed to https://dev.openpride.run) |
| Production | https://openpride.run — revision `5c52b73db996`, built 2026-12-05T18:12:55Z, env `production` |
| Migrations | 0001_init, 0002_city_graph, 0003_accent_fold |
| iOS | openpride-ios `develop` `0f20ded` — 32/32 XCTest on mac128 (simulator "OpenPride QA iPhone 18 Pro"); not submitted (see blockers) |

## Release gates

- CI on PR #1: CodeQL (actions, javascript-typescript), affected build/typecheck/test — all pass; 0 open code-scanning alerts.
  - Fixed before release: SSRF hardening (`apps/api/src/lib/safeFetch.ts`: connect-time public-address DNS guard, per-hop redirect validation, size/time limits), global rate limiting (`@fastify/rate-limit`), two polynomial-regex patterns (`slugify`, intent fallback).
  - Alert #67 (`js/request-forgery`) dismissed as false positive: organizer-supplied URL fetch is intentional and guarded at connect time; covered by `apps/api/test/safefetch.test.ts`.
- API tests (targeted, local Postgres): 21/21 pass.
- Dev E2E (signed-in, two users, 28 checks): 28/28 pass on `6438b14`.

## Production verification (independent, after deploy)

- `/readyz` ok, db ok, revision matches `main`.
- Public routes 200: `/`, `/discover`, `/cities`, `/news`, `/community`, `/resources`, `/signin`, `/admin` (client-gated), `/robots.txt`, `/sitemap.xml`, `/.well-known/apple-app-site-association` (appID `4W6N6K8TQ9.run.openpride.app`).
- robots.txt allows indexing in production (disallows `/api/`, `/admin`).
- No demo data: the only event is a real OpenParty import (`is_demo:false`, Europe/Lisbon, PT); no city hubs are open — the Cities page shows the honest empty state.
- Signed-in journey with two temporary QA accounts (28/28 pass, accounts deleted afterwards): signup; real event detail with provenance `source_verified`; Passport create / private from other user / share / revoked share 404; `plan_weekend` workflow → awaiting_confirmation → idempotent replay → confirm → completed with receipt; plan private to non-member (404); revocable invite → join → vote → revoke; plan ICS; `creator_campaign` truthfully returns `provider_unavailable`; non-admin blocked from admin (403); data export includes Passport; account delete.
  - No moderation correction was filed in production to keep the queue clean (covered on dev).
- Browser check (Playwright/Chromium) at 1440px and 390px: landing, discover, news, community, resources, event, cities, organizations, signin, concierge — HTTP 200, 0 console errors, no horizontal scroll.

## Known gaps at release (tracked in task handoffs and Drive to_do.md)

- iOS App Store: App ID / App Store provisioning profile for `run.openpride.app` not present; submission goes through the authorized release owner only.
- No production pilot city (needs verified partner inventory and human verification).
- OpenParty writes (RSVP/tickets/waitlist/webhooks/organizer publish) unavailable; OpenMedia linking/campaigns not configured.
- Connectors (calendar/maps/push/identity), monetization, product analytics not started.
