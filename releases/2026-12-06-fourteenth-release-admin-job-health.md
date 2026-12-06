# Fourteenth production release: admin job health, run-now and dead-letter retry (2026-12-06)

Task: OP-EVO-2026-12-06-02 D ("Keep partner review and admin secure with concise freshness, moderation SLA, connector health and failed-job controls"; "Consolidate redundant entry points").
Release: PR open-group-ai/openpride#23, production `5ebcb8e`, migration `0018_job_runs.sql` (additive).

## Delivered
- **Persisted worker job health:** `job_runs` stores, per job:
  - last start, success and failure;
  - the last error, redacted (emails and long tokens are masked, capped at 300 characters);
  - duration, run and failure counts, and consecutive failures.
  The worker writes these on a best-effort basis, so a recording failure never stops the schedule. The schedule lives in `src/lib/jobs.ts`, shared by the worker and the admin view.
- **Status per job:**
  - Healthy;
  - Failing (any consecutive failure);
  - Overdue (not started within 3 intervals, and at least 10 minutes, so a restart is not an alarm);
  - Not run yet.
- **Failed-job controls (admin only, audited):**
  - `POST /api/v1/admin/jobs/:name/run` records a run-now request (unknown job → 404). The worker honours it on its next 5-second tick, so jobs never run inside the API process (`admin.job_run_requested`).
  - `POST /api/v1/admin/outbox/retry` requeues one dead message, or up to 100. Processed messages are never requeued (`admin.outbox_retried`).
  - `GET /api/v1/admin/jobs` returns the job health plus outbox pending, dead and oldest-pending counts.
- **Admin UI:**
  - a new Tarefas / Jobs tab: an attention count, queued and failed messages with Retry failed, and a job table with schedule, status, last success with duration, last failure with its error, runs, and Run now;
  - Retry on each dead row in Fila de envio / Outbox.
- **Entry points:** the Explore header no longer repeats the Organisations entry that is already in the Explore tabs. `/organizations` and the footer link are unchanged.

## Verification
- `jobs-health.db.test.ts` passes. It covers:
  - the healthy, failing (redacted), overdue and never statuses, and a success clearing failing;
  - 401 when signed out, 403 for members, 404 for an unknown job, and 400 for an invalid id;
  - a run-now request that stays visible until the job starts;
  - retry scope: one message or all dead messages, never processed or live ones;
  - the audit trail.
- Dev QA `qa-jobs.mjs` passed 14/14 at 1440 (pt-PT) and 390 (en):
  - all 14 jobs are listed and outbox is healthy;
  - Run now on `integrations` made the worker run it (runs 1→2), and the queued state cleared afterwards;
  - the dead synthetic message was offered for retry and requeued from its row;
  - axe WCAG 2.2 AA is clean with no horizontal scroll;
  - Explore has a single Organisations entry in main.
  The synthetic admin and message were deleted.
- **Production:**
  - `/readyz` reports `5ebcb8e` with migration 0018;
  - `/api/v1/admin/jobs` returns 401 when signed out;
  - `job_runs` was populated by the production worker for 13 of 14 jobs within 30 seconds, with 0 consecutive failures (`news_summaries` starts on its first 10-minute interval);
  - the outbox has 0 dead and 0 pending;
  - Explore has one Organisations link in main;
  - `prod4` passed 14/14 and `qa-d1` passed every check.
