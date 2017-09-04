# PS TOOLS setup

Firstly make the target computer discoverable through advanced sharing settings and turn on network discovery.
Secondly if the psexec doesnt connect and gives the error ACCESS DENIED then follow the next steps. 

* Open RegEdit on your remote server
* Navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
* Add a new DWORD value called LocalAccountTokenFilterPolicy
* Set its value to 1
* Reboot your remove server

## PS Exec

Lets us access the target computer remotely.

`psexec \\$ip -u $username -p $password $cmd`

$cmd - command prompt, notepad anything you want to execute. Also by adding -i you can display the executable on the targets screen.

## PSGetSid

The ability to get a computers SID without searching the registry. Also works for local users.

`psgetsid \\test -u $username -p $password`

## PSinfo

Gives you the machines information from uptime to the type of video driver it uses. (fucker didnt work.. only locally)

## PSKill
PSKill allows us to kill processess either locally or on remote targets. An example is if i screw up with PSexec i can use PSKill to kill the process.

`PsKill \\test u $username -p $password notepad`

