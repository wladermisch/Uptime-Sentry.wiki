# Targets and Check Types

A **target** is one thing you watch: a website, a device, a port, a domain name or a certificate. Every target belongs to a [[profile|Profiles]].

![Targets screen](https://raw.githubusercontent.com/wladermisch/Uptime-Sentry/main/docs/images/screens/targets.png)

## Check types

| Type | Address | Up when… |
|---|---|---|
| **HTTP(S)**: website or API | URL, e.g. `https://example.com` | The page answers with an accepted status code and, optionally, contains (or doesn't contain) some text |
| **Ping**: server or device | IP address or hostname, e.g. `192.168.1.1` | The device answers an ICMP ping |
| **TCP port**: database, mail, SSH… | IP address or hostname, plus a **Port** | A TCP connection to the port opens. Good for services without a web page |
| **DNS**: name resolution | Domain name, e.g. `example.com` | The name resolves through this PC's DNS. If you fill in **Expected addresses**, it must resolve to at least one of them |
| **SSL certificate**: expiry | Domain name, plus a **Port** (443 if empty) | The HTTPS certificate is trusted and matches the name, and doesn't expire within **Warn days before expiry** (default 14) |

The address field also accepts `host:port` or a full URL. Uptime Sentry picks the host name and port out of it.

## Live test

The **Live test** section runs the check as you type, without saving anything, and shows the result, response time and reason. Use it to confirm an address before you save.

## When it counts as down

New targets take their defaults from the profile (shown as *Defaults come from the &lt;profile&gt; profile*).

| Field | Meaning |
|---|---|
| **Timeout (s)** | How long to wait for an answer before the check fails |
| **Alert after failures** | How many failed checks **in a row** before the target is marked down and alerts go out. 1 alerts on the first failure; 2–3 avoids alerts for one-off blips |
| **Slow above (ms)** | A reply slower than this counts as **slow** (degraded), not down. Default 1500 ms |
| **Slow checks in a row before alerting** | Sends a *Slow* alert after this many slow checks in a row, and a *Fast again* alert when replies are under the limit again. 0 turns it off. Slow time never counts as downtime |

### HTTP only

| Field | Meaning |
|---|---|
| **Status codes that mean up** | Comma separated, e.g. `200, 201, 204` |
| **Status codes that mean slow** | Counted as degraded instead of down, e.g. `404, 503` |
| **Page content check** | The page must contain, or must not contain, a **Text to look for**, or the check is off |

## Alerts and recovery

Each target can override the profile's sounds, run a **Recovery command** and have its own **Email alerts**. See [[Alerts and Notifications]].

## Pause, check now, remove

- The **Monitoring / Paused** switch at the top of a target stops its checks without deleting it or its history. Paused targets show a **PAUSED** tag.
- **Check now** (on the target's card on Home) runs a check immediately, outside the normal interval.
- **Remove** deletes the target. Its recorded checks stay in the history file until they are older than the retention limit (see [[Settings]]).

## Tips

- For a device that sometimes drops a single ping, set **Alert after failures** to 2 or 3.
- To watch a web app's login page without false alarms, use **Page must contain the text** with a word that only shows when the page works, such as *Sign in*.
- An SSL target warns you weeks before a certificate expires, which is easy to miss with plain HTTP checks.
- Ping needs ICMP to be allowed. Some cloud hosts and firewalls drop pings, so use a TCP or HTTP check for those.
