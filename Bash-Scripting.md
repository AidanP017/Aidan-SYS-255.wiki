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
* * * These files are commonly hidden but can be seen by running the _ls -la_ command.

To create a bash script, enter one of the following commands based on the desired text editor:

_nano "name for script".sh_
_vi "name for script".sh_

* The first line for every bash script is _#!/bin/bash_
* The following lines will indicate what the next commands do.
* * Say, _# My Hello, World! script_
* The last command will use the _echo_ command.
* * Say, _echo "Hello, World!"_

* To save a bash script edited in Nano, press the following keys: ctrl + shift + ^ + X
* To save a bash script edited in Vim, press the following keys: esc + :wq!

To invoke the script, enter the command _bash "name of script"_

**Working With a Parsing Script**

To start, enter the following command to view the permissions associated with the following directories:

_ls -l /etc/passwd /etc/group_

To parse both of the files associated with these directories, enter the following command:

* _awk -F '[:}' '{ print "group:" $1, " groupid:" $3 " members:" $4 }' /etc/group_
* _awk -F '[:}' '{ print "group:" $1, " groupid:" $3 " members:" $4 }' /etc/passwd_

To add users, or entries, to the group wheel, enter the following command:

* _sudo usermod -aG wheel "name of user"_

By running the following command, you should be able to see the group wheel as well as the members a part of it.

* _awk -F '[:}' '{ print "group:" $1, " groupid:" $3 " members:" $4 }' /etc/group | grep wheel_

**Brace Expansion**

To start, install the tree package if not already installed by running the following command with root privileges.

* _yum install tree_

Next, create a directory that can be illustrated using the _tree_ command.

* For example, _mkdir -p bashstuff/{dira,dirb,dirc}/sub1/sub2_

Finally, enter the command _tree bashstuff/ to view the directory in a breakdown.

**Loops**

* To establish a sequence of loops, first enter the command _seq 1 10_
* Next, type the following: _for i in $(seq 1 10); do echo num:$i; done_
* * The text here will be converted into a script called loop.sh
* Create a script called loop.sh and edit it to include the text from above as well as any other appropriate formatting elements.
* Enter the command _cat loop.sh_ to view the contents of the script.
* Enter the command _bash loop.sh_ to invoke the script.

To create a script that pings IP addresses associated with the loops above, take the following steps:

* Create a script called _pingsweeper.sh_ and edit it with the following format.
___________________________________________________________________________________
#!/bin/bash

#Simple Pingsweep Script


echo "Please enter the subnet:"

read SUBNET


for IP in $(seq 1 10); do
        
        ping -c 1 $SUBNET.$IP

done
___________________________________________________________________________________

* Run the command _chmod +x pingsweeper.sh_ to make the script executable.
* Finally, run the command _bash pingsweeper.sh_ or _./pingsweeper.sh_ to execute the script.
* * Remember to enter the appropriate subnet, such as 192.168.4, to ensure that the script executes.

* For a script to run a nslookup of DNS records---say named nslookup.sh---edit it with the following format and repeat the same steps as with the ping script.
___________________________________________________________________________________
#!/bin/bash

#Simple nslookup Script


echo "Please enter the subnet:"

read SUBNET


for IP in $(seq 1 8); do
 
       nslookup $SUBNET.$IP

done
___________________________________________________________________________________

* Lastly, for a script to execute a nmap---say named nmap.sh---edit it with the following format and repeat the same steps as with the previous scripts.
___________________________________________________________________________________
#!/bin/bash

nmap -sT 10.0.5.0/24 -p 21 -oG nmap

cat nmap | grep open > nmap1

cat nmap1 | cut -f2 -d":" | cut -f1 -d"(" > nmap2

For name in $(cat nmap2);do

nmap -sV -p 21 $name

done
___________________________________________________________________________________