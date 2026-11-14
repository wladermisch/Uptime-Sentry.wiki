# Data and Privacy

Uptime Sentry has **no account, no cloud service and no telemetry**. Everything stays on your PC.

## What leaves your PC

| What | Where to | When |
|---|---|---|
| Your checks | The targets you added | Every check interval |
| Outage and report emails | Your own mail server | Only if you set one up |
| Webhooks | The URLs you added | Only on the events you picked |
| Update check | `api.github.com` (latest release) | When you open **About → Updates**, or at startup and every 12 hours if you turned on *Check for updates automatically* (off unless you choose it during setup or in Settings) |
| Status page | Devices on your network | Only if network sharing is on |
| Network discovery | Your own private network | Only when you start a search |

## What is stored where

The monitoring service keeps its files in the folder it runs from, which is the installation folder by default:

| File | Contents |
|---|---|
| `targets.json` | Targets as the monitoring service sees them |
| `history.jsonl` | Every check result (one JSON object per line), trimmed to *Keep history for (days)* |
| `settings.json` | App settings, **without** the mail password |
| `maintenance.json` | Maintenance windows |
| `webhooks.json` | Webhooks |
| `schedules.json` | Scheduled reports and when each was last sent |
| `notes.json` | Outage notes |
| `sentry.log` | The service log (see [[Reporting Issues]]) |
| `audio/notification` folder | Your uploaded WAV files |

The desktop window also keeps profiles, the targets' full settings, templates, report options and the sidebar layout in its own app storage. All of these are included in a [backup](Settings#data).

## The mail password

The SMTP password is stored in **Windows Credential Manager** (*Control Panel → Credential Manager → Windows Credentials*, entry *Uptime Sentry*). It is encrypted for your Windows user and is never written to a file or a backup. If no credential store is available, the password is kept in memory only and must be entered again after a restart.

## Webhook URLs

Webhook URLs often contain a secret token (Slack, Discord, Teams). They are stored in `webhooks.json` and in backups, so treat backup files like passwords.

## Local API

The desktop window talks to the monitoring service over `http://127.0.0.1:8765`. It listens on this PC only (loopback), so other devices can't reach it. Web pages open in a browser on this PC can't use it either, because requests from any origin other than the Uptime Sentry window are refused. The optional network status page uses its own port and serves nothing but that page. See [[REST API]].

## Removing your data

- **Settings → Data → Reset application** removes everything, including the saved password.
- Uninstalling leaves the data files in the installation folder; delete the folder to remove them.
