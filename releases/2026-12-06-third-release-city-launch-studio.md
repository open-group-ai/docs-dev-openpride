# Third production release — City Launch Studio (2026-12-06)

Task: OP-EVO-2026-12-06-01 §2.1 (City Launch Studio), plus P0 branch protection.
Release: PR open-group-ai/openpride#3 → main `07d9913` (develop `f7fb909`, `8767f27`).

## Delivered
- Migration `0005_city_launch.sql` (additive only): `graph_sources`, `city_stewards`, and a `revoked` state on `org_claims`.
- **Readiness gate** (`apps/api/src/lib/cityReadiness.ts`). The criteria are:
  - 8 genuine upcoming events in the next 30 days, across at least 3 categories;
  - 5 verified organizations, places or city resources;
  - 2 independent sources, each with human-reviewed terms and a licence;
  - 90% provenance coverage;
  - 1 accountable real person;
  - 0 critical issues.
  Demo records never count. National resources don't make a city ready.
- Moving a city to pilot or live returns `409 readiness_gate_not_met` with the full report. Demo cities can never launch.
- **Source registry:**
  - only a human admin can write;
  - a licence is required before terms review;
  - changing the URL, licence, owner, kind or fields clears the review;
  - the kill switch needs a reason;
  - every action is audited.
- **City stewards:** only real accounts (never AI, demo or test); revocable; audited.
- **Org claims:** only a human reviewer can approve or reject; approved claims can be revoked, which removes owner membership and reverts `owner_claimed`; a list of claims by status is available.
- **Admin tab "City launch"** (PT-PT/EN/ES): readiness checklist and missing categories, source list (add, review terms, switch on/off), steward appointment and revocation.
- **Branch protection:**
  - openpride `main`/`develop` require the `affected` check;
  - both openpride and openpride-ios block force-push and deletion;
  - no human review is required;
  - admin bypass keeps autonomous delivery working.

## Bug found during the dev browser review
A PATCH that only switched a source off wiped its licence and fields and cleared the terms review: the patch schema had inherited zod defaults from the create schema. Fixed in `8767f27`, with a regression test.

## Verification
- **Targeted API tests** (local disposable DB):
  - `citylaunch.db.test.ts` 7/7;
  - `citygraph.test.ts`, `unit.test.ts` and `workflows.db.test.ts` pass;
  - the API and web typechecks pass.
- **CI on PR #3:** `affected`, CodeQL and Analyze all pass.
- **Dev `8767f27`: 16/16 HTTP checks**, run with a temporary synthetic internal admin that was deleted afterwards:
  - anonymous requests get 401;
  - readiness works, and launch is refused with 409;
  - source create, licence requirement, terms review, kill switch with reason, and licence kept after the kill switch;
  - a synthetic steward is refused with 422.
- **Dev browser review at 1440 and 390 px:**
  - the tab, the recheck button, add-source validation and the steward refusal message all work;
  - no horizontal scroll;
  - the only console entry is the expected 422 network log.
- **Production `07d9913`:**
  - `/readyz` ok, migration 0005 applied, `smoke-prod` 0 failures;
  - readiness, sources and claims return 401 anonymous, and POST does too;
  - 0 public hubs, 0 sources, 0 stewards, 0 opened cities;
  - browser review at 1440 and 390 px: 0 console errors, and `/admin/launch` sends anonymous visitors to sign-in.

## Not verified / not delivered
- The signed-in admin UI was not exercised on production. No real admin credentials were used, and no production account was created.
- No pilot city was launched: no real partner inventory meets the gate (OP-EVO-008 / OP-LP-001 stay open).
- Not yet built from §2.1:
  - source import pipeline (preview, field mapping, dedup, rollback);
  - partner self-service onboarding UI beyond the existing claim flow.
