<p align="center">
  <img src="https://telegra.ph/file/66ccb5726f1ef57c99d36.png">
</p>

[![MAGNEPEDIA](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FKyliekyler%2FMAGNETAR%2Fwiki&count_bg=%2379C83D&title_bg=%23555555&icon=wikipedia.svg&icon_color=%23E7E7E7&title=Wiki+Views&edge_flat=false)](https://github.com/Kyliekyler/MAGNETAR/wiki)

## FAQs

The purpose of this page is to answer all your common question regarding MAGNETAR.

### How to Setup MAGNETAR?

> Setting up is completely optional and can be done through terminal emulator.

See More: `magnetar --manual`

### How can I access MAGNETAR through terminal emulator?

> You need to enter terminal with root permission, this can be done by typing `su` and then type `magnetar`.

Example:

```
$ su
# magnetar
```

### Which version is best?

> Latest. For version naming, MAGNETAR uses the NATO Phonetic Alphabet. A stood for Alpha, B for Bravo, and so on, so it was similar to versioning 1, 2, 3... but with A, B, and C... It includes bug fixes and newer features from previous builds.

### Does MAGNETAR conflicts with other tweaking modules?

> Yes and no. MAGNETAR will attempt to override tweaking modules/apps to avoid file conflict, but for those tweakers that also got alive engine may conflict setting parameters on a file. In conclusion, avoid installing multiple mods on your phone because it can cause more harm than good.

### Can I use thermal modules with MAGNETAR?

> Yes, as long as you don't use MAGNETAR to disable thermals.

### Is MAGNETAR available for all devices?

> Yes, it can be flashed on any aarch64 rooted Android device using Magisk or KernelSU.

### Can I disable cooldown mode?

> No, you cannot disable this feature, but you can increase the threshold (the maximum is 50°C).

See More: [Threshold Wiki](https://github.com/Kyliekyler/MAGNETAR/wiki/Documentation#%EF%B8%8F--threshold)

### My phone is always on endurance+ mode, how can I fix it?

> Make sure the OS Battery Saving Feature is turned off, and you can adjust the automatic powersaver by running `magnetar --powersave <option>`, where option can range from 0 to 50 percent battery percentage.

See More: [Powersave Wiki](https://github.com/Kyliekyler/MAGNETAR/wiki/Documentation#--powersave)

### Phone is lagging when I play games for some time, what to do?

> When the phone heats up, MAGNETAR may activate Cooldown Mode as a precautionary measure to prevent overheating. This may cause the phone to throttle down and cause lag. To avoid MAGNETAR activating Cooldown Mode, do not play while your phone is charging, as MAGNETAR will be more temperature aware and will try keep your phone temperature lower than the threshold you have set.

See More: [Threshold Wiki](https://github.com/Kyliekyler/MAGNETAR/wiki/Documentation#%EF%B8%8F--threshold)

### MAGNETAR App doesn't work, what can I do?

> Uninstall. The unofficial app no longer works with newer MAGNETAR versions and has been deprecated since the KILO version.

### How do I uninstall MAGNETAR?

> Uninstalling is possible via the Magisk or KernelSU app; simply remove as you would any other module.
