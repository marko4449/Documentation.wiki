changing cobbler password

htdigest /etc/cobbler/users.digest "Cobbler" cobbler

if there is an error with cobbler check for example syslinux cant be found in folder x then find where it really is and copy the contents 

cp /usr/share/syslinux/* /usr/lib/syslinux/

distro add

cobbler distro add --name=Centos7 --kernel=/mnt/iso/images/pxeboot/vmlinuz --initrd=/mnt/iso/images/pxeboot/initrd.img

adding an iso the simple way

cobbler import --path=/mnt/ --name=CentOS_6.5

## debian and ubuntu based

Firstly you have to replace initrd and linux files from the original ones if theres a cd rom error.

http://ftp.nl.debian.org/debian/dists/stretch/main/installer-amd64/current/images/netboot/

download netboot.tar.gz

### debian and ubuntu hostname force

If theres a problem with the hostname setup then go to /var/lib/tftpd/$file

and find the hostname line to change or otherwise go to webui system and set the hostname there.