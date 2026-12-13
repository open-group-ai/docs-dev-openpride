# Mobile discovery navigation

[Change 314](https://github.com/open-group-ai/openpride/pull/314) wraps Explore and Concierge tabs, reserves footer and scroll clearance above the opaque bottom navigation and keeps account and theme controls available on narrow screens. The filter panel updates results live. Close and Apply filters collapse the panel with different focus destinations.

The web typecheck and catalog parity test passed. Check the current independent report before closing visual findings. Acceptance covers header actions, touch targets, long labels, focus, the final footer line and both themes at phone and tablet widths. The historical dev hostname is outside approved deployment routing.

[Release 315](https://github.com/open-group-ai/openpride/pull/315) promoted [CI 49174885354](https://github.com/open-group-ai/openpride/actions/runs/49174885354). The combined archive SHA-256 was `78fbf085a6eed6157d9b3e94335482fc1611ba193e3b4fdc740d7bae00f5e65f` at CI, relay and production. Both services were active and the revision endpoint returned `7f4a6a841423`. The previous release was `06f1a7fa2501` with pre-release backup stamp `20261213225210`.

## Follow-up releases

Both web releases reused the unchanged API. Each deployment verified the archive checksum, service readiness and production revision. Backup stamps identify the corresponding pre-release database dumps.

| Release | CI run | Production revision | Backup stamp | Combined SHA-256 |
|---|---|---|---|---|
| [318](https://github.com/open-group-ai/openpride/pull/318) | [49175622748](https://github.com/open-group-ai/openpride/actions/runs/49175622748) | `43440867c723` | 20261213225924 | `af359bcc952e75d8dd410f01613dd314bda88fea26cef7e3af8359bd13316f62` |
| [323](https://github.com/open-group-ai/openpride/pull/323) | [49176594440](https://github.com/open-group-ai/openpride/actions/runs/49176594440) | `53a84cd45f9d` | 20261213230828 | `5b216afb5e8a20d0fccb7efe89556692dfb15f504911861c6cc328f0fe990a4d` |

[317](https://github.com/open-group-ai/openpride/pull/317) corrected the bottom bar backdrop filter. The served stylesheet matched the archive. Independent confirmation of footer clearance remains open. [322](https://github.com/open-group-ai/openpride/pull/322) corrected group headings for membership and post visibility. Eight database tests and twelve isolated render cases passed.
