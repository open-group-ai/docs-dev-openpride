# Registration and email links · December 13

Public registration grants member access only. Existing roles are unchanged. Grant staff permissions separately. Password signup still accepts the existing request. When emailSignup is enabled in GET /api/v1/auth/methods, POST /api/v1/auth/email-signup accepts an email address. Existing accounts receive no registration email and should use sign-in.

The web form sends the token, matching email, displayName and acceptTerms to POST /api/v1/auth/signup. The transaction redeems a hashed verify token, creates a passwordless verified member and records consent and audit together. Sign-in links require confirmation. New registration, sign-in and reset tokens travel in URL fragments. Do not record these URLs or mail bodies. Keep the fragment-aware client deployed while outstanding links remain valid.

Isolated database tests covered consent, wrong address, expiry, mixed credentials, concurrent submissions, role assignment, purpose separation and subsequent sign-in. The parser test covers both link formats and conflicting tokens. Tests used a local outbox without sending mail. Provider delivery and native signup remain separate checks.

## Production

Each release used affected CI and a verified archive, backup and readiness check. Schema remained at 36 migrations. Use the previous release directory recorded during activation for rollback. If rolling back fragment support, restore query-format mail generation first and allow old links to expire.

| Release | Revision and CI | Backup UTC | Archive SHA-256 |
| --- | --- | --- | --- |
| [#303](https://github.com/open-group-ai/openpride/pull/303) | [`783dba690690`](https://github.com/open-group-ai/openpride/actions/runs/49168761632) | `20261213215431` | `88178f7c3055edd374cef05d52279a2c759b2006e3a52eea1a3e8a92860cd34b` |
| [#305](https://github.com/open-group-ai/openpride/pull/305) | [`63af84885905`](https://github.com/open-group-ai/openpride/actions/runs/49169278837) | `20261213215937` | `f0448b65bfd4eb3d74379de394ea685e720b2a38284a981c9cdd9f949ef8e752` |
| [#307](https://github.com/open-group-ai/openpride/pull/307) | [`06f1a7fa2501`](https://github.com/open-group-ai/openpride/actions/runs/49169778329) | `20261213220358` | `6a9f2c689c783f5792dfc1fb6f38c246c06bd481c06d70f2cefb70ba20226ec2` |
