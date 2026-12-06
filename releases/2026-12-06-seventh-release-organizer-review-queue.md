# Seventh production release: organizer review queue (2026-12-06)

Task: OP-EVO-2026-12-06-02 B2. Organizers keep their listings accurate.
Release: PR open-group-ai/openpride#15, merged to main as `cf430af`, from develop `5af8629` and `cfc0b4b`.

## Delivered
- **Migration** `0014_partner_review.sql`, additive only:
  - `listing_review_batches`: org, actor, kind (confirm or correction), the linked correction, and undo time and actor;
  - `listing_review_changes`: exact `before` and `after` JSON for each event in a batch;
  - `corrections.organizer_note` and `organizer_noted_at`.
- **Library** `apps/api/src/lib/partnerReview.ts`:
  - **Queue:** published upcoming events not checked in `STALE_DAYS` (30), the same threshold as the partner overview. Also open member corrections on the org's events, and the last 20 batches.
  - **Bulk confirm** (at most 50): every ID must be a published event of the org, otherwise the request gets `404 not_in_org` and nothing is written. Only `last_verified_at` changes, so plans don't see a change.
  - **Apply correction:** an optional patch to start, end and venue (whitelisted columns), with `ends_before_start` validation. The correction becomes accepted with a resolution. If the start moves, `rescheduled_from` is set and attendees get the reschedule notice. Plans show the change through the 0013 revision trigger.
  - **Dispute:** stores the organizer's note. The correction stays open for moderators, and the listing doesn't change.
  - **Undo:** restores the exact `before` values and reopens the linked correction. It is refused with `409 changed_since` if a listing was edited after the batch, or `409 already_undone`.
  - Every action is audited: `listing.confirmed`, `listing.batch_undone`, `correction.applied_by_organizer` and `correction.disputed_by_organizer`. The org history now includes correction actions for the org.
- **API** (owner, admin or editor only; other members get 403, outsiders 404):
  - `GET /api/v1/orgs/:id/review`;
  - `POST /orgs/:id/review/confirm` (rate-limited);
  - `POST /orgs/:id/review/corrections/:cid/apply`;
  - `POST /orgs/:id/review/corrections/:cid/dispute`;
  - `POST /orgs/:id/review/batches/:bid/undo`.
- **Web:**
  - `/organize/orgs/:id/review` has a selectable confirm list with a before→after dialog, an apply dialog with an editable diff and a required resolution note, a dispute dialog, and history with Undo;
  - the partner overview links to the queue with a pending count;
  - the moderator corrections queue shows the organizer's note;
  - copy in EN, PT-PT and ES; each catalogue has 2,363 keys, with parity.

## Verification
- Local DB tests:
  - `partner-review.db.test.ts` covers permissions, no partial writes, undo exactness, `changed_since`, disputes, audit counts and propagation to plans;
  - `partner.db` and `plan-continuity.db` are also green.
- Dev end to end 22/22, with synthetic labelled org and accounts:
  - in the browser: bulk confirm, then undo, apply with diff (pt-PT, 1440), and dispute (en, 390);
  - no horizontal scroll, and axe WCAG 2.2 AA clean on the page and every dialog;
  - cleanup left 0 users, 0 events and 0 orgs.
  - The 390 history layout was fixed after review (`cfc0b4b`).
- Production `cf430af`: migration 0014 applied, `/health` ok, the new endpoints return 401 without a session, `prod4` smoke 14/14, and 0 review batches (no seeded content).

## Not done
- A pilot with a real organizer steward (OP-LP-001).
- Field-mismatch detection against an authorized source feed, which depends on C.
- iOS parity.
