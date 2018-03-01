changing cobbler password

htdigest /etc/cobbler/users.digest "Cobbler" cobbler

if there is an error with cobbler check for example syslinux cant be found in folder x then find where it really is and copy the contents 

cp /usr/share/syslinux/* /usr/lib/syslinux/

distro add

cobbler distro add --name=Centos7 --kernel=/mnt/iso/images/pxeboot/vmlinuz --initrd=/mnt/iso/images/pxeboot/initrd.img

adding an iso the simple way

cobbler import --path=/mnt/ --name=CentOS_6.5