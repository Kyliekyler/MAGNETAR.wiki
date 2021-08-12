# Thermal
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Notes
- Allows user whether to enable or disable thermals.
- It may cause camera to start slow when disabled.
- Disabled thermals may cause cooldown mode to kick in easily.
- Abusive use of thermal disabler can cause device battery to degrade faster and may cause device to heat-up easily.
- It's not recommended to touch these settings if you dont know what may happen on the device after disabling it.
- Abusive use while thermal is disabled may cause battery to heat-up well that it's unpleasant to touch with bare hands and on worse case scenario can explode.

## Description
**Enable**
> Default state is enabled which uses your stock thermals or custom thermal, if any.

**Disable**
> Disables native thermal throttling and let MAGNETAR take control over thermal throttling.

## Usage
```
magnetar --thermal [OPTION]

Options:
  enable
  disable

Example:
  magnetar --thermal disable
```
