# Twelfth production release: aggregate pilot metrics and dated baselines (2026-12-06)

Task: OP-EVO-2026-12-06-02 E2 ("measure aggregate discovery-to-detail, detail-to-plan, ... compare against pre-release baselines").
Release: PR open-group-ai/openpride#20 (`6a049ba`, migration `0017_metric_baselines.sql`) and PR open-group-ai/openpride#21 (`d297295`, automatic weekly baseline).

## Delivered
- **`GET /api/v1/admin/pilot-metrics?days=7|30|90`** (admin only) returns:
  - **funnel:** discover views, event-detail views, real-account plan event adds, discovery→detail and detail→plan ratios;
  - **plans:** confirmed workflow actions (completed or partial runs with a receipt), and completed, partial and failed workflows;
  - **corrections (events):** reviewed in the window, turnaround hours P50 and P90, open, oldest open in hours;
  - **inventory:** upcoming public non-demo events, stale (30 days), stale share, never verified;
  - **providers:** gateway calls, failures, error rate, refusals (budget or kill switch), capabilities, failing capabilities;
  - **cost:** gateway tokens, AI calls and tool calls per completed workflow. Pricing belongs to the gateway;
  - **repeat use:** active members and members active on 2 or more days, suppressed below 5 members.
- **Privacy:**
  - real accounts only, with the same synthetic rules as analytics;
  - views come from consented analytics counters (DNT/GPC respected);
  - no identities, queries, locations or free text are returned or stored.
- **Baselines:**
  - the `metric_baselines` table stores dated aggregate snapshots with label, window and revision;
  - `POST /admin/pilot-metrics/baselines` captures one, audited as `admin.metrics_baseline_captured`;
  - the worker captures an automatic 30-day snapshot weekly, audited as the system action `metrics.baseline_captured`;
  - the admin Pilot metrics tab compares the current values with the latest baseline for the same window and lists saved baselines.

## Verification
- `pilot-metrics.db.test.ts`:
  - signed out returns 401 and members get 403;
  - all sections are present, and unknown windows fall back to 30;
  - a real member's plan add is counted, a synthetic account's is not;
  - the comparison shows a delta of 1, stale inventory is detected, and the output has no IDs or emails;
  - capture is audited, and the weekly job skips when a recent baseline exists.
- Dev QA 8/8 at 1440 (pt-PT) and 390 (en): sections render, a baseline is captured from the UI and compared, axe WCAG 2.2 AA clean, no horizontal scroll. The synthetic admin and baseline were deleted. During review the section notes were translated because they had been English-only.
- **Production:**
  - `prod4` 14/14, and `pilot-metrics` returns 401 when signed out;
  - the first automatic baseline is id 1, captured 2026-12-06 09:42 UTC at revision `d297295`. It records 1 upcoming public event (0 stale), a discovery→detail ratio of 2, and a 30-day AI error rate of 0.774, which includes the news-summary failures fixed in the eleventh release. Repeat use is suppressed (fewer than 5 active members).

## Not done in E2
- Partner and member feedback with consent needs a real pilot, which is blocked on a steward and partner (OP-LP-001).
- Cost in currency: the shared gateway owns pricing.
