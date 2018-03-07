## show interface

sh ip interface brief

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

## typo clear

Router(config)# no ip domain-lookup 

## configure dhcp with excluded range

R1(config)#ip dhcp pool $name

R1(dhcp-config)#network 10.1.1.0 255.255.255.0

R1(dhcp-config)#default-router 10.1.1.1

R1(dhcp-config)#dns-server 10.1.1.1

R1(config)#ip dhcp excluded-address 10.1.1.1 10.1.1.100

## ip helper 

S1(config)#interface vlan 10

ip helper-address $ip

## static route

ip route $sourceip $netmask $destinationip