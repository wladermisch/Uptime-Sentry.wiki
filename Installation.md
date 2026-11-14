# Installation

## Requirements

| | |
|---|---|
| System | Windows 10 or 11 (64-bit) |
| Java | Bundled with the installer, so you don't need to install it |
| Account | None |
| Network | Only the checks you set up, plus any emails and webhooks you add |

## Install

1. Open the [latest release](https://github.com/wladermisch/Uptime-Sentry/releases/latest) and download `UptimeSentry_Setup_v<version>.exe`.
2. Run the installer. It installs to `C:\Program Files\Uptime Sentry` by default and can run in English or German.
3. Optional tasks during setup:
   - **Create a desktop icon**
   - **Run automatically on startup**: starts Uptime Sentry when you sign in to Windows. You can also change this later in [[Settings]].
4. Finish the installer and launch the app. The first-run setup opens (see [[Getting Started]]).

The desktop window starts the monitoring service (a small Java backend) in the background. If a backend is already running on port 8765, the window uses it instead of starting a second one.

> **Windows SmartScreen** may warn on first launch because the installer isn't code-signed. Choose **More info → Run anyway** if you downloaded it from the official release page.

## Update

- **About → Updates** checks GitHub for a newer release. The setup assistant asks whether Uptime Sentry may also check by itself (at startup and every 12 hours); a newer version then appears under the bell. You can change this later in [[Settings]].
- To update, download the new installer and run it over the existing installation. Your targets, history and settings stay where they are.
- Make a backup first if you want to be safe: **Settings → Data → Backup → Export…** (see [[Settings]]).

## Uninstall

Use **Windows Settings → Apps → Installed apps → Uptime Sentry → Uninstall**.

Your data files (`targets.json`, `history.jsonl`, `settings.json` and others) sit in the installation folder. Delete the folder afterwards if you want everything gone. The saved mail password is in **Windows Credential Manager** under *Uptime Sentry*, and you can remove it there. See [[Data and Privacy]].
