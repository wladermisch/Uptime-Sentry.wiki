# Maintenance Windows

A **maintenance window** is planned quiet time for updates, restarts or backups. Your alerts stay quiet, and your reports don't count the window as downtime.

![Maintenance screen](https://raw.githubusercontent.com/wladermisch/Uptime-Sentry/main/docs/images/screens/maintenance.png)

## During a window

- Checks keep running and are recorded, marked as maintenance.
- No sounds, desktop notifications, emails, webhooks or recovery commands.
- Analytics, reports and the status page leave this time out of availability.
- If a target is still down when the window ends, you are alerted then.

On Home, a target in a window shows **MAINT** (or **MAINT · DOWN** if it is down) instead of a red row.

## Create a window

**Maintenance → Add**, then fill in:

| Field | Meaning |
|---|---|
| **Name** | e.g. *Patch Tuesday* |
| **What** | All targets, **One profile** or **Chosen targets** |
| **When: One time** | **Starts** and **Ends** date and time |
| **When: Every week** | **Days of the week**, **From** and **To**. A *To* earlier than *From* runs past midnight, e.g. 23:00–02:00 |
| **Note (optional)** | Shown with the window, e.g. what is being done |

Every window shows its state in the list:

| State | Meaning |
|---|---|
| **ACTIVE** | Running now |
| **PLANNED** | Starts later |
| **ENDED** | A one-time window that is over |
| **OFF** | Switched off; it is kept but never runs |

## Templates

Use **Templates** to save a window you set up often and load it again in one click. A one-time window from a template keeps its length and starts at the next full hour. See [[Templates]].
