[[Home]] -> [[1. The Basics]]

***

# Overview

PowerShell is a shell language meant to emulate the functionality of unix shells in a Windows environment. Due to every operation in Windows being an API call that returns structured data, PowerShell is, understandably, quite different from unix shells despite being based on the POSIX 1003.2 Korn shell. Since Windows does not treat everything as a text file like *nix does, but rather as structured data, PowerShell wraps that structured data in objects. Having everything be an object allows PowerShell to defer common operations such as data manipulation to the methods of each objects base type, as opposed to relying on tools like awk or sed. That being said, PowerShell is mostly POSIX-compliant so a lot of your favorite commands (ls, cd, cp, etc.) will work as intended.

Similar to other languages and shells, PowerShell can be written in a file and executed as a script. Windows recognizes the .ps1 file extension as PowerShell scripts. Scripts can have parameters and accept arguments, contain functions, and can be used similar to libraries.

Finally, PowerShell is NOT case sensitive!

See the [[PowerShell Reference]] for more information on syntax and examples
