# Thirteenth production release: landing where/when search and shareable, resettable Explore filters (2026-12-06)

Task: OP-EVO-2026-12-06-02 D (the web-only landing and web app slice).
Release: PR open-group-ai/openpride#22, production revision `1437447`. No migration.

## Delivered
- **Landing:**
  - one clear discovery action: a city field (suggestions from real listed cities) and the date presets Any time, Today and This weekend, which open `/discover` with filters in the URL;
  - This weekend runs Saturday to Sunday in the visitor's calendar, or only the remaining days once the weekend has started;
  - a visible organiser route ("List or claim an event" → `/organize`).
- **Explore (`/discover`):**
  - one removable chip per active filter, with localized dates;
  - Reset all;
  - Share, which uses the native share sheet on touch devices and otherwise copies the exact filtered URL, announced through `role=status`;
  - the search box follows the URL on back/forward;
  - when a chosen city has no events, other cities with real listed events are offered, same country first.
- **Narrow screens:** fixed 320 px horizontal overflow that was already in production. The header's sign-in cluster and the landing hero overflowed with long ES and PT strings: a nowrap badge, a grid item with no minimum width, and non-wrapping example chips.

## Verification
- `tsc` and `vite build` pass. A `presetRange` check covers a weekday, Saturday, Sunday and the year boundary.
- Dev QA `qa-d1.mjs`, anonymous with nothing written, passed every check at 1440 (pt-PT), 390 (en) and 320 (es):
  - the hero search and organiser route are visible;
  - keyboard arrows select the weekend preset, and submitting opens Explore with the matching filters;
  - chip removal is per filter, and Reset all clears the URL and the chips;
  - Share copies the current URL and announces it;
  - back restores the search box;
  - the nearby cities appear for an empty city and lead to results;
  - axe WCAG 2.2 AA reports no violations on the landing, chips and empty states, with no horizontal scroll at any width.
- **Performance with an identical profile** (Chromium, 4× CPU throttle, about 6.4 Mb/s at 150 ms latency, median of 3 cold runs):

  | Page and width | Production baseline before the release (LCP / CLS) | Dev with the change (LCP / CLS) |
  |---|---|---|
  | `/` at 390 | 1816 ms / 0.030 | 1800 ms / 0.042 |
  | `/` at 1440 | 1948 ms / 0.019 | 1792 ms / 0.017 |
  | `/discover` at 390 | 1804 ms / 0.016 | 1816 ms / 0.002 |
  | `/discover` at 1440 | 1852 ms / 0.004 | 1892 ms / 0.004 |

  Every value is within the budgets (LCP ≤ 2.5 s, CLS ≤ 0.1).
- **Bundle size (gzip):** the entry chunk grew 413 B (+0.3%, mostly translations) and the Discover chunk grew 825 B.
- **Production:** `qa-d1.mjs` passed every check against https://openpride.run, and `prod4` passed 14/14.

## Not in this slice
- Smart App Banner and storefront link: these wait for OP-LP-002 (a live App Store listing).
- iOS modernization rows: these need a new build and a physical device.
