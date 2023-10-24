**Overview**

In this assignment, we were required to re-install our DHCP server from being stolen from the server room.

**How to Re-install a DHCP Server**

To re-install a DHCP server, take the following steps:

* In FS01, log in as an administrative user and enter the command _Install-WindowsFeature DHCP -IncludeManagementTools_ to install DHCP.
* After DHCP installs, you will need to configure the server with addresses, scopes, leases, and resolutions.
* For addresses;
* * Enter the command _Add-DhcpServerInDC -DnsName <name of DNS server> -IPAddress <desired IP address>_.
* * Verify that the DHCP server is authorized by entering the command _Get-DhcpServerInDC_.
* For scopes;
* * 