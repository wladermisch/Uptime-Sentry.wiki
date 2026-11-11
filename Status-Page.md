# Status Page

The **status page** is a read-only web page that shows each target's current state, 30 days of daily availability, maintenance and recent outages. Open it on a phone, a wall display or another PC.

![Status page](https://raw.githubusercontent.com/wladermisch/Uptime-Sentry/main/docs/images/screens/status.png)

## Turn it on

**Settings → Status page**:

| Field | Meaning |
|---|---|
| **Serve a status page** | On or off. Off by default |
| **Page title** | e.g. *Service status* |
| **Show** | *All monitored targets*, or only some profiles |
| **Show addresses (URLs, IPs) next to names** | Off shows target names only |
| **Share it with other devices on this network** | Also serve the page to other devices on your network |
| **Port** | The network port, default **8766** |

**Open in browser** opens the page on this PC. Click **Save status page** after a change.

## Addresses

| Where | URL |
|---|---|
| This PC | `http://127.0.0.1:8765/status` |
| Other devices (when sharing is on) | `http://<this-pc-ip>:8766/` |

The network port serves **only the status page**, never the API, so nobody on the network can change anything.

<img src="https://raw.githubusercontent.com/wladermisch/Uptime-Sentry/main/docs/images/screens/status-phone.png" alt="Status page on a phone" width="280">

## Notes

- If other devices can't open it, allow the port in **Windows Defender Firewall**, and check both devices are on the same network.
- Turn off *Show addresses* if the page is visible to people who shouldn't see your internal IPs.
- The data is also available as JSON at `http://127.0.0.1:8765/api/status`. See [[REST API]].
