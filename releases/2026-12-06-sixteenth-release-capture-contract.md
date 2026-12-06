# Sixteenth production release: capture contract v1, web capture and share target (2026-12-06)

Task: OP-EVO-2026-12-07-01 (cross-platform discovery: Android and Chrome). Release: PR open-group-ai/openpride#29,
production `a9bae90`, migration `0020_captures.sql` (additive).

## Delivered
- **Capture contract v1** (`apps/api/src/lib/capture.ts`, `routes/captures.ts`): one backend contract for every surface.
  - Link rules: https only; tracking parameters stripped and disclosed; secrets (tokens, signatures, session ids),
    userinfo, ports, IPs and private host names refused; fragment dropped.
  - Deterministic matching first: openpride.run event URLs, then `events.source_url` / `ticket_url`, then
    `event_source_links.source_url`. Only without a match is the page read (6 s, 600 KB, 3 redirects, safe fetch) for
    JSON-LD `Event` or `og:title`. Nothing is invented: unknown fields stay unknown and are listed as missing, with
    evidence per extracted field.
  - States: matched, draft, manual, confirmed. Captures are private to their owner and expire after 14 days (worker cleanup).
  - Revisioned edits (`409 stale`), account-bound 30-minute resume links (a new link revokes the old one), and an
    idempotent confirm into an existing or new plan through the existing plan write path (`addPlanItem`): one key
    replays the receipt, a different key gets `409 already_confirmed`. Audited as `capture.confirm`.
  - Guest check (`POST /captures/check`) previews and matches without fetching or storing anything.
- **Web**: `/capture` (paste or share, preview, recent list), capture view (matched event card, draft form, plan
  picker, confirm with a retry-stable idempotency key, continue on another device, discard) and `/capture/r/:token`.
  Entry points on Home for guests and members. About 87 strings in pt-PT, en and es.
- **Installable web app share target**: `manifest.webmanifest` with `share_target` → `/capture?via=share`, shortcuts and
  192 / 512 / maskable icons.
- Server analytics events `capture_created` and `capture_confirmed` (aggregate only).

## Clients released alongside (separate repositories)
- **Chrome extension** `open-group-ai/openpride-chrome-extension` 0.1.0: MV3, `activeTab` only, no host permissions,
  `incognito: not_allowed`, `connect-src 'none'`, no background script, nothing stored. The popup shows the cleaned
  current-tab link and opens `openpride.run/capture?via=chrome&url=…`; the user can type a link instead. Unit 4/4,
  Playwright e2e 6/6, CI green. Chrome Web Store listing pending (developer account is an owner step).
- **Android** `open-group-ai/openpride-android` 0.1.0 (see its README): Kotlin/Compose, Sharesheet `text/plain` intake,
  discovery, first-party sign-in (session cookie + CSRF kept in EncryptedSharedPreferences), capture save, draft edit,
  plan confirm and handoff, App Links for `/events/*` and `/capture/r/*`. Unit 18/18, lint warnings only, debug APK and
  unsigned release AAB built. Play publisher account, upload keystore and assetlinks.json are owner steps.

## Verification
- `captures.db.test.ts` 5/5; unit, plan-continuity, workflows and safefetch suites pass.
- Dev QA (`qa-cap.mjs`, synthetic accounts, deleted afterwards) 33/33: share-text preview with tracking disclosed;
  canonical match of the real AgendaLX-linked event "Grande entre os assassinos"; offline confirm error then retry →
  exactly one plan item; og:title draft, edit, handoff, resume in another browser at 320 px (es), confirm; another
  account denied; a token link refused; guest check stores nothing; axe WCAG 2.2 AA clean and no overflow at 1440
  (pt-PT), 390 (en) and 320 (es).
- Production (signed out): `prod-cap.mjs` 15/15 (manifest served as `application/manifest+json`, `/capture` and icons
  200, guest check matches the Grande event, token link → `private_url`, member endpoints 401, axe clean at the three
  widths); `prod4` no failures.

## Not in this release
- iOS capture and Share Extension (iOS signing is unchanged; AASA does not yet list `/capture/*`).
- Staff tooling for failed or stale captures.
