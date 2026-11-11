# Network Discovery

Network discovery finds services on **your own network**, such as your NAS, router, printer, Home Assistant or Plex. You then add them as targets in a few clicks.

## Turn it on

Discovery is **off by default**. Turn it on in **Settings → Network discovery**. The switch explains what a search does before you confirm.

Even when it is on, it **never runs on its own**. It only searches when you start it.

## Run a search

Open it in either of two ways:

- **Targets → Find services on my network** (the radar button)
- **Settings → Network discovery → Find services now**

Then:

1. Pick the network(s) to search. Only private networks this PC is on are offered.
2. Choose how far to look:
   - **Ask who announces themselves** asks the network which devices announce themselves (mDNS and UPnP/SSDP). It is not a scan and takes about 5 seconds.
   - **Also check common ports** also connects to about 30 well-known ports on each address that answers, to find web interfaces, SSH and databases that stay quiet. This **is a port scan** of the chosen range; security software may notice it. It takes about a minute.
3. Click **Start search**. **Stop** cancels it.

## Pick the results

Results are grouped by device. Each service shows:

| Mark | Meaning |
|---|---|
| **IDENTIFIED** | Recognised from what the device announced or its web page |
| **LIKELY** | Guessed from the port alone; check the name before adding |
| **MONITORED** ✓ | Already a target, so it is skipped |

Use **Select all new** or **Clear**, or click rows to pick them. Click **Add N targets** to add the picked services to the active profile, with a suggested check type (HTTP, TCP or Ping) and address. **Search again** starts over.

## Recognised services

Among others: Synology, QNAP, TrueNAS, Unraid, OpenMediaVault, Proxmox VE, Home Assistant, Plex, Jellyfin, Emby, Grafana, Uptime Kuma, Portainer, Pi-hole, AdGuard Home, Node-RED, Nextcloud, Paperless-ngx, Vaultwarden, Gitea, OctoPrint, Zigbee2MQTT, ESPHome, Prometheus, Cockpit, UniFi, FRITZ!Box, OpenWrt, pfSense, OPNsense, Philips Hue, Sonos, Shelly, Tasmota, Chromecast, AirPlay and HomeKit devices, printers and routers.

## Ports checked

`22, 53, 80, 443, 445, 631, 1880, 1883, 3000, 3001, 3306, 3389, 5000, 5001, 5432, 5900, 6379, 8006, 8008, 8080, 8081, 8096, 8123, 8443, 8883, 9000, 9090, 9100, 9443, 25565, 27017, 32400`

## Limits by design

- Only your own private network ranges (the /24 around this PC). Never public addresses.
- Never a full port scan, and never in the background.
- Nothing is added on its own. The results are suggestions you pick from.
- Only scan networks you are allowed to scan, for example not a company or hotel network without permission.
