# Monitors

Monitors check that things are reachable and record how long they take. They run in the [worker](CLI-Reference#worker), so the worker must be running.

![Monitors](https://raw.githubusercontent.com/Zxce3/simpeda/master/assets/monitors.jpg)

## Types

| Type | Target | Passes when |
| --- | --- | --- |
| `http` | `https://example.com/health` | Status is 200-399, or equals **Expected status** if set. Follows up to 3 redirects. |
| `tcp` | `host:port` | The connection opens within the timeout. |
| `ping` | hostname or IP | One ICMP reply. Needs the `ping` command on the worker host. |

Latency is milliseconds: total request time for HTTP, connect time for TCP, round trip for ping.

## Add a monitor

**Monitors → Add monitor**

| Field | Default | Limits |
| --- | --- | --- |
| Name | | required, up to 64 characters |
| Type | | http, tcp, ping |
| Target | | must match the type |
| Check every | 60 s | 10 to 86,400 s |
| Timeout | 10 s | 1 to 60 s |
| Expected HTTP status | 0 | 0 means any 2xx/3xx |
| Enabled | on | |
| Public | off | show on the [status page](Public-Status-Page) |

Invalid targets are refused when you save (for example `ftp://…` for an HTTP monitor).

## Reading a monitor card

- **Status**: Up, Down, Pending (not checked yet), Paused.
- **Ticks**: the last 60 results. Green passed, red failed, grey empty.
- **Latency**: of the last check.
- **Uptime 24h**: passed checks divided by all checks in the last 24 hours.
- **Chart**: latency over 1h, 6h, 24h or 7d (failed checks are left out).

## Down and recovery

A monitor is **down** after N failed checks in a row (default 3, set in **Settings → Alert thresholds**). The alert says the monitor is down. After the next successful check, a recovery message is sent. See [Alerts and Notifications](Alerts-and-Notifications).

## Notes

- Checks run from the **worker host**, so they show reachability from there.
- HTTP checks send `User-Agent: simpeda-monitor/<version>` and verify TLS certificates.
- Results older than the retention period are deleted (default 7 days).
- Private addresses are allowed. Only signed-in admins can create monitors.
