# API Reference

JSON over HTTP under `/api/`. Errors look like `{"error": "message"}`.

## Authentication

| Who | How |
| --- | --- |
| Agents | `Authorization: Bearer <server token>` on `POST /api/agent/report` only |
| Anyone | `GET /api/public` (only when the status page is enabled) |
| Admin (browser) | The login session cookie. Writes also need `X-CSRF-Token` |

Get the CSRF token after logging in:

```bash
curl -s -b cookies.txt https://dash.example.com/api/session
# {"csrf":"…","version":"v2.2.0"}
```

| Status | Meaning |
| --- | --- |
| 400 | Invalid input (message says which field) |
| 401 | Not signed in, or bad agent token |
| 403 | Missing or wrong CSRF token |
| 404 | Not found, or status page disabled |
| 503 | Not installed, or service account missing (run `install` / `migrate`) |

## Agent report

`POST /api/agent/report`

```json
{
  "metrics": {
    "cpu": 12.5, "mem": 40.2, "mem_used": 6500000000, "mem_total": 16000000000,
    "swap": 0, "swap_used": 0, "swap_total": 2000000000,
    "disk": 55.1, "disk_used": 80000000000, "disk_total": 146000000000,
    "load1": 0.3, "load5": 0.4, "load15": 0.3,
    "rx_speed": 120000, "tx_speed": 45000, "rx_total": 1398025659, "tx_total": 495576605,
    "uptime": 86400, "procs": 210
  },
  "host": {
    "hostname": "web-1", "platform": "Ubuntu 24.04 LTS", "kernel": "6.8.0", "arch": "x86_64",
    "cpu_model": "AMD EPYC", "cores": 4, "mem_total": 16000000000, "swap_total": 2000000000,
    "disk_total": 146000000000, "boot_time": 1795226814, "agent": "v2.2.0"
  }
}
```

`host` is optional. Response: `{"ok": true}`. Percent fields are clamped to 0-100; missing numbers become 0; body limit 64 KB.

## Servers

| Method and path | Body | Returns |
| --- | --- | --- |
| `GET /api/servers` | | `{"servers": [...], "time": 1795234684}` |
| `GET /api/servers/{id}` | | one server |
| `GET /api/servers/{id}/history?range=1h` | | `{"from","to","points":[...]}` (`1h`, `6h`, `24h`, `7d`) |
| `POST /api/servers` | `{"name", "country_code", "note", "public", "sort"}` | `201 {"id","token"}` (token shown once) |
| `PATCH /api/servers/{id}` | any of the fields above | `{"ok": true}` |
| `POST /api/servers/{id}/token` | `{}` | `{"id","token"}` (new token, old one stops working) |
| `DELETE /api/servers/{id}` | | `{"ok": true}` (history is deleted too) |

Rules: `name` required, up to 64 chars. `country_code` two letters (stored upper case) or empty. `note` up to 200 chars.

Server object:

```json
{
  "id": "pu73q7v9pdb3q3r", "name": "box1", "country_code": "DE", "online": true, "last_seen": 1795234684,
  "live": { "cpu": 29.4, "mem": 62.9, "...": "same fields as an agent report", "ts": 1795234684 },
  "host": { "hostname": "…", "platform": "…", "…": "…" },
  "note": "", "public": false, "sort": 0
}
```

History point: `{"ts","cpu","mem","swap","disk","load1","rx_speed","tx_speed"}`. Points are averaged into at most 240 buckets.

## Monitors

| Method and path | Body | Returns |
| --- | --- | --- |
| `GET /api/monitors` | | `{"monitors": [...]}` with `uptime24` and `recent` |
| `GET /api/monitors/{id}/results?range=1h` | | `{"results": [{"ts","ok","latency","status","error"}]}` (last 500) |
| `POST /api/monitors` | monitor fields | `201 {"id"}` |
| `PATCH /api/monitors/{id}` | any monitor fields | `{"ok": true}` |
| `DELETE /api/monitors/{id}` | | `{"ok": true}` |

Monitor fields: `name`, `type` (`http`/`tcp`/`ping`), `target`, `interval` (10-86400), `timeout` (1-60), `expect_status` (0-599), `enabled`, `public`.

## Settings and alerts

| Method and path | Body | Returns |
| --- | --- | --- |
| `GET /api/settings` | | settings (secrets shown as `********`) |
| `PATCH /api/settings` | any of the keys below | settings |
| `POST /api/settings/test` | `{}` | `{"sent": true}` or `502` |
| `GET /api/alerts` | | `{"alerts": [...]}` newest 50 |

```json
{
  "site_title": "Server Status",
  "public_status": false,
  "alerts": { "offline_after": 60, "cpu": 90, "mem": 90, "disk": 90, "sustain": 120, "monitor_fails": 3 },
  "notify": { "type": "discord", "url": "********", "token": "", "chat_id": "" },
  "retention_days": 7
}
```

`notify.type` is `""`, `webhook`, `discord` or `telegram`.

## Public

`GET /api/public` (no login, 404 when disabled):

```json
{
  "title": "Server Status",
  "servers": [{ "id": "…", "name": "box1", "country_code": "DE", "online": true,
                "live": { "cpu": 29, "mem": 62, "disk": 61, "load1": 0.4, "rx_speed": 1, "tx_speed": 1, "uptime": 8000 },
                "host": { "platform": "Ubuntu 24.04 LTS", "arch": "x86_64" } }],
  "monitors": [{ "name": "Website", "ok": true, "latency": 142, "uptime24": 100, "recent": [], "checked": true }],
  "time": 1795234707
}
```

## Other endpoints

| Path | Purpose |
| --- | --- |
| `GET /download/agent` | The agent (this same PHP file), no login |
| `GET /install/agent.sh` | The bash installer for agents, no login. The dashboard URL is filled in from the request |
| `GET /?api=1` | Legacy single-host snapshot, login required |

## Example: create a server with curl

```bash
jar=$(mktemp)
csrf=$(curl -s -c $jar -b $jar https://dash.example.com/login | sed -n 's/.*name="csrf" value="\([^"]*\)".*/\1/p')
curl -s -b $jar -c $jar -o /dev/null --data-urlencode csrf=$csrf \
  -d email=you@example.com --data-urlencode password='…' https://dash.example.com/login
tok=$(curl -s -b $jar https://dash.example.com/api/session | sed 's/.*"csrf":"\([^"]*\)".*/\1/')
curl -s -b $jar -H "X-CSRF-Token: $tok" -H 'Content-Type: application/json' \
  -d '{"name":"web-1","country_code":"DE"}' https://dash.example.com/api/servers
```
