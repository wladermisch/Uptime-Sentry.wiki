# Settings

**Settings** apply to every profile and are stored on this PC. Click **Save settings** at the bottom after a change.

## General

| Setting | Meaning |
|---|---|
| **Start Uptime Sentry when Windows starts** | Launch on sign-in |
| **Check for updates automatically** | Look for a new GitHub release at startup and every 12 hours and show it under the bell. Off unless you turned it on during setup or here |

## Alerts

| Setting | Meaning |
|---|---|
| **Show desktop notifications** | Tray notes on down and recovery |
| **Play a sound when a target goes down or recovers** | Sound alerts |
| **Email outage details** | Turns on outage emails and shows **Mail server** and **Default outage email** |

See [[Alerts and Notifications]] for the mail server fields, recipients and placeholders.

## Sounds

The **Volume** slider and the app's default sound for **When a target recovers** and **When a target goes down**. Picking a sound plays a preview; **Add sound…** uploads a WAV file. Profiles and targets can choose their own.

## Check history

**Keep history for (days)** deletes check results older than this. The default is 30. A longer history allows longer reports, but the file grows.

## Webhooks

Slack, Teams, Discord, ntfy and JSON webhooks. See [Alerts and Notifications → Webhooks](Alerts-and-Notifications#webhooks).

## Status page

See [[Status Page]].

## Network discovery

On/off switch and **Find services now**. See [[Network Discovery]].

## Sidebar

Choose which screens the sidebar shows and in what order:

- the arrows move a screen **up** or **down**
- the switch **shows** or **hides** it
- **Home** and **Settings** always stay

Right-click the sidebar and choose **Customize sidebar…** to get here quickly.

## Data

### Backup

- **Export…** saves a backup file with your targets, profiles, settings, maintenance windows, webhooks, scheduled reports, outage notes, templates and sidebar layout. Tick **Include the check history (larger file)** to add the history too.
- **Import…** restores a backup. Tick **Replace the check history too** to also restore the history in it. If the backup contains [recovery commands](Alerts-and-Notifications#recovery-commands), they are listed and you must tick **I trust these commands** first.

The mail password is **not** part of a backup; enter it again after restoring on a new PC.

### Clear check history

Deletes every recorded check. Targets and settings stay.

### Reset application

Back to a fresh install: removes all targets, history, settings, maintenance windows, webhooks, scheduled reports, notes, custom sounds and the saved mail password. **This cannot be undone.** Export a backup first.
