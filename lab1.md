[[Home]] -> [[1. The Basics]]

***

# GUIDE: Lab 1 - Navigating Windows

In this lab, we will navigate Windows using both [[Windows Search]] and [[the Run Dialog|Run-Dialog]]. We will also explore the common toolset for a Windows systems administrator: [[Control Panel]], [[Microsoft Management Console|MMC]], and [[PowerShell]].

The overview for this lab can be found here: [[Lab 1 Overview]]

## Prereqs
* Install Microsoft Remote Desktop.
  * OSX - Available on the AppStore
  * Linux - [Here's a good walkthrough](https://www.groovypost.com/howto/remote-desktop-linux-macos-windows-10/)
* Use Remote Desktop to connect and login to your provided Windows machine with the credentials given to you.

## Exercise 1 - Using Windows Search, find and open Control Panel
* [[Windows Search]] can be opened by either hitting the Windows key (command on Mac) or by clicking on the magnifying glass in the lower left side of the desktop.
* Briefly browse through some of the options in [[Control Panel]].
* Close Control Panel.

## Exercise 2 - Using the Run Dialog, open Microsoft Management Console
* The [[Run Dialog]] can be opened using the hotkey `win + r`. To open [[MMC]], type `mmc.exe` in the run dialog.
* Add the Event Viewer snap-in. This can be done using the hotkey `ctrl + m` or going to `File -> Add/Remove Snap-in`.
* Briefly browse through some of the Event Logs.
* Close MMC.

## Exercise 3 - Using Windows Search, find PowerShell and Run as Administrator

[[Cmdlet reference|Basic-Cmdlet-Reference]]

* Using [[Windows Search]], find [[PowerShell]] and right-click the icon. In the context menu, select `Run as Administrator`.
* Run the cmdlet `Get-Help Get-Help`. This will return the help page for the cmdlet `Get-Help` and is an example of how to use the help provided by PowerShell.
* List the contents of your current working directory using the cmdlet `Get-ChildItem`.
* Change your current working directory to the Windows root directory using the cmdlet `Set-Location C:\Windows`.
* Show your current working directory using the cmdlet `Get-Location`.
* When you are finished, keep the PowerShell window open.
