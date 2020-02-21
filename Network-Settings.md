[[Home]] -> [[2. Network Settings and Remote Access]]

***

# Configuring Network Settings

**PowerShell** [[Network Settings Cmdlet Reference]]

In Windows, network settings can be configured via the GUI or with [[PowerShell]]. Most of these settings are similar to the network settings available in *nix, and those that differ are related to Microsoft features such as Network Discovery.

# Network and Sharing Center

The Network and Sharing Center is a GUI utility where you can modify your network and sharing settings. It can be accessed by using [[Windows Search|Basic-Windows-Navigation#Windows-Search]] and typing `Network and Sharing Center`. From here, you can modify the settings of your network adapters, change your Windows network sharing settings, and set up new network connections. There is also an option to have Windows troubleshoot network issues for you but it's notoriously unreliable.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc.png|alt="Network and Sharing Center"|height=300px]]

## Change adapter settings

Selecting change adapter settings will take you to Network Connections, a window where you can manage each physical and virtual network adapter that exists on your machine. You can right click on any of the adapters, select `Properties`, and you will be able to configure IP settings and other low-level adapter properties.

The most commonly configured adapter property is Internet Protocol Version 4 (TCP/IPv4). This option allows you to configure static IP address, DNS resolvers, and more.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_adapter_settings.png|alt="Network Adapter Properties"|height=300px]]

## Network Discovery

Network Discovery is a feature in newer versions of Windows that allows Windows machines to find and communicate with each other over the same network. Network Discovery is typically used to share files and printers between computers. It uses the [CIFS Browser Protocol](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-brws/d2d83b29-4b62-479e-b427-9b750303387b) to enable this sharing.

### Disabling Network Discovery

Network Discovery should be turned off when the machine is not on a trusted network.

Using [[Windows Search|Basic-Windows-Navigation#Windows-Search]], search for `Network and Sharing Center` and select `Change advanced sharing settings`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_cass.png|alt="Network and Sharing Center"|height=300px]]

Then expand both the `Private` and `Guest or Public` network profiles, select `Turn off network discovery`, and click `Save changes`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_nd_off_private.png|alt="Private profile"|height=300px]]

***

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_nd_off_public.png|alt="Private profile"|height=300px]]

# Windows Hosts File

Windows has a traditional `hosts` file. It is located in the System32 directory which is at `C:\Windows\System32\Drivers\etc\hosts`.

# Changing the Hostname

Changing the hostname of a Windows machine is done through the System Panel.

## System Panel

The System panel is accessible from the System and Security section of the [[Control Panel|Basic-Windows-Navigation#Control-Panel]]. The System panel is a wealth of information about you computer and operating system, and it is also where the hostname of the machine can be changed.

### Changing a Windows Hostname

To change the hostname, select the `Change settings` link in the `Computer name, domain, and workgroup settings` section. When you are changing a Windows hostname, do not use a Fully Qualified Domain Name (FQDN) as domain suffixes are configured separately from hostnames.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/system_panel.png|alt="System"|height=300px]]

### Enabling Remote Desktop Protocol

One of the most common way to gain remote access to a Windows machine is to use Remote Desktop Protocol (RDP). To enable RDP, select `Remote settings` from the System window. This will bring up the Remote tab in the System Properties window. From here, select `Allow remote connections to this computer`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/enable_rdp_system.png|alt="Enable RDP"|height=300px]]

#### Network Level Authentication

You will see that just below `Allow remote connections to this computer` there is a checkbox: `Allow connections only from computers running Remote Desktop with Network Level Authentication (recommended)`. This enforces the use of Network Level Authentication on all RDP sessions to the host machine, which requires that all clients are authenticated before starting the RDP session. Network Level Authentication is a mechanism in place to help ward against RDP-based denial of service and remote code execution attacks and is typically recommended. However, there are some drawbacks as well.

* **Pros of Network Level Authentication**
  * RDP connections with Network Level Authentication use less initial resources as authentication is established before the session is started.
  * It allows for using NT Single Sign On with RDP.

* **Cons of Network Level Authentication**
  * Network Level Authentication does not support other credential providers.
  * When Network Level Authentication is enabled, clients must be running Windows XP SP3 or later and the host must be running Windows Vista / Server 2008 or later.

You can [read more about Network Level Authentication here.](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc732713(v=ws.11)?redirectedfrom=MSDN)
