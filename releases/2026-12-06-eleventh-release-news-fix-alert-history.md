# Eleventh production release: news summary fix and in-app alert history filters (2026-12-06)

Tasks: a production defect found during the tenth release, and OP-EVO-2026-12-06-02 B1 (in-app alert history).
Release: PR open-group-ai/openpride#19, merged to main as `94b0f53`, from develop `63a5274`, `23120e0` and `13da59f`. No migration.

## Delivered
- **News summaries (bug fix):**
  - production `news.summarize` failed 103 of 125 calls over 7 days with `schema_mismatch:kind`;
  - the cause: the prompt never listed the allowed `kind` values, the model returned null or an unlisted value, and the strict enum discarded the whole summary;
  - the fix: `kind`, `topics` and `sensitive` drop unknown or null values instead of failing, the prompt lists `reporting|opinion|official|community`, and an empty summary is still refused.
- **Alert history filters:**
  - `GET /api/v1/me/notifications` accepts `category` (`plans`, `events`, `community`, `safety`), `planId` and `unread`, validated with zod and bound as parameters;
  - it also returns the plans in the member's alert history that they can still see, as owner or member;
  - the Notifications tab gets Show / Plan / Unread-only filters, a filtered empty state, and a hint that change alerts are opted into per plan and can be turned off there;
  - in-app plan change alerts now name the event. Web Push still sends generic text only, because it receives just the notification kind.

## Verification
- **Tests:** `news-summary.test.ts` (null, unlisted and padded kinds, more than 4 topics, empty summary refused); `notification-history.db.test.ts` (category, plan and unread filters, no plans the member can't see, malformed filters return 400, signed out returns 401); `unit` green.
- **Dev:** after the fix, 8 of 9 summaries succeeded, up from about 20% before; the one failure was a gateway 422, unrelated.
- **Dev QA 12/12** at 1440 (pt-PT) and 390 (en): category and plan filters narrow correctly, the filtered empty state shows, axe WCAG 2.2 AA clean, no horizontal scroll, synthetic data deleted.
- **Production `94b0f53`:** `prod4` 14/14, and the filtered notifications endpoint returns 401 when signed out. The production summary success rate after the fix is recorded in the Drive log, OP-WEB-009.
