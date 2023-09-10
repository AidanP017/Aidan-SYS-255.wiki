**Overview**

In this lab, we made configurations on a Windows 2019 virtual machine in order to provide a domain name and active directory services for the 10.0.5.0/24 network.

**How to Change a PC Name in Windows**

To change a PC Name on a Windows computer, simply take the following steps:
* Open the Start menu on the bottom-left corner of the desktop.
* Type "View your PC name"
* Scroll down to "Device specifications"
* Click on "Rename this PC"
* Enter your new PC name in the white text box.
* Click on "Next"

Upon completing these steps, your computer will prompt you to restart the system in order to save your changes. Once you restart your computer, you will be able to see your new name for your PC configured.


**How to Install the ADDS Role in Windows**

To install the ADDS Role on a Windows computer, follow the below steps:
* Open the Start menu on the bottom-left corner of the desktop.
* Type "Server Manager" and open it.
* Click on "Local Server" on the lefthand side of the Manager.
* Click on "Manage" on the top of the Manager.
* Click on "Add Roles and Features"
* * You will be directed to a Wizard.
* Click on "Server Roles" on the lefthand side of the Wizard.
* Check the box next to "Active Directory Domain Services"
* * In the tab, click on the box labeled "Add Features"
* Click on "Confirmation" on the lefthand side of the Wizard.
* Check the box labeled "Restart the destination server automatically if required"
* * Select "Yes" in the pop-up box.
* Click on "Install" at the bottom of the Wizard.
* Click on "Close" once the installation is complete.


**How to Promote a Server to a Domain Controller**

To promote a server to a domain controller in Server Manager, complete the following steps:
* Click on the Notification icon (the flag) at the top of the Manager.
* If you have already set up your server, you should see a notification asking for Post-deployment configuration.
* * Select "Promote this server to a domain controller"
* Select "Add a new forest" in the Wizard and assign a root domain name for the forest.
* Click on "Domain Controller Options" on the lefthand side of the Wizard.
* Enter a Directory Services Restore Mode (DSRM) password for the domain controller.
* Click "Install" once the prerequisites check has been completed.

After installing, the system will reboot and you will be prompted to log in as the domain administrator.

