[[Home]] -> [[2. Network Settings and Remote Access]] -> [[Remote Access]]

***

# Overview

Remote Desktop Protocol (RDP) is the most common way Windows system administrators manage Windows machines. RDP allows for a remote session to the target machine's GUI interface, allowing the administrator to interact with the Windows desktop as if they were directly connected.

# Enabling RDP

RDP can be enabled in a few ways. The most common way you will see RDP enabled in a corporate environment is through Group Policy, which is out-of-scope for this class. Instead, we will focus on enabling RDP from the GUI of a machine and with [[PowerShell]].

## Enabling RDP from the GUI

RDP is enabled from the [[System|System#enabling-remote-desktop-protocol-rdp]] window.

## Enabling RDP with PowerShell

RDP can be enabled via two commands in PowerShell: `Set-ItemProperty` to enabled RDP with a registry key value, and `Enable-NetFirewallRule` to configure RDP port allowances in the Windows firewall. Both commands, along with the parameters needed to enable RDP, [[can be viewed here.|Remote-Access-Cmdlet-Reference]]
