# Windows 10+
## Installer Version
The GIF below goes over a quick install of the installer based tracker, using the [`RS3-Ability-Tracker-Installer.exe`](https://github.com/txj-xyz/rs3-ability-tracker/releases/latest) file.

![](https://l.txj-dev.xyz/installer-gif-2)


## Zip Version
The GIF below goes over a quick run of the installer based tracker, using the [`RS3-Ability-Tracker-win32-x64.zip`](https://github.com/txj-xyz/rs3-ability-tracker/releases/latest) file.

![](https://l.txj-dev.xyz/installater-gif-3-zip-only)


# Mac OS (M1+ / Intel)
## Latest Version

1. [Download the latest `
RS3-Ability-Tracker-1.2.4-MacOS-M1.dmg` or `
RS3-Ability-Tracker-1.2.4-MacOS-Intel.dmg ` Build from here](https://github.com/txj-xyz/rs3-ability-tracker/releases/latest) and drag the application to the `Applications` folder.
2. Open Terminal (search in spotlight/launchpad if you can't find it)

3. Type `xattr -dr com.apple.quarantine ` (including trailing space) and drop the app onto Terminal from the `Applications` folder you just dropped the application into. so it would look like the following<br>
  \- `xattr -dr com.apple.quarantine /Users/yourname/Downloads/RS3-Ability-Tracker.app` Press enter.<br>
![](https://l.txj-dev.xyz/installation-macos)

4. If permission prompt appears, grant it in **System Preferences > Security > Accessibility**.
 - The list of permissions are:
   - Accessibility - for access to launch the application itself.
5. Once all permission has been granted to the application re-open the Ability Tracker and it should open as system tray icon (top right) and as a normal window.