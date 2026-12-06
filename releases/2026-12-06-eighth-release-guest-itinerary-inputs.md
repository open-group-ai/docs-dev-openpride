# Eighth production release: guest itinerary inputs (2026-12-06)

Task: OP-EVO-2026-12-06-02 B1, the guest path.
Release: PR open-group-ai/openpride#16, merged to main as `fd5adbf`, from develop `e17e0f6`, `3b0c1c2` and `77bccc2`. No migration.

## Delivered
- **API:** `GET /api/v1/events` accepts `startAfter` and `startBefore` (HH:MM):
  - they are compared with each event's own local wall-clock time (`starts_at AT TIME ZONE e.timezone`);
  - a window past midnight wraps: `22:00`–`02:00` matches 23:30 and 01:00;
  - malformed values are ignored. The value is validated by a strict regex and bound as a parameter.
- **Web Discover:**
  - start-time window inputs, labelled "Depois das / Antes das" in PT, "Starts after / Starts before" in EN, and "Después de / Antes de" in ES;
  - an explicit time-zone selector for reading dates. It defaults to the browser's zone, and the app never asks for location permission;
  - a "Why these appear" line built only from the filters the visitor chose (city, dates and zone, window, budget, stated accessibility), with a reminder that anything the source doesn't state appears as unknown;
  - the budget hint says events without a stated price are included and marked;
  - with no filters, a guest hint explains that an account is only needed to save a private plan, follow or collaborate.
- **Unknowns stay unknown:**
  - when the source gives no price, cards and the event page show "Price not stated" instead of "Paid";
  - the event page always shows the accessibility row, with "Not stated by the organizer — check before you go" when the source says nothing.

## Verification
- `discovery-window.db.test.ts`: local time across zones, wrapping past midnight, and invalid or injection-shaped input ignored. `moderation-shifts.db` is also green.
- Dev guest QA 22/22 with synthetic labelled events, no account, at 1440 (pt-PT) and 390 (en):
  - the window keeps only the evening event, and the why-line is shown;
  - the sourced event is reached in 3 interactions (city, window, open event), and shows the calendar (.ics) link, the source link and accessibility as not stated;
  - no horizontal scroll, and axe WCAG 2.2 AA clean on Discover and the event page;
  - events deleted afterwards.
  - During review the window labels were changed twice: first because they duplicated the date labels, then because they wrapped.
- Production `fd5adbf`:
  - `prod4` 14/14;
  - API window checks on real inventory: the wrap window returns 0 and invalid input is ignored;
  - Discover with a window at 1440 and 390: axe clean, no horizontal scroll, why-line shown.

## Not done in B1
- The in-app alert history filter.
- iOS parity, which needs an iOS build and a physical device for VoiceOver.
- The data model has no "unknown" age value: age defaults to "All ages".
