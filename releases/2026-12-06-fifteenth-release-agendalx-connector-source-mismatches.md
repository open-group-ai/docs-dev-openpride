# Fifteenth production release: Agenda Cultural de Lisboa connector and source field mismatches (2026-12-06)

Task: OP-EVO-2026-12-06-02 C ("one new authorized feed verified end to end") and B2 ("field-mismatch detection").
Release: PR open-group-ai/openpride#24, production `9436eb8`, migration `0019_agendalx_mismatch.sql` (additive).

## Rights review (recorded evidence; activation is a human step)
- dados.gov.pt lists the dataset "Agenda Cultural de Lisboa" (publisher: Município de Lisboa) under **CC BY 4.0**. Its resource is the JSON API `https://www.agendalx.pt/wp-json/agendalx/v1/events`.
- agendalx.pt `robots.txt` allows all user agents and declares `Content-Signal: search=yes, ai-train=no, use=reference`. OpenPride fetches as `OpenPrideBot/1.0 (+https://openpride.run)` for listing and reference only. Nothing is used for AI training.
- dados.cm-lisboa.pt sits behind a bot challenge. It was not worked around; dados.gov.pt was the source of record.
- **Data minimisation:** only factual fields are stored: title, date and time, venue, free or paid, and the link back. No images and no descriptions. Attribution on every imported or merged record: "Agenda Cultural de Lisboa — Município de Lisboa (CC BY 4.0)".

## Delivered
- **New import format `agendalx`** (admin import dialog: "Agenda Cultural de Lisboa (JSON)"; preselected for agendalx.pt sources):
  - polite pagination (`?page=N`, 400 ms between pages, 80-page cap); a failure on page 1 fails the fetch and marks the source failing;
  - LGBTQ+ relevance filter on title, subtitle, excerpt, categories and tags; it avoids false matches such as "trans-românticas";
  - one event per upcoming occurrence (120-day horizon, at most 12), only when the source states **one clear start time** ("21h00", "às 18h"). Records with several or no stated times are listed as invalid ("time not stated") and never guessed;
  - category mapped from AgendaLX category slugs.
- **Field mismatches (B2):** when a source record merges into an event we already list, or confirms an existing link, start time, venue, free or paid, and cancellation are compared. Unknown values never count, and venue wording that one name contains is not a mismatch.
  - The import preview shows each mismatch next to the row.
  - The result is stored on the source link (`event_source_links.mismatch`, `mismatch_checked_at`).
  - Organizers see "Other sources disagree" in their review queue, with both values and a link to the source. Nothing about the event is changed automatically.
  - Every scheduled refresh re-checks the comparison, so a mismatch clears once the listing is fixed.
- **Scheduled refresh** supports `agendalx` sources: it confirms unchanged and linked records and re-checks mismatches. New or changed records still wait for a human-reviewed import.
- **Layout fix:** the signed-in header fits at 320 px (compact account button). Before this fix it overflowed by 2 px.

## Verification
- `agendalx-import.db.test.ts` (4 tests) covers:
  - parsing, the filter, time rules and occurrences;
  - mismatch rules;
  - pagination and failure;
  - the full HTTP flow: an invalid-JSON error; a preview with a merge and two mismatches; commit blocked until the terms review; provenance on created events; the link with its mismatches; the organizer queue; the refresh clearing the mismatch once the organizer fixed the listing; rollback.
- `imports.db.test.ts` and `partner-review.db.test.ts` pass. The existing merge test now also reports its 15-minute start mismatch.
- **Dev QA (`qa-agx.mjs`) against the live AgendaLX feed, with a synthetic admin, source and org:**
  - all 43 pages were fetched in 34 s;
  - 2 LGBTQ+ records matched. "Grande entre os assassinos" (8 Dec, 21h00, Teatro Villaret) merged into the existing OpenParty listing with no mismatch. "Museu Fora do Armário" was reported "time not stated";
  - commit was refused before the terms review; after the dev-only review, the commit linked the event, and the event shows "also listed by Agenda Cultural de Lisboa";
  - the review page and the import dialog were checked at 1440 (pt-PT), 390 (en) and 320 (es): axe WCAG 2.2 AA clean, no horizontal scroll, no console errors before axe;
  - rollback removed the link and left the OpenParty event intact, and all synthetic data was deleted.
- `qa-d1` dev passed every check.
- **Production:**
  - `/readyz` reports `9436eb8` with migration 0019;
  - the `input_kind` CHECK includes `agendalx`, and both new link columns exist;
  - the import route returns 401 when signed out;
  - the production host reaches the AgendaLX API (HTTP 200, 76 KB, 0.05 s);
  - `prod4` passed 14/14 and `qa-d1` passed every check.

## Remaining human step (production)
No source is registered in production (`graph_sources` is empty). To activate:
1. A human admin opens Admin → City launch and adds the source:
   - city: Lisboa; kind: municipal dataset; owner: Município de Lisboa;
   - URL: `https://www.agendalx.pt/wp-json/agendalx/v1/events`;
   - licence: CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`);
   - attribution: "Agenda Cultural de Lisboa — Município de Lisboa (CC BY 4.0)";
   - refresh: daily.
2. The admin records the terms review with the dados.gov.pt evidence above.
3. The admin previews with "Fetch from the source URL", checks the rows and commits.
