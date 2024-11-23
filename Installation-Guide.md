**WinMac** includes centralized method of managing installation and uninstallation process of all its components. With *EasyLauncher*, you can run both fully in terminal or with help of GUI launcher, which will make deployment much easier. It is recommended to install/uninstall components as an Administrator, but for some of them it is mandatory to do so and for *Dock* (Winstep Nexus) it is mandatory to install in *non-elevated (user) session*. 

In order to ensure sucessfull deployment process, it is mandatory to run script in Powershell 7 (**not Windows Powershell!**). You can install it either [manually](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4) or by using winget command *"winget install microsoft.powershell"*. Everything else (including [Nuget](https://learn.microsoft.com/en-us/powershell/gallery/powershellget/supported-repositories?view=powershellget-3.x) and [Winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/)) will be installed automatically, if not already installed.

Download WinMac by cloning main branch locally (**recommended**), or using latest version from [release section](https://github.com/Asteski/WinMac/releases).

I do not recommend installing WinMac on any insiders build of Windows 11. You can try but I can't promise its stability nor support in case of issues.

You can run *EasyLauncher.bat* manually in Explorer, but it's recommended to use Powershell terminal, directly from WinMac directory. Here are the ways you can run different deployment mods:

- *EasyLauncher.bat* by default runs installer with GUI,
- *EasyLayncher.bat -nogui* runs installer fully in terminal,
- *EasyLayncher.bat -uninstall* runs uninstaller with GUI,
- *EasyLayncher.bat -uninstallnogui* runs uninstaller fully in terminal.

Please remember to run *EasyLauncher.bat* as an Administrator, by clicking Run as Administrator in Explorer context menu, or from elevated (administrator) terminal session. Here's the list of components that WinMac currently includes, with requirements to run as an Administrator:

1. [PowerToys](https://github.com/Asteski/WinMac/wiki/Configuration#powertoys) - **mandatory**,
2. [Everything](https://www.voidtools.com/) - **mandatory**,
3. Powershell Profile - recommended,
4. [StartAllBack](https://startallback.com) - recommended,
5. [WinMac Menu](https://github.com/Asteski/WinMac/wiki/Configuration#winmac-menu) - **mandatory**,
6. [TopNotify](https://github.com/SamsidParty/TopNotify) - recommended,
7. [Stahky](https://github.com/joedf/stahky) - recommended,
8. [Keyboard Shortcuts](https://github.com/Asteski/WinMac/wiki/Commands-cheat-sheet#keyboard-shortcuts) - **mandatory**,
9. [Nexus Dock](https://github.com/Asteski/WinMac/wiki/Configuration#nexus) - **not** **recommended**,
10. [Windhawk](https://github.com/ramensoftware/windhawk) - **mandatory**, **not supported on ARM devices**
11. Other settings - recommended.

Windhawk includes these mods:
- Better file sizes in Explorer details (explorer-details-better-file-sizes)
- Dot Hide (dot-hide)
- Name explorer windows (explorer-name-windows)

Other Settings includes these changes:
- installs and sets black cursor as default,
- pins Home (user folder), Programs (start menu programs folder from user folder) and Recycle Bin to Quick Access,
- removes shortcut arrows,
- removes Recycle Bin from Desktop,
- adds End Task to context menu that behaves like Force Quit on macOS,
- [removes explorer context menu entries](https://github.com/Asteski/WinMac/tree/main/config/contextmenu):
    - Give access to
    - Restore Previous Versions
    - Scan with Microsoft Defender
    - Troubleshoot Compatibility
    - Add to Favourites

More details about other components can be found in [Configuration](https://github.com/Asteski/WinMac/wiki/Configuration) wiki page. 

## Configuration details

Powershell Profile includes a ton of functions, aliases and terminal configurations, that improves terminal use, and implements many commands known from macOS and linux. Besides, it also includes two different Powershell prompts to choose from:

- WinMac prompt:

`12:00:00 user_name @ folder_name >`

- macOS prompt - default prompt known from macOS:

`user_name@computer_name folder_name %`

More details on what Powershell profile includes, check [Command cheat sheet](https://github.com/Asteski/WinMac/wiki/Commands-cheat-sheet#winmac-commands) and [Terminal configuration](https://github.com/Asteski/WinMac/wiki/Configuration#terminal).

Start Menu includes two options to choose from:

- WinMac Menu is a customized WinX menu, that includes many useful options, that resembles Apple menu,
- Classic Start Menu is a modernised version of start menu known from Windows 7.

Shell corners style option can enforce specific corners style on windows, context menus and other flyouts menu if possible.

By choosing theme style, you tell WinMac deployment script to which mode you want installer to adapt its components theming to.

Nexus Dock has a bug, that doesn't load correct dock separator on the first run, showing a default separator instead. To activate the correct one, simply go to Nexus Preferences -> Themes -> select desired or keep current theme and click apply.

Nexus Dock has a bug, that doesn't load correct dock separator on the first run. To activate the correct one, simply go to Nexus Preferences -> Themes -> select desired or keep current theme and click apply.

## Uninstallation details

It is recommended to uninstall all components as an Administrator.

Vim and Winstep Nexus will show prompt you need to click through to uninstall, as they do not support silent uninstallation process.

For install/uninstall overview, you can read through logs that are generated in *log* sub-folder in WinMac folder.