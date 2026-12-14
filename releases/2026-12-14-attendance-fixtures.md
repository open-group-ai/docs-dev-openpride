# Rolling attendance test data

[OpenPride iOS 30](https://github.com/open-group-ai/openpride-ios/pull/30) uses `fx-hybrid-circle-1` for the two current modes. The online option links to a public example page. The separate `fx-withdrawn-online` fixture has only in-person attendance and a historical online withdrawal. Both fixtures use rolling dates in development. No production seed was run.

The optional host-change test requires both `TEST_RUNNER_OP_CHANGE_HANDSHAKE` and `TEST_RUNNER_OP_CHANGE_SLUG`. Use a separate mutable hybrid event whose in-person registration starts as optional or walk-in. The operator makes registration mandatory after the test writes `chosen`. The shared rolling series already requires registration.

[Withdrawal history](https://github.com/open-group-ai/openpride/pull/355) and [public host link](https://github.com/open-group-ai/openpride/pull/357) passed API typechecking and five isolated database tests, including public event details after reseeding. Swift typechecking passed with the simulator SDK. Independent attendance audits await an authorized development host.

API promotions [356](https://github.com/open-group-ai/openpride/pull/356) and [358](https://github.com/open-group-ai/openpride/pull/358) passed CI 49186164620 and 49186619459, archive verification, backup, readiness and revision checks at ccc4ecd6472e and 05fb01e8bcdf. The second release used SHA-256 `1654bb4a6db524c567aed278888359207ddee4bddac987f6bafb6a5a52f841a2`.
