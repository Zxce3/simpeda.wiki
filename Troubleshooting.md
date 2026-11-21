# Troubleshooting

## The page says "Service account missing. Run: php index.php migrate"

The app cannot find `pocketbase/service.json`. Run `php index.php migrate` from the app folder, as the user that runs the web app. If you moved the folder, set `SIMPEDA_PB_DIR` for **both** the web app and the worker.

## `/install` shows instructions, nothing else

Expected. Installing is done from the command line: `php index.php install`. See [Getting Started](Getting-Started).

## Install fails

| Message | Fix |
| --- | --- |
| `Failed to download Pocketbase` | Server needs outbound HTTPS to github.com. Check `allow_url_fopen=On`. |
| `checksum verification failed` | The download was corrupted or tampered with. Try again. |
| `Failed to extract Pocketbase` | Install `unzip`. |
| `Failed to start Pocketbase during installation` | Port 8090 busy (set `SIMPEDA_PB_PORT` to another port), `exec()` disabled, or the folder is not writable. Check `pocketbase.log`. |
| `PocketBase is already installed` | `pocketbase/pb_data` exists. Use `migrate` instead. |

## Server shows Offline

- It is offline when no report arrived for 45 seconds. Is the agent running? `systemctl status simpeda-agent`.
- Run once by hand: `php simpeda.php agent --url=… --token=… --once`.
- `HTTP 401`: wrong or rotated token. Create a new one in Settings.
- `Could not resolve host` or timeout: DNS or firewall. The agent needs outbound HTTPS only.
- HTTP 401 behind Apache: the `Authorization` header may be stripped. Add `CGIPassAuthorization On`, or the app also accepts `X-Agent-Token`.
- Clock skew does not matter. The dashboard uses its own clock.

## Agent installer problems

| Message | Fix |
| --- | --- |
| `run this as root` | Use `sudo`, or add `--no-service` for a user-level install. |
| `a token is required` | Add `--token spk_...` (or set `SIMPEDA_AGENT_TOKEN`). |
| `dashboard URL missing or invalid` | Pass `--url https://your-dashboard` (happens when the script was saved from an unusual host name). |
| `could not download the agent` | The server cannot reach your dashboard over HTTPS. Check DNS, firewall and certificates. |
| `the test report failed` | Read the line above it: `HTTP 401` means a wrong or rotated token. Nothing was started. |
| `no supported package manager found` | Install PHP 8.2+ with the curl extension yourself, then run the script again. |
| `PHP 8.2+ with the curl extension is required` | Your distribution ships an older PHP. Add a newer one (for example the Sury repo on Debian or Remi on RHEL) and re-run. |
| `systemd was not found` | Use `--no-service` and start the agent your own way. |
| `the service did not start` | `journalctl -u simpeda-agent` shows why. |

The installer is safe to re-run. It overwrites the settings and restarts the service.

## Charts are empty

History is one row per minute. Wait a minute after the first report. If a server just came online, the 7d range will be mostly empty.

## Monitors stay "Pending" or nothing is alerted

The **worker** is not running. Start it (`php index.php worker`) and check `systemctl status simpeda-worker`. It must run from a user that can read `pocketbase/service.json`.

## Ping monitor says "ping is not installed"

Install `iputils-ping` (Debian/Ubuntu) or the equivalent on the worker host. TCP and HTTP monitors do not need it.

## Notifications do not arrive

- **Send test** in Settings. If it fails, the URL or token is wrong or the web server cannot reach the provider.
- Real alerts are sent by the worker, so the worker host needs outbound HTTPS too.
- Telegram: send your bot a message first, then use the right chat ID.

## Login problems

- "Invalid email or password": use the **PocketBase superuser** from `install`, not a PocketBase "users" account.
- "Your session expired": cookies blocked or expired. Reload and sign in again.
- Login does not stick on plain `http://`: the auth cookie is `Secure`. Use HTTPS (or `localhost`).
- Forgot the password: `pocketbase/pocketbase superuser upsert EMAIL NEWPASS --dir=pocketbase/pb_data` (run in the app folder).

## "Not installed" JSON from the API (503)

`pocketbase/pb_data` does not exist where the app looks. Same cause as the service account message: wrong working directory or `SIMPEDA_PB_DIR`.

## PocketBase will not start by itself

The app starts it on demand. This needs `exec`, a free port 8090 and execute permission on `pocketbase/pocketbase`. Check `pocketbase.log` in the app folder. You can also run it yourself: `pocketbase/pocketbase serve --http=127.0.0.1:8090 --dir=pocketbase/pb_data`.

## Dashboard is slow with the dev server

`php -S` handles one request at a time. With several agents and open browsers it queues. Use PHP-FPM ([Deployment](Deployment)).

## Still stuck

Open an issue with: PHP version, how you serve the app, the exact message, and the last lines of `pocketbase.log` and the worker output. Remove tokens and passwords first.
