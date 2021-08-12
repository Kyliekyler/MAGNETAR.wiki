# Doze
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Notes
- Changing doze profiles doesn't require reboot.
- Higher profiles may affect the incoming notifications.

## Description
**Default**
> Use device's default doze profile.

**Light**
> Savings that will not delay the notification and suitable for daily use.

**Moderate**
> Extra savings from notifications that are slightly less timely.

**Aggressive**
> A profound sleep state in which background processes and checks are postponed.

**Extreme**
> Saves as much power as possible by making significant sacrifices to background tasks.

## Usage
```
magnetar -D [OPTION]
magnetar --doze [OPTION]

Options:
  0 | default
  1 | light
  2 | moderate
  3 | aggressive+
  4 | extreme

Examples:
  magnetar -D extreme
  magnetar --doze 1
```
