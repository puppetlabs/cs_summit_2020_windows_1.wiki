[[Home]] -> [[3. Local Users and Groups]] -> [[Lab 2 Guide|lab2]]

***

# Overview: Lab 2 - Managing Local Users and Groups

[[Local Users and Groups Cmdlet Reference]]

## Exercise 1 - In PowerShell, create a new local user for yourself with a password
* Remember to use Read-Host -AsSecureString for the password and save the output to a variable
  * Read-Host is a cmdlet that reads input from the terminal. Read-Host is typically used to save user input in a variable.
* The -AsSecureString parameter takes no arguments. When Read-Host -AsSecureString is used, the user input in the terminal will appear as asterisks (*) and they input will be converted to the dotNET type System.Security.SecureString.
* New-LocalUser is the PowerShell cmdlet that creates new users. It requires either the -Password or -NoPassword parameter.
* If New-LocalUser is used with the -Password parameter, a password string must be given as an argument

## Exercise 2 - Create a new local group named Awesome People Only
* New-LocalGroup is the cmdlet used to create a new group

## Exercise 3 - Add your new user to the groups Awesome People Only, Remote Desktop Users, and Administrators
* Add-LocalGroupMember is the cmdlet used for adding users to groups.
  * OPTIONAL: Adding one user to multiple groups is a good reason to use a ForEach loop
    * ForEach ($Group in “Awesome People Only”, “Remote Desktop Users”, “Administrators”) {...

## Exercise 4 - List the users in the groups Awesome People Only, Remote Desktop Users, and Administrators. Verify your user is a member of those groups.
* Get-LocalGroupMember is the cmdlet used for listing members of a specified group.
  * OPTIONAL: The ForEach loop needed for this would be the same as adding the user to the groups. Instead of adding a user to the group, you would just use Get-LocalGroupMember.
