# Alerts and Notifications

The [worker](CLI-Reference#worker) checks your servers and monitors every 10 seconds and sends a message when something changes. **The worker must be running.**

## Rules

| Alert | Fires when | Recovers when |
| --- | --- | --- |
| Server offline | no report for longer than **Offline after** | reports resume |
| High CPU | CPU stays at or above the limit for **Sustained for** | below the limit |
| High memory | memory stays at or above the limit for **Sustained for** | below the limit |
| High disk | disk is at or above the limit (immediately) | below the limit |
| Monitor down | **Monitor failures** failed checks in a row | one check passes |

Servers that have never reported are ignored.

## Thresholds

**Settings → Alert thresholds**

| Setting | Default | Notes |
| --- | --- | --- |
| Offline after | 60 s | minimum 15 |
| CPU % | 90 | 0 turns it off |
| Memory % | 90 | 0 turns it off |
| Disk % | 90 | 0 turns it off |
| Sustained for | 120 s | applies to CPU and memory |
| Monitor failures | 3 | consecutive failed checks |

## No spam

Each problem alerts **once**, then sends **one** recovery message. State is kept in the database, so a worker restart does not repeat old alerts. The last 50 alerts are listed under **Recent alerts** (Open or Resolved).

## Channels

**Settings → Notifications**, pick one channel, **Save**, then **Send test**.

### Discord

1. In Discord: channel settings → Integrations → Webhooks → New Webhook → copy URL.
2. Channel: **Discord webhook**, paste the URL.

Message: `{"content": "[ALERT] frankfurt-db\nfrankfurt-db has not reported for 75s"}`

### Telegram

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy the token.
2. Send your bot a message, then find your chat ID (for example via `https://api.telegram.org/bot<token>/getUpdates`).
3. Channel: **Telegram bot**, enter token and chat ID.

### Generic webhook

POSTs JSON:

```json
{
  "title": "[ALERT] frankfurt-db",
  "text": "frankfurt-db has not reported for 75s",
  "message": "[ALERT] frankfurt-db\nfrankfurt-db has not reported for 75s",
  "time": "2026-11-21T11:30:00+00:00"
}
```

Titles start with `[ALERT]` or `[OK]` (recovery). Any 2xx response counts as delivered.

## Secrets

Webhook URLs and bot tokens are stored in the database and shown as `********` afterwards. Leave the stars in place to keep the stored value.

## Troubleshooting

- **Send test fails**: check the URL or token. The test runs from the web app, real alerts from the worker, so both hosts need outbound HTTPS.
- **No alerts at all**: is the worker running? (`systemctl status simpeda-worker`)
- **Alert never recovers**: recovery needs fresh reports or a passing check, and the worker running.
