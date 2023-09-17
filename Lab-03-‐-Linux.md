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


**How to Add a Privileged User in the CentOS Command Line**

To add a privileged user in the CentOS command line, complete the following steps:

* Enter the command _**useradd "your first name"**_
* Enter the command _**passwd "your first name"**_
* Enter the new password for the new user and confirm the password.
* Enter the command _**usermod -aG wheel "your first name"**_
* Type _**exit**_. You should now be able to log in with the new privileged user's credentials.


**How to Access DHCP01 Remotely from WKS01**

To access DHCP01 remotely from WKS01, take the following steps:

* In WKS01, open Windows Powershell as a non-administrative user.
* Enter the command _ssh "yourname"@dhcp01-"yourname"_.
* Upon asking you to continue connecting, type yes.
* Enter your DHCP01 password.

You should now be logged into the DHCP01 client remotely through WKS01.

Once you are logged in, you can view a list of DHCP01's ten most recent commands by _typing history | head -n 10_. You can also view hidden files by typing _ls -la ~_.


**Important Commands:**

* _pwd_ --- Shows the present working directory.
* _cd /home_ --- Navigates to the home directory.
* _ls_ --- Lists the contents of the current directory.
* _cd ..._ --- Navigates to the parent directory.
* _ls -l_ --- Shows a list of files and directories.
* _mkdir_ --- Creates a new directory.
* _yum install -y tree_ --- Installs a "tree" package (with administrative privileges).
* _groups_ --- Shows the groups in which a user has been assigned.
* _sudo -i_ --- Allows a user to extend the time in which they are a root user.