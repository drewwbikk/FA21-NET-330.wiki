# Lab 2-1 Subnet Design

> 💡 Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in

`enable`

`configure terminal`

`exit`

> 💡 Commands to create VLANS on switch

```
enable
vlan database
vlan VLAN_NUM name VLAN_NAME
```

> 💡 Setting access and trunk ports on switch

```
interface range FastEthernet 0/x
switchport access vlan x
```

> 💡 Configure interfaces in "ranges"

```
interface range FastEthernet 0/x-y
switchport access vlan x
```