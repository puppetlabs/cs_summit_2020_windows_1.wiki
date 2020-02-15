[[Home]] -> [[2. Network Settings and Remote Access]] -> [[Remote Access]]

***

# Overview

WinRM, or Windows Remote Management, is the Windows implementation of the WS-Management protocol, a Simple Object Access Protocol (SOAP)-based protocol to allow interoperability between hardware and operating systems over the network via API. WinRM is commonly used with the [Windows Management Instrumentation (WMI)](https://docs.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page) to query the operating system for management information.

WinRM is the default protocol that Puppet Enterprise and Bolt use to manage Windows machines.

WinRM is typically installed by default, and this can be verified by running the command `winrm` from [[PowerShell]]. If WinRM is not installed, you can use PowerShell to install it.

## Enabling WinRM with PowerShell

Although it is typically enabled by default, WinRM can be enabled using PowerShell via a special command: `Enable-SMremoting.exe -enable`. This command is also in the [[PowerShell reference for remote access.|Remote-Access-Cmdlet-Reference]]
