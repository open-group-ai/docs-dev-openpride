# Performance budgets (OP-EVO-2026-12-06-01 §5)

Budgets were set after measuring, not before. Each number below was measured with the scripts and conditions described. Re-measure before and after any optimisation.

## Budgets

| Area | Metric | Budget | Measured on dev, 2026-12-05 (revision 140aa90) |
|---|---|---|---|
| API, server side | p95 for discovery, search, city hub and event detail | ≤ 50 ms | 1–3 ms (curl on the host, n=30) |
| API, as clients see it | p95 from another region | ≤ 300 ms | 102–130 ms (includes about 100 ms of network round trip) |
| Web, mobile | LCP (390 px, 4× CPU throttle, ~6 Mbps, 150 ms RTT, cold cache) | ≤ 2.5 s | 1.59–2.10 s |
| Web, mobile | CLS | ≤ 0.1 | 0.000–0.017 (city hub and event page were 0.22/0.23; fixed in 140aa90) |
| Web, mobile | Bytes transferred on first view | ≤ 350 KB | 257–277 KB |
| Web | Duplicate API requests per view | 0 | 0 |
| Event intake | Poster image to draft, round trip | ≤ 12 s (gateway client timeout) | 5.9–9.0 s |

**Production, 2026-12-05 (`f898640`), same conditions:**
- mobile LCP 1.59–2.00 s;
- CLS 0.000–0.005;
- 257–278 KB per first view;
- no duplicate API calls;
- API p95 102–117 ms from another region.

All within budget.

## How to measure

- **Client-side API latency and web vitals.** Run `perf.mjs` (Playwright plus fetch) from the QA scratch area against `https://dev.openpride.run` or production. It reports API p50/p95 (n=30, sequential), then for each page the median of 3 runs of TTFB, FCP, LCP, CLS, bytes, request count and duplicate API calls.
- **Server-side latency.** Run curl against the API's localhost port on the application host (`prod-n-r` since the move), so network time is excluded. The 2026-12-05 figures were taken on the previous host.
- **Layout shifts.** `cls.mjs` lists the source of each layout-shift entry.

## Known limits

- These are synthetic lab measurements; there is no field RUM yet. Privacy-safe analytics do not collect per-user timing. Any field measurement must stay aggregate and consent-respecting.
- iOS cold launch was measured only on the iPhone 18 Pro simulator: 1.80 s average with `XCTApplicationLaunchMetric` (openpride-ios develop 70b153e). Device launch and navigation times are not yet measured.
