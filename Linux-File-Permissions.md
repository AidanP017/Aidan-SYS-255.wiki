**Overview**

In this assignment, we secured /accounting and /management directories on our DHCP01 virtual machines in order to broaden our understanding of Linux users, groups, and file permissions.


**How to Add a New User and Set its Password in DHCP01**

To add a new user in DHCP01, take the following steps:

* If you do not have elevated privileges, type _sudo -i_ and enter your password.
* Enter the command _useradd "name for new user"_.
* Enter the command _passwd "name of new user"_ and set a password for the user.
* Enter the command _ls /home_ to verify that the new users have been added.