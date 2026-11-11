# REST API

The monitoring service exposes a JSON API on **`http://127.0.0.1:8765`**. The desktop window uses it, and you can use it for your own scripts. It listens on this PC only.

> The API is internal and may change between versions. It has no login, so it is locked down instead:
> - It listens on this PC only (127.0.0.1).
> - Web pages can't call it. Requests that carry a browser `Origin` header are refused (403) unless they come from the Uptime Sentry window itself. Scripts and tools such as PowerShell or curl send no `Origin` and work as usual.
> - Requests must be addressed to `127.0.0.1:8765` or `localhost:8765`. Any other host name is refused, which blocks DNS rebinding.

## Targets

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/targets` | All targets |
| POST | `/api/targets` | Add a target |
| PUT | `/api/targets` | Replace the whole list (used by the desktop window to sync) |
| PUT | `/api/targets/{id}` | Edit a target |
| DELETE | `/api/targets/{id}` | Remove a target |
| POST | `/api/targets/{id}/check` | Check one target now |
| POST | `/api/check/test` | Run a check for the target in the body without saving it (also `/api/targets/check-dryrun`) |

A target looks like this (only `name`, `type` and `host` are required):

```json
{
  "name": "NAS",
  "type": "HTTP",
  "host": "https://192.168.1.20:5001",
  "timeout": 5,
  "consecutiveFailuresLimit": 2,
  "acceptableStatusCodes": [200],
  "degradedLatencyThreshold": 1500,
  "keyword": "DiskStation",
  "keywordRule": "MUST_CONTAIN"
}
```

`type` is `HTTP`, `PING`, `TCP` (with `port`), `DNS` (optionally `dnsExpected`) or `SSL` (`port`, `sslWarnDays`).

## History

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/history?targetId=&since=&until=&limit=` | Check results, filtered |
| GET | `/api/history/stats` | Totals |
| DELETE | `/api/history` | Clear all history |
| POST | `/api/history/import` | Import results (used by backups) |

## Automatic checks

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/autocheck/status` | Running or stopped, and the interval |
| POST | `/api/autocheck/start` / `/api/autocheck/stop` | Start or stop all checks |
| PUT | `/api/autocheck/interval` | Change the interval |

## Status page

| Method | Path | Purpose |
|---|---|---|
| GET | `/status` | The HTML status page |
| GET | `/api/status` | The same data as JSON |
| GET | `/api/status/info` | Whether it is on, and its addresses |

## Everything else

| Area | Paths |
|---|---|
| Settings | `GET/PUT /api/settings` |
| Maintenance | `GET/PUT /api/maintenance` |
| Webhooks | `GET/PUT /api/webhooks`, `POST /api/webhooks/test` |
| Scheduled reports | `GET/PUT /api/schedules`, `POST /api/schedules/send` |
| Outage notes | `GET/PUT /api/notes`, `POST /api/notes/merge` |
| Backup | `GET/POST /api/backup` |
| Email | `POST /api/email/test` |
| Discovery | `GET /api/discovery/networks`, `POST /api/discovery/start`, `GET /api/discovery/status`, `POST /api/discovery/cancel` |
| Sounds | `GET /api/audio/list`, `GET /api/audio/stream`, `POST /api/audio/play`, `POST /api/audio/upload` |
| Log | `GET /api/logs` (latest 200 lines, newest first) |
| Reset | `POST /api/reset` (deletes everything) |
| Shutdown | `POST /api/runtime/shutdown` |

## Example (PowerShell)

```powershell
# Every target that is currently configured
Invoke-RestMethod http://127.0.0.1:8765/api/targets

# Current state of everything, as on the status page
Invoke-RestMethod http://127.0.0.1:8765/api/status

# Pause all checks, e.g. before a planned reboot
Invoke-RestMethod -Method Post http://127.0.0.1:8765/api/autocheck/stop
```

> Targets added through the API directly may be overwritten when the desktop window syncs its own list. For lasting changes, use the app.
