# Public Status Page

An optional read-only page at `/status` for people who do not have an account. It is **off by default**.

![Status page](https://raw.githubusercontent.com/Zxce3/simpeda/master/assets/status.jpg)

## Turn it on

1. **Settings → Public status page**: tick **Enable**, set a title, **Save**.
2. Mark what to show:
   - servers: **Settings → Edit** on the server → *Show on the public status page*
   - monitors: **Monitors → Edit** → *Show on the public status page*

Share `https://dash.example.com/status`. Signed-out visitors who open `/` are sent there too.

## What visitors see

- A banner: "All systems operational" or how many services have problems.
- Per public server: name, flag, OS and architecture, CPU, memory, disk, network speed, uptime, online state.
- Per public monitor: name, up or down, 24h uptime, latency, last 60 results.

## What they never see

Hostnames, kernel, CPU model, notes, IP addresses, processes, logs, tokens, alert history or settings.

The page is refreshed in the browser every 15 seconds. When disabled, `/api/public` returns 404 and `/status` shows "Status page is not enabled".

## Tips

- Use a short, neutral server name. Names are public.
- Put it on its own hostname behind a cache if you expect a lot of visitors. The page costs a few database reads per refresh.
