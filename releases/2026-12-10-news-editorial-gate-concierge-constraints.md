# 2026-12-10 · News editorial gate, syndicated-copy collapse, Concierge constraints

Task: OP-EVO-2026-12-10-01 §2 (P0 publication controls, P1 trustworthy search).
Fixes QA-20261209-OP-WEB-001 (explicit headlines and syndicated duplicates in `/news`) and the parsing and Basic-mode parts of QA-20261209-OP-WEB-002.

## What changed

### News publication (API)
- Migration `0029_news_editorial_gate.sql` adds the `pending` status, `canonical_url`, `duplicate_of`, `hold_reason`, `reviewed_at` and `news_decisions`. All changes are additive.
- Migration `0030_news_review_attempts.sql` adds `review_attempts` and requeues the items that were wrongly held as `classifier_rejected:http_*`.
- Ingest stores new items as `pending`. When a source changes a headline or excerpt, that item goes back to `pending`. Retractions are preserved.
- `reviewNews()` in `apps/api/src/lib/news.ts` is the editorial pass. It runs separately from summarisation, in this order:
  1. A deterministic screen (`apps/api/src/lib/newsPolicy.ts`) checks the headline, excerpt and URL slug. It holds explicit material (`explicit:*`) and sexualised framing (`ambiguous:*`). Identity words are never a reason to hold. Phrases such as "same-sex", "sexual health", "sex education" and "sexual orientation" are exempt, with PT and ES equivalents.
  2. The classifier writes the summary and returns two flags, `explicit` and `ambiguous`. If either is set, the item is held.
  3. The generated summary is screened again.
  4. Syndicated copies are linked to one lead, then the item is published.
- The inference gateway runs with `content_rating=general` and refuses adult material with `422 {code: adult_content_refused}`. The gateway client now keeps that machine code in the error (`http_422:adult_content_refused`). That code holds the item as `classifier:adult_content_refused`, because the gateway's refusal of the item is a content verdict.
- Every other classifier error is treated as transient. An item stays `pending` and retries. After 5 failed attempts it goes to the editor queue. A pass stops calling the classifier after 3 consecutive failures. Items that were already approved keep serving the whole time.
- Regression found and fixed on 10 December: the first version of the classifier instructions listed adult terms. The gateway then refused every `news.summarize` call, and new items stayed pending. The instructions were reworded (a probe from the prod host returned 200 for EN and PT samples), and a unit test now keeps adult terms out of the system prompt.
- A copy counts as syndicated only when it falls within a 72 h window and also matches the lead in one of these ways:
  - the same canonical URL
  - the same distinctive URL slug
  - a headline with Jaccard similarity ≥ 0.85, plus publication within 2 minutes or excerpt similarity ≥ 0.6
- A weak shared title key never merges two items.
- Feed, search, city pages and Concierge show one card per story, and each card has `alternative_sources`. The detail response adds `alternatives` and `lead_id`, and also merges the alternatives into `related` so older web, iOS and Android clients still see them.
- The admin news queue accepts `status=pending` and shows `hold_reason` and the decision history. Editor and moderation hold and restore actions are recorded in `news_decisions`.
- `node apps/api/dist/newsBackfill.js` re-reviews published items in bounded, restartable batches. It runs as a dry run by default; `--apply` writes. Already-published items are re-screened and deduplicated without calling the classifier.

### Concierge (API)
- "Alcohol-free" (an attribute of the event) and "free admission" (a price) are now parsed independently in code for EN, PT-PT and ES (`mentionsFreePrice`, `mentionsAlcoholFree`, `mentionsFamily`).
- These deterministic results override the model's intent, so the model can neither add nor drop a price, alcohol or family constraint.
- Root cause of the permanent "Basic mode": `ai_usage` recorded `concierge.intent` failures as `schema_mismatch:free_only/family/alcohol_free/categories/keywords`. The prompt asks the model to return null for unknown fields, but the schema rejected null. The fields now accept null and are normalised.

## Evidence (UTC)

| Step | Result |
| --- | --- |
| PRs | openpride #131, #132, #133, #135, #136, #137 and the bounded-retry fix; releases #134 and later develop→main PRs |
| Unit | `news-policy.test.ts`: 9 production headlines that must be held, 17 clean controls in EN/PT-PT/ES, syndication checks against unrelated stories. `concierge-constraints.test.ts`: a 10-row table in EN/PT-PT/ES plus null tolerance |
| DB | `news-gate.db.test.ts` 6/6: pending items stay invisible, classifier failure and retry, holds with history, duplicate collapse and idempotent retries, a source change triggers re-review, moderation hold and restore, backfill dry run / apply / restart, transient failures |
| Dev backfill | 403 examined: 336 published, 41 held, 26 copies collapsed, 0 deferred |
| Prod backfill (20e19023fea3) | Dry run, then apply. 396 examined: 328 published, 39 held, 29 copies collapsed |
| Prod read-back | Top 100 `/api/v1/news`: 0 duplicate titles and 0 explicit or sexualised headlines; 12 lead cards with alternatives. `/search` returns 0 news results for porn, onlyfans and sexy; 16 sources |
| Concierge, prod 6f23e4b29871 | "Alcohol-free, family-friendly events in Porto" in en, pt-PT and es returns `ai:true`, city Porto, `free_only:false`, `alcohol_free:true`, `family:true`. Prod has 0 published events, so the answer honestly says there are none. On dev, all three languages return 1 matching event |
| Gateway probe from the prod host | The first classifier prompt got `422 adult_content_refused` and the reworded prompt got 200. The legitimate titles held during the regression were requeued by migration 0030 |
| Prod after the fix (db3b7f26f247) | Over 10 minutes `news.summarize` returned 9 ok; the remaining failures were before the deploy. 13 new items were published, 1 is still pending with retries. Top 100: 0 duplicate titles, 0 flagged, 11 leads with alternatives |

## Known follow-ups
- Five items fetched before the gate are still in `review` with no `hold_reason`. These are legacy holds from the old "sensitive → review" rule, which hid violence and health reporting. An editor should decide each one in the admin news queue (status=review). They were left alone so that no possible editor decision is overridden.
- The Concierge returns no Porto results on prod because prod has 0 published events. That is a supply gap, not a parsing bug.

## Rollback
- Redeploy the previous release. Both migrations are additive.
- Holds stay in `review` and can be reversed from the admin news queue. Every change is recorded in `news_decisions`, and backfill runs carry a `run_id`.
