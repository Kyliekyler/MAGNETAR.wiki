# RAM
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Notes
- Allows user to change between MAGNETAR static and dynamic RAM management.
- Doesn't work for kernels that uses SLMK.

## Description
**Static**
> Static RAM management by MAGNETAR is set to be balanced for all use case scenario.

**Dynamic**
> Dynamic RAM management adjusts the aggressiveness of low memory killer based on real-time RAM usage.

## Usage
```
magnetar -r [OPTION]
magnetar --ram [OPTION]

Options:
  0 | static
  1 | dynamic

Example:
  magnetar -r static
  magnetar --ram 1
```