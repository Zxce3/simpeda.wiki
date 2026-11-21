# Security

## Model

- One kind of user: the **admin** (a PocketBase superuser). Admins can see everything and change everything.
- **Agents** can only send metrics for their own server.
- **Visitors** can only see the optional public status page.

## What is built in

| Area | Protection |
| --- | --- |
| First setup | CLI only. No web installer, so nobody can claim a fresh instance. |
| Login | Checked against PocketBase. Tokens are re-verified every 5 minutes. Forged cookies are rejected. |
| Sessions | HttpOnly, SameSite=Strict cookies. Session id regenerated on login. |
| CSRF | Token on every form and API write (`hash_equals`). |
| Browser | Content-Security-Policy with per-request script nonce, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy: same-origin`. No inline event handlers. |
| Agent tokens | Random, stored only as SHA-256 hashes. Rotate any time. |
| Database | PocketBase listens on `127.0.0.1`. All collections are superuser-only. |
| Downloads | The PocketBase archive is verified against the release checksums. |
| Secrets in the UI | Webhook URLs and bot tokens are shown as `********`. |
| Agent installer | Tests the token before starting anything, keeps it in a 0600 env file (not in `ps`), runs the service as an unprivileged user with systemd sandboxing. |
| Public page | Only coarse data for servers and monitors you mark public. |
| Data you collect | No process lists, command lines, logs or users are collected. |

## What you must do

1. **Use HTTPS.** Without it passwords, tokens and CSRF tokens cross the network in clear text.
2. **Block `/pocketbase/`** in the web server (or move it with `SIMPEDA_PB_DIR`). It holds the database and `service.json`. See [Deployment](Deployment).
3. Keep `pocketbase/service.json` at mode 0600 and owned by the web user.
4. Treat the admin password and agent tokens as secrets. Rotate a token if a server is compromised.
5. Keep PHP and the pinned PocketBase version up to date.

## Known limits

- `curl … | sudo bash` runs a script from your dashboard as root. It is your own server, but read it first (`curl -fsSL https://dash.example.com/install/agent.sh | less`) and only serve the dashboard over HTTPS, or anyone on the network path could change it.
- The admin has full access: there are no roles or read-only users.
- A compromised monitored server holds its agent token, so it can send fake metrics for itself (not for others).
- Monitors run from the worker host and may reach private networks. Only admins can create them.
- During `install`, PocketBase's `superuser create` receives the password as an argument. It is visible in the process list for a few seconds.
- There is no login rate limiting in the app. Use your web server or a firewall (for example nginx `limit_req` on `/login`).
- If a Telegram bot token or webhook URL leaks, rotate it at the provider.

## Reporting a vulnerability

Please open a private security advisory on GitHub (Security tab → Report a vulnerability) instead of a public issue.
