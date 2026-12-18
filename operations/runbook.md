# OpenPride operations runbook

## Environments
| Env | URL | Port | systemd units | DB | Env file |
|---|---|---|---|---|---|
| prod | https://openpride.run | 29901 | `openpride-prod-api`, `openpride-prod-worker` | `openpride_prod` | `/etc/openpride/prod.env` |
| dev | https://dev.openpride.run | 29911 | `openpride-dev-api`, `openpride-dev-worker` | `openpride_dev` | `/etc/openpride/dev.env` |

Both environments run on the pinned non-adult host `prod-n-r`, with separate service users, units, databases and release paths. Development moved there on 16 December. Confirm inventory, hostname, free space, active units and DNS before every change. Never reuse production paths or credentials for development.

Secrets live only in the env files (root:<app user> 0640) and `/etc/grupo-open/<app>/in-apps-inference.token`; never commit or print them.

## Funded inference

On `prod-n-r`, use the [shared HTTPS endpoint](https://github.com/open-group-ai/grow-ops/blob/develop/IN-APPS-INFERENCE-CONTRACT.md) at `https://nsvx.com/internal/inference/route` with the OpenPride production identity. Loopback port 8600 requires a local gateway and has no listener on this host. Keep development credentials and user-authorized provider connections separate.

For each request the [client](https://github.com/open-group-ai/openpride/pull/244) generates an opaque request reference. It checks the returned app project, request reference, policy version, verification status, tier, provider, model, effort and usage before using any text. A failed check records `invalid_receipt` and triggers the local fallback. Model choice and tier limits belong to the [central service](https://github.com/open-group-ai/nsvx-bot/blob/7e2b0517c/clone/backend/clone/inference/in_apps.py).

After a move, verify the approved endpoint in the API and worker without logging environment values. Check aggregate successes and failure categories by purpose in `ai_usage`. Readiness alone cannot establish inference availability. Preserve the previous environment in a root-only backup and restore it with the previous release on rollback.

## Deploy

Follow [deploy/README.md](https://github.com/open-group-ai/openpride/blob/develop/deploy/README.md) in the monorepo.

- **Development.** After `ci.yml` passes on `develop`, run `bash deploy/deploy-dev.sh RUN_ID` from a clean develop tip, with the development JSON on stdin. It verifies the artifact, runs the migrations and seed, switches the units and compares local and public readiness.
- **Production.** Open the `develop` → `main` release PR and wait for the required checks. From a clean checkout of the reviewed tip, run `bash deploy/deploy.sh PR_NUMBER CI_RUN_ID PRIOR_SHA256`, using the successful `pull_request` run of that PR. The helper merges, stages the sealed archive by digest through the release relay, checks 10 GiB free and under 90% disk use, takes a database dump and activates under `/srv/openpride/prod/.release.lock`. It restores the previous release if verification fails.
- The helper refuses migration and seed changes. Plan schema work separately, covering backup, restore, compatibility and rollback.
- Record the CI and release digests, merge commit, previous release directory, backup and readiness in the release receipt. If a run stops after the merge, reconcile `main`, the active revision and the recorded archive before resuming. Never rebuild during recovery.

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
New accounts get only the `member` role. Since 13 December no configuration grants `admin` automatically. An existing admin assigns roles in `/admin` → Users, which is audited. Source review and import commits also require a human (`real` or `internal`) admin account.
