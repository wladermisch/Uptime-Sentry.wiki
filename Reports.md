# Reports

**Reports** turns your check history into an availability report you can save or have emailed.

![Reports screen](https://raw.githubusercontent.com/wladermisch/Uptime-Sentry/main/docs/images/screens/reports.png)

## Build a report

| Field | Meaning |
|---|---|
| **Scope** | Every target, a **Profile** or a single **Target** |
| **Period** | A preset, or your own **From** and **To** |
| **SLA target** | e.g. 99.9 %. Shows whether each target meets it and how much downtime it allows |
| **Report title** | Shown at the top |
| **Notes for readers** | Free text added to the report |

The report shows **Availability**, **Downtime**, **Outages**, **Recovery (MTTR)**, **Avg response**, **Fastest response**, **Checks**, **Targets meeting SLA** and **Targets with outages**.

### Report options

Choose what goes into the report:

- Summary figures
- Compare with previous period
- Per-target table
- Daily uptime bars
- Response time chart
- Downtime by target
- Outage list with causes, including your [outage notes](Analytics-and-Outages#outage-log-and-notes)
- Check log for each outage

## Export

Save the report as **PDF**, **Markdown** or **plain text**. Set the **File name**, and tick **Open the file after saving** to open it right away.

## Scheduled reports

Scheduled reports email the report by themselves. The monitoring service sends them through your mail server, also while the window is closed. You need a working mail server; see [Alerts and Notifications → Email](Alerts-and-Notifications#email).

| Field | Meaning |
|---|---|
| **Name** | Used as the email subject |
| **How often** | Daily, weekly or monthly |
| **On / Day of month / At** | Weekday (weekly), day 1–28 (monthly) and time |
| Scope | All targets, a profile or chosen targets |
| Recipients | One or more addresses |
| **Compare with an SLA target** / **SLA %** | Adds an SLA verdict |
| **List outages with notes** | Adds the outage list |

Each email covers the period that just ended:

| Frequency | Covers |
|---|---|
| Daily | Yesterday |
| Weekly | The last 7 days up to yesterday |
| Monthly | Last calendar month |

**Send now** sends one right away to check it works. If a send fails, the schedule shows **Last send failed** with the reason.

## Templates

**Templates** saves a report setup (scope, period, SLA, options) to load again later. See [[Templates]].
