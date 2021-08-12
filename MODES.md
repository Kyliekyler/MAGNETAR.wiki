# Modes
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Notes
- Changing modes doesn't require reboot.
- Modes like: sleep, charge and cooldown mode cannot be disabled.

## Description
**Adaptive**
> Adjusts automatically depending on device usage. This mode will shuffle between Endurance, Balance, Balance+, Extreme, etc. according to usage scenario.

**Endurance**
> Lowering power draw by 30% to give more SOT but sacrifices device performance.

**Endurance+**
> Activates Endurance mode with lower power draw by 5 more percent, will be activated by OS battery saver and/or the set powersave value.

**Balance**
> Lowering power draw by 20% to save battery while keeping device usability.

**Balance+**
> Improved Balance mode performance but not overpowering too much, just enough to run heavy apps.

**Extreme**
> Increasing throughput thus improving raw performance but in exchange for higher battery consumption.

**Cooldown**
> Steps down performance when threshold is reached, also disables fast charging when enabled.

**Charge**
> Enables while device is plugged in to charger, it'll prioritize temperature over everything and threshold is lower than base threshold that has been set.

**Sleep**
> Puts MAGNETAR on maintenance then pause MAGNETAR processes until the device is used again.

## Usage
```
magnetar -m [OPTION]
magnetar --mode [OPTION]

Options:
  0 | adaptive
  1 | endurance
  2 | balance
  3 | balance+
  4 | extreme

Examples:
  magnetar -m extreme
  magnetar --mode 1
```
