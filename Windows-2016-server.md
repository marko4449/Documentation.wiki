# Installing DNS and active directory
## Preconfiguration and installation
Firstly you have to change the servers ip to a static one. In this documentation i will be using 192.168.1.10 and dns will be 127.0.0.1. Also we wont be using a server DHCP(since my router is being a smartass and i cant disable it -_-)

> Note to self change the servers computer name to something simple.

Firstly in the server manager choose add roles and features from there pick DNS server and Active directory domain services. 

## Active directory

Before ending the installation window there should be an option to promote server to domain controller. Now choose to create a new forest and insert your desired domain name. Add a password, next we cant create a dns delegation so skip that. A default NetBIOS is set but you can change it if it is desired. The other options arent necessary for now so just skip em and press install. 

> ## DNS
> Now comes the DNS part open it up from Tools and choose to create a new zone. It has to be a primary and the store zone in active directory must be ticked > to all dns servers running on domain controllers > ipv4 > add the servers subnet > allow only secure dynamic updates


# Group policy

## disabling cmd

1. Server manager next access group policy management
2. Select the desired domain and right click -> create GPO -> $policyname
3. Edit $policyname ->  User configuration -> Policies -> Administrative -> click on System -> Prevent access to CMD -> enable (dont disable it sten fucked up man...)
4. Add users to the group policy
5. cmd gpupdate /force

## Sharing a drive with group

1. Shrink a desired size partition.
2. change the security settings and add $group
3. Group policy -> user configuration -> Preferences > Windows Settings > Drive Maps > action=update, location=\\POST4SERVER\Jagatud baarikapp, show this drive, reconnect=enabled
4.add authenticated users and $group

## Change the wallpaper

1. Group policy > Computer configuration > administrative templates > system/group policy add Configure user group policy loopback processing mode 
2. User configuration > policies > Administrative templates > desktop  add Desktop Wallpaper > Wallpapername=\\POST4SERVER\share\pilt1.jpg

## Installing files when the user logs in

1. Group policy > policies > software settings > software installation > add msi executable
2. The path cant be a local directory like this C:\Windows\System32 ( \\POST4SERVER\Tarkvara  < correct way to insert path )
3. New package > deployment=assigned, install this application at logon=true
>  IF it doesnt work then you have to add Always wait for the network at computer startup and logon

4. Computer configuration > policies > administrative templates > system/logon > always wait for the network at computer startup and logon

With some programs there are too many languages in the msi file. So that means we have to remove them with Superorca or else Group policy thinks that the file is corrupted. 

Also the path should look like this //server/$file

> If you want to patch the MSI by yourself, you can follow these steps.
>     Download the latest MSI from LibreOffice ( here )
>     Download SuperOrca from THIS website.
>     Install it by spamming next next next ok a few times.
>     Open SuperOrca
>     File -> Open -> Select the LibreOffice MSI you downloaded previously.
>     Click on Tools -> Summary Information…
>     In the field called “Languages”, remove all the numbers in there EXCEPT 1033.
>     Now, click on Apply.
>     Now click on File-> Save as, save it to whatever folder you want

## Deploying printer

Make sure you have a printer installed on one computer.
1. Server manager > print management 

    Open Print Management.

    In the left pane, click Print Servers, click the applicable print server, and click Printers.

    In the center pane, right-click the applicable printer, and then click Deploy with Group Policy.

    In the Deploy with Group Policy dialog box, click Browse, and then choose or create a new GPO for storing the printer connections.

    Click OK.

    Specify whether to deploy the printer connections to users, or to computers:

    Click Add.

    Repeat steps 3 through 6 to add the printer connection setting to another GPO, if necessary.

    Click OK.

## Getting .wim files from esd

open CMD and type dism /Get-WimInfo /WimFile:install.esd

Get the index number and type in the next command.

dism /export-image /SourceImageFile:install.esd /SourceIndex:8 /DestinationImageFile:install.wim /Compress:max /CheckIntegrity

##PXE
66 hostname $server
67 boot\x64\wdsmgfw.efi