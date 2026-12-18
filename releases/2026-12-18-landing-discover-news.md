# Landing, Discover and real news · 18 December 2026

Five web releases shipped to development and then production on prod-n-r. Each one was verified by its /readyz revision and 49 migrations, with no migration or seed changes. Desktop and mobile screenshots were taken in light and dark mode against the production API.

## Shipped

- [Landing and Discover](https://github.com/open-group-ai/openpride/pull/482): photo hero with credits; search pill with Lisboa, Porto, Today, This weekend, Free and Online chips; filters behind one toggle; less text on event detail and Concierge.
- [Empty states](https://github.com/open-group-ai/openpride/pull/483): the Online shortcut label and link were fixed; community empty states now offer join, events and resources; `/img/` is cached for a day.
- [Discover zero results](https://github.com/open-group-ai/openpride/pull/486): the recovery card renders only when it offers an action.
- [Latest news](https://github.com/open-group-ai/openpride/pull/488): the landing shows four published, source-attributed news items matched to the locale's region (pt, es, global).
- [Screens](https://github.com/open-group-ai/openpride/pull/490): Cities shows Lisboa and Porto photo tiles in place of launch-gate text; `/sign-in`, `/login`, `/sign-up` and `/register` redirect to the auth pages; the duplicate News notice was removed; Organisations hides filters when empty.
- [Extension 1.15.2](https://github.com/open-group-ai/open-group-ai-chrome-extension/pull/208) and the [Android Discover title row](https://github.com/open-group-ai/openpride-android/pull/35) were merged. The Android change compiles, but it was not run on a device.

## Native apps and extensions

Merged later the same day. None of these is in a public store yet.

- [Shared Open Group extension 1.15.7](https://github.com/open-group-ai/open-group-ai-chrome-extension/pull/218): the OpenPride panel is titled **Save an event**. It shows a link card with the trackers removed, one **Continue in OpenPride** action, **Find event on this page**, a paste field and a poster target. The release record lists it as a local package only.
- [Standalone openpride-chrome-extension 0.2.0](https://github.com/open-group-ai/openpride-chrome-extension/pull/5): the popup shows a link preview card, **Public link** and **Trackers removed** chips and one **Continue in OpenPride** button. The standalone listing stays retired as a release path.
- [iOS ac660d1](https://github.com/open-group-ai/openpride-ios/pull/39): the Community feed and News footnotes were removed, and the Concierge, Cities and capture subtitles were shortened. Checked in a Debug build on the iPhone 18 Pro simulator.
- Android: [bottom navigation labels](https://github.com/open-group-ai/openpride-android/pull/36) cap text scaling at 1.4x, and the Save a link intro is shorter. Checked on an API 35 emulator. [Discover](https://github.com/open-group-ai/openpride-android/pull/37) gained a brand header, an empty state and a Latest news section that reads `/api/v1/news` for the device language (cbd7b72).

## Blocker: production event supply

Production has 0 organisations, 0 upcoming events and 0 graph sources. Lisboa and Porto are still in `development`. Source creation, terms review and import commit require a human admin (`account_type` real or internal), and demo admins receive `human_reviewer_required`. A reviewed CSV of 23 ILGA Portugal Centro LGBTI+ programme events, with the admin steps, is in [real-data-lisboa-2026-12-18](https://github.com/open-group-ai/openpride/blob/develop/prompts/tasks/real-data-lisboa-2026-12-18.md).
