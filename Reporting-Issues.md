# Reporting Issues

Bugs, ideas and questions are welcome in the [issue tracker](https://github.com/wladermisch/Uptime-Sentry/issues/new/choose). Pick the form that fits:

| Form | For |
|---|---|
| **Bug report** | Something doesn't work as it should |
| **Check gives a wrong result** | A target shows down while it is up, or the other way round |
| **Alert not delivered** | An email, webhook, sound or notification didn't arrive |
| **Feature request** | An idea or improvement |
| **Question** | Help with setup or usage |

## Attach the log

The log usually shows what went wrong. It contains your target names and addresses, so the app masks them for you:

1. Open **Feedback**. The **Service log** shows the latest lines.
2. Leave **Mask target names** and **Mask IPs, hosts and email addresses** ticked. They are replaced with asterisks, and the copy is exactly what you see on screen.
3. Click **Copy log** and paste it into the issue.

You can also find the full log in `sentry.log` in the installation folder. Remove anything private before you post it.

## Please include

- The Uptime Sentry version (**About → Version**)
- Your Windows version
- The check type and settings involved (mask the address if it is private)
- What you did, what you expected, and what happened instead
- Screenshots, if they help

## Security problems

Please **don't** report security problems in a public issue. Report it privately through the repository's [Security tab](https://github.com/wladermisch/Uptime-Sentry/security) instead.

## Before you post

- Search [existing issues](https://github.com/wladermisch/Uptime-Sentry/issues?q=is%3Aissue) first; add a 👍 or a comment to an existing one.
- Check [[FAQ and Troubleshooting]].
- One problem per issue.
