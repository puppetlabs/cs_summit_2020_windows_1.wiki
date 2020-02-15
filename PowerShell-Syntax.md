[[Home]] -> [[PowerShell Reference]]

***

# General PowerShell Syntax

## Cmdlet

A cmdlet is a small program designed to interface with [[PowerShell]], functionally similar to commands in Bash. All cmdlets follow the `<verb>-<noun>` syntax. The verbs used in PowerShell all come from a [list approved by Microsoft](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands?view=powershell-7).

Examples:

```powershell
PS C:\> Get-Help
PS C:\> Set-Location
PS C:\> New-LocalUser
```

## Variables

Variables allow you to store arbitrary data for use later. Variables in PowerShell start with a dollar sign (`$`) and are assigned a value with an equals (`=`) sign. Any object in PowerShell can be stored in a variable. The output of a cmdlet can be stored directly into a variable using the format `$(<cmdlet>)`, similar to Bash.

```powershell
PS C:\> $MyStringVariable = “test”
PS C:\> $MyArrayVariable = "test1","test2","test3"
PS C:\> $MyLocation = $(Get-Location)
```

## Arrays

Arrays in PowerShell are dynamically-sized, integer-indexed containers for objects. To create an array, assign comma-separated values to a variable. Arrays can hold object in PowerShell.

```powershell
PS C:\> $MyArray = “Thing1”,“Thing2”,“Cat”,“Hat”
PS C:\> $MyHelps = $(Get-Help Get-Location),$(Get-Help Set-Location),$(Get-Help Write-Host)
```

In PowerShell, like any other sane language, array indexes start at `0`. To access elements of an array, simply use the index inside of brackets (`[<index>]`). You can also use a negative-index syntax to access elements of an array. This is helpful because the last element of an array always has the index `-1`.

```powershell
PS C:\> Write-Host $MyArray[0]
Thing1
PS C:\> Write-Host $MyArray[2]
Cat
PS C:\> Write-Host $MyArray[-1]
Hat
```

## If-ElseIf-Else Statements

If-ElseIf-Else statements, abbreviated to If statements, allow for implementing conditional logic in your shell. If statements must always include a condition to evaluate, as well some logic for if the condition is met. Conditions must be surrounded in parentheses and curly braces are used for the conditional logic blocks.

```powershell
PS C:\> If (1 -eq 1) {
>>   Write-Host “True”
>> } Else {
>>   Write-Host “wtf?”
>> }
True
PS C:\> If (1 -ne 1) {
>>   Write-Host "wtf?"
>> } ElseIf (1 -eq 1) {
>>   Write-Host "True"
>> } Else {
>>   Write-Host "How did I get here?"
>> }
True
```

### Booleans, Logical Operators, and Equality Operators

Booleans in PowerShell are represented as either `$True` or `$False`.

PowerShell does not use the same logical or equality operator symbols as Bash. Instead, it uses the following:

### Logical

* `-and` - Logical AND. TRUE when both statements are TRUE.
* `-or` - Logical OR. TRUE when either statement is TRUE.
* `-xor` - Logical EXCLUSIVE OR. TRUE when only one statement is TRUE.
* `-not` - Logical NOT. Negates the statement that follows.

### Equality

* `-eq` - Equals.
* `-ne` - Not equals.
* `-gt` - Greater than.
* `-ge` - Greater than or equal.
* `-lt` - Less than.
* `-le` - Less than or equal.

## ForEach Loop

A ForEach loop allows you to easily iterate through items and apply logic to each item individually. ForEach loops are often used with arrays.

```powershell
PS C:\> $MyArray = "own","involve","solve","share"
PS C:\> ForEach ($Item in $MyArray) {
>>   Write-Host $Item
>> }
own
involve
solve
share
```

ForEach loops become much more powerful when you combine them with conditional statements like the If-ElseIf-Else statement.

```powershell
PS C:\> $MyArray = "solve","your","customers","haircut"
PS C:\> ForEach ($Item in $MyArray) {
>>   If ($Item -eq "haircut") {
>>     Write-Host "problem"
>>   } Else {
>>     Write-Host $Item  
>>   }
>> }
solve
your
customers
problem
```

## Working with Objects

### The PowerShell Pipeline

PowerShell, just like Bash, has a pipeline that can be used to pass objects directly to other cmdlets. When ever you want to pipe something to a cmdlet, separate your object and your cmdlet with the pipe symbol: `|`. Some examples:

```powershell
PS C:\> "Snape kills Obi-Wan Kenobi in Star Trek 2" | Write-Host
Snape kills Obi-Wan Kenobi in Star Trek 2
```

As you can see, the `Write-Host` cmdlet took the piped string directly as input. You can also pipe the output of cmdlets directly to other cmdlets.

```powershell
PS C:\> Read-Host | Write-Host
Rey's parents are Frodo and Sam
Rey's parents are Frodo and Sam
```

In this example, the input typed in for `Read-Host` is piped directly to `Write-Host`.

### Get-Member

The `Get-Member` cmdlet is an incredibly helpful cmdlet when working with objects. It shows all of the methods and properties of a given object.

`Get-Member` can be used two ways: a standard cmdlet, `Get-Member -InputObject <my object>` or by piping an object to it, `<my object> | Get-Member`.

There are some gotchas when using `Get-Member` to keep in mind. When you use the `-InputObject` parameter, you will see the methods and properties of the object itself, but when you use piping you will see the properties and methods of any objects stored inside the object. Some examples:

```powershell
PS C:\> $newArray = "never","gonna","give","you","up"
PS C:\> Get-Member -InputObject $newArray


   TypeName: System.Object[]

Name           MemberType            Definition
----           ----------            ----------
Count          AliasProperty         Count = Length
Add            Method                int IList.Add(System.Object value)
...

PS C:\> $newArray | Get-Member


   TypeName: System.String

Name             MemberType            Definition
----             ----------            ----------
Clone            Method                System.Object Clone(), System.Object ICloneable.Clone()
...
```

### Methods

Methods are like functions, but a method is attached to a class or object. For example, `String` objects have a method called `.Contains()`. You can use this method to see if one string contains another string. Some examples:

```powershell
PS C:\> "this string".Contains("string") # Evaluate if "string" is in "this string"
True
PS C:\> $array = "never","gonna","let","you","down"
PS C:\> $array.IndexOf("gonna") # Get the index of "is" in the array
1
PS C:\> $myInteger = 200
PS C:\> $myInteger.GetType() # Find the type of an object

IsPublic IsSerial Name       BaseType
-------- -------- ----       --------
True     True     Int32      System.ValueType

PS C:\> $myString = $myInteger.ToString() # Convert from an integer type to a string type
PS C:\> $myString.GetType()

IsPublic IsSerial Name       BaseType
-------- -------- ----       --------
True     True     String     System.ValueType
```

### Properties

Object properties are bits of data stored within an object. You can think of them like variables, just specific to the object you are looking at. Some examples of properties:

```powershell
PS C:\> $MyArray = "never","gonna","run","around","and","desert","you"
PS C:\> Get-Member -InputObject $MyArray


   TypeName: System.Object[]

Name           MemberType            Definition
----           ----------            ----------
Count          AliasProperty         Count = Length
Add            Method                int IList.Add(System.Object value)
...
Length         Property              int Length {get;}
...

PS C:\> $MyArray.Length
6
PS C:\> $MyArray.Count # Count, an AliasProperty, is the same as Length
6
PS C:\> $MyString = "this is my string, there are many like it but this one is mine"
PS C:\> $MyString.Length
62
PS C:\> $localAdmins = Get-LocalGroup -Name "Administrators"
PS C:\> $localAdmins.Name
Administrators
PS C:\> $localAdmins.Description
Administrators have complete and unrestricted access to the computer/domain
```

### Using Select-Object to Work with Properties

Sometimes you need to use another cmdlet to get the properties of a PowerShell object you're working with, such as using `Get-LocalGroupMember` to get the members of a local group object. Oftentimes, the easiest way to go about this is using the `Select-Object` cmdlet. `Select-Object` is a cmdlet specifically for working with properties of objects. Some examples of why you would need to use `Select-Object`:

```powershell
PS C:\> $newGroup = New-LocalGroup -Name "The Avengers"
PS C:\> Add-LocalGroupMember -Group $newGroup -Member "Administrator"
PS C:\> $newGroup | Get-Member # Group objects have no members property

   TypeName: Microsoft.PowerShell.Commands.LocalGroup

Name            MemberType Definition
----            ---------- ----------
Clone           Method     Microsoft.PowerShell.Commands.LocalGroup Clone()
Equals          Method     bool Equals(System.Object obj)
GetHashCode     Method     int GetHashCode()
GetType         Method     type GetType()
ToString        Method     string ToString()
Description     Property   string Description {get;set;}
Name            Property   string Name {get;set;}
ObjectClass     Property   string ObjectClass {get;set;}
PrincipalSource Property   System.Nullable[Microsoft.PowerShell.Commands.PrincipalSource] PrincipalSource {get;set;}
SID             Property   System.Security.Principal.SecurityIdentifier SID {get;set;}

PS C:\> Get-LocalGroupMember -Group $newGroup

ObjectClass Name                          PrincipalSource
----------- ----                          ---------------
User        <computer name>\Administrator Local

PS C:\> # The Get-LocalGroupMember object has a property, Name, that has group members
PS C:\> Get-LocalGroupMember -Group $newGroup | Select-Object -Property Name

Name
----
<computer name>\Administrator

PS C:\> # The -Property parameter shows the property object
PS C:\> $(Get-LocalGroupMember -Group $newGroup | Select-Object -Property Name).GetType()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    PSCustomObject                           System.Object

PS C:\> # The -ExpandProperty parameter shows the raw value
PS C:\> Get-LocalGroupMember -Group $newGroup | Select-Object -ExpandProperty Name
<computer name>\Administrator
PS C:\> $(Get-LocalGroupMember -Group $newGroup | Select-Object -ExpandProperty Name).GetType()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     True     String                                   System.Object
```
