# Tenth production release: per-user inference budget, metrics and kill switch (2026-12-06)

Task: OP-EVO-2026-12-06-02 B3 ("add per-user limits, budget metrics and a provider disable path").
Release: PR open-group-ai/openpride#18, merged to main as `6723532`, from develop `d59380b`. Migration `0016_ai_user_budget.sql` is additive.

## Delivered
- **Attribution:** `ai_usage.user_id` records which member triggered a gateway call. Only the account is stored, never prompt or output text, and it is nulled when the account is deleted. It is set for Concierge intent and explanation, event extraction (organizer route and workflow tool) and social drafts. Safety triage and news jobs are not attributed and not capped.
- **Per-user budget:** `INFERENCE_USER_DAILY_CALLS`, default 60 per rolling 24 h. Above it, `infer()` refuses before any upstream call (`user_budget`) and the caller uses its deterministic flow: the Concierge rule-based reply, the manual organizer form, and so on.
- **Kill switch:**
  - the feature flag `inference` (seeded on) stops every gateway call; `inference.<purpose>` stops one purpose;
  - a flip is audited (`admin.flag_set`), clears the local cache at once, and reaches other instances within 5 seconds;
  - refusals are recorded with `provider='none'` and no content;
  - the public capability registry shows inference as `unavailable` with a "disabled by an operator" note immediately, not only at the next 15-minute check.
- **Admin AI panel:**
  - a switch card with a one-click off/on button;
  - per-person budget metrics for the last 24 h: people, calls, median, P95, max, people at the cap, refused calls. These are aggregates only, with no identities.
- **Correctness:** usage rows are now awaited, so the cap counts back-to-back calls. Previously the write was fire-and-forget.

## Verification
- `ai-budget.db.test.ts` runs against a fake local gateway and counts upstream hits:
  - calls within the cap are attributed;
  - the fourth call is refused with no upstream hit, and the Concierge still answers (`ai=false`);
  - other members and system jobs are unaffected;
  - the per-purpose and global switch work, are admin-only and audited, and the registry reflects them;
  - the metrics are aggregate without IDs, and re-enabling works.
  `connectors.db`, `unit`, `citygraph` and the workflow suites are green.
- Dev QA 17/17 at 1440 (pt-PT) and 390 (en), with a synthetic admin and member:
  - members get 403;
  - switching off in the UI makes the public registry show `unavailable`, the Concierge answers deterministically, the refusal is recorded and the flip is audited;
  - switching back on from the 390 layout works;
  - axe WCAG 2.2 AA clean, no horizontal scroll;
  - the flag was restored and synthetic data deleted.
- Production `6723532`: `prod4` 14/14; the flag is seeded on; `GET /admin/ai` and `PUT /admin/flags/inference` return 401 when signed out; the registry shows inference `available`.

## Found during this release
- In production, `news.summarize` failed 103 of 125 calls over 7 days with `schema_mismatch:kind`: the model returned null or an unlisted `kind`, and the strict enum discarded the whole summary.
- The fix (develop `63a5274`) makes the optional labels tolerant, lists the values in the prompt, and still refuses an empty summary. It shipped as a follow-up; see the next release note or the Drive log.
