[[Home]] -> [[3.-Local-Users-and-Groups]]

***

# Overview

In Windows, users are typically assigned to various groups that help organize users and ensure proper permissions are set for users. Permissions for groups are assigned with [[Local Security Policy]]. There are several built-in local groups which already have certain permissions assigned to them.

## Users

The *Users* group is the deault group that all new local users belong to. User accounts can run most applications and can even perform limited administrator actions, but are subject to [User Account Control (UAC)](https://docs.microsoft.com/en-us/windows/security/identity-protection/user-account-control/how-user-account-control-works) by default.

## Administrators

The *Administrators* group gives members of this group full administrative control over the local operating system.

## Remote Desktop Users

The *Remote Desktop Users* groups allows members to use [[Remote Desktop Protocol]] to access the local system remotely, as long as remote access is allowed in the machine's configurations.

## Remote Management Users

The *Remote Management Users* group allows members to use [[WinRM]] and similar protocols to access [Windows Management Instrumentation (WMI)](https://docs.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page) resources remotely.
