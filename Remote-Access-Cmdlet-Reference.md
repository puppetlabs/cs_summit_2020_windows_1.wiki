[[Home]] -> [[PowerShell Reference]]

***

* `Set-ItemProperty` - Used for enabling RDP via PowerShell.
  * Registry path for enabling RDP - `HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\`
  * Registry key name - `fDenyTSConnections`
  * Key value - `0`
* `Enable-NetFirewallRule` - Used for enabling firewall exceptions for RDP
  * Example for RDP: `Enable-NetFirewallRule -DisplayGroup “Remote Desktop”`
* `Configure-SMremoting.exe -enable` - Special cmdlet for enabling WinRM
* `Enable-PSRemoting` - Enables receiving remote PowerShell
* `New-PSSession` - Creates a new, persistent PowerShell session
