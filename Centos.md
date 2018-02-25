## Changing an interface to automatically request a dynamic ip

vim /etc/sysconfig/network

> NETWORKING=yes

vim /etc/sysconfig/network-scripts/ifcfg-$device

> DEVICE=$device

> BOOTPROTO=dhcp

> ONBOOT=yes

## SElinux add exceptions

`getsebool -a to show all`

show all cobbler related

`getsebool -a | grep cobbler `

setsebool -P $boolvalue 1 ----> 0 for disable

-P ===> persistent across reboots 


