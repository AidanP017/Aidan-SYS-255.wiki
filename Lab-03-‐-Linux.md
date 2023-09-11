**Overview**

In this lab, we configured the operating system of CentOS and ensured its usability in the growing enterprise.


**How to Edit Network Connections Using the NMTUI**

To edit the network connections using the NMTUI, take the following steps:

* Enter **_nmtui_**
* Select "Edit a connection"
* Select "ens192"
* Set the IPv4 Configuration to "Manual"
* Type in the IP addresses and associated netmask under _IPv4 Configuration_ > _Addresses_.
* Type in the default gateway under _IPv4 Configuration_ > _Gateway_.
* Type in the DNS server(s) under _IPv4 Configuration_ > _DNS servers_.
* Type in your domain under _IPv4 Configuration_ > _Search domains_.
* Move your cursor to the bottom of the "Edit Connection" tab and select "OK"
* Move your cursor and select "Back"
* On the NetworkManager TUI, select "Set system hostname"
* Enter the hostname as desired and press the Enter key.
* Move the cursor and select "Quit" to leave the Manager.
* Back in the command line, enter the command **_systemctl restart network_**. This will restart the system as well as apply all of the above configurations that you established.
* Enter the command **_ifconfig_**. This should show you your updated network information that includes your above configurations.