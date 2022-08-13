<p align="center">
  <img src="https://telegra.ph/file/a6f86d01a1f86e0e3d3c1.png">
</p>

[![MAGNEPEDIA](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FKyliekyler%2FMAGNETAR%2Fwiki&count_bg=%2379C83D&title_bg=%23555555&icon=wikipedia.svg&icon_color=%23E7E7E7&title=Wiki+Views&edge_flat=false)](https://github.com/Kyliekyler/MAGNETAR/wiki)

# FAQs

The purpose of this page is to answer all your common question regarding MAGNETAR.

## How to Setup MAGNETAR?

> Setting up is completely optional and can be done through terminal emulator.

See More: `magnetar --manual`

## How can I access MAGNETAR through terminal emulator?

> You need to enter terminal with root permission, this can be done by typing `su` and then type `magnetar`.

Example:

```
su
magnetar
```

## Which version is best?

> Latest. MAGNETAR follows NATO Phonetic Alphabet for version naming. A for Alpha, B for Bravo and so on, so it was like versioning 1, 2, 3... but using A, B, C... from which it has bug fixes and newer features from previous builds.

## Does MAGNETAR conflicts with other tweaking modules?

> Yes and no. MAGNETAR will try to attempt overriding tweaking modules/app to avoid conflict between files but for those tweaker that also got alive engine may conflict setting parameters on a file. So in conclusion, do avoid installing multiple mods in your phone because it can do more harm than good.

## Can I use thermal modules with MAGNETAR?

> Yes you can as long as you don't disable thermals using MAGNETAR.

## Does MAGNETAR includes touch tweaks?

> No, it doesn't include anything related to touch responsiveness.

## Is MAGNETAR available for all devices?

> Yes it can be flashed on any arm and aarch64 android devices rooted with Magisk.

## Can I disable cooldown mode?

> No, this feature can't be turned off but you can adjust threshold to a higher value (max is 48°C).

See More: `magnetar --help threshold`

## My phone is always on endurance+ mode, how can I fix it?

> Make sure OS Battery Saving Feature is turned off and you can adjust the automatic powersaver by running `magnetar --powersave <option>` in which option can be 0-50 battery percentage.

See More: `magnetar --help powersave`

## Phone is lagging when I play games for some time, what to do?

> When phone heats up, MAGNETAR may activate Cooldown Mode as a safety response to avoid overheating this may cause the phone to throttle down and as a result you can experience lag. Tips to avoid MAGNETAR activating Cooldown Mode. Dont play while phone is charging because when charging MAGNETAR will be more temperature aware and also maintain your phone temperature cooler than the threshold has been set.

See More: `magnetar --help threshold`

## MAGNETAR App doesn't work, what can I do?

> Uninstall. Newer MAGNETAR versions doesn't run with the unofficial app any more and has been deprecated since KILO version.

## How do I uninstall MAGNETAR?

> Uninstalling can be done through Magisk app, remove like any other modules.
