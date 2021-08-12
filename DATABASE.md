# Database
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Notes
- View what MAGNETAR stores on its app database.
- Triggering database without other argument will show custom database by default.

## Description
**Static**
> Pre-detected app that'll run extreme mode on adaptive by default.

**Dynamic**
> When app got a high load and not listed on static database, dynamic database will kick in and automatically adds app to run on extreme mode until the loads go low enough and automatically gets removed too.

**Custom**
> Apps that runs on specific mode specified by user will get listed here for MAGNETAR to check what will it do when the app was detected.

**Refresh**
> Refreshes static database.

## Usage
```
magnetar -d [OPTION]
magnetar --database [OPTION]

Options:
  static
  dynamic
  custom
  refresh

Examples:
  magnetar -d refresh
  magnetar --database static
```
