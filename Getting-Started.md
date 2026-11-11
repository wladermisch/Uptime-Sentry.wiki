# Getting Started

## First-run setup

The first time you open Uptime Sentry, a short setup guides you through four steps:

1. **Welcome**: start fresh, or **Restore a backup…** if you are moving from another PC.
2. **Tour**: a quick look at each screen.
3. **Preferences**:
   - **Start Uptime Sentry when Windows starts**
   - **Check every (seconds)**: how often targets are checked. The default is 60.
   - The sound for a target that **recovers** and one that **goes down**
4. **First target**: a name (for example *Home NAS*), a check type and an address. The address is tested while you type, so you see right away whether it answers.

The first check runs within a minute. You can change all of this later.

## The screens

The sidebar on the left holds every screen. You can reorder or hide entries (see [Settings → Sidebar](Settings#sidebar)); **Home** and **Settings** always stay.

| Screen | What you do there |
|---|---|
| **Home** | The board: every target, ranked so whatever is down comes first, with when it went down and why |
| **Maintenance** | Plan quiet hours ([[Maintenance Windows]]) |
| **Analytics** | Charts, availability and the outage log per target ([[Analytics and Outages]]) |
| **Reports** | Build, export and schedule SLA reports ([[Reports]]) |
| **Targets** | Add, edit, test, pause and remove targets ([[Targets and Check Types]]) |
| **Profiles** | Separate sets of targets with their own defaults ([[Profiles]]) |
| **Settings** | Alerts, mail server, sounds, status page, discovery, sidebar and data ([[Settings]]) |
| **About** | Version, service status, update check and credits |
| **Feedback** | Copy a masked log to report a problem ([[Reporting Issues]]) |

The header shows the **profile switcher**, so you can move between your profiles from any screen. The **bell** lists what changed (down, recovered, slow) until you **Acknowledge** it.

## Add more targets

- **Targets → Add** adds a single target. See [[Targets and Check Types]].
- **Targets → Find services on my network** (the radar button) scans your own network and lets you add several at once. See [[Network Discovery]].

## Get notified

Out of the box you get a **tray notification** and a **sound** when a target goes down or comes back. To get more:

- **Email**: set up a mail server in **Settings → Alerts → Mail server**.
- **Phone push, Slack, Teams or Discord**: add a webhook in **Settings**.
- **Automatic fix**: add a recovery command to a target.

All of these are on [[Alerts and Notifications]].
