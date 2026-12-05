# Release 2026-12-05 (2) — connectors, analytics, recurring QA (main 2ea4dce)

| | |
|---|---|
| Task | OP-EVO-2026-12-05-01, second pass |
| PR | https://github.com/open-group-ai/openpride/pull/2 (develop → main, merge `2ea4dce`) |
| Production | https://openpride.run, revision `2ea4dcea9167`; migrations 0001–0004 |
| Dev | https://dev.openpride.run, revision `3658c4f` |
| iOS | openpride-ios `develop` `a723de4`: 47/47 XCTest on mac128. Not submitted (App Store blocked). |

## Delivered
- **OP-EVO-015** — calendar and maps connectors:
  - Private, revocable calendar subscription feed (only a hash of the token is stored; rotate and revoke).
  - Google Calendar, Apple Maps, Google Maps and OSM links on event and place pages.
  - Web Push (VAPID keys only in `/etc/openpride/{dev,prod}.env`). Lock-screen text is generic, and only known push-service endpoints are accepted.
- **OP-EVO-017** — privacy-safe analytics:
  - Aggregate `analytics_daily` table with no user id, IP, user agent or free text.
  - Allowlisted taxonomy; DNT/GPC respected; synthetic accounts excluded; signed-in members counted only with the usage-statistics consent.
  - Funnel events are counted server-side only. Admin Analytics tab.
- **OP-EVO-019** — `openpride-qa.timer` on prod-public-eu-01, every 4 h (`deploy/qa/`): signed-in synthetic journey on dev (accounts deleted afterwards) and read-only production smoke.
- **OP-WEB-001** — Concierge organize_event opens the organizer draft prefilled (never published automatically).
- **OP-WEB-002** — `aria-current="page"` on the active Explore tab.
- **iOS**:
  - Shared-passport viewer; add-to-plan from event and place pages.
  - EventKit mapping tests and a permission-denied message with a Settings link.
  - iPad layout and 10 iPad screenshots (`docs/screenshots/ipad/`).
  - Home reload after session restore; event times shown in the event's time zone (matching web).

## Verification
- CI on PR #2 green (CodeQL, affected); 0 open code-scanning alerts. API tests 27/27; web and api typecheck; web build.
- Dev: calendar feed create, fetch, revoke → 404; push key served; non-push endpoint refused; browser beacons recorded per route group; signed-in browser checks at 1440 and 390 with 0 console errors; QA timer first run dev 30/30, prod 20/20.
- Production (`2ea4dce`):
  - Read-only smoke 20/20.
  - Temporary-account connectors check 10/10, then the account was deleted. Browser checks used `DNT: 1`, so production analytics stays at 0 rows and no QA users remain.
  - Signed-in browser checks of calendar, notifications, event, cities, discover and concierge at 1440 and 390: HTTP 200, 0 console errors, no horizontal scroll.
  - Registry: calendar_feed and web_push available; apple_push and apple_sign_in not_configured; OpenParty writes unavailable; OpenMedia non-health capabilities not_configured.

## Web Push delivery (verified after release)
- `deploy/qa/push-verify.mjs` subscribed to Mozilla autopush (updates.push.services.mozilla.com) with a fresh P-256 key, registered the subscription with OpenPride and triggered the test push. On dev and production the provider returned 201; the push was received over the autopush WebSocket, decrypted (aes128gcm), then unsubscribed and the account deleted. Automated Chrome refuses push registration, so the browser service-worker display path (`sw.js`) is not exercised by automation.

## Not verified / open
- Web Push: the service-worker notification display in a real browser (delivery and encryption are verified).
- **iOS:** calendar write and the permission-denied alert can't be granted in automated tests. Add-to-plan was verified against the API and in screenshots, not tapped through. iPad screenshots are portrait only.
