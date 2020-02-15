[[Home]] -> [[2. Network Settings and Remote Access]] -> [[Remote Access]]

***

# Overview

Remote [[PowerShell]] is a method of executing PowerShell against remote machines. Although, remote PowerShell typically uses WinRM as the underlying transportation protocol, it is possible with PowerShell 6.0 to use SSH as the transport protocol. 

Remote PowerShell uses PowerShell sessions (PSSession) to execute commands remotely. A PSSession is a persistent connection object that is independent from the PowerShell process that created it. What this means is that a PSSession can be disconnected from and reconnected to at a later time, given that the session hasn't be closed and cleaned up. More information about PSSessions [can be found here.](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pssessions?view=powershell-7)

## Enabling and using PSSessions

Remote PowerShell can be enabled using the `Enable-PSRemoting` cmdlet, and a new PSSession can be created using the `New-PSRemoteSession` cmdlet. Both of these cmdlets are also documented in the [[Remote-Access-Cmdlet-Reference]].
