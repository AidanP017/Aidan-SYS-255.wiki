**Overview**

In this assignment, we secured /accounting and /management directories on our DHCP01 virtual machines in order to broaden our understanding of Linux users, groups, and file permissions.


**How to Add a New User and Set its Password in DHCP01**

To add a new user in DHCP01, take the following steps:

* If you do not have elevated privileges, type _sudo -i_ and enter your password.
* Enter the command _useradd "name for new user"_.
* Enter the command _passwd "name of new user"_ and set a password for the user.
* Enter the command _ls /home_ to verify that the new users have been added.


**How to Add a New Group in DHCP01**

To add a new group in DHCP01, take the following steps:

* Enter the command _groupadd "name for new group"_.

Following, to add a user to the group, take the following steps:

* Enter the command _usermod -aG "name of new group" "name of user"_.


**Important Commands**

* _su - "user"_ --- Allows you to become a user without having to log out.
* _pwd_ --- Prints the path of the current working directory.
* _echo_ --- Repeats what you typed following the word "echo".
** _echo "..." > "file"_ --- Redirects the echo output and turns it into a file.
* _chgrp "group" "directory"_ --- Changes the group ownership of a file or directory.
* _chmod "..." "directory"_ --- Changes the read, write, and execute privileges for a user or group.