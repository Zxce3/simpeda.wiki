# Architecture

## Pieces

```mermaid
flowchart LR
    subgraph servers["Your servers"]
        A1["agent"]
        A2["agent"]
    end
    subgraph host["Dashboard host"]
        APP["index.php<br/>web UI + JSON API"]
        W["worker"]
        PB[("PocketBase<br/>127.0.0.1:8090")]
    end
    U(["admin browser"])
    V(["visitors"])
    T["websites, ports, hosts"]
    N["Discord / Telegram / webhook"]

    A1 & A2 -- "POST /api/agent/report" --> APP
    U -- "login, UI, API" --> APP
    V -. "/status" .-> APP
    APP <--> PB
    W <--> PB
    W -- "HTTP / TCP / ping" --> T
    W -- "alerts" --> N
```

| Piece | What it is |
| --- | --- |
| **index.php** | The app. Serves the UI, the JSON API and the agent download. Also contains the CLI (`install`, `migrate`, `worker`, `agent`). |
| **PocketBase** | Stores everything. Listens on `127.0.0.1` only. The app starts it when needed. |
| **Worker** | CLI loop: monitors, alert rules, pruning. |
| **Agent** | CLI loop on each server: collect from `/proc`, post. No database. |
| **Agent installer** | A bash script served at `/install/agent.sh` (source: `src/agent-install.sh`, embedded into `index.php` at build time). |

Only the app talks to PocketBase. Browsers and agents never do.

## Request flow

1. A request reaches `index.php` (PHP-FPM or `php -S`).
2. Security headers are sent (CSP with a nonce, frame and content-type protection).
3. `/api/*` goes to the API router. Everything else goes to the page router.
4. Pages are shells (`<div id="app" data-page="…">`). The browser JavaScript fetches `/api/*` and draws the UI. Charts are inline SVG.
5. The app talks to PocketBase through a **service account** (superuser) whose credentials are in `pocketbase/service.json`.

## Authentication

- Admins sign in with a PocketBase superuser. The token is stored in the PHP session and an HttpOnly cookie.
- A token is trusted for 5 minutes (`SIMPEDA_VERIFY_INTERVAL`), then re-verified with PocketBase. Revoking the user in PocketBase therefore takes effect within that window.
- Agents authenticate with a per-server token. Only its SHA-256 hash is stored.
- Writes need a CSRF token (form field or `X-CSRF-Token` header).

## Data model

All collections are superuser-only (no public rules).

| Collection | Fields |
| --- | --- |
| `servers` | `name`, `token_hash` (unique), `country_code`, `note`, `public`, `sort`, `last_seen`, `last_history`, `host` (json), `live` (json) |
| `metrics` | `server` (relation, cascade delete), `ts`, `cpu`, `mem`, `swap`, `disk`, `load1`, `load5`, `load15`, `rx_speed`, `tx_speed`, `rx_total`, `tx_total`, `uptime`, `procs` |
| `monitors` | `name`, `type`, `target`, `interval`, `timeout`, `expect_status`, `enabled`, `public`, `last_run`, `last_ok`, `last_latency`, `fail_streak` |
| `monitor_results` | `monitor` (relation, cascade delete), `ts`, `ok`, `latency`, `status`, `error` |
| `alert_events` | `kind`, `subject`, `message`, `ts`, `resolved` |
| `settings` | `key` (unique), `value` (json): `public_status`, `site_title`, `alerts`, `notify` |

Indexes: `metrics(server, ts)`, `metrics(ts)`, `monitor_results(monitor, ts)`, `monitor_results(ts)`, `alert_events(ts)`.

`migrate` creates missing collections and fields. It never deletes anything.

## Data flow

**Metrics.** Agent report → token lookup → update `servers.live` and `last_seen` → if the last history row is 60 s old, insert a `metrics` row. Charts read `metrics`, averaged into at most 240 buckets. The live tiles read `servers.live`.

**Monitors.** Worker lists enabled monitors, runs the due ones, inserts a `monitor_results` row and updates the monitor's `last_*` and `fail_streak`.

**Alerts.** Every 10 s the worker compares state with the rules. A new problem inserts an unresolved `alert_events` row and sends a message. When it clears, the row is marked resolved and a recovery message is sent. Because state is in the database, restarting the worker does not repeat alerts.

**Pruning.** Hourly, rows older than the retention period are deleted from `metrics`, `monitor_results` and resolved `alert_events`.

## Build

`build.php` concatenates `src/**/*.php` into one `build/index.php`:

- PHP is minified with the tokenizer (comments and extra whitespace go, strings and heredocs stay).
- Inline HTML, CSS and JS keep their line breaks, so a `//` comment can never swallow code.
- No timestamp is added: the same sources give the same file.
- The header defines `SIMPEDA_VERSION` and starts the session (not in CLI mode).
- `src/agent-install.sh` is embedded into `agentInstallScript()`, so it can be linted with `shellcheck` and still ship inside the single file.

**Important rule:** `src/api.php` runs first and handles the request or CLI command at its end. Files after it may only declare functions and classes. A top-level `const` or `define()` there would not exist yet.

## Source layout

```
src/api.php               routing, PocketBase install/start, CLI
src/lib/agent.php         metrics collection, agent loop, ingest endpoint
src/lib/worker.php        monitors, alerts, notifications, pruning
src/lib/http_api.php      /api/* router and validation
src/lib/store.php         PocketBase access with the service account
src/lib/schema.php        collections, migrate, service account
src/lib/auth.php          login, sessions, CSRF
src/lib/pocketbase.php    PocketBase HTTP client
src/lib/helper.php        page router, security headers
src/lib/css_style.php     all CSS
src/lib/js_script.php     all JavaScript (pages, charts)
src/lib/SystemInformation.php   legacy single-host snapshot
src/agent-install.sh      bash installer for agents (embedded by build.php)
src/components/           layout (header, body)
src/pages/                dashboard, server, monitors, settings, status, login, install, 404
```
