[[Home]] -> [[3. Local Users and Groups]]

***

# Overview

**PowerShell** [[Local Users and Groups Cmdlet Reference]]

Local users and groups are the most basic part of authorization and authentication in Windows. Local users and groups, as the name suggests, are user accounts and groups that exist only on the local machine.

# Local User Accounts

Windows authentication and permissions are, by default, based on local user accounts. Typically, each user has their own account. However, there are several built-in accounts that are more general than a one-to-one user mapping.

## Administrator

The built-in `Administrator` account has full admnistrative control over the Windows machine. You can think of this account as root.

## Guest

The built-in `Guest` account is, by default, a non-privileged, non-password protected user account.

# Local Groups

In Windows, users are typically assigned to various groups that help organize users and ensure proper permissions are set for users. Permissions for groups are assigned with [[Local Security Policy]]. There are several built-in local groups which already have certain permissions assigned to them.

## Users

The *Users* group is the deault group that all new local users belong to. User accounts can run most applications and can even perform limited administrator actions, but are subject to [User Account Control (UAC)](https://docs.microsoft.com/en-us/windows/security/identity-protection/user-account-control/how-user-account-control-works) by default.

## Administrators

The *Administrators* group gives members of this group full administrative control over the local operating system.

## Remote Desktop Users

The *Remote Desktop Users* groups allows members to use [[Remote Desktop Protocol|Remote-Access#Remote-Desktop-Protocol]] to access the local system remotely, as long as remote access is allowed in the machine's configurations.

## Remote Management Users

The *Remote Management Users* group allows members to use [[WinRM|Remote-Access#WinRM]] and similar protocols to access [Windows Management Instrumentation (WMI)](https://docs.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page) resources remotely.

# Local Users and Groups Manager

Local Users and Groups Manager is a GUI tool for managing local user accounts and groups. It can be accessed using the [[Run Dialog|Basic-Windows-Navigation#Run-Dialog]] and typing `lusrmgr.msc`. In Local Users and Groups Manager, you can create, delete, and modify user accounts and groups, as well as view all properties of the user account or group.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/lusrmgr.png|alt="Local Users and Groups Manager"|height=300px]]
