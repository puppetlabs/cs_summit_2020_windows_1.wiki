[[Home]] -> [[1. The Basics]]

***

# Navigating Windows

When using Windows, most of your time will be spent in the GUI. Therefore, learning how to find the things you need in the GUI is essential to using Windows.

## Navigation

### Windows Search

Using the built-in search functionality of Windows is the easiest way to find what you need. Near everything in the Windows operating system is indexed into Windows Search, making it able to search for files, folders, programs, features, and more.

Windows Search be accessed by clicking on the magnifying glass icon in the task bar or by hitting the Windows key.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/win_search_icon.png|alt="Windows Search Icon"|height=75px]]

You can search for applications, files and folders, system management tools, and even things on the internet (if that functionality is enabled). Windows Search will, in real time, provide you with a list of items from most to least relevant. Windows Search remembers your choices and presents them as a higher priority in future searches.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/win_search_view.png|alt="Windows Search View"|height=300px]]

### Run Dialog

Running programs with the Run Dialog is the fastest way to access what you need. You can think of the Run Dialog as a graphical way to directly execute programs. The Run Dialog is often used for running admin tools because it can directly call `.exe`s and `.msc`s ([[MMC]] snap-ins).

The Run Dialog can be accessed by right-clicking on the Windows button in the task bar and selecting Run or by using the hot key `ctrl + r`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/run_dialog.png|alt="Control Panel"|height=175px]]

## Admin Tools

### Control Panel

Control Panel houses most of the basic configuration tools for Windows. It is very similar to System Preferences on MacOS. The most commonly used tools in Control Panel are Administrative Tools, Internet Options, Device Manager, and Programs and Features.

Control Panel can be accessed by either searching for Control Panel in [[Windows Search]] or right-clicking the Windows button in the task bar and selecting Control Panel.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/control_panel.png|alt="Control Panel"|height=300px]]

### MMC

Microsoft Management Console (MMC) is a pluggable GUI console that is intended to be used by system administrators. Plugins for MMC, called snap-ins, form nearly all of MMC’s functionality. MMC is where you will find the Event Viewer, the Windows equivalent of syslog, Group Policy Object Editor, Performance Monitor, and more.

MMC can be accessed via [[Windows Search]] or typing `mmc.exe` in the [[Run Dialog]]. 

Snap-ins can be added to MMC either through the GUI by clicking `File -> Add / Remove Snap-In` or with the hotkey `ctrl + m`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/mmc.png|alt="Control Panel"|height=300px]]
