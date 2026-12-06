# Sixth production release: plan continuity (2026-12-06)

Task: OP-EVO-2026-12-06-02 B1, plans built on verified local activities.
Release: PR open-group-ai/openpride#14, merged to main as `7a73377`, from develop `8bca697` and `69dab14`.

## Delivered
- **Migration** `0013_plan_continuity.sql`, additive only:
  - `events.revision`;
  - the `event_revisions` table, filled by a `BEFORE UPDATE` trigger when a public material field changes: start, end, status (except draft → published), venue, city, map location or price. `address_private` is never recorded;
  - `plan_items.ack_revision` and `ack_at`, backfilled to each event's current revision;
  - `plans.travel_buffer_min` (default 15);
  - the `plan_alert_subs` table for opt-in alerts;
  - the `plan.event_changed` kind in `alert_deliveries`.
- **Library** `apps/api/src/lib/planContinuity.ts`. Everything is rule-based, with no inference:
  - each item gets a state: ok, changed, cancelled, stale (30 days, reusing the partner `STALE_DAYS`), past or unavailable;
  - changes are merged into one before→after per field;
  - time conflicts are computed with the plan's travel buffer, and events with no end time are treated as two hours long;
  - alternatives are suggested from the same city, within ±3 days or the plan's dates, never already in the plan and never clashing with another item, with same-category events first;
  - `runPlanChangeAlerts` sends notices.
- **API:**
  - `GET /api/v1/plans/:id` returns `continuity` for each item, plus `alerts` for the viewer;
  - `PUT /plans/:id/alerts` turns alerts on or off for the viewer, on that plan only;
  - `POST /plans/:id/items/:itemId/acknowledge` (owner only, audited);
  - `GET /plans/:id/items/:itemId/alternatives` (rate-limited);
  - `POST /plans/:id/items/:itemId/replace`, which takes `{eventId, fromEventId}` (owner only):
    - it swaps the event in place, so the item ID, note, votes and position stay the same;
    - it is refused with `409 plan_changed` if the item changed meanwhile, or `409 already_in_plan` if the event is already in the plan;
    - it is audited as `plan.item_replaced`.
  - When a member leaves a plan, their alert subscription is removed. Deleting the account or the plan removes subscriptions automatically.
- **Worker:** the `plan_changes` job runs every 10 minutes.
  - Only participants who opted in, and are still the owner or an accepted member, get a notice.
  - Each subscriber gets one in-app notice per item until the owner acknowledges the change.
  - Push text is generic, and push follows quiet hours.
- **Web** (`PlanDetail.tsx`, `PlanContinuity.tsx`):
  - state badges and a "What changed" list (start, end, venue, price, location);
  - the cancellation reason and travel-buffer conflict warnings;
  - a link to the source and the last-checked date;
  - Keep and Find a replacement buttons for the owner (the replacement dialog shows reasons such as same type, same day, same city), and an owner-only note for members;
  - a per-plan "Change alerts" card, off by default.
  - All text is in EN, PT-PT and ES. Error texts were added: `plan_changed`, `already_in_plan`, `same_event`.

## Verification
- **Local database:** `test/plan-continuity.db.test.ts` passes 2/2. It covers:
  - the helpers: merged changes, a time moved back showing no change, travel-buffer conflicts and staleness;
  - a non-material edit, which creates no revision;
  - the change diff with no private fields;
  - one notice per subscriber across several runs and revisions, with none for people who didn't opt in or aren't members;
  - members can't acknowledge or replace;
  - cancellation;
  - alternatives exclude clashing, already-planned and other-city events;
  - replacement is refused when the item changed meanwhile and when the event is already in the plan;
  - a successful replacement keeps the note and vote and keeps `event_ids` in step;
  - acknowledging clears the change;
  - a member who leaves gets no further notices;
  - a private event shows as unavailable;
  - turning alerts off, and the cascade when a plan is deleted.
- **Related suites** (workflows, activation, imports, partner, unit) pass. `moderation-shifts` passes 5/5 when run on its own. In a combined run, it can fail on a count shared by test files running in parallel; this is a test-isolation issue that predates this release.
- **Dev end to end** (`8bca697`; synthetic accounts labelled for deletion, deleted afterwards with 0 left): 20/20. It covers:
  - adding to a plan, voting, opting in;
  - a change shown to a member, who can't acknowledge;
  - cancellation by the organizer through the API;
  - alternatives;
  - replacement in the browser, keeping the note and vote;
  - refusal of a replace after the item changed.
  - It also confirmed no horizontal scroll and axe WCAG 2.2 AA clean at 1440 (pt-PT) and 390 (en), for both a member and the owner.
- **Production** (`7a73377`):
  - `/readyz` is healthy with migrations through 0013;
  - all new endpoints return 401 without a session;
  - `prod4` read-only smoke passes 14/14;
  - the worker logged `job_ok plan_changes result 0`.
  - No production data was written by the tests.

## Release note
The first merge attempt was blocked by a conflict in a task file. Before it was resolved, `deploy.sh prod` ran from `main` at `7eb23a5` and applied migration 0013 early, because the working tree still held a build artifact from the dev deploy. The migration is additive, and the old code worked against it with no errors. After the conflict was resolved, #14 was merged and production was redeployed at `7a73377`.
- **Follow-up:** make `deploy.sh` refuse to deploy when untracked build output is present, or when HEAD is behind the expected revision.

## Rollback
Revert the merge. The schema is additive and can stay. To stop notices, remove the `plan_changes` job.

## Open (tracked in the task)
- iOS parity for continuity states, alerts and replacement.
- Guest itinerary inputs from B1: manual city, time zone, budget and accessibility constraints.
- B2, the organizer confirmation queue, and B3, Concierge structured replanning.
- Real pilot inventory under OP-LP-001.
