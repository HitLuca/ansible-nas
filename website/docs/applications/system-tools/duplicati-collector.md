---
title: Duplicati Collector
---

Homepage: [https://github.com/HitLuca/duplicati-collector](https://github.com/HitLuca/duplicati-collector)

Duplicati Collector is a self-hosted receiver for [Duplicati](https://duplicati.com) HTTP reports — it collects the reports Duplicati already sends, stores them in SQLite, and shows a per-machine dashboard of backup jobs with live status, failure details, and result streaks.

## Usage

Set `duplicati_collector_enabled: true` in your `inventories/<your_inventory>/group_vars/nas.yml` file.

The Duplicati Collector web interface can be found at [http://ansible_nas_host_or_ip:8210](http://ansible_nas_host_or_ip:8210).

### Duplicati setup

Point each Duplicati backup at the collector (per job, or globally in the Duplicati server env). In the Duplicati Docker container these map to `DUPLICATI__…` env vars:

```bash
# Completion report (form-encoded or JSON) — required for the dashboard
DUPLICATI__SEND_HTTP_URL="http://<collector-host>:8210/report?token=$REPORT_TOKEN"
# or JSON with multiple URLs (semicolon-separated, Duplicati >= 2.0.9.106):
DUPLICATI__SEND_HTTP_JSON_URLS="http://<collector-host>:8210/report?token=$REPORT_TOKEN"
# Live "running" status (Duplicati >= 2.4.0) — optional, powers the "Running" badges
DUPLICATI__HTTP_REPORT_STATUS_URL="http://<collector-host>:8210/live?token=$REPORT_TOKEN"
DUPLICATI__HTTP_REPORT_STATUS_INTERVAL="30s"
```

For the full list of Duplicati HTTP notification options, see the [Duplicati HTTP notification docs](https://docs.duplicati.com/monitoring-and-notifications/sending-reports-via-email/sending-http-notifications).

## Configuration

All alert/digest settings can also be changed from the `/settings` page (stored in SQLite, overrides env). A blank field there means "use the env value".

| Variable | Default | Function |
| -------- | ------- | -------- |
| `REPORT_TOKEN` | *(unset)* | Shared secret. Must match `?token=…` in every Duplicati report URL and unlocks `/settings`. **If unset, ingestion is unauthenticated** — always set it and keep the service LAN-only. |
| `DATA_DIR` | `./data` | Directory for `reports.db`. Use `/data` in the container. |
| `ALERT_RESULTS` | `Error,Fatal` | Comma-separated parsed results that trigger a per-report alert (add `Success` to test every channel). |
| `GOTIFY_URL` / `GOTIFY_TOKEN` / `GOTIFY_ENABLED` | *(blank)* | Gotify push. `GOTIFY_ENABLED=1` enables the channel even if URL/token are set. |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` / `TELEGRAM_ENABLED` | *(blank)* | Telegram push (bot from @BotFather; chat id via `getUpdates`). `TELEGRAM_ENABLED=1` enables it. |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM` / `SMTP_TO` / `SMTP_ENABLED` | *(blank)* | Email alerts + weekly digest. Port 587 with STARTTLS; for Gmail use an app password. `SMTP_ENABLED=1` enables it. |
| `STALE_HOURS` | `24` | Global grace period: a job with no `Success` report within this window is "stale" (red on dashboard, 503 on `/health`, one alert). |
| `STALE_CHECK_SECONDS` | `300` | How often the stale watcher runs. |
| `WEEKLY_DIGEST` | `off` | `off` \| `dashboard` \| `dashboard+email`. |
| `WEEKLY_DIGEST_DAY` | `0` | Weekday the digest is sent (after 06:00); `0`=Mon … `6`=Sun. |
| `DUPLICATI_URLS` | *(blank)* | Default "Open Duplicati" links: `machine=url,machine=url`. Per-machine URLs set in the UI override this. Keys must match the machine name Duplicati reports. |
| `LOG_LEVEL` | `INFO` | Logging level; alert-send failures are logged on the `duplicati-collector` logger (`docker logs duplicati-collector`). |

### Volumes

| Volume | Function |
| ------ | -------- |
| `/data` | SQLite database (`reports.db`), UI-saved settings, machine URLs, per-job intervals. **Back this up / keep it persistent.** |

## Application setup

| Page / endpoint | What it does |
| --------------- | ------------ |
| `/` | Dashboard: machines → jobs, KPIs, streaks, live status, failure details, "Open Duplicati" links. |
| `/job?machine=X&job=Y` | Last 100 reports for one job, with full details. |
| `/digest` | Last 7 days, summarized per machine/job (success/warning/error counts). |
| `/settings?token=…` | Alert channels + test buttons, alert results, stale hours, digest schedule, per-job expected intervals (with unit selector), machine Duplicati URLs. |
| `/health` | `200 ok` / `503 stale` JSON — wire to Uptime Kuma or healthchecks.io. |

Security notes:

- `/report`, `/live`, `/digest/run` and `/settings` writes require `?token=` == `REPORT_TOKEN`.
- The read pages (`/`, `/job`, `/digest`, `/health`) are unauthenticated — **keep the container LAN-only** (don't publish the port).
- If `REPORT_TOKEN` is unset, ingestion is open to anyone who can reach the port.

## Variables from `defaults/main.yml`

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `duplicati_collector_enabled` | `false` | Enable/disable the role |
| `duplicati_collector_available_externally` | `false` | Expose via Traefik externally |
| `duplicati_collector_data_directory` | `{{ docker_home }}/duplicati-collector` | Data directory (mounted at `/data`, root-owned) |
| `duplicati_collector_port` | `8210` | Host port the collector listens on |
| `duplicati_collector_hostname` | `duplicati-collector` | Hostname for the Traefik router |
| `duplicati_collector_user_id` / `duplicati_collector_group_id` | `"0"` / `"0"` | Passed to the container as `PUID`/`PGID`; the collector chowns `/data` to this uid at start |
| `duplicati_collector_container_name` | `duplicati-collector` | Docker container name |
| `duplicati_collector_image_name` | `hitluca94/duplicati-collector` | Docker image name |
| `duplicati_collector_image_version` | `0.1.0` | Pinned Docker image version |
| `duplicati_collector_memory` | `1g` | Container memory limit |
| `duplicati_collector_uptime_kuma_monitor` | `false` | Enable Uptime Kuma monitoring via container labels |
| `duplicati_collector_report_token` | *(empty)* | Required shared secret — asserted non-empty when the role is enabled |
| The remaining `duplicati_collector_*` vars | see `defaults/main.yml` | Optional env defaults for alerting/digest settings; the `/settings` page in the UI overrides them |
