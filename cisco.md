## saving configuration

en > copy running-config startup-config

## configuring telnet

en > config t > line vty 0 4 > login > password $password > exec-timeout 15 0 (15 minutes 0 seconds)
 
## set hostname

enable -> config t -> hostname $name

## set ip on gigabit ethernet 0/0

enable -> config t > interface gigabitethernet 0/0 > ip address $ip $netmask > no shutdown

## set password and encrypt it

en > config t > enable password $password > service password-encryption

## set console password

en > conf t > console line 0 > password $password
