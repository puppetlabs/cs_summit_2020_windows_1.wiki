[[Home]] -> [[4. Windows Features and Updates]]

***

# Overview

Windows Features are optional features shipped with Windows but not necessarily enabled by default. For the most part, the features enabled advanced aspects of the operating system such as virtualization and directory services.

# Enabling and Disabling Windows Features

Windows Features are managed through the [[Control Panel|Basic-Windows-Navigation#Control-Panel]] by selecting `Programs`, then `Programs and Features`, and finally `Turn Windows Features On or Off`. This will open up a splash page, the `Add Roles and Features Wizard`. In the following pages of the `Add Roles and Features Wizard`, you can install roles and features by checking the unchecked box, or uninstall features by unchecking a checked box.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/programs_features.png|alt="regedit"|height=300px]]

***

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/add_roles_features.png|alt="regedit"|height=300px]]

## Roles vs Features

Roles are specialized feature sets meant to bootstrap a Windows server into a dedicated type of server. Roles are where you can enable the native Hyper-V hypervisor, Active Directory components, IIS, WSUS, and more.

* **Hyper-V** - Hyper-V allows your Windows machine to act as a [type 1 hypervisor](https://phoenixnap.com/kb/what-is-hypervisor-type-1-2) and create / host virtual machines.
* **Active Directory** - Active Directory is Microsoft's implementation of the Lightweight Directory Access Protocol (LDAP). Active Directory, and its ecosystem of complementary features and tools, provide much more than just the standard LDAP experience, however. You will learn more about Active Directory in following lectures.
* **IIS** - Internet Information Services, a webserver like Apache but Windows-ified. Typically used for `.Net` web applications.
* **WSUS** - Windows Server Update Services, used for update management in a Windows environment. You will learn more about WSUS in following lectures.

Features are less comprehensive than roles and are not meant to fundamentally change the functionality of the machine. Features are where you can enable BitLocker encryption, Windows containers, SNMP, Windows Subsystem for Linux (on Windows 10), and more.

* **BitLocker** - Provides full disk encryption for Windows machines.
* **Windows Containers** - Used in conjunction with Docker and Hyper-V to allow containerization of Windows-specific applications.
* **SNMP** - Simple Network Mapping Protocol, a great way to monitor devices over a network.
* **Windows Subsystem for Linux** - Also known as WSL, Windows Subsystem for Linux allows you to run a full linux distro inside of Windows 10. There are multiple distros available to choose from, including Ubuntu and Kali linux. WSL allows you to use your favorite Linux shells and utilities directly from your Windows machine in a nearly seamless manner.
