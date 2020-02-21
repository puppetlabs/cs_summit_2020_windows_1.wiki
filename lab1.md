[[Home]] -> [[1. The Basics]]

***

# GUIDE: Lab 1 - Navigating Windows

In this lab, we will navigate Windows using both [[Windows Search|Basic-Windows-Navigation#Windows-Search]] and [[the Run Dialog|Basic-Windows-Navigation#Run-Dialog]]. We will also explore the common toolset for a Windows systems administrator: [[Control Panel|Basic-Windows-Navigation#control-panel]], [[Microsoft Management Console|Basic-Windows-Navigation#mmc]], and [[PowerShell]].

## Prereqs

* Install Microsoft Remote Desktop.
  * OSX - Available on the AppStore
  * Linux - [Here's a good walkthrough](https://www.groovypost.com/howto/remote-desktop-linux-macos-windows-10/)
* Use Remote Desktop to connect and login to your provided Windows machine with the credentials given to you.

## Exercise 1 - Using Windows Search, find and open Control Panel

* [[Windows Search|Basic-Windows-Navigation#Windows-Search]] can be opened by either hitting the Windows key (command on Mac) or by clicking on the magnifying glass in the lower left side of the desktop.
* Briefly browse through some of the options in [[Control Panel|Basic-Windows-Navigation#Control-Panel]].
* Close Control Panel.

## Exercise 2 - Using the Run Dialog, open Microsoft Management Console

* The [[Run Dialog|Basic-Windows-Navigation#Run-Dialog]] can be opened using the hotkey `win + r`. To open [[MMC|Basic-Windows-Navigation#MMC]], type `mmc.exe` in the run dialog.
* Add the Event Viewer snap-in. This can be done using the hotkey `ctrl + m` or going to `File -> Add/Remove Snap-in`.
* Briefly browse through some of the Event Logs.
* Close MMC.

## Exercise 3 - Using Windows Search, find PowerShell and Run as Administrator

[[Cmdlet reference|Basic-Cmdlet-Reference]]

[[PowerShell Syntax Reference|PowerShell-Syntax]]

* Using Windows Search, find [[PowerShell]] and right-click the icon. In the context menu, select `Run as Administrator`.
* Run the cmdlet `Get-Help Get-Help`. This will return the help page for the cmdlet `Get-Help` and is an example of how to use the help provided by PowerShell.
* List the contents of your current working directory using the cmdlet `Get-ChildItem`.
* Change your current working directory to the Windows root directory using the cmdlet `Set-Location C:\Windows`.
* Show your current working directory using the cmdlet `Get-Location`.
* When you are finished, keep the PowerShell window open.

### Exercise 3 Example

```powershell
PS C:\> Get-Help Get-Help

NAME
    Get-Help

SYNOPSIS
    Displays information about Windows PowerShell commands and concepts.


SYNTAX
...
PS C:\> Get-ChildItem


    Directory: C:\


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----        1/30/2020   8:16 PM                PerfLogs
d-r---         1/7/2020   8:01 AM                Program Files
d-----        7/16/2016   6:23 AM                Program Files (x86)
d-r---       12/13/2019  10:44 PM                Users
d-----         2/5/2020   5:54 PM                Windows

PS C:\> Set-Location C:\Windows
PS C:\Windows> Get-Location

Path
----
C:\Windows

```
