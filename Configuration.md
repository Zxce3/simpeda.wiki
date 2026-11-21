# Configuration

Two places: **environment variables** (set where PHP or the CLI runs) and **settings in the UI** (stored in the database).

## Environment variables

| Variable | Default | Used by | Meaning |
| --- | --- | --- | --- |
| `SIMPEDA_PB_DIR` | `pocketbase` | app, CLI | Folder with the PocketBase binary, `pb_data/` and `service.json`. Relative to the working directory, or absolute. |
| `SIMPEDA_RETENTION_DAYS` | `7` | worker | Days of history, monitor results and resolved alerts to keep. Clamped to 1-90. |
| `SIMPEDA_PB_PORT` | `8090` | app, worker, CLI | Port PocketBase listens on (127.0.0.1 only, 1024-65535). Use it if 8090 is taken. |
| `SIMPEDA_POCKETBASE_URL` | `http://127.0.0.1:<port>` | app, CLI | PocketBase address, if it runs somewhere else. |
| `SIMPEDA_VERIFY_INTERVAL` | `300` | app | Seconds a verified login is trusted before PocketBase is asked again. |
| `SIMPEDA_AGENT_TOKEN` | none | agent, installer | Token, instead of `--token`. |
| `SIMPEDA_URL` | none | agent | Dashboard address, instead of `--url`. The installer writes it to the agent's env file. |
| `SIMPEDA_INTERVAL` | `5` | agent | Seconds between reports, instead of `--interval`. |
| `SIMPEDA_VERSION` | `git describe` | build | Version stamped into `build/index.php` and shown in the UI. |

Set them for PHP-FPM with `env[SIMPEDA_PB_DIR] = /var/lib/simpeda` in the pool config, and for the worker with `Environment=` in its systemd unit. The worker and the web app must use the **same** values for `SIMPEDA_PB_DIR` and `SIMPEDA_POCKETBASE_URL`.

## Settings in the UI

**Settings** page, saved in the `settings` collection.

| Section | Keys |
| --- | --- |
| Public status page | enable, title |
| Alert thresholds | offline after, CPU %, memory %, disk %, sustained for, monitor failures. See [Alerts and Notifications](Alerts-and-Notifications). |
| Notifications | channel (disabled, webhook, Discord, Telegram), URL, bot token, chat ID |
| Servers | name, country code, note, order, public |

## Fixed values

These are constants in the code.

| Value | Setting |
| --- | --- |
| History sample | one row per server per minute |
| Online window | 45 s since the last report |
| Agent body limit | 64 KB |
| Chart points | at most 240 per chart (averaged) |
| Monitor interval | 10 s to 24 h |
| PocketBase version | pinned (see `POCKETBASE_VERSION` in `src/api.php`) |
| PocketBase address | `127.0.0.1`, port 8090 unless `SIMPEDA_PB_PORT` is set |

## Files created

| Path | What |
| --- | --- |
| `pocketbase/pocketbase` | PocketBase binary |
| `pocketbase/pb_data/` | Database and uploads |
| `pocketbase/service.json` | Credentials of the service account the app uses (mode 0600) |
| `pocketbase.log` | PocketBase output (working directory) |

On each monitored server the installer creates `/opt/simpeda/simpeda.php`, `/etc/simpeda-agent.env` (mode 0600) and the `simpeda-agent` systemd unit.
