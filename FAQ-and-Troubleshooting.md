# FAQ and Troubleshooting

## General

**Do I need a server or an account?**
No. Uptime Sentry runs on your PC. It checks only while your PC is on, which is the point: you see what *you* can reach while you work.

**Does it keep checking when I close the window?**
Yes. Closing the window only hides it; the monitoring service keeps checking, and alerts, emails and scheduled reports still go out. Turn on **Start Uptime Sentry when Windows starts** so checks also run after a reboot.

**Is it free?**
Yes, free and open source.

**Does it run on macOS or Linux?**
The installer is for Windows. The Java service itself also runs elsewhere (see [[Console Mode]]), but the desktop app is only built and tested for Windows. Recovery commands only run on Windows.

**How often are targets checked?**
Every 60 seconds by default. Change it per profile with **Check every (s)**.

## Checks

**A target shows down, but it opens in my browser.**
- **HTTP:** check **Status codes that mean up**. A login page may answer with a redirect, a 401 or a 403. Add that code, or point the target at a page that answers 200.
- **Page content check:** the text must be in the page's HTML, not added later by JavaScript.
- **Timeout:** raise **Timeout (s)** for slow services.
- Use **Live test** on the target to see the exact reason.

**Ping is always down for one server.**
Many servers and cloud firewalls drop ICMP. Use a **TCP port** or **HTTP** check instead.

**HTTPS fails with a certificate error.**
Self-signed certificates (common on NAS and router admin pages) are not trusted. Use a **TCP port** check for port 443, or install the certificate in Windows.

**I get alerts for one-off blips.**
Set **Alert after failures** to 2 or 3 on the target or its profile.

**Slow alerts are too noisy.**
Raise **Slow above (ms)** or **Slow checks in a row before alerting**, or set the latter to 0 to turn them off.

## Alerts

**No email arrives.**
1. **Settings → Alerts → Email outage details** must be on.
2. Use **Send test email**. The error message usually names the problem.
3. Gmail, Outlook.com and others need an **app password** when two-factor sign-in is on.
4. Check that **Port** and **Encryption** match: 587 with STARTTLS, or 465 with SSL.
5. Check the recipients at the target, its profile and in Settings: one of them may be set to **Don't email**.
6. Look in the spam folder.

**No sound.**
Check **Settings → Alerts → Play a sound…**, the **Volume** slider and the Windows volume mixer. A target or profile may have its own sound set.

**No alerts during the night.**
A [maintenance window](Maintenance-Windows) may be active. Look for **ACTIVE** on the Maintenance screen.

**The webhook test works, but real alerts don't arrive.**
Check the webhook's **events** and **profiles**. With profiles picked, only those profiles' targets send.

## App

**"Can't reach the monitoring service at 127.0.0.1:8765".**
The Java service isn't running. Close and reopen the app. If it keeps happening, another program may use port 8765, or a leftover service may still be running; end `java.exe` in Task Manager and try again.

**The status page doesn't open on my phone.**
Turn on **Share it with other devices on this network**, allow the port (default 8766) in Windows Defender Firewall, and use the PC's local IP, e.g. `http://192.168.1.10:8766/`.

**Network discovery finds nothing.**
The PC must be on a private network (home or office, not a mobile hotspot with client isolation). Some devices only show up with **Also check common ports**.

**Where is my data?**
In the installation folder. See [[Data and Privacy]].

**How do I move to a new PC?**
On the old PC, **Settings → Data → Export…** (tick *Include the check history* to keep it). On the new PC, choose **Restore a backup…** in the first-run setup or **Settings → Data → Import…**. Enter the mail password again afterwards.

## Still stuck?

[Open an issue](https://github.com/wladermisch/Uptime-Sentry/issues/new/choose) with the masked log from the Feedback screen. See [[Reporting Issues]].
