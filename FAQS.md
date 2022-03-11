# FREQUENTLY ASKED QUESTIONS
<p align="center">
  <img src="https://github.com/Kyliekyler/MAGNETAR/blob/master/.github/logo.png">
  Device Performance Optimizer — Aims To Provide An Optimal Experience At Every Usage Scenario
</p>

# FAQs
The purpose of this page is to answer all your common question regarding MAGNETAR.

## 1. How to Setup MAGNETAR?
> Setting up is completely optional and can be done through terminal emulator.

See More: ```magnetar --manual```

## 2. How can I access MAGNETAR through terminal emulator?
> You need to enter terminal with root permission, this can be done by typing ```su``` and then type ```magnetar```.

Example:
```
su
magnetar
```

## 3. Which version is best?
> Latest. MAGNETAR follows NATO Phonetic Alphabet for version naming. A for Alpha, B for Bravo and so on,
so it was like versioning 1, 2, 3... but using A, B, C... from which it has bug fixes and newer features from
previous builds.

## 4. How can I change modes manually?
> You can change modes by typing ```magnetar --mode <option>``` in which option can be endurance, balance,
balance+, extreme, and adaptive.

See More: ```magnetar --help mode```

## 5. How can I set mode per application and how do I remove it?
> Adding and removing can be done by typing the following command on terminal emulator.

Adding: 
```
magnetar --mode set <mode> <app.pkg.name>
```

Removing:
```
magnetar --mode unset <app.pkg.name>
```

See More: ```magnetar --help mode```

## 6. How to set renderer?
> You can change renderer by typing ```magnetar --renderer <option>``` in which option can be opengl, skiagl,
and vulkan.

See More: ```magnetar --help renderer```

## 7. How can I set renderer per application and how do I remove it?
> Adding and removing can be done by typing the following command on terminal emulator.

Adding: 
```
magnetar --renderer set <renderer> <app.pkg.name>
```

Removing:
```
magnetar --renderer unset <app.pkg.name>
```

See More: ```magnetar --help renderer```

## 8. How to set refresh rate?
> You can change refresh-rate by typing ```magnetar --refresh-rate <option>``` in which option can be a whole number or
in-range separated with '-'.

Example:
```
magnetar --refresh-rate 60-120
```

See More: ```magnetar --help refresh-rate```

## 9. How can I set refresh-rate per application and how do I remove it?
> Adding and removing can be done by typing the following command on terminal emulator.

Adding: 
```
magnetar --refresh-rate set <refresh-rate> <app.pkg.name>
```

Removing:
```
magnetar --refresh-rate unset <app.pkg.name>
```

See More: ```magnetar --help refresh-rate```

## 10. Does MAGNETAR conflicts with other tweaking modules?
> Yes and no. MAGNETAR will try to attempt overriding tweaking modules/app to avoid conflict between files
but for those tweaker that also got alive engine may conflict setting parameters on a file. So in conclusion,
do avoid installing multiple mods in your phone because it can do more harm than good.

## 11. Can I use thermal modules with MAGNETAR?
> Yes you can as long as you don't disable thermals using MAGNETAR.

## 12. Does MAGNETAR includes touch tweaks?
> No, it doesn't include anything related to touch responsiveness.

## 13. Is MAGNETAR available for all devices?
> Yes it can be flashed on any arm and aarch64 android devices rooted with Magisk.

## 14. Can I disable cooldown mode?
> No, this feature can't be turned off but you can adjust threshold to a higher value (max is 48°C).

See More: ```magnetar --help threshold```

## 15. My phone is always on endurance+ mode, how can I fix it?
> Make sure OS Battery Saving Feature is turned off and you can adjust the automatic powersaver by
running ```magnetar --powersave <option>``` in which option can be 0-50 battery percentage.

See More: ```magnetar --help powersave```

## 16. Why I can't set dynamic RAM tuning?
> If it says unsupported that means it is using SLMK for managing RAM which can't be modified by MAGNETAR.

## 17. Phone is lagging when I play games for some time, what to do?
> When phone heats up, MAGNETAR may activate Cooldown Mode as a safety response to avoid overheating this
may cause the phone to throttle down and as a result you can experience lag. Tips to avoid MAGNETAR activating
Cooldown Mode. Dont play while phone is charging because when charging MAGNETAR will be more temperature aware and
also maintain your phone temperature cooler than the threshold has been set.

See More: ```magnetar --help threshold```

## 18. Can I disable thermals with MAGNETAR?
> Yes it has a feature that could turn off thermals but as a warning if you don't know what you're doing
please do avoid disabling thermals.

See More: ```magnetar --help thermal```

## 19. Why my frequencies are always low on all modes except extreme mode?
> MAGNETAR has automatic and precise CPU Frequency Handling feature which will lower frequencies depending on the mode
and your available frequencies.

## 20. Help I ran into an issue, how could I file a proper bug report?
> MAGNETAR has a bugreport feature that may help sending required files for the dev to fix the reported issue.

See More: ```magnetar --help bugreport```

## 21. MAGNETAR App doesn't work, what can I do?
> Uninstall. Newer MAGNETAR versions doesn't run with the unofficial app any more and has been deprecated since KILO version.

## 22. How do I uninstall MAGNETAR?
> Uninstalling can be done through Magisk app, remove like any other modules.

## 23. Why I can't set refresh-rate?
> This feature requires phone that has multiple screen refresh-rate support, it cannot be activated on phone that doesn't
support multiple refresh-rate.

## 24. My phone can't set fast charge, what's the problem?
> The Fast Charge is kernel dependent feature that may not be available on your kernel. Alternatively you can disable thermals
for fast charging but this may have a huge cost on battery, so make sure you know what you're doing.

See More: ```magnetar --help thermal```

## 25. Does MAGNETAR has a game graphics unlocker?
> No, it doesn't have this feature as it was known to break safety net by changing or modifying the device info.
