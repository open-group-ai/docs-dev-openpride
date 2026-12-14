# Android account entry and discovery

[Android #22](https://github.com/open-group-ai/openpride-android/pull/22) promotes [#21](https://github.com/open-group-ai/openpride-android/pull/21). The production debug variant passed unit tests, lint and assembly. No production account was created. The Play listing, release installation and independent device confirmation remain open.

Account calls POST /api/v1/auth/signup with a display name, email, password and explicit consent. The client adopts the member session and CSRF token using the sign-in path. POST /api/v1/auth/password-reset sends only a normalized email. The user completes recovery from their email. Passwords stay out of saved UI state. Privacy and deletion lead to /me/privacy in a separate browser session.

Demo access requires the staging base and an affirmative response from /api/v1/auth/methods before POST /api/v1/auth/demo. Tests use a fake transport. The production client skips both demo requests. Keep real personal information out of shared demos.

Discover links to the current environment for cities, places, community, news, Passport and the needs shortlist. Event detail has one full heading below the back control. To roll back, revert #21 on develop and promote the verified revert through main. No database or signing change is required.

## Event search

[Android #24](https://github.com/open-group-ai/openpride-android/pull/24) reached main at `4bb5819`. Event queries wait 300 ms after the last edit. A new query or explicit search cancels the previous request. Concierge requires explicit submission. Virtual time tests cover cancellation and dispatch. Keyboard dismissal and layout still need independent device confirmation.

## Discover cards

[Android #26](https://github.com/open-group-ai/openpride-android/pull/26) reached main at `f30cdff`. Discover keeps the supplied venue and city. Only online events with neither value show a remote location fallback. A nonblank series_public_id or a resolved series adds a series label. All 54 isolated JVM combinations passed across English, Portuguese and Spanish. Device confirmation remains open.
