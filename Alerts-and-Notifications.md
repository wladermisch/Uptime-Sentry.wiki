# Alerts and Notifications

Uptime Sentry alerts you when a target's state **changes**:

| Event | When | Webhook name |
|---|---|---|
| **Down** | After *Alert after failures* failed checks in a row | `DOWN` |
| **Recovered** | The first successful check after a down | `UP` |
| **Slow** | After *Slow checks in a row before alerting* checks over the *Slow above (ms)* limit | `SLOW` |
| **Fast again** | The first fast check after a slow alert | `NORMAL` |

During an active [[maintenance window|Maintenance Windows]], checks still run but **no alerts go out**.

## Tray notifications

**Settings → Alerts → Show desktop notifications** shows a Windows notification when a target goes down or recovers.

## Sounds

**Settings → Alerts → Play a sound when a target goes down or recovers** turns sounds on or off. The **Volume** slider and the app's default sounds are in **Settings → Sounds**.

Sounds can be set at three levels, and the most specific one wins:

1. **Target**: *Sound when it recovers / goes down* on the target
2. **Profile**: *Sounds* on the profile
3. **App**: *Settings → Sounds*

Several sounds are built in, and picking one plays a preview. **Add sound…** (next to the sound pickers) uploads your own `.wav` file, up to 5 MB, for *goes down*, *recovers* or both. It can then be picked anywhere.

## Email

Outage emails go through **your own mail server** (SMTP); there is no Uptime Sentry mail service.

### 1. Set up the mail server

Turn on **Settings → Alerts → Email outage details**, then fill in **Mail server**:

| Field | Example |
|---|---|
| SMTP server | `smtp.gmail.com`, `smtp.office365.com`, `mail.example.com` |
| Port | 587 for STARTTLS, 465 for SSL, 25 for none |
| Encryption | STARTTLS (usually port 587), SSL or none |
| User name / Password | Your mail login. Many providers need an **app password** instead of your normal one |
| Send from address / Sender name | The sender shown to recipients. Default name: *Uptime Sentry* |

The password is stored in **Windows Credential Manager**, never in a file. See [[Data and Privacy]].

### 2. Choose who gets it

Recipients and messages are set at three levels:

- **Settings → Default outage email**: recipients and message for every target
- **Profile → Email alerts**: use the app default, a **Custom** rule, or **Don't email**
- **Target → Email alerts**: use the profile's rule, a **Custom** rule, or **Don't email**

Separate several addresses with commas; each person gets the same message. **Also send an email when it's back up** adds a recovery email. **Send test email** sends the *goes down* message with example values.

### Placeholders

Subjects and messages can use these placeholders:

| Placeholder | Value |
|---|---|
| `{target}` | Target name |
| `{host}` | Address |
| `{type}` | Check type |
| `{profile}` | Profile name |
| `{status}` | `DOWN` or `UP` |
| `{time}` | Time of the event |
| `{downSince}` | First failed check |
| `{duration}` | How long it was down (recovery emails) |
| `{failures}` | Failed checks in a row |
| `{reason}` | Why the check failed, e.g. a timeout or a status code |
| `{responseTime}` | Last response time |
| `{computer}` | Name of the PC that ran the check |

**Preview with example values** shows the finished email.

## Webhooks

**Settings → Webhooks** sends alerts to chat apps, your phone or any service that accepts a web request.

| Service | URL to paste |
|---|---|
| **Slack** | An incoming webhook URL from your Slack app (`https://hooks.slack.com/services/…`) |
| **Microsoft Teams** | In Teams, add the Workflows template *Post to a channel when a webhook request is received* and paste its URL |
| **Discord** | Channel settings → Integrations → Webhooks → Copy webhook URL |
| **ntfy (phone push)** | A topic on ntfy.sh or your own ntfy server, e.g. `https://ntfy.sh/my-uptime-alerts`; subscribe to it in the ntfy app. Down alerts are sent with high priority |
| **Other (JSON)** | Any URL; for Home Assistant, n8n, scripts… |

For each webhook you choose the **events** (Down, Recovered, Slow, Fast again) and optionally the **profiles** (empty means all). **Send test** sends a sample alert.

> Pick a hard-to-guess ntfy topic name: anyone who knows a public topic on ntfy.sh can read it.

### JSON format (Other)

```json
{
  "event": "DOWN",
  "text": "NAS is DOWN",
  "target": { "id": 3, "name": "NAS", "type": "PING", "host": "192.168.1.20", "profile": "Home" },
  "time": "2026-11-10 21:14:03",
  "since": "2026-11-10 21:12:03",
  "durationSeconds": 120,
  "checks": 3,
  "message": "Request timed out",
  "responseTimeMs": -1,
  "source": "Uptime Sentry"
}
```

`event` is one of `DOWN`, `UP`, `SLOW` or `NORMAL`.

## Recovery commands

A target's **Recovery command** runs after *Alert after failures* failed checks in a row. Use it to fix the problem automatically, for example:

```bat
net stop "MyService" && net start "MyService"
```

```bat
powershell -ExecutionPolicy Bypass -File "C:\Scripts\restart-container.ps1"
```

```bat
"C:\Scripts\restart-router.bat"
```

The command runs through `cmd /c` with the rights of the Uptime Sentry process. Leave the field empty to only alert.

Because a command can do anything your Windows user can do, Uptime Sentry asks before it saves one:

- While the field has a command, a warning below it says the command will run on this PC.
- Saving a **new or changed** command opens **Run this command on this PC?**, which shows the exact command. Choose **Save with command** to keep it, or **Cancel**.
- Restoring a [backup](Settings#data) that contains commands lists every target and its command, and **Restore** stays disabled until you tick **I trust these commands**.

> Only enter commands you wrote yourself or fully trust.
