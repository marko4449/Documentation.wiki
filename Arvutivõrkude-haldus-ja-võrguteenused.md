# PS TOOLS setup

Firstly make the target computer discoverable through advanced sharing settings and turn on network discovery.
Secondly if the psexec doesnt connect and gives the error ACCESS DENIED then follow the next steps. 

* Open RegEdit on your remote server
* Navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
* Add a new DWORD value called LocalAccountTokenFilterPolicy
* Set its value to 1
* Reboot your remove server

## PS Exec
