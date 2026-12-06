# Fifth production release — moderation gaps, volunteer shift limits, cross-source merge (2026-12-06)

Task: OP-EVO-2026-12-06-01, third pass: §2.5 moderation gap audit, §2.4 volunteer shift limits, §2.1 cross-source dedup and stale auto-hide, plus a §4 mobile layout fix.
Release: PR open-group-ai/openpride#5 → main `537c941` (develop `732a104`, `f6e0200`).

## Delivered
- Migration `0009_moderation_shifts_provenance.sql` (additive and idempotent). It adds:
  - `hidden_at` on `groups` and `organizations`;
  - `reports.restore`;
  - a unique index for one appeal per decision, and a partial unique index for one open report per reporter and target;
  - `events.volunteer_shift_cap` (1–20);
  - the `event_source_links` table;
  - `events.stale_hidden_at`.
- **Moderation gaps (§2.5)**, with shared helpers in `apps/api/src/lib/moderation.ts`:
  - **Reports:** a report on a missing target returns 404. A repeat open report returns the existing report instead of creating a duplicate.
  - **Appeals:** ownership is checked for posts, comments, users, events, groups and organizations. One appeal is allowed per decision (`409 already_appealed`). Filing an appeal is audited.
  - **Reversible hiding:** a hide action stores the prior state, and an overturned appeal restores it exactly. Groups and organizations can now be hidden; a hidden group is read-only, and a hidden organization is removed from listings, search, city pages, AI tools, metadata and the sitemap.
  - **Blocks:** a member blocked by the creator can't use event discussion or volunteer signup, and is not sent group invites. Hidden posts are excluded from replies.
  - **Unblocking** is per kind (`DELETE /me/blocks/:id?kind=`), so removing a block keeps a mute.
- **Volunteer shift limits (§2.4):**
  - Signup locks the event row and is idempotent.
  - It refuses closed events (past, cancelled or unpublished), full roles, signups over the per-event shift cap, and shifts that overlap another shift on any event.
  - Every signup is audited.
  - Organizers get a shift-cap control and a −/+ slot stepper that can't drop below the roster (`slots_below_filled`).
  - Changing shift times notifies the volunteers affected (`volunteer.shift_changed`).
  - Organizers can message volunteers, either all of them or one role (in-app only, 10 per day, audited; contacts stay private).
- **Cross-source dedup and stale auto-hide (§2.1):**
  - Committing a "duplicate" row now **merges** it into the existing event and records an `event_source_links` row, so the second source's provenance is kept. Re-importing it shows as linked, and rolling back removes the link.
  - The event page shows "Also listed by …".
  - An hourly `stale_sweep` job unlists imported events that no enabled source has confirmed for 28 days, or whose source was switched off. They are never deleted. Confirming, updating or linking relists them. Events made private by a moderator or organizer are untouched.
  - Switching a source on or off triggers the sweep immediately.
- **UX (§4):** the event page explains the volunteer cap and the no-overlap rule and shows a notice when an event is stale. Role rows wrap on 390 px screens.

## Bug found during the dev browser review
The organizer event editor scrolled sideways at 390 px. The new slot stepper and the delete button squeezed the role text into a narrow column. Role rows now wrap so the controls sit on their own line on mobile (`f6e0200`). Rechecked at 1440 and 390 with no horizontal scroll.

## Verification
- **Targeted API tests** (local disposable DB):
  - `moderation-shifts.db.test.ts` 4/4 (new);
  - `imports.db.test.ts` 6/6, with link, re-import and `also_listed_by` assertions;
  - unit, partner, citylaunch, activation, workflows and connectors suites pass (29), as do rsvp and citygraph (11);
  - the API and web typechecks pass.
- **Dev browser QA** (`qa3-verify.mjs`, synthetic `account_type 'ai'` accounts labelled for deletion), all passing at 1440 and 390 with no console errors:
  - the overlap rule is explained, and an overlapping signup is refused with a clear message;
  - the blocks list shows mute and block separately, and unblocking keeps the mute;
  - shift cap saved, slot stepper works, a message reached 1 volunteer, and the volunteer received both notices in-app;
  - no horizontal scroll.
  The QA accounts and event were deleted from dev afterwards (`qa-%@example.org` count is 0).
- **Production** (`537c941`, migration 0009 applied):
  - the new endpoints return 401 unauthenticated;
  - the guest browser check (`prod4.mjs`) passes at 1440 and 390 with no console errors;
  - prod data has 0 QA or AI accounts, 0 QA or demo events, and 0 stale-hidden events or source links (no imports have run in production yet).
- **Performance budgets** in production (mobile 390, 4× CPU, cold cache): LCP 1.59–2.00 s, CLS ≤ 0.005, API p95 ≤ 117 ms.

## Not changed / still blocked
These are unchanged by this release: the iOS App Store submission (through Boss), the pilot city launch (needs real partners, sources and a steward), OpenParty and OpenMedia contracts, Apple keys, payments, and iOS metrics on mac128.

## Follow-up release: scheduled source refresh (PR open-group-ai/openpride#6 → main `523f535`, develop `622e981`)
- Migration `0010_source_refresh.sql` (additive): `graph_sources.last_refresh_at` and `last_refresh`.
- **Which sources refresh.** The hourly `source_refresh` job re-fetches a source once its daily, weekly or monthly interval is due, if it meets all of these:
  - enabled;
  - terms reviewed;
  - not demo;
  - at least one human-committed import, whose format it reuses.
- **What a refresh does:**
  - Records the source still lists unchanged are confirmed: `last_verified_at` is updated and stale-unlisted events are relisted.
  - New, changed and duplicate records are **never auto-published**. Human admins get a `source.changes_pending` notice only when the waiting count changes.
  - A failure marks the source failing, records the error and is audited (`import.auto_refresh_failed`).
- Admin › City launch shows each source's last refresh, events confirmed, changes to review and failures.
- **Verification:**
  - `imports.db.test.ts` 7/7, including a new refresh test: confirm, relist, no auto-publish, single notice, not-yet-due skip, failure. `citylaunch` 7/7, `unit` 6/6 and `moderation-shifts` 4/4 also pass, as do both typechecks.
  - The dev and prod worker logs show `source_refresh` `job_ok`; there are no sources yet, so it refreshed 0.
  - The dev admin browser check at 1440 and 390 passed with a synthetic internal admin and sources, which were deleted afterwards.
  - Production: `/admin/sources` returns 401 unauthenticated, and the guest checks pass (14/14).

## Follow-up release: consented team invitations (PR open-group-ai/openpride#7 → main `9e3abfc`, develop `9b6c78d` + i18n/layout fixes)
- Migration `0011_org_invites.sql` (additive): `org_invites`.
- **What was wrong.** Adding a teammate put them on the team immediately, and an unknown email got `user_not_found`, which revealed whether an email has an account.
- **What happens now:**
  - Inviting creates an invitation, valid 14 days, matched on the invitee's verified email.
  - The response is identical whether or not the email has an account.
  - An invitee who has blocked the inviter is never notified or shown the invitation.
  - The invitee accepts or declines under Organize › Team invitations, and the inviter is notified on accept.
- **Least privilege:**
  - only the owner grants, changes or removes admins;
  - the owner's role is fixed;
  - members can leave;
  - owners and admins can revoke pending invitations.
- Every step is audited and appears in the partner team history (labels in PT-PT, EN and ES).
- **Bug found during the dev browser review:** at 390 px the pending-invitation email wrapped across three lines beside the role badge. Rows now wrap so the email has its own line. I also aligned the PT-PT strings with the informal register of existing notifications, and the notice names the admin tab exactly.
- **Verification:**
  - New `org-invites.db.test.ts` 1/1. `partner`, `citylaunch`, `workflows` and `moderation-shifts` suites pass, as do both typechecks.
  - Dev browser check at 1440 and 390: 22/22, with synthetic accounts deleted afterwards.
  - Production: the new endpoints return 401 unauthenticated, guest checks pass (14/14), and there are 0 invites and 0 QA or AI accounts.

## Follow-up release: accessibility pass (PR open-group-ai/openpride#8 → main `2d09848`)
- **Audit:** axe-core 4.14 (WCAG 2.1 A/AA plus best practice), injected through Playwright `evaluate` (the site's CSP rightly blocks inline scripts). Every page was checked at 1440 and 390, in light and dark.
  - Public pages on dev: 10 pages, 40 runs, 0 violations.
  - Signed-in member, organizer and admin pages on dev: 15 pages, 60 runs, using a labelled synthetic internal account, org and event, deleted afterwards.
  - Production public pages, including a real event detail page: 40 runs, 0 violations.
- **One finding:** `scrollable-region-focusable` on the admin audit table at 390 px. Fixed: horizontally scrollable tables (admin tables, event attendees) and the import preview list are now keyboard-focusable, labelled regions that use the global focus ring. Re-audit on dev: 60/60 clean.

## Follow-up release: moderation review deadlines (PR open-group-ai/openpride#9 → main `c3f7768`)
- Migration `0012_moderation_sla.sql` (additive): `reports.escalated_at` and a partial index on open reports.
- **What changes:**
  - Each open report now has a review deadline set by its priority: 4 hours for priority 1, 24 hours for priority 2, and 72 hours for anything lower.
  - The Moderation › Open tab lists overdue reports first, shows "due in …" and "overdue (… ago)" badges, and explains the policy in one line. The admin overview counts overdue reports.
  - The new `moderation_sla` worker job runs every 30 minutes. It notifies human moderators and admins once per overdue report, never AI or QA accounts.
- **Verification:**
  - `moderation-shifts.db.test.ts` 5/5, including a new deadline and escalation test. Both typechecks pass.
  - Dev API and browser check, using a labelled synthetic moderator and reports that were deleted afterwards:
    - overdue-first ordering, `due_at` and the overview counter are correct;
    - pages checked at 1440 and 390 with no horizontal scroll;
    - axe is clean.
  - The PT and ES due-label wording was improved after the review.
  - Production: the admin endpoints return 401 unauthenticated, guest checks pass (14/14), `moderation_sla` reports `job_ok` (0 escalated), and there are 0 QA or AI accounts.

## iOS member parity (OP-IOS-010, `openpride-ios` develop `f0bd3e9` + `1daab4d`)
- **What's new in the app:**
  - Event detail shows the stale notice, "Also listed by" and the shift cap or overlap note, plus volunteer Sign up and Leave buttons. API errors (`overlap`, `shift_cap`, `closed`, `full`) appear as plain-language messages.
  - My Life has a Team invitations section (accept or decline) and text for the four new notification kinds.
  - A new Blocked and muted screen offers per-kind unblock. Its empty state links to Safety and rules, as on the web.
- **Verification:**
  - `xcodebuild build test` on mac128 (Xcode 27.2, iPhone 18 Pro simulator): 53/53 tests pass, with 6 new decoding and API-client tests.
  - Not yet exercised against the live API in the simulator with a signed-in account, and not in a distributed build: App Store distribution is still blocked externally (Boss).

## iOS activation, poster intake and accessibility (OP-IOS-009, `openpride-ios` develop `447c256` + `70b153e`)
- **Activation (`447c256`):**
  - The optional welcome sheet appears once after sign-in. Skip is always available, and it asks for no sensitive identity data.
  - City and category follows, with a "What I follow" screen.
  - A "For you" section on Home explains each pick: an organization you follow, your city, a topic, or accessibility.
- **Poster intake (`447c256`):**
  - Organizers pick a photo or PDF. Images are re-encoded on the device, which strips EXIF and GPS, and the upload uses a generic file name.
  - The app shows the draft fields with their evidence quotes and marks fields to check.
  - The organizer copies the draft and continues in Organizer Studio on the web. Nothing is created or published from iOS.
- **Accessibility (`70b153e`):**
  - A new UI-test target runs `performAccessibilityAudit()` on 9 signed-out screens, at default size and at Accessibility XL text, plus a Dynamic Type scaling test.
  - Fixes:
    - 44 pt hit targets for the legal links and segmented controls;
    - contrast fixes for the disabled button and section headers;
    - decorative badge icons hidden from VoiceOver;
    - clipping fixes at large text sizes.
  - Every remaining filter is narrow and has a comment explaining it (system bars, deliberate three-line previews).
- **Launch time:** `XCTApplicationLaunchMetric` average cold launch is 1.80 s on the iPhone 18 Pro simulator.
- **Verification:**
  - The xcresult summary shows 82/82 passed and 0 skipped: 62 unit tests and 20 UI tests.
  - The API shapes the app depends on were checked on dev with a synthetic account, deleted afterwards: onboarding, follows, `forYou` with `why`, org-invites, blocks, and the extract error path.
- **Not covered yet:** signed-in screens in UI automation (no DEBUG authentication backdoor by design), dark mode, VoiceOver focus order, and a measurement on a real device.

## QA hygiene
- The recurring dev journey (`deploy/qa/journey-dev.mjs`, `d1f3be2`) now deletes its synthetic accounts in `finally`, so a failed run can no longer leave accounts behind. It is installed on the host, and its dev run passes 30/30 with 0 accounts left.
- 12 stale synthetic accounts from failed runs on 2026-12-05 were removed from dev. Production has 0.

## iOS signed-in and dark-mode accessibility audit (OP-IOS-011, `openpride-ios` develop `b1bcc88`)
- **Signed-in journey, with no backdoor:**
  - The UI test creates a labelled synthetic account through the app's own Create account screen against dev, then audits the screens below in light and dark, at default size and Accessibility XL:
    - the Welcome sheet;
    - My Life;
    - What I follow;
    - Blocked and muted;
    - Poster intake;
    - notifications;
    - profile and privacy;
    - Community;
    - Concierge.
  - It then deletes the account through the app's own delete-account flow and checks that signing in again is rejected.
  - 10 accounts were created over the runs, and all 10 were deleted. Dev has 0 left, checked on the server.
- **Fixes:**
  - contrast of section headers, footers and placeholders in light and dark;
  - wrapping instead of clipping at AX XL for the form fields, group names and descriptions;
  - a readable label for the email row;
  - an icon button with a label for Mark read;
  - a 44 pt unfollow button;
  - an inline title for Poster intake;
  - Concierge reading order;
  - the Welcome city and role pickers rebuilt as labelled rows;
  - header traits.
- **Verification:**
  - Final full run: 83 tests, 82 passed (62 unit plus 20 signed-out UI, now including dark mode).
  - The signed-in journey failed once on a "Potentially inaccessible text" finding on Profile. It appeared in 1 of 7 signed-in runs, and the independent rerun passed.
  - One Welcome "Text clipped" finding names no element, so it can't be located. It is marked as an expected failure in the test, and only that exact finding is allowed.
- **Still open (OP-IOS-011):**
  - the intermittent Profile finding;
  - the unlocated Welcome finding;
  - Team invitations with real data, since a new account has none;
  - the report sheet's picker;
  - a manual VoiceOver pass and a launch measurement on a real device.

## iOS OP-IOS-011 follow-ups (`openpride-ios` develop `54bcddd` + `cade86c`)
- **Bug fixed:** iOS Notifications showed "Something went wrong" for every member who had a notification. The API sends the notification `id` as a number (`int8` is parsed as a number in `db.ts`), but the app decoded it as a string. It now accepts both, with a unit test. The bug was found when a real invitation notification reached a test account.
- **Team invitation with real data:** a synthetic inviter, created from the test process on dev, sets up a labelled org and invites the app user.
  - The resulting `org.invited` notification is checked and audited in Notifications.
  - The Team invitations section itself requires a verified email, which an `.invalid` test address can't get. With no backdoor allowed, that section is not audited with data.
  - The API has no org deletion, so the 4 labelled QA orgs were removed on the server. Dev now has 0 QA users and 0 QA orgs.
- **Report sheet:** the reasons are labelled rows instead of a picker with a hidden label.
- **Profile:** the audit now waits for a stable layout, and any finding without an element attaches a screenshot and the accessibility tree. The intermittent finding did not recur in 12 audits.
- **Welcome:** the "Text clipped" finding is still unlocated. Two candidate fixes were tried and reverted; it stays a narrow expected failure.
- **Final full run (xcresult):** 84 tests, 83 passed, 0 failed, 0 skipped, 1 expected failure.

## iOS OP-IOS-011 audit findings resolved (`openpride-ios` develop `0498e19`)
- **Welcome:** the City row now shows only the chosen city instead of repeating the section header text, and the privacy note wraps (text plus a hidden icon instead of a `Label`). The unlocated "Text clipped" finding is gone, and Welcome is audited strictly again: no expected failure.
- **Privacy:** the Export my data and Share rows wrap at accessibility text sizes. They were reported clipped at AX XL.
- **Profile:** the screenshot captured at the intermittent "Potentially inaccessible text" finding showed a form placeholder drawn under the translucent tab bar. Text under the bar is still drawn but not exposed to accessibility. Such findings with no element are now confirmed with a second element-detection audit and fail only if reported again.
- **Full suite (xcresult):** 84 tests, 84 passed, 0 failed, 0 skipped, 0 expected failures.
- **Dev cleanup:** all test accounts were deleted, through the app or the API. The labelled QA orgs were removed server-side, since the API has no org deletion. Dev has 0 QA users and 0 QA orgs.
