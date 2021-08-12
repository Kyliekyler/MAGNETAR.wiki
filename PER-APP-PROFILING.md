# Per-App-Profiling
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Note
- Allows user to choose what mode the app will run specifically.

## Description
**Add**
> Add specific app to run on specified mode

**Delete**
> Removes app on the custom database

## Usage
```
magnetar --database add [MODE] [PKG]
magnetar --database delete [PKG]

Modes:
  1 | endurance
  2 | balance
  3 | balance+
  4 | extreme

Package:
  com.package.name or package name keyword
  
  Example:
    com.riotgames.league.wildrift or wildrift

Examples:
  magnetar --database add extreme wildrift
  magnetar --database delete com.riotgames.league.wildrift 
```
