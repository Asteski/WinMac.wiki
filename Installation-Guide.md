**WinMac** simplifies the management process by enabling the use of a single bash script, for both installation and uninstallation. _EasyLauncher_ supports both a user-friendly graphical user interface (GUI) and a command-line interface for terminal use, making it accessible for users of all technical backgrounds.

**It is recommended to install/uninstall components as an Administrator. *Dock* (Winstep Nexus) installation will be skipped in admin session, as it is mandatory to install it in *non-elevated (user) session*.**

**Please disable Windows Defender/3rd party Anti-virus to prevent issues with installing and uninstalling icons pack. Icon Pack installer replaces system files, so Windows Defender will detect it as a security risk. Check [Icon Pack Maker home page](https://uxthemepatcher.com/icon-pack-maker/) for more information.**

In order to ensure sucessfull deployment process, it is mandatory to run batch script in Powershell 7 (**not Windows Powershell**). Do not run scripts directly from _pwsh_ directory! You can install it either [manually](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4) or by using winget command *"winget install microsoft.powershell"*. Everything else (including [Nuget](https://learn.microsoft.com/en-us/powershell/gallery/powershellget/supported-repositories?view=powershellget-3.x) and [Winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/)) will be installed automatically, if not already installed. 

Download WinMac by cloning main branch locally (**recommended**), or using latest version from [release section](https://github.com/Asteski/WinMac/releases).

I do not recommend installing WinMac on any insiders build of Windows 11. You can try but I can't promise its stability nor support in case of issues.

You can run *EasyLauncher.bat* manually in Explorer, but it's recommended to use Powershell terminal, directly from WinMac directory. Here are the ways you can run different deployment mods:

- *EasyLauncher.bat* runs installation GUI by default
- *EasyLayncher.bat -nogui* or *-n* runs installer fully in terminal

Please remember to run *EasyLauncher.bat* as an Administrator, by clicking Run as Administrator in Explorer context menu, or from elevated (administrator) terminal session. Here's the list of components that WinMac currently includes:

1. [PowerToys](https://github.com/Asteski/WinMac/wiki/Configuration#powertoys)
2. [Everything](https://www.voidtools.com)
3. Powershell Profile
4. [StartAllBack](https://startallback.com)
5. [WinMac Menu](https://github.com/Asteski/WinMac/wiki/Configuration#winmac-menu) (including [NewModernWinver](https://github.com/torchgm/NewModernWinver) and [Open-Shell](https://github.com/Open-Shell/Open-Shell-Menu))
6. [TopNotify](https://github.com/SamsidParty/TopNotify)
7. [Stahky](https://github.com/joedf/stahky)
8. [Keyboard Shortcuts](https://github.com/Asteski/WinMac/wiki/Keyboard-Shortcuts)
9. [Nexus](https://github.com/Asteski/WinMac/wiki/Configuration#nexus)
10. [Windhawk](https://github.com/ramensoftware/windhawk) (**not supported on ARM devices**)
11. [HotCorners](https://github.com/Asteski/WinMac/wiki/Configuration#hot-corners) (including [WinXCorners](https://github.com/vhanla/winxcorners), [Simple Sticky Notes](https://www.simplestickynotes.com/) and [WinLaunch](https://github.com/jensroth-git/WinLaunch))
12. Other settings

Other Settings includes these changes:
- installs icon pack
- installs and sets black cursor as default
- pins User, Programs folders and Recycle Bin to Explorer quick access
- removes shortcut arrows
- removes Recycle Bin from Desktop
- removes Home and Gallery from Explorer navigation pane
- removes Widgets
- adds End Task to Taskbar context menu
- adds Themes option to Desktop context menu
- adds Hidden items option to Desktop and File Explorer context menu
- [removes explorer context menu entries](https://github.com/Asteski/WinMac/tree/main/config/contextmenu):
    - Give access to
    - Restore Previous Versions
    - Scan with Microsoft Defender
    - Troubleshoot Compatibility
    - Add to Favourites
    - Edit with Photos

More details about other components can be found in [Configuration](https://github.com/Asteski/WinMac/wiki/Configuration) wiki page. 

## Configuration

Powershell Profile includes a ton of functions, aliases and terminal configurations, that improves terminal use, and implements many commands known from macOS and linux. Besides, it also includes two different Powershell prompts to choose from:

- WinMac prompt:

`00:00:00 user_name @ folder_name >`

- macOS prompt - default prompt known from macOS:

`user_name@computer_name folder_name %`

More details on what Powershell profile includes, check [Command cheat sheet](https://github.com/Asteski/WinMac/wiki/Commands-cheat-sheet#winmac-commands) and [Terminal configuration](https://github.com/Asteski/WinMac/wiki/Configuration#terminal).

Start Menu includes two options to choose from:

- WinMac Menu is a customized WinX menu, that includes many useful options, that resembles Apple menu,
- Classic Start Menu is a modernised version of start menu known from Windows 7.

Shell corners style option can enforce specific corners style on windows, context menus and other flyouts menu if possible.

By choosing theme style, you tell WinMac deployment script to which mode you want installer to adapt its components theming to.

Default Dock resembles native macOS style, [reserving whole screen width at the bottom](https://github.com/Asteski/WinMac/blob/main/img/winmac_dark_04.png).

Dynamic Dock [allows windows to fill whole desktop space](https://github.com/Asteski/WinMac/blob/main/img/winmac_light_02.png), keeping dock on top and hide it when window will be maximized.

## Issues

Nexus Dock has a bug, that doesn't load correct dock separator upon installation. To activate the correct one, simply go to Nexus Preferences -> Themes -> select desired or keep current theme, click apply and restart Nexus.

System DLL files that are replaced by Icons Pack, can often be replaced by Windows Update. If that happens, you don't need to uninstall and install _Others_ component again, you can just simply run [either icon pack manually](https://github.com/Asteski/WinMac/tree/main/bin/iconpack), and safely redeploy those DLLs. You'd need to run it twice - once for uninstallation, and again for installation.

## Uninstallation

Run Administrator Powershell session, directly from WinMac directory. Here are the ways you can run different mods:

- *EasyLayncher.bat -uninstall* or *-u* runs uninstallation GUI
- *EasyLayncher.bat -uninstallnogui*  or *-un* runs uninstaller fully in terminal

Vim, Winstep Nexus, Windhawk and Icon Pack will show prompt you need to click through to uninstall, as they do not support silent uninstallation process.