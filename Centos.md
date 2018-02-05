## Changing an interface to automatically request a dynamic ip

> vim /etc/sysconfig/network

> NETWORKING=yes

> vim /etc/sysconfig/network-scripts/ifcfg-$device

> DEVICE=$device

> BOOTPROTO=dhcp

> ONBOOT=yes