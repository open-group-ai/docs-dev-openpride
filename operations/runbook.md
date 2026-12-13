# OpenPride operations runbook

## Environments
| Env | URL | Port | systemd units | DB | Env file |
|---|---|---|---|---|---|
| prod | https://openpride.run | 29901 | `openpride-prod-api`, `openpride-prod-worker` | `openpride_prod` | `/etc/openpride/prod.env` |
| dev | https://dev.openpride.run | 29911 | `openpride-dev-api`, `openpride-dev-worker` | `openpride_dev` | `/etc/openpride/dev.env` |

Production runs on the pinned non-adult host `prod-n-r`. Confirm inventory, hostname, free space, active units and DNS before every change. Development is a separate environment. Its DNS did not establish a safe current deployment target on 13 December. Do not use historical aliases or reuse a production release path for development.

Secrets live only in the env files (root:<app user> 0640) and `/etc/grupo-open/<app>/in-apps-inference.token`; never commit or print them.

## Funded inference

On `prod-n-r`, use the [shared HTTPS endpoint](https://github.com/open-group-ai/grow-ops/blob/develop/IN-APPS-INFERENCE-CONTRACT.md) at `https://nsvx.com/internal/inference/route` with the OpenPride production identity. Loopback port 8600 requires a local gateway and has no listener on this host. Keep development credentials and user-authorized provider connections separate.

For each request the [client](https://github.com/open-group-ai/openpride/pull/244) generates an opaque request reference. It checks the returned app project, request reference, policy version, verification status, tier, provider, model, effort and usage before using any text. A failed check records `invalid_receipt` and triggers the local fallback. Model choice and tier limits belong to the [central service](https://github.com/open-group-ai/nsvx-bot/blob/7e2b0517c/clone/backend/clone/inference/in_apps.py).

After a move, verify the approved endpoint in the API and worker without logging environment values. Check aggregate successes and failure categories by purpose in `ai_usage`. Readiness alone cannot establish inference availability. Preserve the previous environment in a root-only backup and restore it with the previous release on rollback.

## Deploy
1. Merge the feature PR to `develop`, then open the release PR to `main`. Require the self-hosted affected check, protected checks and one release owner. Record the head SHA and CI run attempt.
2. Verify the GitHub artifact ZIP digest, extract it, run `sha256sum -c openpride.sha256` and compare the tar digest with the CI log. Require the embedded `source-tree` to equal the merged main tree. Stop on any mismatch. Stage the same sealed archive by digest on `release-eu-01` and verify again on the target.
3. Hold `/srv/openpride/prod/.release.lock` with flock. Record the prior `current` target. Verify schema, take a mode 0600 custom-format backup and inspect its restore inventory before activation. This procedure assumes unchanged migrations and seed data. Plan and review any database changes separately.
4. Extract into a fresh `releases/<UTC>-<main-short-sha>` with service group read access. Set `REVISION.env`, validate entry points and atomically replace the symlink with a same-directory rename. Restart API and worker. Roll back immediately on readiness, revision, service or artifact mismatch. Retain the backup and prior release. The historical deploy script rebuilds and prunes releases and is unsuitable for this promotion.

## Verify
```bash
curl -s https://openpride.run/readyz
curl -s https://openpride.run/api/v1/revision
```
`readyz` must show `ok:true`, `db:"ok"`, the expected revision and all migrations.

## Rollback
```bash
ssh prod-n-r 'cd /srv/openpride/prod && ls releases'   # choose previous release
# Under the same release lock, after checking the previous path and schema compatibility
ssh prod-n-r 'cd /srv/openpride/prod && flock -n .release.lock bash -ec "test -f releases/PRIOR_RELEASE/REVISION.env && ln -s releases/PRIOR_RELEASE .rollback && mv -T .rollback current && sudo systemctl restart openpride-prod-api openpride-prod-worker"'
```
Replace `PRIOR_RELEASE` with the recorded directory name. Verify both services and the prior revision again. Migrations are additive, do not roll back schema without a written plan.

## Logs
```bash
ssh prod-n-r 'sudo journalctl -u openpride-prod-worker -n 100 --no-pager'
```
Worker logs are JSON lines (`job_ok`, `job_failed`). Outbox dead letters are visible in `/admin` → Outbox.

## Admin access
Accounts whose email is in `ADMIN_EMAILS` get the `admin` role at API start (never removed automatically).
