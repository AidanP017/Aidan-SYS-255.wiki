In this lab, we utilized the vSphere application through the Champlain network to configure routing services between a pfSense firewall (fw01) and a virtual workstation (wks01) using **cyber.local** credentials.


**Notes:**

* By right-clicking on the firewall in vSphere and clicking on _Edit Settings_, you can select a network adapter as well as add an additional network adapter to establish connections for, which was used in the case of this lab to cable the firewalls using two network adapters.
* In addition, by selecting a network adapter in the settings, you will be able to view its MAC address which is needed to verify network connectivity between vSphere and pfSense.


* By typing "1" in the "Enter an option" field within the fw01 terminal, you can assign interfaces to specific network devices such as wide area networks (WANs) and local area networks (LANs).
* By typing "2" in the "Enter an option" field within the fw01 terminal, you can assign IP addresses to existing interfaces through either IPv4 or IPv6 connectivity.
* By typing "8" in the "Enter an option" field within the fw01 terminal, you can utilize a shell that allows you to enter specific commands---such as pinging champlain.edu as demonstrated in this lab.

