# Deployment

How to run SIMPEDA for real. Four things need to run: the web app, PocketBase (started by the app), the worker, and an agent on each server.

## Layout

```
/var/www/simpeda/
├── index.php          the app (public)
└── pocketbase/        database, binary, service.json  (must NOT be public)
```

You can move the private folder with `SIMPEDA_PB_DIR=/var/lib/simpeda`.

## Web server

Send **every** request to `index.php`, and block `pocketbase/`.

### nginx + PHP-FPM

```nginx
server {
    listen 443 ssl http2;
    server_name dash.example.com;
    root /var/www/simpeda;

    # database and credentials
    location ^~ /pocketbase/ { deny all; }

    location / {
        try_files $uri /index.php$is_args$args;
    }

    location = /index.php {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root/index.php;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }
}
```

### Apache

```apache
<VirtualHost *:443>
    ServerName dash.example.com
    DocumentRoot /var/www/simpeda
    FallbackResource /index.php
    # pass the Authorization header to PHP (agents use it)
    CGIPassAuthorization On

    <Directory /var/www/simpeda/pocketbase>
        Require all denied
    </Directory>
</VirtualHost>
```

Agents send their token in the `Authorization: Bearer` header. If your setup strips it, the app also accepts an `X-Agent-Token` header.

### HTTPS

Use HTTPS. Logins, CSRF tokens and agent tokens travel in requests. The auth cookie is marked `Secure`, so login only persists over HTTPS (browsers also allow it on `localhost`).

## Port conflicts

PocketBase listens on `127.0.0.1:8090`. If that port is taken, set `SIMPEDA_PB_PORT=8091` (or any port from 1024) for **both** the web app and the worker, and use the same value when you run `install` and `migrate`.

## PHP settings

The app starts PocketBase itself with `exec()`, and `install` downloads with `file_get_contents()`. Make sure PHP-FPM allows:

- `exec` (not in `disable_functions`)
- `allow_url_fopen = On` for the CLI (default)
- the web user can run `pocketbase/pocketbase` and write to `pocketbase/`

## Services (systemd)

### Worker

```ini
# /etc/systemd/system/simpeda-worker.service
[Unit]
Description=SIMPEDA worker
After=network-online.target

[Service]
User=www-data
WorkingDirectory=/var/www/simpeda
ExecStart=/usr/bin/php index.php worker
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable --now simpeda-worker
```

### Agent (on each monitored server)

Use the installer. It creates and enables the service for you:

```bash
curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --token spk_...
```

See [Agents](Agents) for options, updating and removing. The agent only needs outbound HTTPS to the dashboard. No inbound ports, no database.

If you prefer to write the unit yourself:

```ini
# /etc/systemd/system/simpeda-agent.service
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

## Installing as the right user

Run `php index.php install` as the same user the web app runs as (for example `sudo -u www-data php index.php install`). Otherwise file permissions in `pocketbase/` will not match.

## Upgrading

1. Replace `index.php` with the new version.
2. Run `php index.php migrate` (asks for the admin email and password). It is safe to repeat.
3. Restart the worker: `systemctl restart simpeda-worker`.
4. Update agents if you want the new agent features: `curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --update`. Old agents keep working as long as the report format is unchanged.

## Backups

All state is in `pocketbase/pb_data/` (plus `pocketbase/service.json`).

- Simple: stop the app and worker, copy the `pocketbase/` folder, start again.
- Live: PocketBase has built-in backups. Its admin UI listens on `127.0.0.1:8090/_/`, so tunnel to it: `ssh -L 8090:127.0.0.1:8090 server` and open `http://localhost:8090/_/`.

History is disposable (7 days by default). The important data is servers, monitors and settings.

## Sizing

Per server: about 1,440 history rows per day (one per minute), kept 7 days by default, around 10,000 rows. Ten servers is roughly 100,000 rows. The worker prunes hourly. Raise `SIMPEDA_RETENTION_DAYS` carefully: the 7d chart reads every row in its range.

## Checklist

- [ ] HTTPS on
- [ ] `/pocketbase/` blocked (test: `curl -I https://dash.example.com/pocketbase/service.json` must not return 200)
- [ ] worker running as a service
- [ ] agents installed with the installer (running as services)
- [ ] a notification channel configured and tested
- [ ] backups scheduled
