# Uptime Sentry Wiki

Uptime Sentry watches your websites, servers and devices **from your own Windows PC**. You don't need a separate server, an account or a cloud service. It checks your targets, plays a sound or sends an email, webhook or tray note when one goes down, and keeps a history you can turn into reports.

![The home board](https://raw.githubusercontent.com/wladermisch/Uptime-Sentry/main/docs/images/screens/home.png)

## Start here

| | |
|---|---|
| [[Installation]] | Download, install, update and uninstall |
| [[Getting Started]] | The first-run setup and your first target, step by step |
| [[FAQ and Troubleshooting]] | Common questions and fixes |

## Using the app

| Page | What it covers |
|---|---|
| [[Targets and Check Types]] | HTTP, Ping, TCP, DNS and SSL checks, and when a target counts as down or slow |
| [[Profiles]] | Separate sets of targets with their own check interval and defaults |
| [[Alerts and Notifications]] | Tray notes, sounds, outage emails, webhooks and recovery commands |
| [[Maintenance Windows]] | Planned quiet hours that pause alerts and leave reports clean |
| [[Analytics and Outages]] | Response charts, availability and the outage log with notes |
| [[Reports]] | SLA reports as PDF, Markdown or text, plus scheduled email reports |
| [[Templates]] | Save and reuse maintenance windows and report setups |
| [[Status Page]] | A read-only page for this PC or your network |
| [[Network Discovery]] | Find services on your own network and add them in one go |
| [[Settings]] | Every setting, the sidebar, backups and reset |

## Behind the scenes

| Page | What it covers |
|---|---|
| [[Data and Privacy]] | What is stored where, and what leaves your PC |
| [[REST API]] | The local API on port 8765 the desktop app talks to |
| [[Console Mode]] | Running the Java backend without the desktop window |
| [[Development]] | Building from source, running in dev mode and making a release |
| [[Reporting Issues]] | How to report a bug or suggest a feature |

## At a glance

- **Checks:** HTTP(S) with status codes and keyword rules, ICMP ping, TCP ports, DNS resolution and SSL certificate expiry
- **Alerts:** tray notifications, built-in or custom WAV sounds, email through your own SMTP server, and webhooks for Slack, Teams, Discord, ntfy or plain JSON
- **Self-healing:** run a command or script after repeated failures
- **Slow counts too:** alerts when replies stay over your limit, and again when they are fast again
- **Reports:** availability, downtime, MTTR and SLA results, exported or emailed on a schedule
- **Private by default:** history and settings stay on your PC, and the mail password goes to Windows Credential Manager

> Uptime Sentry is free and open source. Questions, ideas and bugs are welcome in the [issue tracker](https://github.com/wladermisch/Uptime-Sentry/issues/new/choose).
