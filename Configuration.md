# PowerToys
Microsoft PowerToys is a set of utilities designed to enhance productivity and customization on Windows systems. It provides users with additional functionalities to streamline their workflow and personalize their Windows experience. By default, WinMac activates these PowerToys utilities:

- [PowerToys Run](https://learn.microsoft.com/en-us/windows/powertoys/run) - Spotlight-like utility, activated with Ctrl+Space
- [Always On Top](https://learn.microsoft.com/en-us/windows/powertoys/always-on-top) - activated with Win+A
- [FancyZones](https://learn.microsoft.com/en-us/windows/powertoys/fancyzones) - activated by holding Shift while dragging a window
- [Find My Mouse](https://learn.microsoft.com/en-us/windows/powertoys/mouse-utilities) - find cursor by shaking your mouse
- [Peek](https://learn.microsoft.com/en-us/windows/powertoys/peek) - QuickLook-like extension, activated with Spacebar
- [Image Resizer](https://learn.microsoft.com/en-us/windows/powertoys/image-resizer) - right click from File Explorer and instantly resize one or many images
- [Color Picker](https://learn.microsoft.com/en-us/windows/powertoys/color-picker) - activated with Win+C
- [Advanced Paste](https://learn.microsoft.com/en-us/windows/powertoys/advanced-paste) - activated with Ctrl+Shift+V
- [Workspaces](https://learn.microsoft.com/en-us/windows/powertoys/workspaces) -  desktop manager utility for launching a set of applications to custom positions and configurations, activated with Win+Ctrl+`
- [Everything](https://github.com/lin-ycv/EverythingPowerToys) - quick search plugin for PowerToys Run, activated with ?

PowerToys include many other utilities, which are all detailed in [MS Documentation](https://learn.microsoft.com/en-us/windows/powertoys/).

# StartAllBack
StartAllBack is a versatile software that provides users with numerous configuration options to customize their experience. Configuration is accessible in taskbar context menu and start menu under Properties. Here's a breakdown of each configuration option:

- Taskbar - brings back Windows legacy taskbar, with options to change position, choose taskbar style and Start Orb icon, tweak tasks icons alignment and transparency,
- Tray Icons - choose between 11, 10 (default) and 7 flyout style, turn system icons on or off and hide/show system tray icons,
- Explorer - choose between 11, 10 and 7 (default) Explorer styles, turn mica effect on top and bring back classic context menu (default).

You can switch between four File Explorer Styles:
- _WinMac Modern_: enable Win 11 Command Bar and enable _Windows 11 File Explorer Styler_ and _Classic Explorer navigation bar_ in Windhawk
- _Windows 11_: enable Win 11 Command Bar and disable _Windows 11 File Explorer Styler_ and _Classic Explorer navigation bar_ in Windhawk
- _Windows 10_: enable Win 10 Ribbon UI and disable _Windows 11 File Explorer Styler_ and _Classic Explorer navigation bar_ in Windhawk
- _Classic (Windows 7)_: enable Win 7 Command Bar and disable _Windows 11 File Explorer Styler_ and _Classic Explorer navigation bar_ in Windhawk

Keep in mind that [StartAllBack](https://www.startallback.com) is not a free software and requires license to run permanently. **Free version will stop working after 100 days.**

# WinMac Menu
Start Menu have been replaced with context-menu-like application called WinMac Menu - it was created exclusively for WinMac with mind to fully resemble the Apple menu in terms of possible menu options to choose from (with addition of File Explorer option). Additionally, it provides a lot of customization capabilties, so you can configure your menu however you want. More info on [WinMac Menu](https://github.com/Asteski/WinMac-Menu) GitHub page.

WinMac menu component includes two additional applications:

- [NewModernWinver](https://github.com/torchgm/NewModernWinver) - modernised version of Winver window, named _About Windows_ within menu
- [Open-Shell](https://github.com/Open-Shell/Open-Shell-Menu) - used to assign WinX menu to left mouse click on start orb and Windows key

Menu can be triggered with windows key, ctrl+esc, left, middle and right mouse buttons.
Each of the options in WinMac Menu can be run with windows key combination, by pushing the other letter key after windows key is released. You can also navigate through the menu with arrow keys.

# Nexus
Nexus Dock is a customizable dock for Windows that allows users to add shortcuts and widgets for quick access. You can access it by going to Nexus _Preferences_ in tray or Dock context menu. Here are some of the customization options available:

- Content - minimize windows to the dock, combine dock icons, show/hide running applications or system tray icons
- Modules - integrate widgets like clock, weather forecast, CPU meter, etc.
- Position - place the dock on any edge of the screen and adjust its alignment
- Behaviour - set the dock to auto-hide, stay on top, prevent dock overlapping or behave like a normal window
- Appearance - adjust dock transparency, dock color and blur effect, icons size, icon shadows, label settings, choose indicators for specific theme and dock position,
- Effects - add special effects like magnification or bounce on mouse-over
- Themes - choose from a variety of themes to change the look of your dock,
- Sounds - assign sounds to different actions like launching item, hiding dock or recycling bin
- Tasks - adjust appearance of running tasks or permanently hide taskbar
- Shortcuts - add shortcuts to your favorite applications, files, directories and show their content as list
- About - change Nexus preference window and dock context menus theme

There are two styling choices you can make:
- Default Dock resembles native macOS style, [reserving whole screen width at the bottom](https://github.com/Asteski/WinMac/blob/main/img/winmac_dark_04.png).
- Dynamic Dock [allows windows to fill whole screen space](https://github.com/Asteski/WinMac/blob/main/img/winmac_light_02.png), keeping dock on top and hide it when window will be maximized.

When Thumbnails for running app is enabled, it can cause some graphical issues (explorer top bar randomly flashes) for apps with mica effect enabled. To fix that, either disable Thumbnails in Nexus preferences in Advanced tab -> Performance Settings -> Advanced -> Disable window thumbnails, or disable mica effect (Taskbar Properties -> Explorer -> disable Mica effect on top.

Recent Items content can be cleared using:
- context menu of Recent Items icon in Dock,
- StartAllBack Properties: Taskbar Properties -> Advanced -> Clear list for either items or programs.

Icons are stored in *%Public%\Documents\Winstep\Icons*

For more details on Nexus, please visit [Winstep Documentation](https://www.winstep.net/nexus.asp).

# Hot Corners
WinXCorners allows to configure each of the screen corner to trigger specific actions. Advanced settings allow to configure triger delays, showing countdown and disabling hot corners on full screen app.

HotCorners component installs two additonal apps: Simple Sticky Notes and WinLaunch.

Default setup includes two triggers at the bottom corners, with actions:

- Launchpad (WinLaunch) at bottom left (Custom Command 2)
- create new note (Simple Sticky Notes alt+n hotkey) at bottom right (Custom Command 3)

WinXCorners already includes many default actions from which you can choose from, like:

- Show All Windows
- Show Desktop
- Start Screen Saver
- Turn Off Monitors
- Start Menu
- Action Center
- Hide Other Windows

Other custom commands:

- Custom Command 1 - run file explorer
- Custom Command 4 - hide unfocused windows as an alternative to _Hide Other Windows_ action if not working

Custom commands supports running executable files, by simply providing executable file path to Custom Command in Advanced settings.

[Here's a guide on how to configure custom commands to trigger keyboard shortcuts.](https://github.com/vhanla/winxcorners?tab=readme-ov-file#-custom-hotkeys--%EF%B8%8F)

You can easily change Simple Sticky Notes trigger behavior, by changing keyboard shortcut for Custom Command 3. [List of available SSN hotkeys.](https://github.com/Asteski/WinMac/wiki/Keyboard-Shortcuts#notes)

# Stahky
Configuration file is part of Stahky installation directory, which you can access using _stack go_ command. It also includes _config_ subfolder, with config templates and predefined shortcuts.

[Usage description](https://github.com/joedf/stahky?tab=readme-ov-file#usage)

Once custom stack shortcut is created, you can assign different icon in shortcut file properties.

Set _iconSize=-1_ in _stahky.ini_ for no icons in context menu.

Use [Super God Mode](https://github.com/ThioJoe/Windows-Super-God-Mode) to generate shortcuts to all special shell folders, named folders, task links, system settings, deep links, and URL protocols in Windows, which you can use as a context menu entries.

WinX Editor can be used to create control panel shortcuts or other customized shortcuts.

# Windhawk
Windhawk includes these mods:
- Better file sizes in Explorer details
- Classic Explorer navigation bar
- CTRL+SHIFT+C quotes remover
- Custom Shutdown dialog
- Customize Windows notifications placement
- Disable Feedback Hub Hotkey
- Dot Hide
- Modernize Folder Picker Dialog
- Name Explorer windows
- No Focus Rectangle
- Open With - Remove Microsoft Store Menu Item
- Remove Command Bar
- Remove File Explorer Suffixes
- Resource Redirect
- Themed Regedit ListView
- Turn off change file extension warning
- Windows 11 File Explorer Styler
- Windows 11 Notification Center Styler
- Windows 11 Start Menu Styler

Audio Flyuot app icon and name can be enabled, by going to Windows 11 Notification Center Styler mod Settings, Advanced tab and:
- icon - replace `"controlStyles[4].styles[0]": "Visibility=Collapsed"` with `"controlStyles[4].styles[0]": "Margin=109,-20,0,-90"`
- name - replace `"controlStyles[5].styles[0]": "Visibility=Collapsed"` with `"controlStyles[5].styles[0]": "Margin=7,-20,0,-90"`

Control center can be customized in many ways, like.:
- expand it to show more buttons by adding or substracting the property *controlStyles[7].styles[0]* value, for example:
    - 1 row  - Height=90
    - 2 rows - Height=190 (WinMac default)
    - 3 rows - Height=290 (Windows 11 default)
    - 4 rows - Height=390
- restore footer grid with battery and settings buttons: *"controlStyles[10].styles[0]": "Visibility=0"*

For more suggestions for custom Windhawk styles, please check [Windows XAML Styles](https://github.com/Asteski/Windows-XAML-Styles) GitHub repository.

# Theme Switcher

You can use Rectify11 themes (or any other custom theme) with Theme Switcher, by modifying *[ThemeSwitcher.ps1](https://github.com/Asteski/WinMac/blob/main/config/reg/ThemeSwitcher.ps1#L70)* file. Command for custom theme is prepared for default Rectified themes, but you can replace it with any pair of themes you want:
- make sure they have *dark* and *light* strings in their file names,
- include *$($mode)* variable in Start-Process command .theme file path, where it's defined as the file name of your custom theme,
- remember to comment line 63 and uncomment line 64 to avoid applying *WinMac Default themes*,
- make sure that theme related files (*.theme, *.msstyles) are stored within *%SystemRoot%\Resources\Themes* directory.

In order to force dark titlebars with darkrectified or other themes, enable 'Show accent colour on title bars and window borders' in Settings > Personalization > Colours, or use application like MicaForEveryone.

Theme Switcher includes these steps in order:

- Shutting down Explorer and Nexus Dock processes
- Windows Theme change
- Nexus Dock theme change
- Store icon change in Dock
- Recycle Bin icons changes in both Dock and File Explorer
- Start orb change in Taskbar
- [Cursors](https://github.com/imshvc/windows-cursors-modern) change
- Starting Explorer and Nexus Dock processes