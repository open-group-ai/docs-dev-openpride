# Production release: recurring series import, explicit price status and private series follows (2026-12-09)

Task: OP-EVO-2026-12-09-02, pass 1. Web and API only; native clients, the Google Calendar adapter and series alert delivery are pending (see below).
Release: open-group-ai/openpride#96 (feature), #97 (nearest eligible date), #98 (copy), release PR #99. Production revision `c1b8d6e`, migration `0024_series_price_follows.sql`.

## Delivered
- **Bounded calendar recurrence** (`apps/api/src/lib/icsRecurrence.ts`):
  - RRULE with DAILY, WEEKLY or MONTHLY frequency, INTERVAL, COUNT or UNTIL, BYDAY (including ordinals) and BYMONTHDAY;
  - RDATE and EXDATE;
  - RECURRENCE-ID overrides and cancellations;
  - revisions ordered by SEQUENCE, then DTSTAMP and LAST-MODIFIED;
  - all-day dates, and DST gaps and overlaps;
  - hard limits: 2000 components, 5000 iterations and 200 slots per series. Anything over a limit is held for review, never truncated silently.
- **Privacy:** only allow-listed properties are read. Attendees, organizers, alarms and conference links are dropped. PRIVATE and CONFIDENTIAL events are withheld.
- **Slot identity:** each date is keyed `UID#<original UTC start>`, so a moved date updates in place and a cancellation changes status exactly once.
  - A legacy bare-UID row is adopted only when it holds the same slot; other legacy rows are flagged for review.
  - If any date in a series needs review, the whole series waits for review.
- **Safe commits:**
  - each commit re-plans and compares the preview digest; a stale preview returns 409 `stale_preview` with a refreshed preview;
  - per-series advisory locks and a unique `(series_id, original_start)` index make concurrent replays safe.
- **Explicit price status** (`free` / `paid` / `unknown`):
  - a trigger keeps `is_free` in step;
  - the backfill is by provenance: imported events are unknown unless they came from an AgendaLX batch;
  - the free filter and budget filters never match an unknown price;
  - the web shows "Check price" when a price is neither free nor stated.
- **Series on event detail:**
  - up to 5 other eligible dates, with "Show more" using cursor pagination through `GET /api/v1/series/:publicId/dates`;
  - each date keeps its existing event URL;
  - hidden, private, stale and past siblings are excluded from every field;
  - a cancelled date offers the eligible date nearest to it.
- **Private series follows** (`PUT`, `PATCH`, `DELETE` and `GET /api/v1/me/series-follows`):
  - idempotent; mute and unmute;
  - never public: no follower counts or identities, and responses are `no-store`;
  - included in the data export and removed on account deletion;
  - My Life → Saved shows a Following list.
- **Languages:** EN, PT-PT and ES.

## Verification
- **Tests** (isolated DB, serial):
  - `recurrence.db.test.ts`: 10/10, including the Lisbon fixture (replay, order and revision independence), privacy stripping, rules, DST, leap day, overflow, the price matrix, the commit → move → cancel → older revision → rollback journey, stale preview, concurrent replay, legacy adoption, price filters, series dates and follows, and the nearest eligible date;
  - the affected set of 19 files: 69/0;
  - `unit.test.ts`: 6/6;
  - CI (`affected` and CodeQL) green on #96, #97 and #98.
- **Dev API journey** (`7e3d5b0`): 26/26. It used a synthetic demo series (5 weekly dates, one cancelled) and two synthetic `@openpride.invalid` accounts, deleted afterwards.
  - Guest: event detail includes the series and the opaque id; dates page without overlap; a bad cursor returns 400 and an unknown series 404; the cancelled date offers the nearest date; following is refused with 401.
  - Member: follow is idempotent; the list is `no-store`; the viewer flag is set; another user sees nothing; mute and unmute work; the export includes follows; unfollow is idempotent.
  - The public detail shows no follower identity or count, and the free filter returns only free events.
- **Existing dev journey** (`journey-dev.mjs`): 30/30.
- **Browser matrix** (headless Chromium against dev): event detail in EN, PT-PT and ES at 320, 390 and 1440 px, in light and dark, 54/54 checks, with no raw i18n keys, no horizontal overflow and no console errors.
  - The signed-in journey also passes 8/8: follow (`aria-pressed`), the Following list in My Life, mute, unfollow, the cancelled date's nearest-date notice, and cleanup.
- **Dev backfill:** 1 imported OpenParty event is `unknown`, 6 organizer events are `free` and 1 is `paid`; no row is free with `is_free` false.
- **Production** (read-only): `readyz` is ok at `c1b8d6e` and migration 0024 is applied; the free filter (0 events) and budget filter return 200; an unknown or malformed series returns 404; an anonymous follow list returns 401; `/`, `/discover` and `/me/saved` return 200; the standing `smoke-prod.mjs` passes 20/20.

## Not done / follow-ups
- **Native clients:** iOS, Android and the Chrome extension do not have series dates, follows or "Check price" yet.
- **Google Calendar adapter:** not built. ICS is the only recurrence source.
- **Series alerts:** follows store `alerts` and `muted`, but no notification is sent for series updates yet.
- **Concierge:** it exposes `price_status` in search, but there is no series-aware flow.
- **Production data:** production has 0 events, so no real series exists there yet.
- **Pre-existing test failure:** `test/captures.db.test.ts` fails on unmodified develop (timezone null). It is unrelated to this change.
