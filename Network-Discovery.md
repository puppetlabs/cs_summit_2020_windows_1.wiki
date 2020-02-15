[[Home]] -> [[2. Network Settings and Remote Access]] -> [[Network Settings]]

***

# Network Discovery Overview

Network Discovery is a feature in newer versions of Windows that allows Windows machines to find and communicate with each other over the same network. Network Discovery is typically used to share files and printers between computers. It uses the [CIFS Browser Protocol](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-brws/d2d83b29-4b62-479e-b427-9b750303387b) to enable this sharing.

## Disabling Network Discovery

Network Discovery should be turned off when the machine is not on a trusted network.

Using [[Windows Search]], search for `Network and Sharing Center` and select `Change advanced sharing settings`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_cass.png|alt="Network and Sharing Center"|height=300px]]

Then expand both the `Private` and `Guest or Public` network profiles, select `Turn off network discovery`, and click `Save changes`.

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_nd_off_private.png|alt="Private profile"|height=300px]]

***

[[https://github.com/puppetlabs/cs_summit_2020_windows_1/blob/master/img/nwsc_nd_off_public.png|alt="Private profile"|height=300px]]
