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

Drag your WKS01 to SYS255 > Computers as this will allow users to treat the SYS255 OU computers in a different manner.


**How to Create a New Global Security Group Within an Organizational Unit in AD01**

To create a new global security group within an organizational unit in AD01, take the following steps:

* Right-click on the Groups OU within SYS255 and navigate to New > Group.
* Specify a name for the group.
* Make sure the group scope as specified as "Global" and the group type is specified as "Security".

To assign members to the new group, take the following steps:

* Open the Properties for the new group.
* Select the Members tab.
* Select Add.
* Add the users that you want to assign to the new group by typing their name in the "Enter the object names to select (examples):" box and checking their names. Then, select OK.
* Click Apply, then click OK to save your changes.