# Database
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Eliminate Lags and Throttling — Run Your Game Smoothly and Comfortably with No Substantial Performance Drops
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

## Usage
```
magnetar --database [OPTION]

Options:
  static
  dynamic
  custom

Example:
  magnetar --database static
```
