**Overview**

In this lab, we were tasked to set up and configure the web01 workstation and join it to the active directory (AD) domain.

**How to Initially Setup web01**

To initially setup web01, take the following steps:

* Log in as a root user.
* Enter the command _nmtui_.
* Edit a connection > ens192.
* Set the IPv4 Configuration to "Manual".
* Type in the IP addresses and associated netmask under IPv4 Configuration > Addresses.
* Type in the default gateway under IPv4 Configuration > Gateway.
* Type in the DNS server(s) under IPv4 Configuration > DNS servers.
* Type in your domain under IPv4 Configuration > Search domains.
* At the bottom, select "OK".
* Select "Back".
* Select "Set system hostname".
* Enter the hostname as desired and press the Enter key.
* Select "Quit" to leave the Manager.
* Back in the command line, enter the command _systemctl restart network_ to restart the system and apply the above configurations.
* Enter the command _ifconfig_ to view your updated network information that includes your above configurations.

