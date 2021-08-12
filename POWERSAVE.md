# Powersave
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Notes
- Enables endurance+ mode automatically when battery is lower than or equal to the value that is set.
- Powersave value can be any integer and will not accept null value or any letters.

## Usage
```
magnetar -p [INTEGER]
magnetar --powersave [INTEGER]

Integer:
  0 to 20

Examples:
  magnetar -p 20
  magnetar --powersave 0
```