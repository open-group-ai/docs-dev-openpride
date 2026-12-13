# Trusted discovery and private planning · 13 December 2026

## Production receipt

The release owner promoted the self-hosted PR artifacts without a rebuild. Both ZIP digests matched GitHub. Each tar digest matched the producing job and the release relay. The embedded source tree matched the main merge tree. The production file checks covered every archived API and web output. After each switch, both units were active, public readiness reported the expected revision and the database returned all 34 migrations. No migration, seed, new provider grant or store listing was applied.

| Release | Required gates | Archive SHA-256 | Restore point |
|---|---|---|---|
| [78a264cf4237](https://github.com/open-group-ai/openpride/pull/215) | [affected](https://github.com/open-group-ai/openpride/actions/runs/49060014627) and CodeQL passed | `c4ede53254165b1a448f0987fd496bbc4d21be4a62ec39a0e490592688a6b0e0` | Prior ccd43802df57, backup 20261213031523 |
| [6b22500f3405](https://github.com/open-group-ai/openpride/pull/217) | [affected](https://github.com/open-group-ai/openpride/actions/runs/49061453838) and CodeQL passed | `9aa907344ce9becfe31b7814264609c4b9e64ba7be1073e835dd0c97206d28fd` | Prior 78a264cf4237, backup 20261213032752 |

For rollback follow the [runbook](../operations/runbook.md). Both mode 0600 custom-format backups had 87 table-data entries in their restore lists. Neither backup was restored over production. Development was excluded because its route needs fleet reconciliation.

[Capture, constraints and agent access](https://github.com/open-group-ai/openpride/pull/213) and [web continuity](https://github.com/open-group-ai/openpride/pull/214) passed 58 targeted checks. [Source-bound confirmations](https://github.com/open-group-ai/openpride/pull/216) passed 49 targeted checks including concurrent retries, revocation, changed sources, cancellations, alert deduplication and capacity. API and web typechecks passed. The groups overlap. These are code and database checks, with no new browser or device audit.

## What is available

- Private planning, calendar feeds and web push have server support. Web push requires member permission. The private plan receipt now records real plan items with acknowledged event revisions. The shared [Chrome module](https://github.com/open-group-ai/open-group-ai-chrome-extension/pull/29) merged into develop. The shared publisher owns the next release and disclosures. No separate listing.
- [iOS main](https://github.com/open-group-ai/openpride-ios/pull/16) includes private series follows, recovery dates and accessibility changes. Mac128 passed focused typechecks and 71 URL vectors. The attached review binary predates these changes. On 13 December App Store Connect still showed the unresolved submission, rejected 1.0.0, valid build 202612060001, manual release, invited tester, 235 characters in Notes and no attachment. Both paired mobile devices were unavailable. The existing [response draft](2026-12-07-app-review-guideline-2-1-response-draft.md) stays under its current release owner. Reconcile the live thread and physical evidence before responding.
- [Android discovery](https://github.com/open-group-ai/openpride-android/pull/11), [planning](https://github.com/open-group-ai/openpride-android/pull/12) and [API 36](https://github.com/open-group-ai/openpride-android/pull/13) passed self-hosted CI. The shared publisher authenticated, but three read-only Publisher API calls returned 404 for the package. Recheck the Console record and first artifact with the shared publisher. The upload key was backed up and retrieved. Only a verified distribution certificate for the correct package and flavor belongs in `MOBILE_ASSETLINKS_JSON`. The API refuses missing, malformed and cross-environment associations.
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
