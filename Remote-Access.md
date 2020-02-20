[[Home]] -> [[2. Network Settings and Remote Access]]

***

# Overview

Remote access to machines is crucial to systems administration, regardless of the platform. While Unix-based operating systems typically rely on SSH and SCP to accomplish these tasks, these protocols are not (at the time of this writing) supported for managing Windows machines.

This section covers the three most common ways to gain remote access to a Windows machine: Remote Desktop Protocol, WinRM, and Remote PowerShell.

# Remote Desktop Protocol

Remote Desktop Protocol (RDP) is the most common way Windows system administrators manage Windows machines. RDP allows for a remote session to the target machine's GUI interface, allowing the administrator to interact with the Windows desktop as if they were directly connected.

## Enabling RDP

RDP can be enabled in a few ways. The most common way you will see RDP enabled in a corporate environment is through Group Policy, which is out-of-scope for this class. Instead, we will focus on enabling RDP from the GUI of a machine and with [[PowerShell]].

### Enabling RDP from the GUI

RDP is enabled from the [[System Panel|Network-Settings#Enabling-Remote-Desktop-Protocol]].

### Enabling RDP with PowerShell

RDP can be enabled via two commands in PowerShell: `Set-ItemProperty` to enabled RDP with a registry key value, and `Enable-NetFirewallRule` to configure RDP port allowances in the Windows firewall. Both commands, along with the parameters needed to enable RDP, [[can be viewed here.|Remote-Access-Cmdlet-Reference]]

# WinRM

WinRM, or Windows Remote Management, is the Windows implementation of the WS-Management protocol, a Simple Object Access Protocol (SOAP)-based protocol to allow interoperability between hardware and operating systems over the network via API. WinRM is commonly used with the [Windows Management Instrumentation (WMI)](https://docs.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page) to query the operating system for management information.

WinRM is the default protocol that Puppet Enterprise and Bolt use to manage Windows machines.

WinRM is typically installed by default, and this can be verified by running the command `winrm` from [[PowerShell]]. If WinRM is not installed, you can use PowerShell to install it.

## Enabling WinRM with PowerShell

Although it is typically enabled by default, WinRM can be enabled using PowerShell via a special command: `Enable-SMremoting.exe -enable`. This command is also in the [[PowerShell reference for remote access.|Remote-Access-Cmdlet-Reference]]

# Remote PowerShell

Remote [[PowerShell]] is a method of executing PowerShell against remote machines. Although, remote PowerShell typically uses WinRM as the underlying transportation protocol, it is possible with PowerShell 6.0 to use SSH as the transport protocol. 

Remote PowerShell uses PowerShell sessions (PSSession) to execute commands remotely. A PSSession is a persistent connection object that is independent from the PowerShell process that created it. What this means is that a PSSession can be disconnected from and reconnected to at a later time, given that the session hasn't be closed and cleaned up. More information about PSSessions [can be found here.](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pssessions?view=powershell-7)

## Enabling and using PSSessions

Remote PowerShell can be enabled using the `Enable-PSRemoting` cmdlet, and a new PSSession can be created using the `New-PSRemoteSession` cmdlet. Both of these cmdlets are also documented in the [[Remote-Access-Cmdlet-Reference]].
