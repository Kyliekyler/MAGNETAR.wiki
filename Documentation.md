# MAGNEPEDIA

<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

## Documentation & Manual

The purpose of this page is to give you all information about MAGNETAR.

## [🧠](:brain:) | AI

> MAGNETAR employs a machine learning algorithm to improve overall user experience by adapting how things are set and/or controlled based on how users interact with the device.

- Train

  > Begin force training of the algorithm; this command may take some time to execute depending on how much data is already on the device.

- Reset

  > Reset machine learning data; this command will erase learn rates and may result in incorrect adaptation based on user usage after resetting. Keep in mind that the longer you use MAGNETAR, the better you will become at adapting; resetting will return you to the beginning.

Example Usages:

```
magnetar --ai train
magnetar --ai reset
```

## [⚙️](:gear:) | Android Runtime

> ART performs better than JIT (just-in-time) compilation into bytecode because it uses AOT (ahead-of-time) compilation into native code. ART can be configured to perform this optimization in a variety of ways.

- Optimize

  > Run the background dexopt job; this command will optimize the background dexopt job, which may take some time to complete.

- Profile

  > Recompile native app code to specific profiles; this command requires MAGNETAR+ to function. This allows the user to select optimization profiles such as the ones listed below:

  - balance
  - everything
  - everything-profile
  - size
  - size-profile
  - space
  - space-profile
  - speed
  - speed-profile

Exanple Usages:

```
magnetar --art optimize
magnetar --art profile speed-profile
```

## [📀](:dvd:) | Backup

> MAGNETAR allows the user to save a backup of all configuration settings.

- Export

  > Back up your configuration in the MAGNETAR folder on your internal storage.

- Import

  > Select and restore your backup; all of your previous data will be restored.

Example Usages:

```
magnetar --backup import
magnetar --backup export
```

## [🐞](:lady_beetle:) | Bugreport

> MAGNETAR allows you to send a bugreport directly from its CLI; however, you must have an active internet connection to send the file to the [bugreport channel](https://telegram.dog/MAGNETARBUGREPORT).

Example Usage:

```
magnetar --bugreport
```

## [🗃️](:card_index_dividers:) | Database

> MAGNETAR allows you to manage and view saved data for per-app profiles such as renderer, refresh rate, kcal, and others...

- Custom

  > View the custom profiles you've created.

- Static

  > Find out which games MAGNETAR might be able to detect automatically on your device.

- Refresh

  > Updates the static database app list; use this command if you want MAGNETAR to detect a newly installed app.

- Reset

  > Delete all or specific databases, such as the ones listed below:

  - Mode
  - KCAL
  - Refresh-rate
  - Renderer

Example Usages:

```
magnetar --database custom
magnetar --database static
magnetar --database reset renderer
```

## [💤](:zzz:) | Doze

> In doze mode, the system tries to save battery life by limiting app access to network and CPU-intensive services. It also prevents apps from connecting to the network and postpones their jobs, syncs, and standard alarms. With MAGNETAR, you can choose a preset profile to help you restrict apps with varying intensities, as shown below:

- Default

  > Device default doze profile.

- Light

  > A light doze profile that has no effect on normal usage.

- Moderate

  > In exchange for a little more saving, notification can be slightly delayed.

- Aggressive

  > System checks and processes will be delayed to allow for deeper device sleep.

- Extreme

  > Prioritizes power savings with a significant impact on background tasks.

Example Usage:

```
magnetar --doze aggressive
```

## [⚡](:zap:) | Fast Charge

> Allows compatible kernels to enable or disable the force fast charging feature; enabling this feature may cause the device to overheat due to the faster charging speed.

- Enable

  > Enable the fast charging feature.

- Disable

  > Disable the fast charging feature.

Example Usage:

```
magnetar --fastcharge disable
```

## [🎮](:video_game:) | Game Utility

> MAGNETAR enables a game dashboard-like experience for a more immersive gaming experience.

- Enable

  > Enable DND and disable automatic brightness while playing games.

- Disable

  > Turn off this feature completely.

Example Usage:

```
magnetar --game enable
```

## [🎨](:art:) | KCAL

> With MAGNETAR, you can select different color profiles for your device's screen or even set them per application. To function, this feature requires MAGNETAR+.

- Default

  > Make use of the device's standard color profile.

- Coffee

  > Coffee-colored color profile.

- Cozy

  > A nice looking warm color profile.

- Lucid

  > Improved color profile for a more appealing appearance.

- Nostalgia

  > A saturated color profile from an early version of MAGNETAR.

- Obsidian

  > Deep color profile with a slight saturation boost.

Example Usage:

```
magnetar --kcal obsidian
```

### Profiling

Adding:

```
magnetar --kcal set <profile> <com.package.name>
```

Removing:

```
magnetar --kcal unset <com.package.name>
```

## [🗝️](:key:) | Key

> MAGNETAR allows you to generate a secure key that will be used when you register for MAGNETAR+.

- Generate

  > This option has two modes; providing an argument results in key generation from the input.

- Verify

  > Check the status of user verification, whether it is a basic or MAGNETAR+ user.

Example Usages:

```
magnetar --key generate
magnetar --key generate abc123
magnetar --key verify
```

## [📋](:clipboard:) | Log

> MAGNETAR lets you view and/or export logs as needed.

- Activity

  > Displays user activity logs.

- Debug

  > Display the debug log, which is displayed whenever MAGNETAR encounters an error while setting something on your device.

- Export

  > Save logs to the MAGENTAR folder on internal storage.

Example Usages:

```
magnetar --log debug
magnetar --log export
```

## [📳](:vibration_mode:) | Modes

> MAGNETAR enables you to run and/or configure modes per application. Cooldown and sleep modes, for example, cannot be overridden.

- Adaptive (Recommended)

  > This mode employs MAGNETAR's machine learning and includes all available modes; it will dynamically adjust device tuning as the ML predicts the best mode for the scenario.

- Endurance+

  > This mode reduces CPU frequencies by 20% and GPU frequencies by 50%, favoring battery life over performance and giving you an extra screen on time. This option is not available through the CLI, but it can be enabled by enabling system battery saver or automatically by the powersave option.

- Endurance

  > This mode reduces CPU and GPU frequencies by about 15% and 50%, respectively, allowing you to gain an extra screen on time at the expense of performance.

- Balance

  > This mode reduces CPU frequencies by about 10% and GPU frequencies by 25%, giving you just enough performance while saving battery life.

- Balance+

  > This mode will still reduce frequencies by 5% while increasing GPU frequencies by about 25%, enough to handle heavy tasks but not all the way through.

- Extreme

  > In this mode, the CPU frequency limiter is removed, and the GPU frequency is increased by 50% to maintain good quality performance suitable for heavy tasks and/or games at the expense of battery life.

- Cooldown

  > This mode will gradually reduce performance; the longer it is active, the lower the performance you will receive to prevent the device from overheating. This action can be accelerated or delayed by lowering or raising the threshold value.

- Sleep

  > This mode will be active after the device has gone to sleep, which will perform other maintenance tasks before pausing MAGNETAR's processes, which will resume once the device is activated again.

Example Usage:

```
magnetar --mode balance+
```

### Profiling

Adding:

```
magnetar --mode set <mode> <com.package.name>
```

Removing:

```
magnetar --mode unset <com.package.name>
```

## [📌](:pushpin:) | Notification

> You can disable or enable MAGNETAR's notification service.

- Enable

  > Turn on notification service.

- Disable

  > Turn of notification service.

Example Usage:

```
magnetar --notification disable
```

## [🔋](:battery:) | Powersave

> With MAGNETAR, you can set an automatic power saver between 0 and 50 percent battery capacity.

- 0-50
  > A value between 1 and 50 tells MAGNETAR when to enable endurance+ mode and overrides other modes. If set to 0, this functionality is disabled.

Example Usage:

```
magnetar --powersave 25
```

## [🗄️](:file_cabinet:) | RAM

> MAGNETAR gives you the option of managing your memory in a static or dynamic manner. The dynamic option, on the other hand, does not work on kernels that use SLMK.

- Static

  > Balanced memory management based on actual device RAM.

- Dynamic

  > Improves overall RAM management based on how much RAM is currently in use.

Example Usage:

```
magnetar --ram dynamic
```

## [📱](:iphone:) | Refresh-rate

> MAGNETAR allows you to customize the refresh rate for each application. This is not applicable to devices that do not support multiple screen refresh rates. This option can also be synchronized, enabled, and disabled.

- Enable

  > Enables the refresh-rate manager.

- Disable

  > Disables the refresh-rate manager.

- Sync

  > Synchronize with the current refresh-rate of the device.

- Integer (According to device refresh-rates)

  > Sets an application's refresh rate. This option may also be available for dynamic refresh-rate.

Example Usage:

```
magnetar --refresh-rate sync
```

### Profiling

Adding:

```
magnetar --refresh-rate set <refresh-rate> <com.package.name>
```

Removing:

```
magnetar --refresh-rate unset <com.package.name>
```

## [🖼️](:framed_picture:) | Renderer

> MAGNETAR allows you to configure the renderer, even per application. It can also be turned off.

- OpenGL

  > This renderer is primarily set as the default for Android, providing balanced performance between 2D and 3D rendering.

- SkiaGL

  > This renderer performs better in 2D but not in 3D screen element rendering.

- Vulkan

  > This renderer will perform better at 3D rendering, giving you an advantage in the 3D space that is commonly used in games, but 2D rendering will be inferior to SkiaGL and OpenGL.

- Disable

  > Disable renderer manager; setting another renderer activates renderer manager again.

Example Usage:

```
magnetar --renderer skiagl
```

### Profiling

Adding:

```
magnetar --renderer set <renderer> <com.package.name>
```

Removing:

```
magnetar --renderer unset <com.package.name>
```

## [🖼️](:framed_picture:) | Resolution

> MAGNETAR allows you to rescale your device's resolution to be lower, freeing up GPU resources for improved game performance at the expense of graphics quality. Be aware of the setting resolution and confirm that the phone is operational before locking it.

- 50-100

  > Select a percentage for device resolution; 100% will set your device's native screen resolution.

- Disable

  > Disable resolution manager; setting resolution will re-enable it.

- Sync

  > Synchronize your DPI to allow MAGNETAR to rescale the resolution as it appears on your screen.

- Fix

  > Resolves UI and in-app elements that break after changing resolution.

Example Usage:

```
magnetar --resolution 69
```

## [🔥](:fire:) | Thermal

> You can disable or enable system thermals with MAGNETAR. Disabling may improve performance, but the phone may heat up faster and degrade battery life faster over time. Additionally, disabling thermals will not disable MAGNETAR cooldown mode for safety reasons.

- Enable

  > Turns on system thermals and, if applicable, custom thermals.

- Disable

  > Disable and override thermals.

Example Usage:

```
magnetar --thermal enable
```

## [🌡️](:thermometer:) | Threshold

> With MAGNETAR, you can adjust the threshold to delay or advance cooldown mode activation. This only allows for a temperature range of 38-48 degrees Celsius.

- 38-48
  > The threshold value at which MAGNETAR's cooldown mode feature is activated.

Example Usage:

```
magnetar --threshold 45
```

## [✂️](:scissors:) | Trim

> MAGNETAR allows you to specify how much activity should be recorded in your activity log.

- Integer (Can be any whole number)
  > The number of activities to be recorded in the log.

Example Usage:

```
magnetar --trim 1000
```

## [🔄](:arrows_counterclockwise:) | Update

> MAGNETAR allows you to check or switch between stable and beta update channels.

- Check

  > To keep an eye out for MAGNETAR updates.

- Stable

  > Switch updates channel to stable.

- Beta

  > Switch updates channel to beta.

Example Usage:

```
magnetar --update check
```

## [👤](:bust_in_silhouette:) | User

> You can check and manage user configurations with MAGNETAR.

- View

  > Show the MAGNETAR configuration.

- Reset

  > Clear all MAGNETAR configuration.

Example Usage:

```
magnetar --user view
```

## [🆘](:sos:) | CLI

> Can't seem to find what you're looking for or getting an error message? Some of the commands in the wiki may not be available for all MAGNETAR versions, but it is equipped with a manual to guide users based on the version they have.

Check Out: `magnetar --manual`
