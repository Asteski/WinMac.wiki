`WIP`

Most WinMac components can be installed on Windows 10 22H2+ as well. Only components that are not supported are:

1. StartAllBack
2. WinMac Menu

You can use [TaskbarX](https://taskbarx.org/) and [OldNewExplorer](https://www.majorgeeks.com/files/details/oldnewexplorer.html) to immitate StartAllBack functionality:

1. OldNewExplorer:

- *Use command bar instead of Ribbon* for Windows 7 File Explorer style
- *Use classical drive grouping in This PC*

2. TaskbarX moves tasks icons to center by default, so you just need to:
- make taskbar smaller
- move it to top
- set *Combine taskbar buttons* to *Never* in Windows Taskbar settings
- install _Middle click to close on the taskbar_ mod in Windhawk

For WinMac Menu you need to replace content of *C:\Users\\%USERNAME%\AppData\Local\Microsoft\Windows\WinX* folder, by removing its content first, and copying files from [WinX folder from repository](https://github.com/Asteski/WinMac/tree/main/config/winx) to WinX folder in AppData. I recommend to backup default WinX content, or you can restore it using [WinX-default.zip](https://github.com/Asteski/WinMac/blob/main/config/WinX-default.zip).

Additionally, you need to replace About Windows option in WinMac menu, using [WinX Menu Editor](https://winaero.com/winx-menu-editor-v3-0/), by removing About Windows, and replacing it with System option, using *Add a program* -> *Add a Control Panel item* -> filter by *System* -> *Select*. This method only replaces WinX menu content, triggering that menu with Win key or left mouse click and etc. is not supported.