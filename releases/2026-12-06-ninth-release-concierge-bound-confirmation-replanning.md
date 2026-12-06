# Ninth production release: Concierge bound confirmation and replanning (2026-12-06)

Task: OP-EVO-2026-12-06-02 B3.
Release: PR open-group-ai/openpride#17, merged to main as `0834314`, from develop `66677c3` and `9c8220a`. Migration `0015_workflow_confirmation.sql` is additive.

## Delivered
- **Bound confirmation:**
  - when a workflow proposes writes, the run stores `confirm_digest`, a SHA-256 over the run, the account and the exact canonical step payloads, plus `confirm_expires_at` (30 minutes);
  - confirm is refused with `confirmation_expired`, with `confirmation_mismatch` (supplied or recomputed digest differs, for example a tampered payload), with `invalid_steps`, or with 404 for another account;
  - cancelling or replanning clears the digest, so the old offer can't be confirmed;
  - the receipt records `binding` (`digest`, or `legacy_no_digest`) and the first 16 characters of the digest.
- **Compatibility:** iOS 1.0.0 confirms without a digest. That path is still accepted but checked for payload integrity and expiry.
- **Structured replanning:**
  - `POST /api/v1/concierge/runs/:id/replan` works for `plan_weekend`, `plan_with_friends` and `explore_city`;
  - it takes typed inputs: `exclude` (up to 30 event IDs), `startAfter` and `startBefore` (HH:MM, local event time), and for `plan_weekend` also `budgetMax` and `bufferMin` (0–240);
  - it refuses busy runs and invalid input, and is rate-limited;
  - the original offer is cancelled, `replanned_from` links the two runs, and `workflow.replanned` is audited;
  - planning stays deterministic, so it works without inference.
- **Read tool:** `city.search_events` takes the start-time window and the set-aside list.
- **Web:**
  - the confirmation card shows "valid until HH:MM" while the offer is live;
  - the expired and changed errors are explained, and point to replanning;
  - an "Adjust and replan" panel lets you set aside proposed events and change the window, budget and buffer;
  - the replanned run notes that it replaces an earlier version.

## Verification
- `workflow-confirmation.db.test.ts` covers:
  - wrong account, wrong digest, a tampered payload with and without a digest, and expiry;
  - replanning with set-aside events and a window;
  - cancellation of the original;
  - hostile event text treated as data, with proposals still only `plans.create_private`;
  - unknown workflows and not-replannable workflows, with inference down.
  `workflows.db.test.ts` is still green.
- Dev QA 19/19, at 1440 (pt-PT) and 390 (en), with a synthetic city, events and accounts, all deleted afterwards:
  - replan returns 401 when signed out and 404 for another account, and a wrong digest is refused;
  - in the browser, set the late event aside with a window after 18:00: only the evening event remains, the original is cancelled, and confirming in the UI completes with `binding=digest`;
  - an expired offer is explained in the UI and nothing is written;
  - axe WCAG 2.2 AA clean and no horizontal scroll.
- Production `0834314`: `prod4` 14/14; replan and confirm return 401 when signed out.

## Not done in B3
- iOS should send the digest in `WorkflowConfirmBody`. 1.0.0 is in App Store review, so this goes in the next iOS build.
- Already in place: per-run tool and AI-call budgets, per-user rate limits on these routes, and the deterministic fallback when inference is down.
- Not verified in this release: per-user aggregate budget metrics and an operator kill switch for the inference provider.
