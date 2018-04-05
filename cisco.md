## show interface

sh ip interface brief

## set switch ip address

S1 conf t -> ip name-server $ip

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

## ip helper for vlan and static routing

switch

S1(config)#interface vlan 10

ip helper-address $ip

router

ip route $sourceip $netmask $destinationip

Since the router doesnt know about the switches vlans we will route them. For example vlan 10 is 10.1.10.0 and the switches ip is 10.1.1.1. So for the router we create this rule `ip route 10.1.10.0 255.255.255.0 10.1.1.1`. Same for the other vlans if the switch has more than one.

## OSPF setup

this lesson requires 3 router which are connected to subnets 10.1.1.4/30 and 10.1.1.8/30. 

R1 -> router ospf 1 -> network 10.1.1.4 0.0.0.3 area 0 

R2 -> router ospf 1 -> network 10.1.1.4 0.0.0.3 area 0 and network 10.1.1.8 0.0.0.3 area 0

R3 -> router ospf 1 -> network 10.1.1.8 0.0.0.3 area 0

## Switch create vlan

S1 -> vlan 10 -> name $name -> vlan 20 -> name $name

S1 -> vtp domain $name

S1 -> interface range fastethernet f0/1-15 -> switchport mode trunk

S2 -> vtp mode client

S2 -> interface range fastethernet f0/15-20 -> switchport mode access -> switchport access vlan 10

S2 -> interface range fastethernet f0/10-14 -> switchport mode access -> switchport access vlan 20

