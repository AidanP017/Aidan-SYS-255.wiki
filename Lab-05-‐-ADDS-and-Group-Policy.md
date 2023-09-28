**Overview**

In this lab, we created an organizational unit (OU) in our domain as well as a group policy to enforce various options and apply these settings to newly added groups and computers in the OU.


**How to Create an Organizational Unit in AD01**

To create an organizational unit in AD01, take the following steps:

* Open Server Manager.
* Select "Tools" at the top-right corner of the dashboard.
* Select "Active Directory Users and Computers".
* Right-click on your domain on the left-hand side and select New > Organizational Unit.
* Assign a name to the organizational unit and click "OK".
* * In this case, the name would be "SYS255".
* Within this organizational unit, add sub-organizational units titled "Accounts", "Computers", and "Groups".
* * Note: In the event that you accidentally choose to protect the organizational units from accidental deletion, select the View tab and check "Advanced Features". Then, navigate to the OU's Properties > Object > Uncheck where it says "Protect object from accidental deletion".


**How to Create a New User Within an Organizational Unit in AD01**

To create a new user within an organizational unit in AD01, take the following steps:

* Right-click on the organizational unit and navigate to New > User.
* Specify the First Name and User Logon Name.
* Click Next.
* Assign a password to the user.
* * If desired, check the box that says "User must change password at next logon".
* Click Next.
* Review the information and click Finish.


