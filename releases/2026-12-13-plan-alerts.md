# Plan continuity on iOS

[Implementation](https://github.com/open-group-ai/openpride-ios/pull/25) and [source promotion](https://github.com/open-group-ai/openpride-ios/pull/26) reached main at eaa5852. Distribution remains open under OP-WEB-004.

- Plan rows show source differences and travel conflicts. Keeping the latest version acknowledges it for the group. Marking changes seen affects the viewer.
- Owner replacement checks a single event swap against the displayed source, target and plan revision. Confirmation sends the server digest, base revision and a stable retry key for that preview.
- Notification history uses server categories, unread state and currently visible plans. Global mark-read is hidden when filtered. Quiet hours preserve the latest digest and reminder preferences.
- Mac128 passed focused Swift typechecking for the simulator SDK and three XCTest cases on the host. Five API tests passed across history, continuity and recovery. No device or App Store verification is implied.
