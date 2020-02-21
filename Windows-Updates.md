[[Home]] -> [[4. Windows Features and Updates]]

***

# Overview

Windows Updates is the catch-all term for Windows operating system updates and security patches. Windows Updates almost invariably require a reboot after applying, and [have a bit of a reputation for being really bad sometimes](https://www.windowscentral.com/microsoft-latest-windows-10-update-blunder-particularly-bad). That being said, Windows Updates are a fact of life when using Windows.

# Windows Update Settings

Windows Updates are, to a degree, configurable using the `Windows Update Settings` page of the `Settings` panel. This can be found using [[Windows Search|Basic-Windows-Navigation#Windows-Search]] and typing `Windows Update Settings`.

In the `Windows Update Settings` panel, you can see your update history, configure Active Hours (hours when the machine tries not to reboot after updates), configure restart options for updates, and a few advanced settings.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/win_update_settings.png|alt="regedit"|height=300px]]

# Windows Updates in the Enterprise

Most of the time, enterprises do not let their Windows machines update at-will. One common method for controlling how machines update is using Windows Server Update Services(WSUS) and Group Policy to manage update and patch cycles. It's also possible to use Puppet to manage Windows patching. Controlling Windows updates is complex enough to warrant its own, dedicated talks and, fortunately, we will be having lectures on WSUS and Puppet patch management in a bit.
