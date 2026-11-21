# FAQ

**Is it really one file?**
The app is one PHP file (`index.php`). It also needs PocketBase, which `install` downloads next to it. Agents use the same file.

**How is it different from Nezha?**
Same idea (agents, dashboard, monitors, alerts, status page) but much smaller: PHP + PocketBase instead of Go services, no extra daemons besides an optional worker. It has fewer features: no remote command execution, no multi-user roles, no DDNS or cron tasks.

**Does it run on Windows or macOS?**
The agent reads `/proc`, so monitored servers must be Linux. The dashboard host is Linux in practice (it starts the PocketBase Linux binary).

**Does the agent need a database?**
No. The agent is one small PHP file that reads `/proc` and posts to your dashboard. Only the dashboard host runs PocketBase, one database for every agent.

**How do I install an agent?**
Run the one-liner from **Settings → Add server** as root on that server. See [Agents](Agents).

**What does the agent cost?**
A PHP process, a few MB of memory, one small HTTPS request every 5 seconds. Raise `--interval` to lower it.

**Do I have to open ports on my servers?**
No. Agents only make outbound HTTPS requests to the dashboard.

**Can I use my existing PocketBase?**
Not supported. SIMPEDA installs and manages its own PocketBase, pinned to a tested version.

**How many servers can it handle?**
Tens of servers is comfortable on PHP-FPM (each agent sends 12 requests a minute). Hundreds work if you raise the agent interval and keep retention short. The built-in `php -S` server is for testing only.

**How long is history kept?**
7 days by default. Set `SIMPEDA_RETENTION_DAYS` (1 to 90). One sample per minute per server.

**Can I get history older than 7 days?**
Raise the retention. The 7d chart is the longest range in the UI.

**Why is a server "offline" while the agent runs?**
See [Troubleshooting](Troubleshooting#server-shows-offline). The usual cause is a wrong token or blocked outbound HTTPS.

**Can I hide a server's name on the public page?**
Names are public. Use a neutral name, or do not mark it public.

**Are alerts sent if the dashboard itself is down?**
No. The worker runs on the dashboard host. Use an external uptime service for the dashboard itself.

**Can I add more admins?**
Admins are PocketBase superusers. You can add more with `pocketbase/pocketbase superuser create EMAIL PASS` (run in the app folder). All admins have full access.

**How do I move to a new server?**
Stop everything, copy the `pocketbase/` folder and `index.php`, start the app and worker, point agents at the new URL (or keep the DNS name).

**How do I uninstall?**
Stop the worker and agents, delete the app folder (including `pocketbase/`), remove the systemd units.

**Where do I report bugs?**
[GitHub issues](https://github.com/Zxce3/simpeda/issues). Include the details listed at the end of [Troubleshooting](Troubleshooting).
