**Overview**

In this assignment, we were tasked with securing SSH by disabling root user access to DHCP01.

Ply02!

**How to Disable Root User Access to DHCP01**

To disable root user access to DHCP01, the first thing you will want to do is add a new user that you can use to access the server after root is disabled. This can be done by entering the following command:

* _useradd "name for new user"_
* _passwd "name of new user"_

Once you have created a new user and set its password, you will want to configure the settings so that the new user can run sudo commands without permission. This can be done by performing the following steps:

* Enter the command _visudo_.
* Scroll down until you find the section mentioning "Allows people in group wheel to run all commands".
* Under where it says "%wheel  ALL=(ALL)        ALL", enter ""name of new user" ALL=(ALL)        ALL" to match similarly to the line above.
* Press the esc key and type :wq! to save these changes and exit the visudo menu.

To verify whether or not these changes have been applied, take the following steps:

* Enter the command _su "name of new user"_.
* Enter the command _sudo ls_ and enter your new user password.

Next, you will want to edit your SSH configuration file in order to prevent root access into the server. To do this, take the following steps:

* Type _exit_ to return to the root user.
* Enter the command _vi /etc/ssh/sshd_config_.
* Type the backslash symbol (/) and search for "Permit".
* * This should take you to a line saying "#PermitRootLogin yes".
* Delete the hash symbol (#) before the above line and type "no" in place of where "yes" is.
* Press the esc key and type :wq! to save these changes and exit the menu.

Then, we will restart the ssh service by typing _service sshd restart_.

Finally, to ensure that root user access has indeed been disabled, locate the IP address for your network using the command _ifconfig_ and copy it. Next, take the following steps:

* Enter the command _ssh "name of new user"@"IP address"_.
* * Type _yes_.
* Type _sudo ls_.
* * Enter your user password.
* Type _cd /_ to return to the main directory.
* Type _sudo ls_ to view the main directory. If you are able to view it, then the new user was set up correctly for the purposes of this assignment.

Now, try to perform the same steps as the root user.

* Enter the command _ssh root@"IP address"_.
* * Type _yes_.
* * * Once you type in the password, the root user should be denied permission and not be able to log in.