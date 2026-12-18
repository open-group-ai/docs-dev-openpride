# Landing, Discover and real news · 18 December 2026

Five web releases shipped to development and then production on prod-n-r. Each one was verified by its /readyz revision and 49 migrations, with no migration or seed changes. Desktop and mobile screenshots were taken in light and dark mode against the production API.

## Shipped

- [Landing and Discover](https://github.com/open-group-ai/openpride/pull/482): photo hero with credits; search pill with Lisboa, Porto, Today, This weekend, Free and Online chips; filters behind one toggle; less text on event detail and Concierge.
- [Empty states](https://github.com/open-group-ai/openpride/pull/483): the Online shortcut label and link were fixed; community empty states now offer join, events and resources; `/img/` is cached for a day.
- [Discover zero results](https://github.com/open-group-ai/openpride/pull/486): the recovery card renders only when it offers an action.
- [Latest news](https://github.com/open-group-ai/openpride/pull/488): the landing shows four published, source-attributed news items matched to the locale's region (pt, es, global).
- [Screens](https://github.com/open-group-ai/openpride/pull/490): Cities shows Lisboa and Porto photo tiles in place of launch-gate text; `/sign-in`, `/login`, `/sign-up` and `/register` redirect to the auth pages; the duplicate News notice was removed; Organisations hides filters when empty.
- [Extension 1.15.2](https://github.com/open-group-ai/open-group-ai-chrome-extension/pull/208) and [Android Discover header](https://github.com/open-group-ai/openpride-android/pull/35) were merged. The Android change compiles, but it was not run on a device.

## Blocker: production event supply

Production has 0 organisations, 0 upcoming events and 0 graph sources. Lisboa and Porto are still in `development`. Source creation, terms review and import commit require a human admin (`account_type` real or internal), and demo admins receive `human_reviewer_required`. A reviewed CSV of 23 ILGA Portugal Centro LGBTI+ programme events, with the admin steps, is in [real-data-lisboa-2026-12-18](https://github.com/open-group-ai/openpride/blob/develop/prompts/tasks/real-data-lisboa-2026-12-18.md).
