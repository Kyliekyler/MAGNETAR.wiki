# Rendering
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Notes
- Changing renderer doesn't require reboot.
- Vulkan and SkiaGL would not work on API below 29.

## Description
**OpenGL**
> Works good for both 2D and 3D rendering.

**SkiaGL**
> Good for 2D rendering but may or may not affect 3D rendering capability.

**Vulkan**
> Desiged for better 3D rendering but may cause some glitch while using it.

## Usage
```
magnetar -R [OPTION]
magnetar --renderer [OPTION]

Options:
  1 | opengl
  2 | skiagl
  3 | vulkan

Examples:
  magnetar -R vulkan
  magnetar --renderer opengl
```
