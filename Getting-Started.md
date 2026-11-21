# Getting Started

Goal: a working dashboard with one server and the worker running, in about five minutes.

## 1. Requirements

- Linux (metrics are read from `/proc`)
- PHP 8.2 or newer with the `curl` extension
- `unzip`
- Internet access once, to download PocketBase

## 2. Get the file

Either download `index.php` from a [release](https://github.com/Zxce3/simpeda/releases), or build it:

```bash
git clone https://github.com/Zxce3/simpeda.git
cd simpeda
php build.php build      # creates build/index.php
cd build
```

## 3. Create your admin account

```bash
php index.php install
```

You are asked for an email and a password (typed hidden, entered twice). This:

1. downloads the pinned PocketBase release and checks its SHA-256 checksum,
2. starts PocketBase on `127.0.0.1:8090`,
3. creates your superuser,
4. creates the collections and a service account (`pocketbase/service.json`, mode 0600).

There is no web installer on purpose. Nobody can claim a fresh instance from a browser.

## 4. Start the dashboard

```bash
php -S 0.0.0.0:8000 index.php
```

This is the PHP development server. It is fine for trying things out. For real use see [Deployment](Deployment).

Open `http://localhost:8000` and sign in with the account from step 3.

## 5. Start the worker

In a second terminal, from the same folder:

```bash
php index.php worker
```

The worker runs monitors, sends alerts and deletes old data. Without it nothing is checked and no alert is sent.

## 6. Add your first server

1. **Settings → Add server**, type a name, press **Create**.
2. Copy the command shown. The token appears **once**.
3. Run it as root on the server you want to watch:

```bash
curl -fsSL http://YOUR-DASHBOARD:8000/install/agent.sh | sudo bash -s -- --token spk_...
```

The script installs PHP if needed, tests the token and starts a service. No database is installed on that server. Not on systemd or no root? Use the manual commands from [Agents](Agents#without-systemd-or-root).

Within seconds the server shows up as **online** on the dashboard. History charts fill in after the first minute. Details: [Agents](Agents).

## What next

- Keep the agent and worker running: [Deployment](Deployment).
- Add [monitors](Monitors) and [alerts](Alerts-and-Notifications).
- Turn on the [public status page](Public-Status-Page) if you want one.
