[[Home]] -> [[PowerShell Reference]]

***

# General PowerShell Syntax

## Cmdlet

A cmdlet is a small program designed to interface with [[PowerShell]], functionally similar to commands in Bash. All cmdlets follow the <verb>-<noun> syntax. The verbs used in PowerShell all come from a [list approved by Microsoft](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands?view=powershell-7).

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

In PowerShell, everything is an object. This means that everything in PowerShell has methods and properties. Learning how to use these methods and properties is essential to working with PowerShell.

### Methods

Methods are like functions, but a method is attached to a class or object. To view the methods of an object, you can use `Get-Member -InputObject <your object>`. Some examples of methods in action:

```powershell
PS C:\> "this string".Contains("string") # Evaluate if "string" is in "this string"
True
PS C:\> $array = "this","is","my","array"
PS C:\> $array.IndexOf("is") # Get the index of "is" in the array
1
PS C:\> $myInteger = 200
PS C:\> $myInteger.GetType()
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

Object properties are bits of data stored within an object. You can think of them like variables, just specific to the object you are looking at. Properties can also be viewed with `Get-Method -InputObject <your object>`. Some examples of properties:

```powershell
PS C:\> $MyArray = "I","never","wanna","give","you","up"
PS C:\> $MyArray.Length
6
```
