[[Home]] -> [[1. The Basics]] -> [[Lab 1 Guide|lab1]]

# Overview: Lab 1 - Navigating Windows

[[Full lab guide can be found here|lab1]]

## Exercise 1 - Using Windows Search, find and open Control Panel
* [[Windows Search]] can be opened by either hitting the Windows key (command on Mac) or by clicking on the magnifying glass in the lower left side of the desktop.
  * The strip at the bottom of the desktop that holds icons is called the Task Bar.
* Briefly browse through some of the options in [[Control Panel]].
  * By default, Control Panel shows icons for categories of tools. You can change this by clicking on the view by dropdown in the top left of the control panel window and selecting another option.
* Control Panel, just like almost every Windows GUI app, can be closed by clicking the red X button at the top right of the window

## Exercise 2 - Using the Run Dialog, open Microsoft Management Console (MMC)
* Remember that the [[Run Dialog]] opens programs directly. To open [[MMC]], use `mmc.exe`.
* Snap-ins can be added from the MMC GUI, or by using the shortcut `ctrl + m`.
 

## Exercise 3 - Using Windows Search, find PowerShell and Run as Admin
* In Windows, much like other operating systems, right-clicking something in the GUI opens a context menu. User accounts have access to a special option: `Run as Administrator`.
* Running programs as administrator allows programs to bypass most default security restrictions, similar to sudo on *nix systems
* When running the cmdlet `Get-Help`, it may prompt you to download help files. Select Yes at this prompt.
* If updating the help files takes longer than a few seconds, please open another [[PowerShell]] window and continue with the lab. Let the help files continue downloading in your first window.
* `Get-ChildItem` is the cmdlet that lists the contents of objects
* `Get-ChildItem` with no params is equivalent to `ls` with no directory specified
* `Set-Location` allows you to change your working directory
* `Set-Location` with no params will set your working directory to your home directory, just like `cd` with no directory specified
* Remember to use the cmdlet Get-Help if you forget a cmdlets [[syntax|PowerShell-Reference]]