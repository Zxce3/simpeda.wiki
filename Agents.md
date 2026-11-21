# Agents

An agent is a small loop that reads `/proc` on a server and posts the numbers to your dashboard. It is the same `index.php` file, run in agent mode.

## Add a server

1. **Settings → Add server**. Give it a name. Optional: country code (shows a flag), note, public.
2. The dialog shows the token **once**. Copy the commands:

```bash
curl -fsSL https://dash.example.com/download/agent -o simpeda.php
php simpeda.php agent --url=https://dash.example.com --token=spk_...
```

Requirements on that server: Linux, PHP 8.2+ with `curl`. Nothing else. No inbound ports.

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| `--url=URL` | required | Dashboard address (`http://` or `https://`) |
| `--token=TOKEN` | required | The server token. Or set `SIMPEDA_AGENT_TOKEN` |
| `--interval=N` | `5` | Seconds between reports (minimum 1) |
| `--once` | off | Send one report, print the result, exit |

Test first with `--once`. It prints `Reported OK` and exits 0, or prints the reason and exits 1.

## What it sends

Every report has live metrics. Every 10 minutes it also sends host details.

| Metrics | Notes |
| --- | --- |
| `cpu` | Percent, from `/proc/stat` between two samples |
| `mem`, `mem_used`, `mem_total` | Used = total minus available |
| `swap`, `swap_used`, `swap_total` | |
| `disk`, `disk_used`, `disk_total` | Root filesystem `/` |
| `load1`, `load5`, `load15` | |
| `rx_speed`, `tx_speed` | Bytes per second, all real interfaces |
| `rx_total`, `tx_total` | Bytes since boot. Ignores `lo`, `veth*`, `docker*`, `br-*`, `virbr*`, `cni*`, `flannel*`, `tun*`, `tap*` |
| `uptime`, `procs` | Seconds, process count |

Host details: hostname, OS, kernel, architecture, CPU model, cores, memory, swap and disk totals, boot time, agent version.

It does **not** send process lists, command lines, logs, users or IP addresses.

## What the dashboard does with it

- Updates the "live" numbers on every report.
- Saves one history row per server per minute (see [Configuration](Configuration)).
- A server counts as **online** if its last report is under 45 seconds old.

## Keep it running

systemd unit (also shown in the Add server dialog):

```ini
[Unit]
Description=SIMPEDA agent
After=network-online.target

[Service]
ExecStart=/usr/bin/php /opt/simpeda/simpeda.php agent --url=https://dash.example.com --token=spk_...
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Without systemd: `nohup php simpeda.php agent --url=... --token=... >agent.log 2>&1 &`

## Behaviour on errors

- Network or server error: it logs to stderr and retries with backoff (up to 60 seconds).
- HTTP 401 (bad or rotated token): it exits with code 1. systemd restarts it, which keeps failing until you fix the token.
- It handles SIGTERM and SIGINT and exits cleanly.

## Rotate or revoke a token

- **Settings → New token** creates a new token. The old one stops working immediately. Update the agent.
- **Settings → Delete** removes the server and all its history.

Tokens are stored only as SHA-256 hashes. The dashboard cannot show an old token again.

## Writing your own agent

Any language works. POST JSON to `/api/agent/report` with `Authorization: Bearer <token>`:

```bash
curl -s -X POST https://dash.example.com/api/agent/report \
  -H "Authorization: Bearer spk_..." -H "Content-Type: application/json" \
  -d '{"metrics":{"cpu":12.5,"mem":40,"disk":55,"load1":0.3,"uptime":86400}}'
```

Missing metrics count as 0. Percent values are clamped to 0-100. The body limit is 64 KB. Full field list in the [API Reference](API-Reference#agent-report).
