[[Home]] -> [[3. Local Users and Groups]]

***

# Guide: Lab 2 - Managing Local Users and Groups

In this lab, we will create a new local user, a new local group, and add that user to several groups all using [[PowerShell]]. Although this lab will be prescriptive, the [[PowerShell Reference]] could come in handy, specifically the [[Local Users and Groups Cmdlet Reference]].

The overview for this lab can be found here: [[Lab 2 Overview]]

## Prereqs

* Remote access to your test Windows machine
* A PowerShell window open (Run as Administrator)

## Exercise 1 - Creating a New Local User in Powershell

[[Cmdlet Reference|Local-Users-and-Groups-Cmdlet-Reference]]

[[PowerShell Syntax Reference|PowerShell-Syntax]]

* Create a varible called `$pass` to hold the output of `Read-Host -AsSecureString`
  * Don't use a real password.
  * The password must adhear to the Windows complexity standards. `P@ssword123!!` is an example of a dummy password that will work.
  * This user will be deleted at the end of this lab, so don't stress too much over having a secure password.
* Use the `New-LocalUser` cmdlet to create a user named `awesome_<your first name>` and save the user to a variable called `$myUser`.
  * Users require either the `-Password` or `-NoPassword` parameter. Use the `-Password` parameter with the 
* Saving the output of a cmdlet to a variable is just like creating any other variable. The syntax is `$myUser = <cmdlet>`
* Type `$myUser` into your terminal. You'll see some output in a table. This output shows the user objects properties.
* In PowerShell, you can [[manipulate properties of specific objects using the Select-Object cmdlet.|PowerShell-Syntax#Using-Select-Object-to-Work-with-Properties]]
  * There are two ways to specify which object you want to manipulate with `Select-Object`: using the `-InputObject` parameter or using the PowerShell pipeline.
  * To output a specific property of an object, use `Select-Object` with the parameter `-ExpandProperty <property name>`.
* Using the [[user's `Name` property|PowerShell-Syntax#Properties]], output your user's name.
* Using `Select-Object -InputObject $myUser` and the `-Property` parameter, output the `Name` property object of your user

### Exercise 1 Example

```powershell
PS C:\> $pass = Read-Host -AsSecureString
*************
PS C:\> New-LocalUser -Name "awesome_heston" -Password $pass

Name           Enabled Description
----           ------- -----------
awesome_heston True

PS C:\> $myUser.Name
awesome_heston
PS C:\> Select-Object -InputObject $myUser -Property Name

Name
----
awesome_heston

```

## Exercise 2 - Creating a New Local Group in PowerShell

* Use the `New-LocalGroup` cmdlet to create a new local group named "Awesome People Only" and save the new group to a variable called `$myGroup`
  * Remember, group names with spaces should be quoted
* We want to show the name of this group using `Select-Object`, but this time we'll use the [[PowerShell Pipeline|PowerShell-Syntax#The-PowerShell-Pipeline]] instead of the `-InputObject` parameter
  * Using the PowerShell pipeline is easy. Passing a variable down the pipeline to `Select-Object` looks like this: `$myGroup | Select-Object`
  * Whenever you want to "pipe" something to another cmdlet, use the pipe symbol: `|`
* Once again expand the name property of `$myGroup`, but pipe the output to `Write-Host -ForegroundColor "red"`
  * This will print "Awesome People Only" to your terminal in red letters

### Exercise 2 Example

```powershell
PS C:\> $myGroup = New-LocalGroup -Name "Awesome People Only"
PS C:\> $myGroup | Select-Object -ExpandProperty Name
Awesome People Only
PS C:\> $myGroup | Select-Object -ExpandProperty Name | Write-Host -ForegroundColor "red"
Awesome People Only
```

## Exercise 3 - Using Loops to Add Local Users to Local Groups

* Create an array variable to hold the group names called `$allGroups`
  * Arrays in PowerShell can be declared as comma-separated values
  * The groups for this variable are "Awesome People Only", "Remote Desktop Users", and "Administrators"
* Using a [[ForEach loop|PowerShell-Syntax#ForEach-Loop]] and the array of group names, add your user to each group
  * `ForEach` loops are useful when you want to iterate through an array as they shortcut a lot of the syntax involved with regular `For` loops.
  * Using a `ForEach` loop is as simple as `ForEach ($group in $allGroups) { ... }`. Each individual item in the $allGroups array is accessed with the `$group` variable.
* Inside the `ForEach` loop, use `Add-LocalGroupMember` to add your new user to each group

### Exercise 3 Example

```powershell
PS C:\> $allGroups = "Awesome People Only","Remote Desktop Users","Administrators"
PS C:\> ForEach ($group in $allGroups) {
>>   Add-LocalGroupMember -Group $group -Member "awesome_heston"
>> }
```

## Exercise 4 - Testing for a Local User in a Local Group

* Using a `ForEach` loop, iterate through the members of the `Administrators` group and test if your user is a member of `Administrators`
* Iterating through the output of the `Get-LocalGroupMember` cmdlet is as easy as `ForEach ($member in $(Get-LocalGroupMember -Group <group name>)) { ... }`
  * Remeber that you can treat the output of a cmdlet like a variable if you add a dollar sign and parentheses around the cmdlet: `$(<cmdlet>)`
  * Since everything is an object in PowerShell, and the property of the `Get-LocalGroupMember` object we want to iterate through is `Name`, we will [[pipe the Get-LocalGroupMember object to the Select-Object cmdlet| PowerShell-Syntax#The-PowerShell-Pipeline]] and expand the property `Name`
* To check if your user is a member of the group, we will use an [[if statement|PowerShell-Syntax#If-ElseIf-Else-Statements]] inside the `ForEach` loop
  * In the `if` statement, we will [[use a method|PowerShell-Syntax#Methods]] of the `String` type, `.Contains()` to check for your user's name
    * The `.Contains()` method outputs either `True` or `False`
    * The method `.Contains()` is called like this `"my string".Contains("string")` which would evaluate to `True`
* If the user is found in one of the name strings of the group members, we'll print `I found myself!`

### Exercise 4 Example

```powershell
PS C:\> ForEach ($name in $(Get-LocalGroupMember -Group "Administrators" | Select-Object -ExpandProperty Name)) {
>>   if ($name.Contains("awesome_heston")) {
>>     Write-Host "I found myself!"
>>   }
>> }
I found myself!
```
