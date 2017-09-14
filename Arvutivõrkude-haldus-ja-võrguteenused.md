# PS TOOLS setup

Firstly make the target computer discoverable through advanced sharing settings and turn on network discovery.
Secondly if the psexec doesnt connect and gives the error ACCESS DENIED then follow the next steps. 

* Open RegEdit on your remote server
* Navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
* Add a new DWORD value called LocalAccountTokenFilterPolicy
* Set its value to 1
* Reboot your remove server
Also the fast way is to just copy this line into CMD

`reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\system`
`/v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f`

Lastly some of these utilities wont work without Remote Registry being enabled. Check PsService on how to enable it.
## PsExec

Lets us access the target computer remotely.

`psexec \\$ip -u $username -p $password $cmd`

$cmd - command prompt, notepad anything you want to execute. Also by adding -i you can display the executable on the targets screen.

Sending messages using PsExec

`psexec -s \\test -u test -p $password msg * nub`

-s admin rights

`psexec \\test -u test -p test -i "c:\Program Files\Internet Explorer\iexplore.exe" "https://9gag.com"`

## PsGetSid

The ability to get a computers SID without searching the registry. Also works for local users.

`psgetsid \\test -u $username -p $password`

## PsInfo
PSinfo \\test
Gives you the machines information from uptime to the type of video driver it uses. (fucker didnt work.. only locally Remote Registry service isnt enabled run -> services.msc)

-d disk information

-h hotfixes

-s installed applications and their versions

## PsKill
PSKill allows us to kill processess either locally or on remote targets. An example is if i screw up with PSexec i can use PSKill to kill the process.

`PsKill \\test u $username -p $password notepad`


## PsLoggedon
Shows all users logged on the target locally and remotely.
 
> Needs to have remote registry enabled. Run -> services.msc

## PsLoglist
Shows the event log
Theres a shit ton of options here...

`psloglist \\test -u $username -p $password System`

## PsPasswd
Changes password
`pspasswd \\test -u $username -p $password $targetuser $newpassword`

Benefit: you can change passwords for multiple computers at once.

## PsPing
Really dude you need info for this?

`psping test`

also

`psping test:80`

## PsService

`psservice \\test -u $username -p $password $cmd $options`

$cmd-> start, stop, restart, pause, find, config and more

We can remotely set a service to either manual(demand), automatic or disabled also we can start and stop it.

`psservice \\test -u $username -p $password setconfig RemoteRegistry demand`

`psservice \\test -u $username -p $password start RemoteRegistry`

## PsShutdown

psshutdown \\test

-d instead hibernate
## PsSuspend

Similar to PsKill but lets you suspend the process and later on resume it.

pssuspend \\test $PID or $Name

To resume the process just add -r next to $PID or $Name.
