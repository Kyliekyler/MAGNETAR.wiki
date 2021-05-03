# Modes
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Eliminate Lags and Throttling — Run Your Game Smoothly and Comfortably with No Substantial Performance Drops
</p>

## Notes
- Changing modes doesn't require reboot.
- Modes like, endurance+, sleep, charge and cooldown mode cannot be disabled.

## Description
**Adaptive**
> Adjusts automatically depending on device usage. This mode will shuffle between Endurance, Balance, Balance+, Extreme, etc. according to usage scenario.

**Endurance**
> Lowering power draw by 25% to give more SOT but sacrifices device performance.

**Endurance+**
> Activates Endurance mode and disable some CPU cores to further sustain battery life below 10%.

**Balance**
> Lowering power draw by 15% to save battery while keeping device usability.

**Balance+**
> Improved Balance mode performance but not overpowering too much, just enough to run heavy apps.

**Extreme**
> Increasing throughput thus improving raw performance but in exchange for higher battery consumption.

**Cooldown**
> Disables some CPU core at different temperature levels to cool the device down and to avoid further heating.

**Charge**
> Enables while device is plugged in to charger, it'll prioritize temperature over everything and threshold is lower than base threshold that has been set.

**Sleep**
> Puts MAGNETAR on maintenance then pause MAGNETAR processes until the device is used again.

## Usage
```
magnetar --mode [OPTION]

Options:
  0 | adaptive
  1 | endurance
  2 | balance
  3 | extreme

Example:
  magnetar --mode endurance
```
