[[Home]] -> [[1. The Basics]]

***

# Overview

**PowerShell** [[Windows Registry Cmdlet Reference]]

The Windows Registry is a primary source of configuration information for the Windows operating system. The Windows Registry is structured as a hierarchical database of one-to-many keys. This means that each key can contain values as well as other keys. This nested structure makes the Windows Registry similar to a file system in terms of navigation.

Keys and values in the Windows Registry can be managed either via the GUI with `regedit` or with [[PowerShell]].

## Root Keys

There are several top-level, or root, keys that logically separate their child keys into several different configuration domains based on which components or contexts of the OS they manage.

* HKEY_LOCAL_MACHINE (HKLM) - This root key holds registry keys that configure the local machine. Keys under this root key manage settings independent of any context, such as a logged in user.
* HKEY_CURRENT_USER (HKCU) - This root key holds registry keys that configure the local machine given the context that a user is currently logged in to Windows.

## Value Types

All key values are statically typed and there are many data types available for values. These types define how the value data is structured when it is stored, as well as when it is retrieved.

* REG_DWORD - This type represents a 32-bit unsigned integer. This is also the type used to store boolean values in the registry. To use a DWORD as a boolean value, either set the last digit to 1 or 0, or set all digits to 1 or 0.
* REG_SZ - This type represents a value in the form of a UTF-16LE string.
* REG_EXPAND_SZ - This type represents a UTF-16LE string that will expand environment variables embedded in it via substitution.
* REG_MULTI_SZ - This type represents an array of UTF-16LE strings.

## regedit

The Registry Editor (regedit) is a GUI tool for manipulating the Windows Registry. It can be accessed via [[Windows Search|Basic-Windows-Navigation#Windows-Search]] or the [[Run Dialog|Basic-Windows-Navigation#Run-Dialog]] (`regedit.exe`). Accessing `regedit` requires administrative privileges. There is also a fair ammount of risk involved with changing registry settings, so `regedit` should be used with care.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/regedit.png|alt="regedit"|height=375px]]
