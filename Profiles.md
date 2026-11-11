# Profiles

A **profile** is a separate set of targets with its own defaults, such as *Home*, *Work* or *Dev*. The header's profile switcher picks the **active** profile; Home, Targets and Analytics show its targets.

## Profile settings

| Section | Field | Meaning |
|---|---|---|
| Name | **Profile name** | Shown in the profile switcher in the header |
| Checks | **Check every (s)** | How often the profile's targets are checked |
| | **Timeout (s)** | Default timeout for new targets |
| | **Alert after failures** | Default number of failed checks in a row before a target counts as down |
| | **Keep checking in the background** | The profile's targets are still checked while another profile is active |
| Sounds | **When a target recovers / goes down** | Default sounds for this profile's targets. *App default (from Settings)* uses the global sound |
| Email alerts | | Who gets an outage email for this profile's targets. See [Alerts and Notifications → Email](Alerts-and-Notifications#email) |

A target can override its profile's timeout, failure threshold, sounds and email rule.

## Background checks

Without **Keep checking in the background**, only the active profile is checked. Turn it on for profiles that must always be watched, for example your production servers, even while you look at your *Dev* profile.

## Profiles elsewhere in the app

Profiles also set the scope of:

- [[Maintenance Windows]]: a window can cover *all targets*, *one profile* or *chosen targets*.
- [Webhooks](Alerts-and-Notifications#webhooks): a webhook can be limited to certain profiles.
- [[Reports]]: scheduled and exported reports can cover a profile.
- The [[Status Page]]: it can show only some profiles.
