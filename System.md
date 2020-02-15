[[Home]] -> [[2. Network Settings and Remote Access]] -> [[Network Settings]]

***

# Overview

The System panel is accessible from the System and Security section of the [[Control Panel]]. The System panel is a wealth of information about you computer and operating system, and it is also where the hostname of the machine can be changed.

## Changing a Windows Hostname

To change the hostname, select the `Change settings` link in the `Computer name, domain, and workgroup settings` section. When you are changing a Windows hostname, do not use a Fully Qualified Domain Name (FQDN) as domain suffixes are configured separately from hostnames.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/system_panel.png|alt="System"|height=300px]]

## Enabling Remote Desktop Protocol (RDP)

One of the most common way to gain [[Remote Access]] to a Windows machine is to use [[Remote Desktop Protocol (RDP)|Remote-Desktop-Protocol]]. To enable RDP, select `Remote settings` from the System window. This will bring up the Remote tab in the System Properties window. From here, select `Allow remote connections to this computer`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/enable_rdp_system.png|alt="Enable RDP"|height=300px]]

### Network Level Authentication

You will see that just below `Allow remote connections to this computer` there is a checkbox: `Allow connections only from computers running Remote Desktop with Network Level Authentication (recommended)`. This enforces the use of Network Level Authentication on all RDP sessions to the host machine, which requires that all clients are authenticated before starting the RDP session. Network Level Authentication is a mechanism in place to help ward against RDP-based denial of service and remote code execution attacks and is typically recommended. However, there are some drawbacks as well.

* **Pros of Network Level Authentication**
  * RDP connections with Network Level Authentication use less initial resources as authentication is established before the session is started.
  * It allows for using NT Single Sign On with RDP.

* **Cons of Network Level Authentication**
  * Network Level Authentication does not support other credential providers.
  * When Network Level Authentication is enabled, clients must be running Windows XP SP3 or later and the host must be running Windows Vista / Server 2008 or later.

You can [read more about Network Level Authentication here.](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc732713(v=ws.11)?redirectedfrom=MSDN)
