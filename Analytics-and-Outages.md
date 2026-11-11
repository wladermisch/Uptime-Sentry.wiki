# Analytics and Outages

**Analytics** shows how one target has been doing. Pick a target on the left.

![Analytics screen](https://raw.githubusercontent.com/wladermisch/Uptime-Sentry/main/docs/images/screens/analytics.png)

## Period

Choose **Today**, **Last 7 days** or **Last 30 days**, or set your own **From** and **To**. How far back you can go depends on **Keep history for (days)** in [[Settings]] (default 30).

## Figures

| Figure | Meaning |
|---|---|
| **Availability** | Share of successful checks in the period, without maintenance time |
| **Outages recorded** | Number of outages in the period |
| **Last checked** | Time and result of the latest check |
| Response chart | Response time of every check, so slow periods stand out |

**Downtime** runs from the first failed check of an outage to the next successful one. Checks during [[Maintenance Windows]] are not counted.

## Outage log and notes

Every outage is listed with its start, its length, the reason and the failed checks that belong to it. Open an outage to:

- see each failed check with its result and response time
- **add a note**, for example what caused it and what fixed it
- **delete a note**

Notes are stored by the monitoring service, so they show up in [[Reports]] (*Outage list with causes*) and in scheduled report emails. They are included in backups.
