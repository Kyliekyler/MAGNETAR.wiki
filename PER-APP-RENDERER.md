# Per-App-Renderer
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Note
- Allows user to choose what mode the app will run specifically.

## Description
**Add**
> Add specific app to run on specified renderer

**Delete**
> Removes app from database

## Usage
```
magnetar --renderer add [MODE] [PKG]
magnetar --renderer delete [PKG]

Modes:
  1 | opengl
  2 | skiagl
  3 | vulkan

Package:
  com.package.name or package name keyword
  
  Example:
    com.riotgames.league.wildrift or wildrift

Examples:
  magnetar --database add vulkan wildrift
  magnetar --database delete com.riotgames.league.wildrift 
```
