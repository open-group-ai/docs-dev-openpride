# Android links and host labels

At 22:36 UTC on 13 December 2026, [Android #19](https://github.com/open-group-ai/openpride-android/pull/19) reached [main at efeb706](https://github.com/open-group-ai/openpride-android/pull/20). The [staging link finding](https://github.com/open-group-ai/openpride/blob/develop/prompts/tasks/qa-20261209-op-and-002.md) also identified production text in staging. Event Detail and Account now display the host from the API base used by their actions. Edit the generator in `scripts/strings.py` to change these labels.

| Build | Expected action and manifest host | Checked result |
| --- | --- | --- |
| staging | dev.openpride.run | Both labels in English, Portuguese and Spanish matched |
| prod | openpride.run | Both labels in English, Portuguese and Spanish matched |

Checked manifest substitution for HTTPS paths under `/events/` and `/capture/r/`. Eleven focused JVM checks passed per API base. The server association test and [promotion CI](https://github.com/open-group-ai/openpride-android/actions/runs/49172875404) passed. Public canonical event identifiers retain their production host. To roll back the labels, revert the first-parent change from #19 on develop, regenerate resources and promote after CI.

## Device and distribution evidence still required

At 22:29 UTC the authenticated [generated APK lookup](https://developers.google.com/android-publisher/api-ref/rest/v3/generatedapks/list) returned package not found for run.openpride.app codes 3 and 4. The production association URL returned HTTP 404. The shared publisher needs to verify the Console record and first artifact and obtain the Play signing certificate. Keep the upload certificate out of production associations. Restore authorized development routing before staging checks. Confirm a signed install resolves an event and a valid account-bound resume link only for the intended environment. No store upload or device result is claimed here.
