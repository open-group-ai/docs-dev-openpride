# Trusted discovery and private planning · 13 December 2026

## Production receipt

The release owner promoted the self-hosted PR artifacts without a rebuild. All ZIP digests matched GitHub. Each tar digest matched the producing job and the release relay. The embedded source tree matched the main merge tree. The production file checks covered every archived API and web output. After each switch, both units were active, public readiness reported the expected revision and the database returned all 34 migrations. No migration, seed, new provider grant or store listing was applied.

| Release | Required gates | Archive SHA-256 | Restore point |
|---|---|---|---|
| [78a264cf4237](https://github.com/open-group-ai/openpride/pull/215) | [affected](https://github.com/open-group-ai/openpride/actions/runs/49060014627) and CodeQL passed | `c4ede53254165b1a448f0987fd496bbc4d21be4a62ec39a0e490592688a6b0e0` | Prior ccd43802df57, backup 20261213031523 |
| [6b22500f3405](https://github.com/open-group-ai/openpride/pull/217) | [affected](https://github.com/open-group-ai/openpride/actions/runs/49061453838) and CodeQL passed | `9aa907344ce9becfe31b7814264609c4b9e64ba7be1073e835dd0c97206d28fd` | Prior 78a264cf4237, backup 20261213032752 |
| [9dfc21921e49](https://github.com/open-group-ai/openpride/pull/221) | [affected](https://github.com/open-group-ai/openpride/actions/runs/49063407208) and CodeQL passed | `086101c22cb564764537a1179ce2dc13809fe88a7bc531c2a548cd73f5664abb` | Prior 6b22500f3405, backup 20261213035409 |

For rollback follow the [runbook](../operations/runbook.md). All three mode 0600 custom-format backups had 87 table-data entries in their restore lists. No backup was restored over production. Development was excluded because its route needs fleet reconciliation.

[Capture, constraints and agent access](https://github.com/open-group-ai/openpride/pull/213) and [web continuity](https://github.com/open-group-ai/openpride/pull/214) passed 58 targeted checks. [Source-bound confirmations](https://github.com/open-group-ai/openpride/pull/216) passed 49 targeted checks including concurrent retries, revocation, changed sources, cancellations, alert deduplication and capacity. API and web typechecks passed. The groups overlap. These are code and database checks, with no new browser or device audit.

## Alerts, allowances and transit

[Private alerts](https://github.com/open-group-ai/openpride/pull/218) let members review a narrower set of saved fields before confirming. The receipt is scoped to the account. Deleted searches stay deleted on replay within the retry window. [Allowance accounting](https://github.com/open-group-ai/openpride/pull/220) passed 16 focused checks. Local refusals do not consume calls. See the [API contract](../api/http-api-v1.md). Sales remain disabled.

[Metro suggestions](https://github.com/open-group-ai/openpride/pull/219) passed 28 focused checks. They use a coarse public event location and a 1 km cutoff. Private locations and expired coverage yield no suggestion. Only static station and line data are included. The [official feed](https://www.metrolisboa.pt/dados-abertos/) from Metropolitano de Lisboa, E.P.E. is listed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) in the [national catalogue](https://dados.gov.pt/en/datasets/gtfs-do-metropolitano-de-lisboa). The derived snapshot drops timetable and route geometry, retaining 50 stations on four lines. GTFS 23.04.00 covers dates through 31 December 2026. Archive SHA-256 is `b96350e2f8a9445e31d26ebbd740d3d4ee99141035647fcd52b5a7d43c47f830`. Catalogue SHA-1 matched `e7ebe53cc6cf6b24fe7d018f8775471116a0dca2`.

Before expiry check the admin integrations panel, review updated rights, verify the replacement download and regenerate with `apps/api/scripts/lisbon_metro.py`. Review the diff and run the targeted transit checks before promotion. Carris alerts remain excluded until licensing and coverage are confirmed.

## What is available

- Private planning, calendar feeds and web push have server support. Web push requires member permission. The private plan receipt now records real plan items with acknowledged event revisions. The shared [Chrome module](https://github.com/open-group-ai/open-group-ai-chrome-extension/pull/29) merged into develop. The shared publisher owns the next release and disclosures. No separate listing.
- [iOS main](https://github.com/open-group-ai/openpride-ios/pull/16) includes private series follows, recovery dates and accessibility changes. Mac128 passed focused typechecks and 71 URL vectors. The [latest main release](https://github.com/open-group-ai/openpride-ios/pull/20) at `47463fa` includes paginated dates, muting, resuming and stopping follows. Changed Swift files passed focused typechecks. The attached review binary predates these changes. On 13 December App Store Connect still showed the unresolved submission, rejected 1.0.0, valid build 202612060001, manual release, invited tester, 235 characters in Notes and no attachment. Both paired mobile devices were unavailable. The existing [response draft](2026-12-07-app-review-guideline-2-1-response-draft.md) stays under its current release owner. Reconcile the live thread and physical evidence before responding.
- [Android discovery](https://github.com/open-group-ai/openpride-android/pull/11), [planning](https://github.com/open-group-ai/openpride-android/pull/12) and [API 36](https://github.com/open-group-ai/openpride-android/pull/13) passed self-hosted CI. [Series changes](https://github.com/open-group-ai/openpride-android/pull/14) reached [main](https://github.com/open-group-ai/openpride-android/pull/15) at `0eb1a05`. The production bundle for `run.openpride.app` 0.1.0 (2), target SDK 36, has SHA-256 `536b0d0371f7d6fdb5465d46a4171ae63226cd04f61bdbe6dafe5189d53cb528`. The signature, upload certificate, manifest and bundletool validation passed. Retained on the release relay by digest. The shared publisher authenticated, but three read-only Publisher API calls returned 404 for the package. Recheck the Console record and first artifact with the shared publisher. The upload key was backed up and retrieved. Only a verified distribution certificate for the correct package and flavor belongs in `MOBILE_ASSETLINKS_JSON`. The API refuses missing, malformed and cross-environment associations.
- Calendar and Eventbrite organizer imports need provider configuration and a specific organizer grant. After selection and rights review, record preview, import, update, cancellation and revoke. Apple sign-in and push remain unconfigured. [OpenParty](https://github.com/open-group-ai/openparty/pull/365) supports public discovery and source handoff. [OpenMedia](https://github.com/open-group-ai/openmedia/pull/720) exposes health only for this integration. Both partner requests still await a scoped contract and a real grant. Keep writes disabled until lifecycle signatures, replay handling, readback and compensation are verified.

## Lisbon launch decision

Keep Lisbon in development. The 13 December read-only production aggregate returned zero qualifying upcoming events within 30 days, zero represented categories, zero accountable stewards and zero enabled reviewed sources. Seventeen resources do not count as events. Five bounded pages of the municipal feed yielded 50 records and no qualifying match. Nothing was imported. The [municipal catalogue](https://dados.cm-lisboa.pt/dataset/agenda-cultural-de-lisboa) identifies Município de Lisboa and Creative Commons Attribution. Retain attribution and confirm record and media rights with a responsible steward before activation.

Require eight genuine upcoming events in 30 days across three categories, five verified entities, two independent sources, 90% provenance, a steward and zero critical issues. Exclude demo content. Do not report a conversion baseline from an empty cohort.

## Ranked experiments

These are hypotheses. No outcome lift was measured.

1. **Useful empty results.** [Meetup](https://help.meetup.com/hc/en-us/articles/39235072484109-Finding-an-event) separates location, date, type and distance. Offer a single explicit adjustment or a private alert. Measure completed private plans per eligible discovery session and aggregate inference spend per completed plan.
2. **Faster source review.** [GayCities](https://www.gaycities.com/events) organizes featured events by city. Test a city queue that groups candidate duplicates with rights, source changes and expiry visible before approval. Measure median organizer minutes per approved event and the share requiring a correction.
3. **Useful returns.** [Eventbrite](https://support.eventbrite.com/hc/en-us/articles/34823063209362-Using-the-Eventbrite-app) lets people follow and unfollow organizers. Compare opt-in series updates with search alerts by four-week return-to-plan rate and mute rate. Never opt members in automatically.

Use consented first-party aggregates only. Suppress groups under five and undefined denominators. Keep messages, URLs, member identifiers and precise locations out of exported metrics. No identity inference.

## Commercial release conditions

The free submission stays independent. Discovery, planning, privacy controls, safety and support remain free. The rolling allowance reports funded calls, including unsuccessful provider attempts. The current counter creates no payment obligation.

For a future organizer trial, show the funded call limit, remaining calls and reset window before generating a draft. Stop at zero and keep manual editing available. Paid organizer drafting would fund additional capped inference. Require approved prices, renewal interval, fair-use cap and cancellation terms before offering a subscription. No surprise overage charges. Users choosing the Open option would connect their own provider separately and pay it directly with no OpenPride markup. That connection remains unavailable.

Before enabling any sale, verify central Stripe for web, StoreKit for iOS and Play Billing for Android in their respective sandboxes. Verify each signed notification and re-read the transaction with the issuer. Bind it to the correct account, environment, package and product. Deduplicate provider event IDs, reject older state and re-read on restore. Cancellation stops renewal and keeps access through the paid term. Expiry or confirmed revocation removes only paid access. Exercise renewal, out-of-order retries, refund and restore with sandbox evidence. Reconcile only eligible confirmed seller transactions through Open Invoice/FIZ after checking issuer, series and prior invoices. No sandbox receipt or third-party invoice should create a live invoice.

No approved products, sandbox transactions, subscription entitlements or billing verification are claimed here.
