[[Home]] -> [[3. Local Users and Groups]]

***

# Overview

Local Security Policy is a GUI tool that is used for configuring security settings on the local machine. These security settings can influence local users, local groups, and the local machine itself. Local Security Policy is can be launched using the [[Run Dialog|Basic-Windows-Navigation#Run-Dialog]] and typing `secpol.msc`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/secpol.png|alt="Local Security Policy"|height=300px]]

## Local User and Group Security Settings

Settings in Local Security Policy are organized into several logical domains, each containing configuration options that cover different parts of the machine. This gives Local Security Policy the look of a file system, with each configuration domain being a top-level folder. The security settings for local users and groups are found under the following folders:

### Account Policies

Account Policies is where local account password and lockout policies can be configured. These are the most common account settings that a systems administrator configures on a Windows machine.

#### Password Policy

Password Policy allows for granular control over user account passwords. Below are the configurable options in Password Policy:

* **Enforce password history** - Sets how many passwords will be remembered and enforces that the account can not reuse any of these remembered passwords.
* **Maximum password age** - Enforces a maximum number of days that a given password remains valid. After the set number of days, the password must be reset.
* **Minimum password age** - Enforces the minimum number of days that a given password is valid. If a password is younger than the configured number of days it cannot be reset.
* **Minimum password length** - Set the minimum number of characters that a password can contain.
* **Password must meet complexity requirements** - Enabled or disabled, enforces whether an account password must meet the default Windows password complexity requirements. Requirements are:
  * Minimum six characters in length
  * Contain chracters from three of the following four categories:
    * English uppercase characters (A through Z)
    * English lowercase characters (a through z)
    * Base 10 digits (0 through 9)
    * Non-alphabetic characters (Ex. !, $, #, %)
* **Store passwords using reversible encryption** - Enabled or disabled, enforces whether reversible encryption should be used to store passwords. Enabling this option is **essentially the same as storing passwords in plaintext and should never be enabled**.

#### Account Lockout Policy

Account Lockout Policy allows for granular control over how user accounts can become locked out, and for how long. Below are the configurable options in Account Lockout Policy:

* **Account lockout duration** - The time in minutes that a locked account reamins locked. Has no effect unless Account lockout threshold is enabled.
* **Account lockout threshold** - The number of invalid login attempts before the account becomes locked out.
* **Reset lockout counter after** - The time in minutes after which a failed login attempt is forgotten about.

### Local Policies

Local Policies is where audit logging, User Rights Assignment, and machine security settings are configured.

#### Audit Policy

Audit Policy allows for enabling and configuring system audit logging. By default, audit logging is not enabled.

#### User Rights Assignment

User Rights Assignment allows for granular control over administrative privileges assigned to specific user accounts or local groups.

#### Security Options

Security options allows for granular control over parts of the system that are associated with security hardening. Each option in Security Options is prefaced with a security category for organization. The security category of the option is directly followed by a colon. Example: `Shutdown: Clear virtual memory pagefile`.
