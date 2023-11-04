**Overview**

For this assignment, we performed basic Bash Scripting that required the use of our fw02, ad02, wks02, and web01 workstations.

**Performing Bash Scripting**

On wks02, run the following command to verify the user account currently logged on and the OS being used:

_Write-Host ; Write-Host "who is logged in atm?" ; whoami ; Write-Host ; echo "which OS is this on atm?" ; hostname ; Write-Host_

Next, run an SSH session in wks02 to web01 and give yourself root privileges. Then, run the following command to identify the version of the bash installed and where its program resides:

_echo ; echo "What is the version of BASH atm?" ; bash -version | grep version ; echo ; echo "Where is BASH's file path?" ; which bash ; echo_

* An important note, you can also run the command _echo $PATH_ which tells the Bash interpreter which directories to scan for applications that correspond to your command. Further, all environment variables can be viewed by running the _env_ command.
* Another important note, you can also modify paths that involve two criteria.
* * To modify a path for all users, you would modify a file in /etc.
* * To modify the user's specific environment, you would modify the configurations found in the home directory.
* * * Those files would be .bash_profile and .bashrc