**Summary**

In this lab, we established and configured a Windows 2019 Server Core to behave like a file server and connected the new server (FS01) using RSAT.

**How to Change the Hostname of FS01**

To change the hostname of FS01, take the following steps:

* Enter the command _sconfig_ to be directed to the server configuration menu.
* Enter the number 2 to edit the hostname.
* Specify the new hostname and press Enter.

After rebooting, the server configuration menu should show the updated hostname.


**How to Add an AD Domain Administrative User to FS01**

To add an AD domain administrative user to FS01, take the following steps:

* In the server configuration menu, enter the number 1 to edit the domain/workgroup settings.
* Type _D_ for domain settings.
* Enter the name of the domain to join.
* Specify an authorized domain user and enter their password when prompted.

After rebooting, the server configuration menu should show that FS01 is now joined to the domain with an administrative user.


