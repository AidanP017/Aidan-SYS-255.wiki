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
