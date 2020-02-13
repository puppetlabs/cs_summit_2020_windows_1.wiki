[[Home]] -> [[3. Local Users and Groups]]

***

# Guide: Lab 2 - Managing Local Users and Groups

In this lab, we will create a new local user, a new local group, and add that user to several groups all using [[PowerShell]]. Although this lab will be prescriptive, the [[PowerShell Reference]] could come in handy, specifically the [[Local Users and Groups Cmdlet Reference]].

The overview for this lab can be found here: [[Lab 2 Overview]]

## Prereqs

* Remote access to your test Windows machine
* A PowerShell window open (Run as Administrator)

## Exercise 1 - In PowerShell, create a new local user for yourself with a password

[[Cmdlet Reference|Local-Users-and-Groups-Cmdlet-Reference]]

* Create a varible to hold the output of `Read-Host -AsSecureString`
* Use the `New-LocalUser` cmdlet to create a user and save the user to a variable called `$myUser`. The user shoudl have the following attributes:
  * Name: `awesome_<your first name>`
  * Password: Use the variable you created previously
* Saving the output of a cmdlet to a variable is just like creating any other variable. The syntax is `$myUser = <cmdlet>`
* Type `$myUser` into your terminal. You'll see some output in a table. This output shows the user objects properties.
* In PowerShell, you can manipulate specific objects using the [[Select-Object]] cmdlet.
  * There are two ways to specify which object you want to manipulate with `Select-Object`: using the `-InputObject` parameter or using the PowerShell pipeline.
  * To output a specific property of an object, use `Select-Object` with the parameter `-ExpandProperty <property name>`.
* Using `Select-Object -InputObject $myUser` and the `-ExpandProperty` parameter, output the `Name` property of your user

### Exercise 3 Example

## Exercise 2 - Create a new local group named _Awesome People Only_

* Use the `New-LocalGroup` cmdlet to create a new local group and save the new group to a variable called `$myGroup`
  * Remember, group names with spaces should be quoted
* We want to show the name of this group using `Select-Object`, but this time we'll use the [[PowerShell Pipeline]] instead of the `-InputObject` parameter
  * Using the PowerShell pipeline is easy. Passing a variable down the pipeline to `Select-Object` looks like this: `$myGroup | Select-Object`
  * Whenever you want to "pipe" something to another cmdlet, use the pipe symbol: `|`

## Exercise 3 - Add your new user to the groups _Awesome People Only_,_Remote Desktop Users_, and _Administrators_

* Create an array variable to hold the group names called `$allGroups`
  * Arrays in PowerShell can be declared as comma-separated values
* Using a [[ForEach loop|PowerShell-Syntax#ForEach-Loop]] and the array of group names, add your user to each group
  * `ForEach` loops are useful when you want to iterate through an array as they shortcut a lot of the syntax involved with regular `For` loops.
  * Using a `ForEach` loop is as simple as `ForEach ($group in $allGroups) { ... }`. Each individual item in the $allGroups array is accessed with the `$group` variable.

## Exercise 4 - Testing for a User in a Group

* Using a `ForEach` loop, iterate through the members of the `Administrators` group and test if your user is a member of `Administrators`
  * Iterating through the output of the `Get-LocalGroupMember` cmdlet is as easy as `ForEach ($member in $(Get-LocalGroupMember -Group <group name>)) { ... }`
    * Remeber that you can treat the output of a cmdlet like a variable if you add a dollar sign and parentheses around the cmdlet: `$(<cmdlet>)`
  * To check if your user is a member of the group, we will use an [[if statement|PowerShell-Syntax#If-ElseIf-Else-Statements]] inside the `ForEach` loop
    * In the `if` statement, we will use a method of the `String` type, `.Contains()` to check for your user's name
      * The `.Contains()` method outputs either `True` or `False`
      * The method `.Contains()` is called like this `"my string".Contains("string")` which would evaluate to `True`
      * [[You can read more about Contains() here|Working-with-PowerShell-Objects]]
* Use the `Get-LocalGroupMember` cmdlet to list all members of a local group
* 

### Lab 2 Example

```powershell
PS C:\> $pass = Read-Host -AsSecureString
**************
PS C:\> New-LocalUser -Name "awesome_heston" -Password $pass
Name           Enabled Description
----           ------- -----------
awesome_heston True
PS C:\> New-LocalGroup -Name "Awesome People Only"
Name                Description
----                -----------
Awesome People Only
PS C:\> $awesomeGroups = "Awesome People Only","Remote Desktop Users","Administrators"
PS C:\> ForEach ($group in $awesomeGroups) {
>> Add-LocalGroupMember -Group $group -Member "awesome_heston"
>> }
```
