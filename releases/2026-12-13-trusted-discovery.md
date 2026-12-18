# Trusted discovery and private planning · 13 December 2026

## Localized native suggestions

[Release 790b6ef90d70](https://github.com/open-group-ai/openpride/pull/251) includes [localized Concierge constraints](https://github.com/open-group-ai/openpride/pull/250). Lisbon and Oporto resolve to Lisboa and Porto. The localized weekend suggestions use the remaining Saturday and Sunday in Europe/Lisbon. An explicit price still takes precedence. Account and request language take precedence over a guest's Accept-Language header.

Twenty isolated checks and two typechecks passed. A focused Mac128 check compiled the [native composer model](https://github.com/open-group-ai/openpride-ios/blob/0a1f75f53dd1170811464a8c0b08c0a4985f93f3/ios/App/Sources/Features/Concierge/ConciergeScreen.swift) with its request method, encoder and an isolated transport. Both disabled inference and a local gateway fixture returned exactly one paid, family-friendly, alcohol-free Porto event for a member with Lisboa as the default city. The check used a reduced response decoder. Device UI, the development host and store acceptance remain separate gates.

The CI archive (run 49105221225) matched SHA-256 `d45f2f6cb59ce337ba69915ecab1fdc33d08d6f41156c00505a30bfbd4e7b3ad`. Restore point `20261213123130` retains `f34ed9ff799f`. API and worker were active with 35 migrations and no seed changes.

## Private homepage questions at 10:55 UTC

[Release f34ed9ff799f](https://github.com/open-group-ai/openpride/pull/248) includes [private handoff and Porto recovery](https://github.com/open-group-ai/openpride/pull/247). Homepage submissions use a single-use, member-bound reference valid for one minute in the current tab. Legacy question links prefill the editor without a submission. In Spanish, Oporto selects Porto. An empty search can be edited without sending it again.

Both affected checks and CodeQL passed. The CI ZIP (run 49099801040), source tree, relay and installed assets matched. Archive SHA-256 was `216a5beea1bc40aeed5a98d4fa7de4d5d9edd73bb5b1710cc41a0c1bfbe7278c`. Restore point `20261213105559` retains `70bddf8ad702`. Both services were active and readiness returned 35 migrations without a seed or schema change. Fifteen isolated checks, two typechecks and a component check passed. Independent development confirmation remains open.

## Concierge and gateway recovery at 10:11 UTC

[Production 70bddf8ad702](https://github.com/open-group-ai/openpride/pull/245) includes the [decision controls and inference receipt checks](https://github.com/open-group-ai/openpride/pull/244). CodeQL and both affected checks passed. Verified CI archive (run 49096054453) ZIP, source tree, relay, installed files and tar SHA-256 `71b508a5d75ba2e78147450af84db9270f7a589cd8dda54da1e7f61883872b1d`. Restore point `20261213101151` includes the database and root-only environment backup for `e0f636519eae`. Both services were active. Readiness showed 35 migrations. No seed or migration ran.

The old loopback port had no listener. The preceding day recorded 218 network failures in news summarization. A bounded synthetic Porto intent request verified the approved remote route and the correct project, tier and constraints. After switching, both running services had the expected endpoint and the worker recorded a successful Haiku 5.5 summary. This verifies provider connectivity. It does not establish a live member request or native acceptance. Eighteen isolated tests, both typechecks and targeted component checks passed. Development routing and keyboard acceptance remain open.

## Member session recovery at 09:44 UTC

[Release e0f636519eae](https://github.com/open-group-ai/openpride/pull/242) includes [member-bound retries](https://github.com/open-group-ai/openpride/pull/241) and [capture regression coverage](https://github.com/open-group-ai/openpride/pull/240). CodeQL and both affected checks passed. Verified the CI ZIP (run 49093533630), merged tree, archive digest `64f406ef0201cfd35cfe2fb8695d1de773ef2430ac2b013209abbb6d06a96a2b`, relay and installed files. The release owner verified backup `20261213094408` before activation. Rollback points to `1e765a7355c3`. No seed or migration ran. Both units were active and readiness returned the new revision with 35 migrations.

Sixteen focused capture and policy checks passed. Ten focused checks covered session refresh, rate limits and private receipts. Two additional scripted client checks covered a path change and cancellation. These checks used isolated data. Development routing and visual acceptance remain open.

## Private discovery and series updates at 08:44 UTC

[Release 1e765a7355c3](https://github.com/open-group-ai/openpride/pull/234) promoted develop `a495d75` after both affected checks and CodeQL passed. The CI archive (run 49088210802) matched the GitHub ZIP digest, merged tree and relay copy. The tar SHA-256 was `cb919b2d98bbb62ff6ac0711358e9ef2944300bcef4f8143591357019adb6840`. The production files matched the archive. Both services were active and public readiness returned the expected revision and 35 migrations.

The release lock protected backup `20261213084417` and the atomic switch from `8028da643509`. The restore inventory was checked before applying only 0035. The additive occurrence inbox records one delivery per member, event and revision. On rollback retain that table and restore the prior release link and both services. No seed ran. The recurring QA timer was disabled and verified inactive. Development DNS still points to the reserved personal production address. Keep development deployment suspended until routing is isolated.

[Private discovery](https://github.com/open-group-ai/openpride/pull/232) and [series notifications](https://github.com/open-group-ai/openpride/pull/233) passed focused checks alongside [locale and chat changes](https://github.com/open-group-ai/openpride/pull/236). The isolated run passed 40 database checks, 13 policy and discovery tests and four temporary component checks. Rerunning migrations was a no-op. Browser and device acceptance remain open.

## Production receipt

The release owner promoted the self-hosted PR artifacts without a rebuild. All ZIP digests matched GitHub. Each tar digest matched the producing job and the release relay. The embedded source tree matched the main merge tree. The production file checks covered every archived API and web output. After each switch, both units were active, public readiness reported the expected revision and the database returned all 34 migrations. No migration, seed, new provider grant or store listing was applied.

| Release | Required gates | Archive SHA-256 | Restore point |
|---|---|---|---|
| [78a264cf4237](https://github.com/open-group-ai/openpride/pull/215) | affected (run 49060014627) and CodeQL passed | `c4ede53254165b1a448f0987fd496bbc4d21be4a62ec39a0e490592688a6b0e0` | Prior ccd43802df57, backup 20261213031523 |
| [6b22500f3405](https://github.com/open-group-ai/openpride/pull/217) | affected (run 49061453838) and CodeQL passed | `9aa907344ce9becfe31b7814264609c4b9e64ba7be1073e835dd0c97206d28fd` | Prior 78a264cf4237, backup 20261213032752 |
| [9dfc21921e49](https://github.com/open-group-ai/openpride/pull/221) | affected (run 49063407208) and CodeQL passed | `086101c22cb564764537a1179ce2dc13809fe88a7bc531c2a548cd73f5664abb` | Prior 6b22500f3405, backup 20261213035409 |
| [f943f54ebad9](https://github.com/open-group-ai/openpride/pull/225) | affected (run 49065705089) and CodeQL passed | `1f4a2e695cafb50b9d641849c4e3f2ed71c314801399dfd0bace5eba878671f7` | Prior 9dfc21921e49, backup 20261213042125 |
| [3c6db0fd224e](https://github.com/open-group-ai/openpride/pull/227) | affected (run 49068199902) and CodeQL passed | `7c796c01d2730a34e2039fa5e9ac6fb2ecaa4d0ab6732fe433b560f6bb9a7ff9` | Prior f943f54ebad9, backup 20261213044837 |
| [8028da643509](https://github.com/open-group-ai/openpride/pull/229) | affected (run 49069237480) and CodeQL passed | `c8c4efa2ec5c4b642ea5694cf07151de9b7211f5ad7b26f1c231e746f0d32b0f` | Prior 3c6db0fd224e, backup 20261213050029 |

For rollback follow the [runbook](../operations/runbook.md). All six mode 0600 custom-format backups had 87 table-data entries in their restore lists. No backup was restored over production. Development was excluded because its route needs fleet reconciliation.

[Capture, constraints and agent access](https://github.com/open-group-ai/openpride/pull/213) and [web continuity](https://github.com/open-group-ai/openpride/pull/214) passed 58 targeted checks. [Source-bound confirmations](https://github.com/open-group-ai/openpride/pull/216) passed 49 targeted checks including concurrent retries, revocation, changed sources, cancellations, alert deduplication and capacity. API and web typechecks passed. The groups overlap. These are code and database checks, with no new browser or device audit.

## Opening an alert

[Delivery and readback](https://github.com/open-group-ai/openpride/pull/224) passed API and web typechecks and 22 focused database tests using isolated synthetic records. Coverage includes concurrent saves and edits, suspension, a locked search, cancellation, stale events, muted hosts, expiry and paging. The worker sends count-only in-app notices. Opening one re-evaluates the private scope instead of copying filters into a public URL. The migration set stayed unchanged.

## Publishing and group access

[Organizer review and group access](https://github.com/open-group-ai/openpride/pull/226) passed API and web typechecks and 36 focused database checks. Publishing requires a 15-minute review of the saved draft, including the audience, source links, attendance options, access facts and possible duplicates. The editor must confirm publication rights. Save changes and refresh older editor tabs before publishing. See [request and retry behavior](../api/http-api-v1.md#organizer-publication).

Group access checks now cover rosters, feeds and comments. Blocks apply in both directions. Repeated joins preserve existing status, including bans. Staff inspection of a hidden group does not confer permission to participate.

At 04:44 UTC, a read-only production aggregate found 314 news items held for review, including 61 with no review time. Of 366 published rows, 29 were marked as copies. All 337 leads had a review timestamp and no hold reason. Sixteen approved sources had no recorded last error. Two lead records share a generic headline and fundraising text but have distinct links and publication times. Those fields alone cannot establish syndication. No editorial rows were changed.

## Demo access

[Demo isolation](https://github.com/open-group-ai/openpride/pull/228) passed both affected typechecks. Six dedicated database checks cover all eight role logins, staff boundaries, conflicting addresses, concurrent provisioning, credential rotation and loss of shared access. Thirteen related fixture and agent checks passed, including preservation of a moderation hold. The eight distinct [development vault items](https://github.com/open-group-ai/openpride/blob/develop/Demo%20Credentials.md) were stored and retrieved. Tests used independent throwaway credentials. The signed-in reviewer is separate.

No production seeding took place. The development owner must confirm the approved non-adult route and database before activation. The eight seed roles include one labelled AI member and one labelled AI organizer. They provide no evidence of 500 active fictional accounts per role. Licensed image provenance, B2 inventory, disclosed responses and recurring moderation remain open.

## Alerts, allowances and transit

[Private alerts](https://github.com/open-group-ai/openpride/pull/218) let members review a narrower set of saved fields before confirming. The receipt is scoped to the account. Deleted searches stay deleted on replay within the retry window. [Allowance accounting](https://github.com/open-group-ai/openpride/pull/220) passed 16 focused checks. Local refusals do not consume calls. See the [API contract](../api/http-api-v1.md). Sales remain disabled.

[Metro suggestions](https://github.com/open-group-ai/openpride/pull/219) passed 28 focused checks. They use a coarse public event location and a 1 km cutoff. Private locations and expired coverage yield no suggestion. Only static station and line data are included. The [official feed](https://www.metrolisboa.pt/dados-abertos/) from Metropolitano de Lisboa, E.P.E. is listed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) in the [national catalogue](https://dados.gov.pt/en/datasets/gtfs-do-metropolitano-de-lisboa). The derived snapshot drops timetable and route geometry, retaining 50 stations on four lines. GTFS 23.04.00 covers dates through 31 December 2026. Archive SHA-256 is `b96350e2f8a9445e31d26ebbd740d3d4ee99141035647fcd52b5a7d43c47f830`. Catalogue SHA-1 matched `e7ebe53cc6cf6b24fe7d018f8775471116a0dca2`.

Before expiry check the admin integrations panel, review updated rights, verify the replacement download and regenerate with `apps/api/scripts/lisbon_metro.py`. Review the diff and run the targeted transit checks before promotion. Carris alerts remain excluded until licensing and coverage are confirmed.

## What is available

- Private planning, calendar feeds and web push have server support. Web push requires member permission. The private plan receipt now records real plan items with acknowledged event revisions. The shared [Chrome module](https://github.com/open-group-ai/open-group-ai-chrome-extension/pull/29) merged into develop. The [capture and disclosure follow-up](https://github.com/open-group-ai/open-group-ai-chrome-extension/pull/36) passed 15 focused checks, 58 CI checks and both package jobs. The shared publisher owns the next release and disclosures. No separate listing.
- [iOS main](https://github.com/open-group-ai/openpride-ios/pull/16) includes private series follows, recovery dates and accessibility changes. Mac128 passed focused typechecks and 71 URL vectors. The [series release](https://github.com/open-group-ai/openpride-ios/pull/20) at `47463fa` includes paginated dates, muting, resuming and stopping follows. Changed Swift files passed focused typechecks. [Private alerts and proposal controls](https://github.com/open-group-ai/openpride-ios/pull/22) reached main at `e0cc493`. Mac128 typechecked the seven affected Swift sources and passed two focused XCTest cases covering privacy, online scope and retry IDs. The 71 URL vectors also passed. Selection and cancellation use the displayed turn's own run ID. The attached review binary predates these changes. On 13 December App Store Connect still showed the unresolved submission, rejected 1.0.0, valid build 202612060001, manual release, invited tester, 235 characters in Notes and no attachment. The review account fields matched the dedicated vault item, and contact fields were populated. The en-US listing had one completed iPhone 6.1-inch screenshot and one completed iPad Pro 12.9-inch screenshot. Marketing, support and privacy URLs pointed to openpride.run. This metadata readback establishes neither installation nor review acceptance. The catalog returned zero in-app purchases and zero subscription groups. The availability endpoint returned HTTP 404, leaving territory settings unverified. Both paired mobile devices were unavailable. The existing [response draft](2026-12-07-app-review-guideline-2-1-response-draft.md) stays under its current release owner. Reconcile the live thread and physical evidence before responding.
- [Android discovery](https://github.com/open-group-ai/openpride-android/pull/11), [planning](https://github.com/open-group-ai/openpride-android/pull/12) and [API 36](https://github.com/open-group-ai/openpride-android/pull/13) passed self-hosted CI. [Series changes](https://github.com/open-group-ai/openpride-android/pull/14) reached [main](https://github.com/open-group-ai/openpride-android/pull/15) at `0eb1a05`. The previous production bundle for `run.openpride.app` 0.1.0 (2), target SDK 36, has SHA-256 `536b0d0371f7d6fdb5465d46a4171ae63226cd04f61bdbe6dafe5189d53cb528`. The signature, upload certificate, manifest and bundletool validation passed. Retained on the release relay by digest. [Private alert management and reviewed proposals](https://github.com/open-group-ai/openpride-android/pull/16) reached [main fe9b6de](https://github.com/open-group-ai/openpride-android/pull/17). The self-hosted release job (run 49067073214) passed. The signed 0.1.0 (3) bundle for `run.openpride.app` targets API 36 and uses `openpride.run`. SHA-256 `7009db7db457439f7b5776ae3516a8f8ae750444a09f2fcb07c695eaffac49e6` matched the immutable copy on release-eu-01. The signing certificate matched the prior upload identity. Bundletool validated the bundle and manifest. The local source tree matched main. Each flavor passed 25 focused unit tests across API, models and link policy. No store distribution is implied. The shared publisher authenticated, but three read-only Publisher API calls returned 404 for the package. Recheck the Console record and first artifact with the shared publisher. The upload key was backed up and retrieved. Only a verified distribution certificate for the correct package and flavor belongs in `MOBILE_ASSETLINKS_JSON`. The API refuses missing, malformed and cross-environment associations.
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

The authorized vault search did not identify an OpenPride or shared central Stripe sandbox credential. Use the central billing owner’s scoped test configuration when available. No approved products, sandbox transactions, subscription entitlements or billing verification are claimed here.
