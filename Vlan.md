en -> conf t -> vlan 10 -> name $name

en -> conf t -> interface fastethernet 0/1
switchport mode access 
switchport access vlan 10

interface range fastethernet 0/3 - 5
swithcport mode access
switchport access vlan 10
