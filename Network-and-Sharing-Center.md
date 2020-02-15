[[Home]] -> [[2. Network Settings and Remote Access]] -> [[Network Settings]]

***

# Overview

The Network and Sharing Center is a GUI utility where you can modify your network and sharing settings. It can be accessed by using [[Windows Search]] and typing `Network and Sharing Center`. From here, you can modify the settings of your network adapters, change your [[Windows sharing settings|Network-Discovery]], and set up new network connections. There is also an option to have Windows troubleshoot network issues for you but it's notoriously unreliable.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc.png|alt="Network and Sharing Center"|height=300px]]

## Change adapter settings

Selecting change adapter settings will take you to Network Connections, a window where you can manage each physical and virtual network adapter that exists on your machine. You can right click on any of the adapters, select `Properties`, and you will be able to configure IP settings and other low-level adapter properties.

The most commonly configured adapter property is Internet Protocol Version 4 (TCP/IPv4). This option allows you to configure static IP address, DNS resolvers, and more.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_adapter_settings.png|alt="Network Adapter Properties"|height=300px]]
