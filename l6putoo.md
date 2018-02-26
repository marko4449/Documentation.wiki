changing cobbler password

htdigest /etc/cobbler/users.digest "Cobbler" cobbler

if there is an error with cobbler check for example syslinux cant be found in folder x then find where it really is and copy the contents 

cp /usr/share/syslinux/* /usr/lib/syslinux/