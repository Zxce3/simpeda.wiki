# Agents

An agent is a small loop that reads `/proc` on a server and posts the numbers to your dashboard. It is the same `index.php` file, run in agent mode.

## Add a server

1. **Settings → Add server**. Give it a name. Optional: country code (shows a flag), note, public.
2. The dialog shows the token **once**, with this command. Run it as root on the server:

```bash
curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --token spk_...
```

Requirements on that server: Linux and root access. PHP is installed for you if it is missing. No inbound ports.

### What the installer does

1. Checks for PHP 8.2+ with `curl`. If missing it installs it (apt, dnf/yum, apk or zypper).
2. Downloads the agent from your dashboard (`/download/agent`) and checks it is valid PHP.
3. **Sends one test report** with your token. If that fails it stops and starts nothing.
4. Saves the settings in `/etc/simpeda-agent.env` (mode 0600), so the token never appears in the process list.
5. Creates a `simpeda` system user and a hardened systemd service `simpeda-agent` (`NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`), then enables and starts it.

The agent is one small PHP file. It does **not** download or run a database. All data is stored in the dashboard's PocketBase, one database for every agent.

To read the script before running it: `curl -fsSL https://dash.example.com/install/agent.sh | less`

### Installer options

Pass them after `--`: `... | sudo bash -s -- --token spk_... --interval 10`

| Option | Meaning |
| --- | --- |
| `--token TOKEN` | Server token (or set `SIMPEDA_AGENT_TOKEN`) |
| `--url URL` | Dashboard address. Default: the address you downloaded the script from |
| `--interval N` | Seconds between reports (default 5) |
| `--dir PATH` | Install folder (default `/opt/simpeda`) |
| `--user NAME` | User the service runs as (default `simpeda`) |
| `--no-service` | Install and test only, no systemd service (no root needed) |
| `--no-deps` | Do not install PHP, fail if it is missing |
| `--update` | Download the latest agent and restart the service |
| `--uninstall` | Stop and remove the service and files (the `simpeda` user stays) |

Day to day:

```bash
systemctl status simpeda-agent
journalctl -u simpeda-agent -f
curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --update
curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --uninstall
```

### Without systemd or root

Run the agent by hand instead:

```bash
curl -fsSL https://dash.example.com/download/agent -o simpeda.php
php simpeda.php agent --url=https://dash.example.com --token=spk_...
```

Requirements: PHP 8.2+ with `curl`. Add `--once` to test one report.

## Agent options

These are for `php simpeda.php agent` (the installer sets them through the env file).

| Option | Default | Meaning |
| --- | --- | --- |
| `--url=URL` | required | Dashboard address (`http://` or `https://`). Or set `SIMPEDA_URL` |
| `--token=TOKEN` | required | The server token. Or set `SIMPEDA_AGENT_TOKEN` |
| `--interval=N` | `5` | Seconds between reports (minimum 1). Or set `SIMPEDA_INTERVAL` |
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

## Keep it running by hand

The installer does this for you. If you installed manually, use this systemd unit (also shown in the Add server dialog):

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

- **Settings → New token** creates a new token. The old one stops working immediately. Re-run the installer with the new token (it overwrites the old settings).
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
