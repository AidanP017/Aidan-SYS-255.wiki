**Overview**

In this lab, we played through the Bandit Overthewire game to use appropriate commands and practices in order to complete system tasks and access later levels.

**Creating and Running datetime.cmd**

The purpose of this bash file is to acknowledge what user is active on which computer as well as the date and time in which they are online. This file can be created by taking the following steps:

* In AD02 as an administrative user, open the command prompt and enter _timedate.cpl_ to open the time and date settings for the computer. Validate that the time, date, and time zone are accurate.
* Open Notepad and create a file named datetime.cmd with the following syntax:
_________________________________________________________________________________________________________________________________________________________
@echo off

for /F "tokens=2" %%d in ('date /t') do set mydate=%%d

set myuser=%username%

set myhost=%computername%

set mytime=%time%

echo You guessed it, %myuser% is on %myhost% currently at %mydate% : %mytime%
_________________________________________________________________________________________________________________________________________________________
* The above syntax will create a bash script that displays the active user, computer name, and current date and time.
* Save the file as datetime.txt and change the extension type to .cmd. Save this file to the desktop.
* Now, back in the command prompt, navigate to the desktop directory for your user.
* * _cd C:\Users\"name of user"\Desktop_
* Type _datetime.cmd_ to run the bash script.
* Below this, you should see the command prompt echo the syntax that you established in the script.