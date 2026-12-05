# OpenPride operations runbook

## Environments
| Env | URL | Port | systemd units | DB | Env file |
|---|---|---|---|---|---|
| prod | https://openpride.run | 29901 | `openpride-prod-api`, `openpride-prod-worker` | `openpride_prod` | `/etc/openpride/prod.env` |
| dev | https://dev.openpride.run | 29911 | `openpride-dev-api`, `openpride-dev-worker` | `openpride_dev` | `/etc/openpride/dev.env` |

Host: `prod-public-eu-01` (51.77.85.58). nginx vhost `/etc/nginx/sites-enabled/openpride.run.conf` (www → apex; dev sends `X-Robots-Tag: noindex`). TLS: Let's Encrypt cert `openpride.run` (apex, www, dev), auto-renewed by certbot. Ports block 29900–29919 recorded in `/etc/grupo-open/PORTS.md`.

Secrets live only in the env files (root:<app user> 0640) and `/etc/grupo-open/<app>/in-apps-inference.token`; never commit or print them.

## Deploy
Branch flow: feature → `develop` → (PR) → `main`.
```bash
deploy/deploy.sh dev    # from develop, clean tree
deploy/deploy.sh prod   # from main, clean tree
```
The script builds, rsyncs to `/srv/openpride/<env>/releases/<ts>-<sha>`, runs `migrate.js` and `seed.js` (idempotent, approved sources/resources only), flips `current`, restarts units and waits for `/readyz` to report the new revision; on failure it restores the previous `current` and restarts. Five releases are kept.

## Verify
```bash
curl -s https://openpride.run/readyz
curl -s https://openpride.run/api/v1/revision
```
`readyz` must show `ok:true`, `db:"ok"`, the expected revision and all migrations.

## Rollback
```bash
ssh ogp 'cd /srv/openpride/prod && ls releases'   # choose previous release
ssh ogp 'sudo ln -sfn /srv/openpride/prod/releases/<release> /srv/openpride/prod/current && sudo systemctl restart openpride-prod-api openpride-prod-worker'
```
Migrations are additive; do not roll back schema without a written plan.

## Logs
```bash
ssh ogp 'sudo journalctl -u openpride-prod-worker -n 100 --no-pager'
```
Worker logs are JSON lines (`job_ok`, `job_failed`). Outbox dead letters are visible in `/admin` → Outbox.

## Admin access
Accounts whose email is in `ADMIN_EMAILS` get the `admin` role at API start (never removed automatically).
