# Lisbon source review · 13 December 2026

The public pilot remains closed. Production had no upcoming public events, reviewed sources, appointed Lisbon steward or event-specific practical facts. City Launch Studio requires eight real events in 30 days across three categories, five verified local entities (organizations, venues or city-specific resources), two independent reviewed sources, an accountable steward, at least 90% provenance coverage and no critical issues.

At production revision `8e330ab72c8b`, Lisbon and Porto each had zero events in the window, verified organizations, verified venues, verified city-specific resources, eligible source owners and active stewards. Both remained in development. The 17 general resources do not qualify. A second municipal preview again found 380 distinct listings and no eligible timed event. Seven isolated gate and review tests passed, including the exact threshold, each missing criterion, demo exclusion and human approval. Keep discovery, comparison and access details free.

## Agenda Cultural de Lisboa

The [municipal catalog entry](https://dados.gov.pt/pt/datasets/agenda-cultural-de-lisboa/) lists Município de Lisboa, CC BY 4.0 and the [events resource](https://www.agendalx.pt/wp-json/agendalx/v1/events). The catalog provides no refresh frequency. Treat polling frequency as an operator choice. Retain attribution and a link to each listing. Restrict any future import to reviewed facts. Exclude descriptions and imagery from publication.

A read-only retrieval via the existing importer received 38 data pages containing 380 distinct records, followed by an empty page. The relevance and date filters returned one candidate without a single stated start time. No time was inferred. No event, draft, source or rights approval was created.

The [import change](https://github.com/open-group-ai/openpride/pull/258) rejects failed or malformed continuation pages and an exhausted page budget. Preserve the previous evidence and organizer warnings on failure. Retry the preview after checking the feed. The same calendar validity and horizon apply to single-day and repeated dates.

For activation, a human source reviewer must verify terms, contact and ownership, record the permitted fields and review schedule, inspect a fresh preview and approve a genuine dated listing. Check its source revision, any conflicting fields and the rollback record. Do not count a source preview as pilot coverage.

## Venue evidence

The [Teatros catalog](https://dados.gov.pt/pt/datasets/teatros/) lists CC0 and an unknown refresh interval. The [municipal layer schema](https://services.arcgis.com/1dSrzEWVQn5kHHyK/arcgis/rest/services/POICultura/FeatureServer/4?f=json) supplies GlobalID, COD_SIG, name, address, contact, website and activity information. It has no structured fields for entrance, toilet, seating, quiet space or interpretation. No verified event-to-venue key was established. Keep the layer outside the practical facts registry. Never infer access from a venue name, general description or missing field. Use a reviewed organizer statement with scope and expiry, or link to the source and show uncertainty.

## Priorities for a consented pilot

1. Separate entrance and toilet evidence, following the distinction in [Wheelmap’s criteria](https://news.wheelmap.org/en/FAQ/). Ask participants to identify the source and find an alternative. Measure time to source in coarse bands without recording selected criteria.
2. Keep the city and dates when comparing nearby choices. [Everywhere Is Queer](https://www.everywhereisqueer.com/about) illustrates filterable local discovery. Measure aggregate shortlist-to-plan completions and funded inference cost per completed action. The practical shortlist uses deterministic matching.
3. Reduce repeat organizer work with reusable location references, following [Meetup’s venue selection](https://help.meetup.com/hc/en-us/articles/39790436736525-Creating-an-event). Measure time from authorized preview to reviewed publication. Require event-specific confirmation for each changed arrangement.
4. Make the source organizer easy to find, as in [Eventbrite’s contact and follow flow](https://www.eventbrite.com/help/en-us/articles/783059/). Measure returns after a consented update and keep unsubscribe available.

No production counter rows for compare, shortlist display, shortlist saves or practical source opens were present in the prior 30 days. A save and a completed plan are distinct outcomes. No conversion rate, retention estimate or target is established.

## Production receipts

| Release | Revision and CI | Restore point | Archive SHA-256 |
| --- | --- | --- | --- |
| [#259](https://github.com/open-group-ai/openpride/pull/259) | [`7f8476d95372`](https://github.com/open-group-ai/openpride/actions/runs/49132180617) | `20261213171454` | `7859e1be00af350d6815a258260ca773c1648231139810c60f5f54ca70a77b32` |
| [#261](https://github.com/open-group-ai/openpride/pull/261) | [`d9c31f2661f4`](https://github.com/open-group-ai/openpride/actions/runs/49139224138) | `20261213184748` | `c6ad5f8bac2a43a9bd3b39577aed43ef621259c65dc3578bb61734bedbe35f1e` |

The API and worker remained active with 35 migrations. Each archive matched the CI source tree and relay digest. No seed or schema changes were applied.

Ten focused import and practical evidence checks covered incomplete responses, request limits, calendar bounds and organizer corrections. The [shortlist update](https://github.com/open-group-ai/openpride/pull/260) applies publication status, city, event-local dates and exclusions before limiting candidates. Editing a requirement clears the previous results. Five database checks and an isolated out-of-order component check passed. API and web typechecks passed for both releases. These checks do not establish physical device behavior or a live provider grant.

## Event concentration

| Release | Revision and CI | Restore point | Archive SHA-256 |
| --- | --- | --- | --- |
| [#269](https://github.com/open-group-ai/openpride/pull/269) | [`2e177eb691ec`](https://github.com/open-group-ai/openpride/actions/runs/49156629115) | `20261213200324` | `5a6a60e437a7ecf962a5f5a0f9362a860654e297c856bb5f6686a569fbdb20f3` |

[Launch review](https://github.com/open-group-ai/openpride/pull/268) now reports distinct linked series and organizers for the same published, public, non-demo dates in the next 30 days. A missing link contributes no identity. Use these counts to spot repeated programming from one source. They do not change the launch criteria. Seven isolated tests passed, including eight dates with one series and two organizers. Both typechecks passed.

At revision `2e177eb691ec`, a read-only recount returned zero dates, series and organizers in both Lisbon and Porto. Keep the sample day plan unpublished until approved inventory exists. Visitors can still reach support resources directly from the empty homepage.
