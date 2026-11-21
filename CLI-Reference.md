# CLI Reference

Everything is `php index.php <command>`. Run from the folder that contains `index.php` (the app changes into its own folder, so `pocketbase/` is found either way). Run `php index.php help` for a summary.

| Command | Purpose |
| --- | --- |
| [`install`](#install) | First setup |
| [`migrate`](#migrate) | Apply schema changes |
| [`worker`](#worker) | Monitors, alerts, pruning |
| [`agent`](#agent) | Report this machine to a dashboard |

Exit code is 0 on success and 1 on any error.

## install

```bash
php index.php install [--email=EMAIL]
```

Creates the first superuser and sets everything up. Asks for the password twice (hidden). When input is piped, it reads one line and does not ask twice:

```bash
printf '%s\n' "$PASSWORD" | php index.php install --email=you@example.com
```

Steps: download PocketBase, verify SHA-256 against the release `checksums.txt`, unzip, start it, create the superuser, create collections, create the service account.

Refuses to run if `pocketbase/pb_data` already exists. Password: at least 8 characters.

Note: PocketBase's own `superuser create` takes the password as an argument, so it is visible in the process list for a few seconds.

## migrate

```bash
php index.php migrate [--email=EMAIL]
```

Creates missing collections and fields and (re)creates the service account. Asks for an existing superuser password. **Safe to run again.** Run it after every upgrade.

## worker

```bash
php index.php worker
```

Runs until stopped (SIGINT or SIGTERM exit cleanly):

- every ~2 s: run monitors that are due
- every 10 s: evaluate alerts and send notifications
- every hour: delete data older than `SIMPEDA_RETENTION_DAYS` (up to 3,000 rows per run)

Errors are logged to stderr and the loop continues. Needs `pocketbase/service.json` (created by `install` or `migrate`). See [Deployment](Deployment#worker) for a systemd unit.

## agent

```bash
php index.php agent --url=URL --token=TOKEN [--interval=5] [--once]
```

See [Agents](Agents) for details. `--url`, `--token` and `--interval` can also come from the environment variables `SIMPEDA_URL`, `SIMPEDA_AGENT_TOKEN` and `SIMPEDA_INTERVAL`. Most people use the [installer script](Agents#add-a-server) instead of running this by hand.

## Installer script

```bash
curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --token spk_...
```

Served by the dashboard. Installs and starts the agent as a systemd service. Options: `--token --url --interval --dir --user --no-service --no-deps --update --uninstall`. See [Agents](Agents#installer-options).

## Other entry points

| Command | Where | Purpose |
| --- | --- | --- |
| `php build.php build` | repo | Build `build/index.php` |
| `php build.php watch` | repo | Rebuild on file changes |
| `php build.php serve [port]` | repo | Build, watch and serve on `localhost:8000` |
| `composer check` | repo | Lint, PHPStan, build, smoke tests |
| `composer test:e2e` | repo | End-to-end test with real PocketBase |
