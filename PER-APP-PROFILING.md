# Per-App-Profiling
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Eliminate Lags and Throttling — Run Your Game Smoothly and Comfortably with No Substantial Performance Drops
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
  endurance
  balance
  extreme

Package:
  com.package.name or package name keyword
  
  Example:
    com.riotgames.league.wildrift or wildrift

Examples:
  magnetar --database add extreme wildrift
  magnetar --database delete com.riotgames.league.wildrift 
```
