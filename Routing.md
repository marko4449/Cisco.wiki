# Basic commands

## adding static route

en -> conf t -> ip route $ip $subnetmask $nexthopip

## shows ip routes

en -> sh ip route

## show ip protocols 

en -> sh ip protocols

## show rip database

en -> sh ip rip database

## default route

en -> conf t -> route $routingprotocol -> default-information originate

## passive interface

en -> conf t -> route $routingprotocol -> passive-interface $int

# OSPF

# adding area range

en -> conf t -> router ospf 1 -> network 10.0.0.0 0.0.255.255 area 1

area 1 range 10.0.0.0 255.255.0.0