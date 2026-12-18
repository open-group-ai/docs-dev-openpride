# OpenPride HTTP API (v1)

Generated from `openpride/apps/api/src/routes/*.ts` on 2026-12-18 (322 routes, develop 53babd5). Source of truth is the code; regenerate when routes change.

## Conventions

- JSON over HTTPS; base path `/api/v1`. Responses on `/api/*` carry `Cache-Control: no-store`.
- Session: `__Host-op_session` cookie (HttpOnly, Secure, SameSite=Lax). State-changing requests require the `X-CSRF-Token` header (value returned by `GET /api/v1/me` / auth responses) and a same-origin `Origin`.
- The [web client](https://github.com/open-group-ai/openpride/pull/241) retries a rejected write once only on an explicit HTTP 403 `csrf` response. It refreshes `GET /api/v1/me` without caching and requires a new token for the same member in the original login. The retry preserves the request body and idempotency key. Changing accounts, signing out or cancelling stops the replay. A temporary refresh failure leaves the original error visible and does not sign the member out.
- Errors: `{ "error": "<code>" }` with 4xx codes; 5xx return `server_error` only (details logged server-side, never returned).
- Admin routes require the `admin` role (moderation routes accept `moderator`). Every admin mutation writes an `audit_log` row.
- Agent actions (`/concierge`) are *proposed* first; nothing executes until `POST /concierge/:runId/confirm`, which re-checks authorization, executes, reads back state and stores a receipt.

Health: `GET /healthz`, `GET /readyz` (db + applied migrations + revision), `GET /api/v1/revision`, `GET /robots.txt`, `GET /sitemap.xml`.

Concierge workflows: `POST /api/v1/concierge/workflows/:name` creates a run that stops at `awaiting_confirmation` when it proposes writes; `POST /api/v1/concierge/runs/:id/confirm` executes, reads back and stores `run.receipt`. Idempotency via `idempotencyKey` (replay returns `replayed: true`).


## auth

| Method | Path |
|---|---|
| POST | `/api/v1/auth/demo` |
| POST | `/api/v1/auth/email-signup` |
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
| GET | `/api/v1/events/recovery` |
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
| GET | `/api/v1/series/:publicId/dates` |

## member

| Method | Path |
|---|---|
| POST | `/api/v1/events/:id/rsvp` |
| GET | `/api/v1/me/blocks` |
| DELETE | `/api/v1/me/blocks/:id` |
| PUT | `/api/v1/me/blocks/:id` |
| GET | `/api/v1/me/calendar` |
| GET | `/api/v1/me/calendar.ics` |
| DELETE | `/api/v1/me/event-options/:eventId` |
| GET | `/api/v1/me/event-options/:eventId` |
| PUT | `/api/v1/me/event-options/:eventId` |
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
| GET | `/api/v1/me/saved/event/:id/wallet/apple` |
| POST | `/api/v1/me/saved/event/:id/wallet/google` |
| GET | `/api/v1/me/series-follows` |
| DELETE | `/api/v1/me/series-follows/:publicId` |
| PATCH | `/api/v1/me/series-follows/:publicId` |
| PUT | `/api/v1/me/series-follows/:publicId` |
| GET | `/api/v1/me/series-follows/:publicId/updates` |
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
| GET | `/api/v1/me/org-invites` |
| POST | `/api/v1/me/org-invites/:inviteId` |
| GET | `/api/v1/me/orgs` |
| POST | `/api/v1/organize/duplicates` |
| GET | `/api/v1/organize/events` |
| POST | `/api/v1/organize/events` |
| DELETE | `/api/v1/organize/events/:id` |
| GET | `/api/v1/organize/events/:id` |
| PUT | `/api/v1/organize/events/:id` |
| POST | `/api/v1/organize/events/:id/announce` |
| PUT | `/api/v1/organize/events/:id/attendance-options` |
| POST | `/api/v1/organize/events/:id/cancel` |
| POST | `/api/v1/organize/events/:id/publication-review` |
| POST | `/api/v1/organize/events/:id/publish` |
| POST | `/api/v1/organize/events/:id/roles` |
| POST | `/api/v1/organize/events/:id/social` |
| PUT | `/api/v1/organize/events/:id/volunteer-settings` |
| POST | `/api/v1/organize/events/:id/volunteers/message` |
| POST | `/api/v1/organize/extract` |
| DELETE | `/api/v1/organize/roles/:roleId` |
| PATCH | `/api/v1/organize/roles/:roleId` |
| PATCH | `/api/v1/organize/social/:draftId` |
| POST | `/api/v1/orgs` |
| PATCH | `/api/v1/orgs/:id` |
| POST | `/api/v1/orgs/:id/claim` |
| GET | `/api/v1/orgs/:id/invites` |
| DELETE | `/api/v1/orgs/:id/invites/:inviteId` |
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
| PUT | `/api/v1/plans/:id/alerts` |
| GET | `/api/v1/plans/:id/calendar.ics` |
| GET | `/api/v1/plans/:id/day` |
| GET | `/api/v1/plans/:id/invites` |
| POST | `/api/v1/plans/:id/invites` |
| DELETE | `/api/v1/plans/:id/invites/:inviteId` |
| POST | `/api/v1/plans/:id/items` |
| DELETE | `/api/v1/plans/:id/items/:itemId` |
| PATCH | `/api/v1/plans/:id/items/:itemId` |
| POST | `/api/v1/plans/:id/items/:itemId/acknowledge` |
| GET | `/api/v1/plans/:id/items/:itemId/alternatives` |
| POST | `/api/v1/plans/:id/items/:itemId/replace` |
| PUT | `/api/v1/plans/:id/items/:itemId/vote` |
| POST | `/api/v1/plans/:id/leave` |
| PATCH | `/api/v1/plans/:id/me` |

## Agent access

Start at [Agents](https://openpride.run/agents). The machine guides at `/AGENTS.md`, `/llms.txt` and `/llms-full.txt` describe the same read boundary as `/openapi.json` and `/api/docs`.

The public [agent card](https://openpride.run/.well-known/agent-card.json) and its [agents.json alias](https://openpride.run/.well-known/agents.json) return the same generated JSON. Both paths describe the MCP endpoint and its scopes. Reading the card grants no member access.

- Send JSON-RPC 2.0 to `POST /mcp`. Anonymous callers get `public:read`. Use `tools/list` with the same authorization as `tools/call`.
- An account holder can issue an expiring token in Privacy. Send it only to this endpoint as a Bearer credential for that member’s read tools. OAuth, write tools, invitations and drafts are unavailable. Revoking a token leaves any other active grant intact. Revoking all ends member access.
- Invalid, revoked or expired credentials return HTTP 401 and `-32001`. Malformed JSON returns 400. Invalid parameters or an unknown tool yield `-32602`. Rate limiting returns 429 and `-32000`.

## captures

A public link is required before saving. Credential-bearing, private or reserved addresses, onion links and meeting invitations are refused. Fetches check redirects and resolved destinations separately. A lexical pass alone never authorizes network access.

Capture contract v1 (OP-EVO-2026-12-07-01). Feature flags `FEATURE_CAPTURE` and `FEATURE_CAPTURE_FETCH`. Links are https only, tracking parameters are stripped, and links carrying secrets or private hosts are refused (`422 private_url`). Captures expire after 14 days; resume links after 30 minutes and only for the issuing account.

| Method | Path |
|---|---|
| POST | `/api/v1/captures/check` (guest; preview and canonical match, nothing stored, 60 per 10 min per IP) |
| GET | `/api/v1/captures` |
| POST | `/api/v1/captures` `{url, surface: web\|ios\|android\|chrome\|share_target\|concierge}` |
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
| GET | `/api/v1/me/ai-usage` |

## workflows

| Method | Path |
|---|---|
| GET | `/api/v1/concierge/runs` |
| GET | `/api/v1/concierge/runs/:id` |
| POST | `/api/v1/concierge/runs/:id/cancel` |
| POST | `/api/v1/concierge/runs/:id/confirm` |
| POST | `/api/v1/concierge/runs/:id/replan` |
| POST | `/api/v1/concierge/runs/:id/resume` |
| POST | `/api/v1/concierge/series-dates` |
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
| GET | `/api/v1/admin/captures` |
| GET | `/api/v1/admin/captures/:id/history` |
| POST | `/api/v1/admin/captures/:id/retry` |
| GET | `/api/v1/admin/claims` |
| POST | `/api/v1/admin/claims/:id` |
| POST | `/api/v1/admin/claims/:id/revoke` |
| GET | `/api/v1/admin/flags` |
| PUT | `/api/v1/admin/flags/:key` |
| GET | `/api/v1/admin/integrations` |
| POST | `/api/v1/admin/integrations/check` |
| POST | `/api/v1/admin/integrations/openparty/sync` |
| GET | `/api/v1/admin/jobs` |
| POST | `/api/v1/admin/jobs/:name/run` |
| GET | `/api/v1/admin/news/items` |
| PATCH | `/api/v1/admin/news/items/:id` |
| GET | `/api/v1/admin/news/sources` |
| POST | `/api/v1/admin/news/sources` |
| PATCH | `/api/v1/admin/news/sources/:id` |
| POST | `/api/v1/admin/news/sources/:id/fetch` |
| GET | `/api/v1/admin/ops` |
| GET | `/api/v1/admin/orgs` |
| POST | `/api/v1/admin/orgs/:id/verification` |
| GET | `/api/v1/admin/outbox` |
| POST | `/api/v1/admin/outbox/retry` |
| GET | `/api/v1/admin/overview` |
| GET | `/api/v1/admin/reports` |
| POST | `/api/v1/admin/reports/:id/resolve` |
| GET | `/api/v1/admin/source-suggestions` |
| GET | `/api/v1/admin/unserved-cities` |
| GET | `/api/v1/admin/users` |
| PATCH | `/api/v1/admin/users/:id` |

## admin-graph

| Method | Path |
|---|---|
| GET | `/api/v1/admin/capabilities` |
| GET | `/api/v1/admin/cities` |
| POST | `/api/v1/admin/cities/:slug/launch-status` |
| GET | `/api/v1/admin/cities/:slug/readiness` |
| GET | `/api/v1/admin/cities/:slug/stewards` |
| POST | `/api/v1/admin/cities/:slug/stewards` |
| GET | `/api/v1/admin/corrections` |
| POST | `/api/v1/admin/corrections/:id/resolve` |
| POST | `/api/v1/admin/graph/edges` |
| DELETE | `/api/v1/admin/graph/edges/:id` |
| POST | `/api/v1/admin/imports/:id/commit` |
| POST | `/api/v1/admin/imports/:id/reject` |
| POST | `/api/v1/admin/imports/:id/rollback` |
| GET | `/api/v1/admin/places` |
| POST | `/api/v1/admin/places` |
| PATCH | `/api/v1/admin/places/:id` |
| POST | `/api/v1/admin/places/:id/verify` |
| GET | `/api/v1/admin/sources` |
| POST | `/api/v1/admin/sources` |
| PATCH | `/api/v1/admin/sources/:id` |
| GET | `/api/v1/admin/sources/:id/imports` |
| POST | `/api/v1/admin/sources/:id/imports` |
| POST | `/api/v1/admin/sources/:id/places` |
| POST | `/api/v1/admin/sources/:id/replay` |
| POST | `/api/v1/admin/sources/:id/terms-review` |
| DELETE | `/api/v1/admin/stewards/:id` |

## activation

| Method | Path |
|---|---|
| GET | `/api/v1/me/digest-preview` |
| GET | `/api/v1/me/follows` |
| DELETE | `/api/v1/me/follows/:kind/:key` |
| PUT | `/api/v1/me/follows/:kind/:key` |
| PUT | `/api/v1/me/onboarding` |
| POST | `/api/v1/unsubscribe` |

## agents

| Method | Path |
|---|---|
| GET | `/agents` |
| GET | `/api/docs` |
| GET | `/api/v1/me/agent-tokens` |
| POST | `/api/v1/me/agent-tokens` |
| PUT | `/api/v1/me/agent-tokens/:id/inbox-hook` |
| PUT | `/api/v1/me/agent-tokens/:id/plan-hook` |
| GET | `/api/v1/me/inbox` |
| POST | `/api/v1/me/inbox` |
| DELETE | `/api/v1/me/inbox/:id` |
| POST | `/api/v1/me/inbox/:id/` |
| POST | `/api/v1/me/inbox/poster` |
| GET | `/llms-full.txt` |
| GET | `/llms.txt` |
| GET | `/mcp` |
| POST | `/mcp` |
| GET | `/openapi.json` |

## analytics

| Method | Path |
|---|---|
| GET | `/api/v1/admin/analytics` |
| GET | `/api/v1/admin/pilot-metrics` |
| POST | `/api/v1/admin/pilot-metrics/baselines` |
| POST | `/api/v1/analytics/events` |

## connectors

| Method | Path |
|---|---|
| GET | `/api/v1/calendar/:file` |
| DELETE | `/api/v1/me/calendar-feed` |
| GET | `/api/v1/me/calendar-feed` |
| POST | `/api/v1/me/calendar-feed` |
| DELETE | `/api/v1/me/push-subscriptions` |
| GET | `/api/v1/me/push-subscriptions` |
| POST | `/api/v1/me/push-subscriptions` |
| POST | `/api/v1/me/push-subscriptions/test` |
| GET | `/api/v1/push/public-key` |

## identities

| Method | Path |
|---|---|
| GET | `/api/v1/me/identities` |
| DELETE | `/api/v1/me/identities/:provider` |

## inboxCalendar

| Method | Path |
|---|---|
| POST | `/api/v1/me/inbox/:id/google` |

## oauth

| Method | Path |
|---|---|
| GET | `/.well-known/oauth-authorization-server` |
| GET | `/.well-known/oauth-protected-resource` |
| GET | `/.well-known/oauth-protected-resource/mcp` |
| GET | `/api/v1/oauth/consent` |
| POST | `/api/v1/oauth/consent` |
| GET | `/oauth/authorize` |
| POST | `/oauth/register` |

## partner

| Method | Path |
|---|---|
| POST | `/api/v1/organize/events/:id/repeat` |
| GET | `/api/v1/orgs/:id/audit` |
| GET | `/api/v1/orgs/:id/overview` |
| GET | `/api/v1/orgs/:id/review` |
| POST | `/api/v1/orgs/:id/review/batches/:bid/undo` |
| POST | `/api/v1/orgs/:id/review/confirm` |
| POST | `/api/v1/orgs/:id/review/corrections/:cid/apply` |
| POST | `/api/v1/orgs/:id/review/corrections/:cid/dispute` |

## passkeys

| Method | Path |
|---|---|
| POST | `/api/v1/auth/passkey` |
| POST | `/api/v1/auth/passkey/options` |
| DELETE | `/api/v1/me/passkey` |
| GET | `/api/v1/me/passkey` |
| POST | `/api/v1/me/passkey` |
| POST | `/api/v1/me/passkey/options` |

## phone

| Method | Path |
|---|---|
| POST | `/api/v1/auth/phone/finish` |
| POST | `/api/v1/auth/phone/start` |

## planDecisions

| Method | Path |
|---|---|
| GET | `/api/v1/plans/:id/decision` |
| POST | `/api/v1/plans/:id/decision` |
| POST | `/api/v1/plans/:id/decision/:roundId/${action}` |
| DELETE | `/api/v1/plans/:id/decision/:roundId/answers` |
| PUT | `/api/v1/plans/:id/decision/:roundId/answers` |
| POST | `/api/v1/plans/:id/decision/:roundId/confirm` |

## planRecovery

| Method | Path |
|---|---|
| GET | `/api/v1/plans/:id/changes` |
| POST | `/api/v1/plans/:id/changes/seen` |
| GET | `/api/v1/plans/:id/recovery` |
| POST | `/api/v1/plans/:id/recovery` |
| GET | `/api/v1/plans/:id/recovery/:rid` |
| POST | `/api/v1/plans/:id/recovery/:rid/cancel` |
| POST | `/api/v1/plans/:id/recovery/:rid/confirm` |
| POST | `/api/v1/plans/:id/recovery/suggest` |

## practical

| Method | Path |
|---|---|
| GET | `/api/v1/admin/practical-facts` |
| PATCH | `/api/v1/admin/practical-facts/:id` |
| GET | `/api/v1/admin/practical-health` |
| POST | `/api/v1/discover/shortlist` |
| GET | `/api/v1/events/compare` |
| GET | `/api/v1/organize/events/:id/practical` |
| PUT | `/api/v1/organize/events/:id/practical` |

## providerStatus

| Method | Path |
|---|---|

## savedSearches

| Method | Path |
|---|---|
| GET | `/api/v1/me/saved-searches` |
| POST | `/api/v1/me/saved-searches` |
| DELETE | `/api/v1/me/saved-searches/:id` |
| PATCH | `/api/v1/me/saved-searches/:id` |
| GET | `/api/v1/me/saved-searches/:id/matches` |

## Confirmation and retries

Each authenticated Concierge turn has its own run ID. Continuing an unanswered proposal cancels that proposal. Pass the new ID to `POST /api/v1/concierge/:runId/confirm` with the selected action indexes. Identical retries replay the stored receipt. A different selection cannot reuse that receipt. Review again after HTTP 409 `proposal_changed` when a source changes, is withdrawn or the 30-minute window expires.

For a matched capture, echo the revision included in the preview. HTTP 409 `stale` supplies a refreshed preview. Do not auto-confirm it. Cancelled sources cannot be added. Re-adding the same occurrence through `POST /api/v1/plans/:id/items` returns the existing item ID with HTTP 200. A newly created item returns 201.

## Private search retries and AI allowance

For `POST /api/v1/me/saved-searches` send one optional UUID in `Idempotency-Key` per confirmed action. Reuse it with the same body after a transport failure. Creation returns 201. An identical retry returns 200 with the current search. A changed body returns 409 and a deleted search returns 410 while the receipt exists. A malformed key returns 400. Rate limits still apply. The worker removes receipts older than 48 hours. After that window re-read the member's searches before seeking new confirmation.

Use `GET /api/v1/me/saved-searches` to read the account's current searches. A result includes `id`, `status`, `revision`, `alerts`, `scope`, `expires_at`, `created_at` and a current match count. The scope covers city, category, attendance, a rolling window and either free-only or a price cap. Sending the search text, personal filters or exact dates as additional fields fails validation.

`PATCH /api/v1/me/saved-searches/:id` accepts an optional positive `revision`. Pass the last reviewed revision when editing. Scope edits advance it. Pause and expiry changes leave it unchanged. Omitted fields are preserved under the row lock. Explicit nulls clear optional fields. A stale edit returns 409 `search_changed` and a missing or foreign search returns 404. Use `DELETE` on the same path to stop and remove a search.

`GET /api/v1/me/saved-searches/:id/matches?revision=2&offset=0` rechecks ownership, expiry, the stored time window, publish state, public visibility, stale flags and current blocks or mutes. Paused and silent searches can be opened manually. The response has `Cache-Control: no-store`, the current `search`, up to 20 public `events` with attendance options and a nullable `nextOffset`. Offset and revision are optional. Use the returned offset for the next page. A missing or foreign search returns 404, a changed revision returns 409, and expiry returns 410. Invalid query fields return 400. Never widen the search or replay cached results on an error.

The worker locks each active search before evaluating candidate publications. It skips suspended accounts and locked rows, scans in pages of 200 and considers at most 50 eligible events per search per run. A followed series suppresses overlapping notifications. New `saved_search.match` notifications contain only `searchId` and `count` and are in-app only. Read the matches endpoint on open. Legacy inbox responses strip historical titles and event IDs from this kind. No new MCP operations or scopes were added.

Authenticated `GET /api/v1/me/ai-usage` returns private, uncached `used`, `limit`, `remaining` and `windowHours` (24). Counts exclude local refusals. Available calls do not guarantee a configured provider or override shared limits.

## Organizer publication

The first-party web editor posts an empty object to `/api/v1/organize/events/:id/publication-review` for a saved organizer draft. The response contains `event`, `options`, approved current `facts`, up to five `candidates`, an opaque `review` and `expiresAt`. Keep the token in memory and out of URLs and logs. Review creation has a per-user limit of 120 per hour. Source text and links are presented for permission review. The app cannot certify ownership.

Only after explicit confirmation, POST `{"review":"<opaque value>","rightsConfirmed":true}` to `/api/v1/organize/events/:id/publish`. The token belongs to one editor and draft. The server rechecks membership and email eligibility, public links, source, options, approved facts and duplicate candidates under transaction locks. A missing confirmation returns 400, an unauthorized review or unavailable draft returns 404, and a changed or expired snapshot returns 409. Refresh and review again. Historical invalid URLs require correction. The first-party editor must refresh after deployment if it still attempts an empty publish request.

The review lasts 15 minutes. Retrying an accepted review during receipt retention reports the currently published event with `replayed` set to true. Replaying after cancellation cannot publish again. The audit records the editor, event, reviewed revision, digest, permission confirmation and candidate count without copying draft text, addresses, review tokens or source URLs. The existing two-day cleanup covers the opaque receipts. This route does not authorize provider imports, agent writes or publication of social drafts.

## Development demo access

`GET /api/v1/auth/methods` reports `demo` only for an available shared member in a designated development or test database. The corresponding `POST /api/v1/auth/demo` accepts no role selection. Suspended, staff, organization and group leadership accounts are ineligible. Ordinary signup cannot claim the reserved demo domain. Existing access is rechecked for the reserved member. One-click entry is absent in production.

The [role and vault reference](https://github.com/open-group-ai/openpride/blob/develop/Demo%20Credentials.md) describes the operator-only seed. Role passwords belong in the development vault. Never return them through the API. Treat shared activity as visible to other testers.

### RSVP capacity

A successful `POST /api/v1/events/:id/rsvp` returns `status`, `going_count` and `waitlist`. The counts reflect the transaction after any waitlist promotion. Cancelling a confirmed place can leave the event full. An idempotent replay returns its saved response, which can predate the counts. The web detail page applies available totals immediately and then refreshes the event.

### Travel in a shared plan

The web client sends a timed note to `POST /api/v1/plans/:id/items`. It converts both local times in one selected zone to instants and sends `kind` set to `note`, a route in `note`, and `startsAt` and `endsAt`. The client rejects skipped local times and arrivals at or before departure. The plan response uses `starts_at` and `ends_at`. Plan members can read the route. Calendar downloads omit the note.

[Database coverage](https://github.com/open-group-ai/openpride/pull/473) includes an overnight journey, refusal of a write from outside the plan, calendar privacy and a watched event whose time zone alone changed. [Organizer checks](https://github.com/open-group-ai/openpride/pull/475) distinguish Bristol Pride Day from its wider festival. The staff list has seven research drafts. Matching a date never publishes a listing.
