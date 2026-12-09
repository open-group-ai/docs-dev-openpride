# Production release: Before you go practical facts, compare and needs shortlist (2026-12-09)

Task: OP-EVO-2026-12-09-01, pass 1 (accessible discovery; the guideline 2.1 part is still pending — see below).
Release: open-group-ai/openpride#86 (feature), #87 (320 px reflow fix), release PR #88. Production revision `ee90c35`, migration `0023_practical_facts.sql`.

## Delivered
- **Practical facts per event** (`event_practical_facts`):
  - six fields: step-free entry, accessible toilet, seating, quiet space, captions, sign language interpretation;
  - each fact has a value (yes, no or partial), a note of up to 200 characters, an optional https source, an observed date and an expiry;
  - facts become stale after 180 days;
  - review states: pending, approved, disputed, withdrawn.
- **Organizer editor** in the event editor. Only changed fields are sent. A change to a fact that a moderator already decided goes back to pending. Tags sync only for approved "yes" facts, and every save is audited.
- **Moderator review** in the admin Practical tab, plus a health view. Disputed and withdrawn facts never show as confirmed.
- **Provenance:**
  - venue facts come only from the event's linked place and are labelled "venue only";
  - a legacy accessibility tag counts only when the organizer has no fact for that field.
- **Before you go panel** on event detail:
  - one status per field (confirmed, partial, not available, venue only, stale, conflicting or unknown) with its source and date;
  - when a detail is uncertain, the next step is to contact the organiser.
- **Compare** (`/compare`):
  - up to 3 published events side by side;
  - the tray holds only event ids, in sessionStorage;
  - unpublished or unknown ids are reported as unavailable.
- **Needs shortlist** (Concierge → Shortlist, linked from Explore):
  - rules only;
  - works for guests;
  - rate limited;
  - needs are sent only in the request body, are never stored, and never go into URLs, logs, analytics, notifications or model prompts.
- **Analytics events:** `practical_source_opened`, `compare_opened`, `shortlist_shown` and `shortlist_saved`. These record no needs.
- **Kill switch:** feature flag `practical_facts`.
- **Languages:** EN, PT-PT and ES.
- **320 px reflow** (#87): in Spanish, the header's "Iniciar sesión" overflowed by 17 px and the sign-in prompt by 41 px. Below 360 px the header sign-in now shows as an icon, with its text kept as the accessible name, and the prompt buttons wrap.

## Scope decisions
- **Shortlist ranking:** the shortlist is deterministic. Concierge model inference is not used for it, because needs must never enter model prompts.
- **No inference:** no disability or identity is inferred, and nothing is booked or RSVP'd automatically.

## Verification
- **Tests:**
  - `practical.db.test.ts`: 4/4, including a regression test for the blockers found in the independent review (withdrawn or disputed facts shown as confirmed, an organizer save re-approving disputed facts, compare remove);
  - CI (`affected` and CodeQL) green on #86, #87 and #88.
- **Dev API journey** (`e985f75`), synthetic `@openpride.invalid` organizer and second user, both deleted afterwards: 18/18 checks pass:
  - organizer PUT and GET;
  - a non-editor gets 404;
  - an http source is rejected, and so is an unknown field;
  - a draft is not exposed through compare;
  - a non-moderator gets 403 on health;
  - a guest can use compare, and more than 3 ids returns 400;
  - event detail includes `practical`;
  - a guest shortlist returns 200 with `source: rules`;
  - the shortlist rejects extra keys and empty needs.
- **Browser matrix** (Playwright, against the dev API): event detail, compare and shortlist at 320, 390 and 1440 px, in light and dark, in EN, PT-PT and ES. 54/54 pass, with no console errors, no horizontal overflow and no raw i18n keys. axe (WCAG 2 A/AA) at 390 px found no serious or critical violations.
- **Production** (read-only):
  - `readyz` is ok at `ee90c35` and migration 0023 is applied;
  - compare with no ids returns 400, and an unknown id returns 200 marked unavailable;
  - a guest shortlist returns 200;
  - an anonymous request for admin health returns 401;
  - `/compare` and `/concierge?tab=shortlist` return 200.

## Not done / follow-ups
- **Production has no facts yet:** it has 0 published events, so no real organizer or venue facts exist there.
- **Event detail legacy tags:** the Accessibility row still shows raw tags such as `step_free_unconfirmed`, an issue that predates this release.
- **Native views:** iOS and Android Before you go views (OP-IOS-016, OP-AND-F01).
- **Apple guideline 2.1** (OP-IOS-001): needs a physical-device recording of build 202612060001 through the internal TestFlight review group, a Resolution Center reply and corrected App Review Notes.

## Addendum — pass 2 (2026-12-09)
- **Web** (production `7f0dc1e`, release PR #92): event detail and place access lists no longer show raw machine tags such as `step_free_unconfirmed` (#91). On dev, 2 events and 1 place in EN, PT-PT and ES (9 page checks) showed no raw tokens.
- **iOS:** [openpride-ios #8](https://github.com/open-group-ai/openpride-ios/pull/8) (develop `34e4f6a`) adds Before you go to event detail.
  - Simulator results: `OpenPrideTests` 112/112, and `BeforeYouGoUITests` 4/4 in light and dark at default and AX XL text sizes.
  - Not verified: iPad layout and a physical device.
- **Android:** [openpride-android #4](https://github.com/open-group-ai/openpride-android/pull/4) (develop `6c3d100`) adds Before you go to the event screen.
  - Unit tests 33/33.
  - On the op35 emulator, each row is read by TalkBack as one item, and dark mode at font scale 2.0 shows no truncation.
  - Host fix: the emulator could not start until the `ubuntu` user was added to the `kvm` group.
- **App Review:**
  - The live Notes no longer claim AgendaLX (written through the App Store Connect API and read back).
  - The reviewer account signs in on production with the `member` role.
  - The response draft now discloses the Concierge AI assistant.
  - The physical recording and the Resolution Center reply are still outstanding.
