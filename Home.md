<p align="center">
  <img src="https://github.com/user-attachments/assets/a07ba3fb-5b64-49fa-8ccc-fc78d3321570" alt="SIMPEDA logo" width="180">
</p>

# SIMPEDA wiki

Self-hosted server monitoring in one PHP file. Watch many servers, see history, check services, get alerts. Inspired by [Nezha](https://github.com/nezhahq/nezha). Data lives in [PocketBase](https://pocketbase.io).

![Dashboard](https://raw.githubusercontent.com/Zxce3/simpeda/master/assets/dashboard.jpg)

## Start here

| I want to… | Read |
| --- | --- |
| Try it in five minutes | [Getting Started](Getting-Started) |
| Run it for real (nginx, systemd, HTTPS) | [Deployment](Deployment) |
| Add servers | [Agents](Agents) |
| Watch websites and ports | [Monitors](Monitors) |
| Get alerts in Discord or Telegram | [Alerts and Notifications](Alerts-and-Notifications) |
| Share a public status page | [Public Status Page](Public-Status-Page) |
| Tune settings | [Configuration](Configuration) |
| Look up a command or endpoint | [CLI Reference](CLI-Reference), [API Reference](API-Reference) |
| Understand how it works | [Architecture](Architecture), [Security](Security) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| Work on the code | [Development](Development) |
| See how the project got here | [Project History](Project-History) |

## What you get

- **Dashboard** with CPU, memory, disk, network, load, uptime and traffic for every server.
- **History charts** over 1h, 6h, 24h and 7d.
- **Agents**: one command on any Linux box (installs PHP and a service for you), one token per server, no database on the agent.
- **Monitors**: HTTP(S), TCP and ping checks with latency and uptime.
- **Alerts** to Discord, Telegram or any webhook, with recovery notices.
- **Public status page**, opt-in, only shows what you mark public.
- Light and dark theme, mobile friendly.

## At a glance

```mermaid
flowchart LR
    A["agents on your servers"] -- "metrics + token" --> APP["index.php<br/>UI + API"]
    APP <--> PB[("PocketBase")]
    W["worker"] <--> PB
    W -- "checks" --> T["websites, ports, hosts"]
    W -- "alerts" --> N["Discord / Telegram / webhook"]
    U(["you"]) --> APP
```

Requirements: Linux, PHP 8.2+ with `curl`, and `unzip`. License: MIT.
