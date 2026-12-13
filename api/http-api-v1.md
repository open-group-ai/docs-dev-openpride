# OpenPride HTTP API (v1)

Generated from `openpride/apps/api/src/routes/*.ts` on 2026-12-05 (167 routes, rev 16f33c2). Source of truth is the code; regenerate when routes change.

## Conventions

- JSON over HTTPS; base path `/api/v1`. Responses on `/api/*` carry `Cache-Control: no-store`.
- Session: `__Host-op_session` cookie (HttpOnly, Secure, SameSite=Lax). State-changing requests require the `X-CSRF-Token` header (value returned by `GET /api/v1/me` / auth responses) and a same-origin `Origin`.
- Errors: `{ "error": "<code>" }` with 4xx codes; 5xx return `server_error` only (details logged server-side, never returned).
- Admin routes require the `admin` role (moderation routes accept `moderator`). Every admin mutation writes an `audit_log` row.
- Agent actions (`/concierge`) are *proposed* first; nothing executes until `POST /concierge/:runId/confirm`, which re-checks authorization, executes, reads back state and stores a receipt.

Health: `GET /healthz`, `GET /readyz` (db + applied migrations + revision), `GET /api/v1/revision`, `GET /robots.txt`, `GET /sitemap.xml`.

Concierge workflows: `POST /api/v1/concierge/workflows/:name` creates a run that stops at `awaiting_confirmation` when it proposes writes; `POST /api/v1/concierge/runs/:id/confirm` executes, reads back and stores `run.receipt`. Idempotency via `idempotencyKey` (replay returns `replayed: true`).


## auth

| Method | Path |
|---|---|
| POST | `/api/v1/auth/login` |
| POST | `/api/v1/auth/logout` |
| POST | `/api/v1/auth/magic-link` |
| POST | `/api/v1/auth/magic-link/verify` |
| GET | `/api/v1/auth/methods` |
| POST | `/api/v1/auth/password-reset` |
| POST | `/api/v1/auth/password-reset/confirm` |
| POST | `/api/v1/auth/signup` |
| GET | `/api/v1/me` |
| PATCH | `/api/v1/me` |
| GET | `/api/v1/me/access-history` |
| POST | `/api/v1/me/consents` |
| POST | `/api/v1/me/delete` |
| GET | `/api/v1/me/export` |
| GET | `/api/v1/me/sessions` |
| DELETE | `/api/v1/me/sessions/:id` |

## public

| Method | Path |
|---|---|
| GET | `/api/v1/events` |
| GET | `/api/v1/events/:id/calendar.ics` |
| GET | `/api/v1/events/:ref` |
| GET | `/api/v1/groups` |
| GET | `/api/v1/integrations` |
| GET | `/api/v1/news` |
| GET | `/api/v1/news-sources` |
| GET | `/api/v1/news/:id` |
| GET | `/api/v1/organizations` |
| GET | `/api/v1/organizations/:slug` |
| GET | `/api/v1/profiles/:id` |
| GET | `/api/v1/resources` |
| GET | `/api/v1/search` |

## member

| Method | Path |
|---|---|
| POST | `/api/v1/events/:id/rsvp` |
| GET | `/api/v1/me/blocks` |
| DELETE | `/api/v1/me/blocks/:id` |
| PUT | `/api/v1/me/blocks/:id` |
| GET | `/api/v1/me/calendar` |
| GET | `/api/v1/me/calendar.ics` |
| DELETE | `/api/v1/me/follows/organization/:id` |
| PUT | `/api/v1/me/follows/organization/:id` |
| GET | `/api/v1/me/home` |
| GET | `/api/v1/me/moderation` |
| GET | `/api/v1/me/notifications` |
| POST | `/api/v1/me/notifications/read` |
| GET | `/api/v1/me/plans` |
| POST | `/api/v1/me/plans` |
| DELETE | `/api/v1/me/plans/:id` |
| PATCH | `/api/v1/me/plans/:id` |
| POST | `/api/v1/me/plans/:id/invite` |
| POST | `/api/v1/me/plans/:id/respond` |
| GET | `/api/v1/me/saved` |
| DELETE | `/api/v1/me/saved/:kind/:id` |
| PUT | `/api/v1/me/saved/:kind/:id` |
| POST | `/api/v1/reports` |
| POST | `/api/v1/reports/:id/appeal` |
| POST | `/api/v1/volunteer-roles/:id/signup` |

## community

| Method | Path |
|---|---|
| GET | `/api/v1/events/:id/discussion` |
| POST | `/api/v1/events/:id/discussion` |
| GET | `/api/v1/feed` |
| POST | `/api/v1/groups` |
| POST | `/api/v1/groups/:id/invite` |
| POST | `/api/v1/groups/:id/join` |
| POST | `/api/v1/groups/:id/leave` |
| GET | `/api/v1/groups/:id/members` |
| POST | `/api/v1/groups/:id/members/:userId` |
| GET | `/api/v1/groups/:slug` |
| POST | `/api/v1/posts` |
| DELETE | `/api/v1/posts/:id` |
| GET | `/api/v1/posts/:id/comments` |
| POST | `/api/v1/posts/:id/comments` |
| POST | `/api/v1/posts/:id/react` |
| POST | `/api/v1/posts/:id/vote` |

## organize

| Method | Path |
|---|---|
| GET | `/api/v1/me/orgs` |
| GET | `/api/v1/organize/events` |
| POST | `/api/v1/organize/events` |
| DELETE | `/api/v1/organize/events/:id` |
| GET | `/api/v1/organize/events/:id` |
| PUT | `/api/v1/organize/events/:id` |
| POST | `/api/v1/organize/events/:id/announce` |
| POST | `/api/v1/organize/events/:id/cancel` |
| POST | `/api/v1/organize/events/:id/publish` |
| POST | `/api/v1/organize/events/:id/roles` |
| POST | `/api/v1/organize/events/:id/social` |
| POST | `/api/v1/organize/extract` |
| DELETE | `/api/v1/organize/roles/:roleId` |
| PATCH | `/api/v1/organize/social/:draftId` |
| POST | `/api/v1/orgs` |
| PATCH | `/api/v1/orgs/:id` |
| POST | `/api/v1/orgs/:id/claim` |
| GET | `/api/v1/orgs/:id/members` |
| POST | `/api/v1/orgs/:id/members` |
| DELETE | `/api/v1/orgs/:id/members/:userId` |

## cities

| Method | Path |
|---|---|
| GET | `/api/v1/cities` |
| GET | `/api/v1/cities/:slug` |
| GET | `/api/v1/cities/:slug/map` |
| POST | `/api/v1/corrections` |
| GET | `/api/v1/places` |
| GET | `/api/v1/places/:slug` |

## passport

| Method | Path |
|---|---|
| GET | `/api/v1/me/passport` |
| POST | `/api/v1/me/passport` |
| DELETE | `/api/v1/me/passport/:id` |
| PATCH | `/api/v1/me/passport/:id` |
| DELETE | `/api/v1/me/passport/:id/share` |
| POST | `/api/v1/me/passport/:id/share` |
| POST | `/api/v1/me/passport/delete-all` |
| GET | `/api/v1/me/passport/export` |
| GET | `/api/v1/me/passport/settings` |
| PUT | `/api/v1/me/passport/settings` |
| GET | `/api/v1/passport/shared/:token` |

## plans

| Method | Path |
|---|---|
| GET | `/api/v1/plan-invites/:token` |
| POST | `/api/v1/plan-invites/:token/join` |
| GET | `/api/v1/plans/:id` |
| GET | `/api/v1/plans/:id/calendar.ics` |
| GET | `/api/v1/plans/:id/invites` |
| POST | `/api/v1/plans/:id/invites` |
| DELETE | `/api/v1/plans/:id/invites/:inviteId` |
| POST | `/api/v1/plans/:id/items` |
| DELETE | `/api/v1/plans/:id/items/:itemId` |
| PATCH | `/api/v1/plans/:id/items/:itemId` |
| PUT | `/api/v1/plans/:id/items/:itemId/vote` |
| POST | `/api/v1/plans/:id/leave` |
| PATCH | `/api/v1/plans/:id/me` |

## Agent access

Start at [Agents](https://openpride.run/agents). The machine guides at `/AGENTS.md`, `/llms.txt` and `/llms-full.txt` describe the same read boundary as `/openapi.json` and `/api/docs`.

- Send JSON-RPC 2.0 to `POST /mcp`. Anonymous callers get `public:read`. Use `tools/list` with the same authorization as `tools/call`.
- An account holder can issue an expiring token in Privacy. Send it only to this endpoint as a Bearer credential for that member’s read tools. OAuth, write tools, invitations and drafts are unavailable. Revoking a token leaves any other active grant intact. Revoking all ends member access.
- Invalid, revoked or expired credentials return HTTP 401 and `-32001`. Malformed JSON returns 400. Invalid parameters or an unknown tool yield `-32602`. Rate limiting returns 429 and `-32000`.

## captures

A public link is required before saving. Credential-bearing, private or reserved addresses, onion links and meeting invitations are refused. Fetches check redirects and resolved destinations separately. A lexical pass alone never authorizes network access.

Capture contract v1 (OP-EVO-2026-12-07-01). Feature flags `FEATURE_CAPTURE` and `FEATURE_CAPTURE_FETCH`. Links are https only, tracking parameters are stripped, and links carrying secrets or private hosts are refused (`422 private_url`). Captures expire after 14 days; resume links after 30 minutes and only for the issuing account.

| Method | Path |
|---|---|
| POST | `/api/v1/captures/check` (guest; preview and canonical match, nothing stored, 60 per 10 min per IP) |
| POST | `/api/v1/captures` `{url, surface: web\|ios\|android\|chrome\|share_target\|concierge}` |
| GET | `/api/v1/captures` |
| GET | `/api/v1/captures/:id` (410 `expired`) |
| PATCH | `/api/v1/captures/:id` `{revision, title?, starts_at?, ends_at?, timezone?, venue?, notes?}` (409 `stale` with the newer capture, 409 `not_editable`) |
| DELETE | `/api/v1/captures/:id` |
| POST | `/api/v1/captures/:id/handoff` → `{token, url, expires_at}` (a new token revokes the old one) |
| DELETE | `/api/v1/captures/:id/handoff` |
| GET | `/api/v1/captures/resume/:token` (another account: 404) |
| POST | `/api/v1/captures/:id/confirm` `{revision, idempotencyKey, planId \| newPlanTitle}` → `{receipt}`; same key replays, another key gets 409 `already_confirmed` with the receipt |

## concierge

| Method | Path |
|---|---|
| POST | `/api/v1/concierge` |
| POST | `/api/v1/concierge/:runId/cancel` |
| POST | `/api/v1/concierge/:runId/confirm` |
| DELETE | `/api/v1/concierge/history` |
| GET | `/api/v1/concierge/history` |

## workflows

| Method | Path |
|---|---|
| GET | `/api/v1/concierge/runs` |
| GET | `/api/v1/concierge/runs/:id` |
| POST | `/api/v1/concierge/runs/:id/cancel` |
| POST | `/api/v1/concierge/runs/:id/confirm` |
| POST | `/api/v1/concierge/runs/:id/resume` |
| GET | `/api/v1/concierge/tools` |
| GET | `/api/v1/concierge/workflows` |
| POST | `/api/v1/concierge/workflows/:name` |

## admin

| Method | Path |
|---|---|
| GET | `/api/v1/admin/ai` |
| GET | `/api/v1/admin/appeals` |
| POST | `/api/v1/admin/appeals/:id` |
| GET | `/api/v1/admin/audit` |
| POST | `/api/v1/admin/claims/:id` |
| GET | `/api/v1/admin/flags` |
| PUT | `/api/v1/admin/flags/:key` |
| GET | `/api/v1/admin/integrations` |
| POST | `/api/v1/admin/integrations/check` |
| POST | `/api/v1/admin/integrations/openparty/sync` |
| GET | `/api/v1/admin/news/items` |
| PATCH | `/api/v1/admin/news/items/:id` |
| GET | `/api/v1/admin/news/sources` |
| POST | `/api/v1/admin/news/sources` |
| PATCH | `/api/v1/admin/news/sources/:id` |
| POST | `/api/v1/admin/news/sources/:id/fetch` |
| GET | `/api/v1/admin/orgs` |
| POST | `/api/v1/admin/orgs/:id/verification` |
| GET | `/api/v1/admin/outbox` |
| GET | `/api/v1/admin/overview` |
| GET | `/api/v1/admin/reports` |
| POST | `/api/v1/admin/reports/:id/resolve` |
| GET | `/api/v1/admin/users` |
| PATCH | `/api/v1/admin/users/:id` |

## admin-graph

| Method | Path |
|---|---|
| GET | `/api/v1/admin/capabilities` |
| GET | `/api/v1/admin/cities` |
| POST | `/api/v1/admin/cities/:slug/launch-status` |
| GET | `/api/v1/admin/corrections` |
| POST | `/api/v1/admin/corrections/:id/resolve` |
| POST | `/api/v1/admin/graph/edges` |
| DELETE | `/api/v1/admin/graph/edges/:id` |
| GET | `/api/v1/admin/places` |
| POST | `/api/v1/admin/places` |
| PATCH | `/api/v1/admin/places/:id` |
| POST | `/api/v1/admin/places/:id/verify` |

## Confirmation and retries

Each authenticated Concierge turn has its own run ID. Continuing an unanswered proposal cancels that proposal. Pass the new ID to `POST /api/v1/concierge/:runId/confirm` with the selected action indexes. Identical retries replay the stored receipt. A different selection cannot reuse that receipt. Review again after HTTP 409 `proposal_changed` when a source changes, is withdrawn or the 30-minute window expires.

For a matched capture, echo the revision included in the preview. HTTP 409 `stale` supplies a refreshed preview. Do not auto-confirm it. Cancelled sources cannot be added. Re-adding the same occurrence through `POST /api/v1/plans/:id/items` returns the existing item ID with HTTP 200. A newly created item returns 201.

## Private search retries and AI allowance

For `POST /api/v1/me/saved-searches` send one optional UUID in `Idempotency-Key` per confirmed action. Reuse it with the same body after a transport failure. Creation returns 201. An identical retry returns 200 with the current search. A changed body returns 409 and a deleted search returns 410 while the receipt exists. A malformed key returns 400. Rate limits still apply. The worker removes receipts older than 48 hours. After that window re-read the member's searches before seeking new confirmation.

Authenticated `GET /api/v1/me/ai-usage` returns private, uncached `used`, `limit`, `remaining` and `windowHours` (24). Counts exclude local refusals. Available calls do not guarantee a configured provider or override shared limits.
