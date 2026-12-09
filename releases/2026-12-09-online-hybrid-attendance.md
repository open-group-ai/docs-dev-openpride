# Production release: meeting-link safety and ways to attend online or in person (2026-12-09)

Task: OP-EVO-2026-12-09-03, pass 1 (batches A and B; batches C–E are pending, see below).
Releases: open-group-ai/openpride#104 → release #105 (prod `3b6bd58`), #106 → release #107 (prod `4fdf25e`, migration `0025_attendance_options.sql`).

## Delivered

### Batch A: link and time integrity (#104)
- **Meeting-link policy v1** (`packages/shared/src/linkPolicy.ts`, synthetic vectors in `linkPolicy.vectors.json`):
  - classification is lexical only, and links are never fetched;
  - it recognizes Zoom, Meet, Teams (including hash routes), Webex, Jitsi, shorteners, nested or encoded links, and credentials in the query or fragment.
- **Where room links are refused:**
  - capture check, capture PATCH and confirm, and Concierge return 422 `meeting_link` with the hint "Use the public event page". Concierge refuses before any AI call or storage;
  - source imports hold the item as `private_access_held` with its text blanked;
  - the web capture form clears the field locally.
- **Fetching:** safeFetch is https-only, checks `allowUrl` on every redirect hop, and drops partial or truncated bodies.
- **Time handling:**
  - instants from structured sources are preserved;
  - an ambiguous or unknown city zone marks the time as uncertain instead of guessing;
  - JSON-LD online and hybrid events no longer require a venue.
- **Capture test fixture:** it now seeds and cleans its own city, which fixes the failure when no city is seeded.

### Batch B: options and private choice (#106)
- **`event_attendance_options`:** one row per mode per event (`in_person`, `online`). Each option holds:
  - registration: walk-in, required or none;
  - an https public action URL, checked against link policy v1;
  - a cutoff with its time zone;
  - price status and language;
  - status: scheduled or cancelled.

  Organizers edit options with `PUT /api/v1/organize/events/:id/attendance-options`, which is audited and bumps the revision when an option changes. Event detail and search expose `format` (derived) and `attendance_options`.
- **Discovery:**
  - `attend=online|in_person|hybrid` filters on the same option, so language and price must match that option;
  - `basis=viewer&tz=…&fromDate&toDate` is an opt-in viewer-zone window: half-open and DST-safe. The response reports `time_basis`;
  - results are ordered by `starts_at, id`.
- **Private choice:**
  - `GET`, `PUT` and `DELETE /api/v1/me/event-options/:eventId` use `Cache-Control: private, no-store`, revision checks (409 on conflict) and the errors `option_unavailable` and `option_cancelled`;
  - when the host changes the chosen option, the member sees the exact list of changes;
  - the choice is included in the account export and in deletion;
  - the host never sees it, and nothing is reserved.
- **Web:**
  - a "Ways to attend" panel on event detail, with the private choice;
  - an organizer editor in Manage event;
  - an attend select on Discover;
  - EN, PT-PT and ES.
- **Cache headers:** the global `no-store` hook now respects a Cache-Control header the route sets itself.

## Verification
- **Tests on the isolated DB** (port 55497):
  - linkPolicy 4/4;
  - linkTimeIntegrity 11/11;
  - captures.db 8/8;
  - attendance.db 2/2;
  - affected DB suites (discovery-window, recurrence, practical, plan-continuity, workflow-confirmation, captures, attendance) 29/29;
  - API and web typecheck clean, web build passes;
  - CI (`affected` and CodeQL) green on #104–#107.
- **Dev journey** (`526cb46`), with a synthetic host and reader and a demo event, all deleted afterwards (0 users and 0 events left): 14/14 checks pass:
  - an organizer room link is refused without echoing it;
  - a non-organizer gets 403;
  - a hybrid save works;
  - a Bangkok viewer-zone search finds the 19:30 Lisbon event on 29 March;
  - same-option filtering works;
  - a private choice is saved with `private, no-store`;
  - a stale revision returns 409;
  - the host cannot read the choice;
  - after the host cancels, the reader gets the exact change `status scheduled→cancelled`;
  - the choice appears in the export, and DELETE works;
  - batch A refusals still apply.
- **Headless UI:** the event page at 390 px renders the panel, cancelled badge and private-choice copy, with no console errors and no room-link text.
- **Production** (read-only, `4fdf25e`):
  - migration 0025 is applied;
  - `attend=online` returns an honest empty list;
  - `basis=viewer` returns `time_basis: viewer`;
  - anonymous requests for the choice and the organizer endpoint return 401;
  - a meeting link returns 422 `meeting_link`;
  - `/discover` returns 200.
- **Browser:** headless Playwright was used instead of the owner's Chrome tab, because the spec allows only the existing active tab, and opening a tab or window would break that rule.

## Not done / follow-ups
- Online-only events still need a city and country; make them nullable.
- Per-date option overrides, plan-level receipts with two members choosing on one plan, and the concurrent-confirm receipt are not built.
- Concierge does not yet know about options.
- Native iOS and Android, and Chrome MV3: port link policy v1 and its vectors, the panel and the choice.
- Batch C: provider connector (Eventbrite or other). It needs authorized provider access.
- Batch D: the five-surface QA matrix.
- Batch E: live proof with a real online session. Production inventory is empty.
- Unknown `attend` values are ignored, the same as other lenient filters.
