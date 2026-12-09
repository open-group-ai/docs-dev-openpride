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

## Addendum — pass 2 (2026-12-09, prod `c4c6232`)

Shipped through develop → main:
- [#110](https://github.com/open-group-ai/openpride/pull/110) online-only geography;
- [#111](https://github.com/open-group-ai/openpride/pull/111) Concierge;
- [#112](https://github.com/open-group-ai/openpride/pull/112) Eventbrite;
- [#113](https://github.com/open-group-ai/openpride/pull/113) withdrawals;
- [#114](https://github.com/open-group-ai/openpride/pull/114) also-online;
- [#115](https://github.com/open-group-ai/openpride/pull/115) series options;
- [#116](https://github.com/open-group-ai/openpride/pull/116) city-list fix;
- release [#117](https://github.com/open-group-ai/openpride/pull/117).

Migrations 0026–0028 are additive.

- **Online-only events.** City and country are nullable (`events_geo_pair`, `events_online_no_place`). An online-only occurrence always carries its online option and can never have an in-person one. Only clients that send `x-op-geo: optional` see these events, so older venue-assuming clients never receive a null city. JSON-LD uses `VirtualLocation`, and ICS `LOCATION` is "Online".
- **Concierge.** It reads the mode, an evening hour and "my time" (en, pt, es). The viewer zone is used only for that request and is never echoed back. It makes at most one named relaxation (`any_time` or `any_price`). If "my time" is asked without a zone, it reports `missing: timezone`.
- **Eventbrite organization connector (batch C).**
  - Read-only, with continuation pagination (at most 10 pages). An incomplete listing never withdraws events.
  - Jittered retry. A 401 or 403 pauses the source (`eventbrite_auth_paused`); a 429 honours Retry-After.
  - Unlisted, invite-only, password-protected and non-public-URL events are counted but never staged. Only `online_event` counts as online evidence.
  - Capability: **not_configured**. There is no organization-authorized token, so no live import was run.
- **Withdrawal history.** `event_option_withdrawals` keeps public facts only. Detail returns `withdrawn_options`, and a member's choice reads `withdrawn`, which is different from "never supplied". A re-added option continues its revision.
- **Also look online.** `alsoOnline=true` on a city search adds events that offer an online option, marked `remote`. On the web this is a separate section, and Back restores the search. Remote cards never show the host's venue as a place to go.
- **Per-date options.** Options live on each occurrence. `scope: 'future'` applies them to this date and later editable dates in the series, and skips (and reports) dates that don't fit.
- **Plan privacy evidence.** Two members on one plan choose different options. Neither choice appears in the plan view, plan ICS, public detail or the other member's export. Racing first writes return 200 and 409, leaving one choice.
- **Link policy parity.**
  - Chrome MV3: merged in [openpride-chrome-extension#3](https://github.com/open-group-ai/openpride-chrome-extension/pull/3), with 39/39 URL and 9/9 text vectors.
  - iOS: [openpride-ios#9](https://github.com/open-group-ai/openpride-ios/pull/9) is open and **not compiled**, because there is no Swift toolchain or CI. It needs an Xcode build and test run.
  - Android: see the Drive log.

### Verification
- **Tests:** attendance.db 10/10, eventbrite.db 6/6. The imports, agendalx, connectors and unit suites are green, and CI is green on every PR.
- **Dev journey** (`07f4821`): 16/16 on synthetic accounts, covering online-only gates, withdrawal, also-online, series scope, Concierge "my time", and Eventbrite 422 `provider_not_configured`.
- **Headless QA matrix:** 18/18 combinations at 320/768/1440 px × light/dark × en/pt-PT/es. Zero serious or critical axe violations, no horizontal overflow, no console errors. Back restores the search.
- **Bug found and fixed:** the matrix caught a Discover crash. A null-city group in `/api/v1/cities` broke the page, and #116 fixed it before prod.
- **Cleanup:** synthetic dev data removed (0/0/0).
- **Prod** (read-only):
  - migrations 0026–0028 are applied and the DB is OK;
  - the city list has no null rows;
  - `alsoOnline` returns an honest empty result with `remote` flags;
  - anonymous options and Eventbrite writes return 401;
  - `/discover` returns 200.
- **Browser:** headless Playwright again (same reason as pass 1). Production inventory is still empty.

### Still open
- Eventbrite live proof needs an organization-authorized token.
- The iOS link policy needs an Xcode build.
- The native iOS and Android attendance panel and private choice are not built.
- Batch E live proof needs a real online session.
- The importer does not yet withdraw an option when a provider drops `online_event`.
- Saved items and plans may still hand an online-only event to an older native client.

## Pass 3 addendum (prod `634e60a`)

### Shipped
- **Importer withdrawal** ([openpride#119](https://github.com/open-group-ai/openpride/pull/119), release [#120](https://github.com/open-group-ai/openpride/pull/120)):
  - When a provider explicitly stops offering a mode (Eventbrite `online_event: false`, via `Row.deniedModes`), only OpenPride's imported option for it is withdrawn, with history. Members who chose it see "withdrawn". Organizer-entered options are never touched.
  - An online-only event that gains a venue gets the source city back, as required by the `events_online_no_place` constraint.
  - Rolling back the batch restores both the option and the online-only place.
- **Discover:** a compact format control (Any / In person / Online / Hybrid radio group) sits directly after the dates. It replaces the select.
- **Tests** ([openpride#121](https://github.com/open-group-ai/openpride/pull/121)):
  - migrations 0025–0028 replayed twice leave the data unchanged;
  - a private event refuses a choice and hides its detail;
  - account deletion removes the private choice.
- **Native parity:**
  - Android: [openpride-android#6](https://github.com/open-group-ai/openpride-android/pull/6) adds the Ways to attend panel and private choice, with 25 focused JVM tests; unit CI green.
  - iOS: [openpride-ios#9](https://github.com/open-group-ai/openpride-ios/pull/9) (link policy, 118/118 unit tests) and [#10](https://github.com/open-group-ai/openpride-ios/pull/10) (Ways to attend and private choice, 137/137) were built and tested on mac128 with Xcode 27.2 on an iPhone 18 Pro simulator.
  - Both native apps send `x-op-geo: optional`.
- **Old-client audit:** event `city` is optional in both the iOS and Android models. Only the city list requires it, and it excludes null since #116. Online-only saved items and plans therefore decode safely on older builds.

### Verification
- **API tests:** eventbrite/imports/agendalx/attendance 27/27, and attendance 11/11. CI green on every PR.
- **Dev** (`6425c60`): journey 16/16 and UI matrix 18/18. The matrix now also checks the format control: its placement after the dates, keyboard arrow selection, reset to Any, axe and overflow.
- **Prod** (`634e60a`): health OK. The Discover bundle contains the format control, and keyboard selection sets `attend=online`. Anonymous Eventbrite import returns 401.

### Still open
- **Eventbrite live proof:** no organisation-authorized token. Nothing among the service account's 2,120 vault items matches.
- **Batch E live proof:** needs real inventory and a consented pilot.
- **Native release builds:** not done. The new native screens have not been checked by hand on a device (VoiceOver/TalkBack, Dynamic Type) against a live hybrid event.

## Pass 4 addendum: measurements and native accessibility
- **Prod lab measurements** (`634e60a`, median of 5 loads, mobile throttled):
  - Home on mobile: LCP 2.12 s, CLS 0.028.
  - Discover (online) on mobile: LCP 2.41 s, CLS 0.002.
  - Discover on desktop: LCP 1.08 s.
  - Search p95: 315 ms (n=40, 0 errors).
  - These are lab numbers on an empty inventory, not field data.
- **Android** ([openpride-android#7](https://github.com/open-group-ai/openpride-android/pull/7)): Accessibility Test Framework 4.1.1 reports 0 errors and 0 warnings on the Ways to attend panel and the event screen, at font scale 1.0 and 2.0 (API 35 emulator, dev hybrid event, signed in). The choice rows act as radio buttons and are 48 dp tall.
- **iOS** ([openpride-ios#11](https://github.com/open-group-ai/openpride-ios/pull/11)): the `performAccessibilityAudit` XCUITest passes at default size and AX XXXL, signed out and signed in. The only exclusion is clipping of the system navigation-bar title. One fix: the choice list's accessibility identifier was copied onto its children.
- **Still open:** VoiceOver and TalkBack passes by a person on a device, native dark-mode contrast, the Eventbrite token, the live pilot and store releases.

## Pass 5 addendum: native dark mode and option states
- **Android** ([openpride-android#8](https://github.com/open-group-ai/openpride-android/pull/8)): dark mode, the withdrawn notice and the changed-option notice are covered by instrumented tests. The lowest contrast measured from screenshots is 6.6:1. The top-bar title now wraps to 2 lines, and from font scale 1.5 the bottom bar shows icons only.
- **iOS** ([openpride-ios#12](https://github.com/open-group-ai/openpride-ios/pull/12)): the accessibility audit passes in light and dark, at default size and AX XXXL, for the panel, the withdrawn state and the changed-option state. Contrast measured 5.9–21:1. The pt-PT label is now "Penso ir em pessoa", so it no longer breaks mid-word at AX XXXL.
- **Copy parity:** web and Android pt-PT still say "Penso ir presencialmente". Align them in the next change to either.
- **Still open:** VoiceOver and TalkBack passes by a person on a device, the Eventbrite token, the live pilot and store releases.
