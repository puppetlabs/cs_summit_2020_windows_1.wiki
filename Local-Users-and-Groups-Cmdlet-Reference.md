[[Home]] -> [[PowerShell Reference]]

***

* `Get-LocalUser` - Gets a local user via name or SID.
* `Get-LocalGroup` - Gets a local group via name or SID
* `New-LocalUser` - Creates a local user account. Requires either the -Password or the -NoPassword parameter
  * Best practice is to use the cmdlet Read-Host -AsSecureString, store the output to a variable, and use that variable for the -Password parameter
* `New-LocalGroup` - Creates a local group. The parameter -Name is required
* `(Add / Remove)-LocalGroupMember` - Add / Remove a local user to a group via group name and user account name or SID
* `Get-LocalGroupMember` - Returns all members of a specified local group

**NOTE:** Many group names in Windows have spaces in them (Remote Desktop Users). When referencing these groups by name in PowerShell, you must surround the name in quotes (‘Remote Desktop Users’ or “Remote Desktop Users”). 