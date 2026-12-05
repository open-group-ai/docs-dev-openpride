# Fourth production release — imports, activation, multimodal intake, partner overview (2026-12-06)

Task: OP-EVO-2026-12-06-01 §2.1 (imports), §2.2, §2.3, §2.4, §2.5 (gaps) and §5 (budgets).
Release: PR open-group-ai/openpride#4 → main `f898640` (develop `c1f550b`).

## Delivered
- **Source imports** (migration `0006`). Admins can import ICS, CSV or JSON from a licensed source.
  - Every import is previewed first: create, update, reschedule, cancel, unchanged, or skipped as past.
  - Publishing needs reviewed source terms. Each batch is recorded and can be rolled back with a stated reason.
  - Times are converted with the city's time zone, including daylight saving.
  - A failed fetch marks the source as failing.
- **Activation** (migration `0007`):
  - an optional, skippable welcome step that asks for no sensitive identity data;
  - city and topic follows;
  - a "For you" section that gives a reason for each event, based only on the member's explicit choices;
  - opt-in 24-hour reminders, and daily or weekly digests (in-app, plus email for verified addresses) that respect quiet hours;
  - unsubscribe takes a click, so mail link scanners can't trigger it;
  - the site picks the visitor's language from the browser.
- **Multimodal intake**. Organizers can create a draft from a poster image or PDF.
  - Files are checked by their actual bytes. Image metadata (EXIF/GPS, XMP, IPTC, comments, PNG text chunks, WebP EXIF/XMP) is stripped in pure JS. Nothing is stored.
  - PDF text is extracted with `unpdf`. A scanned PDF gets a `pdf_no_text` message asking for an image.
  - The browser shrinks images before upload, to at most 1600 px as JPEG.
  - Dictation uses Web Speech where supported, shows a clear listening state, and carries a privacy hint.
  - Each filled field shows the quote it came from. Fields without a quote are marked uncertain.
  - Poster times are kept as written, in the matched city's time zone.
  - Images are sent to the gateway as `{mime, data_base64}`, per the contract.
  - When model JSON fails validation, `ai_usage` records why, using field paths only.
- **Partner overview** (migration `0008`), at `/organize/orgs/:id/overview`:
  - next steps ordered by urgency;
  - measured totals: RSVPs, saves and daily view counts (aggregate only; bots, the organizer's team and prefetches excluded);
  - open corrections, a content calendar, and team history for owners and admins (metadata hidden).
- **Recurring drafts.** Events can be repeated weekly, every two weeks or monthly (1–12 dates). Each draft keeps the same local time across daylight-saving changes, and repeating again creates no duplicates.
- **Volunteers.** Organizers see a volunteer roster (display names only). Announcements and cancellations now reach volunteers too.
- **Safety and privacy:**
  - event pages show a trust badge;
  - Concierge conversation text and workflow step inputs are cleared after 180 days without activity, while receipts and audit records are kept; the privacy page says so.
- **Performance:** the main area reserves viewport height. Mobile CLS dropped from 0.22 to 0.002 on the city hub and from 0.23 to 0.017 on the event page. See `operations/performance-budgets.md`.

## Verification
- **Targeted tests:** intake 4, extract-tz 1, partner 2, activation 7, imports 6, citylaunch 7, workflows+connectors+rsvp+citygraph 18, unit 6. Typecheck is clean and i18n is at parity.
- **Dev checks** (browser at 1440 and 390, no unexpected console errors, synthetic QA accounts and data deleted afterwards):
  - import preview, publish and rollback;
  - welcome and follows, "For you", digest preview, unsubscribe;
  - poster and PDF intake: GPS metadata removed, title and date read, wall-clock time kept in Europe/Lisbon with the browser set to New York, scanned PDF explained;
  - partner overview and recurring drafts across the 2027-03-28 daylight-saving change.
- **Production:** see "Production evidence" below.

## Production evidence
- Deployed `f898640` with migrations 0006–0008 applied.
- The eight new endpoints return 401 without a session. Unsubscribe with an invalid token returns 400.
- Production worker jobs ran cleanly: cleanup, digests, reminders and workflows.
- Data isolation: 0 demo events, 0 `@example.org` users, 1 upcoming public event.
- Guest browser checks at 1440 (es-ES) and 390 (pt-PT), all passing:
  - the language is picked up from the browser;
  - `/welcome` and the partner overview redirect to sign-in;
  - an invalid unsubscribe link is explained;
  - the event page shows the trust and freshness badge;
  - no horizontal scroll and no console errors.
- Performance on mobile 390 (cold cache, median of 3), all within budget:
  - LCP 1.59–2.00 s;
  - CLS 0.000–0.005;
  - 257–278 KB per first view;
  - no duplicate API calls;
  - API p95 102–117 ms from another region.
- Signed-in flows were verified on dev only, because synthetic accounts are not allowed in production.

## Still pending (external)
- A pilot city with real, verified inventory and an accountable partner.
- OP-IOS-001: Boss/master access for the iOS build and App Store submission.
- OpenParty and OpenMedia write contracts.
- Apple keys.
- Payments.
