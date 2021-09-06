# Lab 2-1 Subnet Design

> 💡 Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in

`enable` | Enters Privileged EXEC mode from User EXEC

`configure terminal` | Enter Global Configuration from Privileged EXEC mode

`exit` | Exit whatever mode or configuration user is currently in.

> 💡 Commands to create VLANS on switch

```
enable
vlan database
vlan VLAN_NUM name VLAN_NAME
```

> 💡 Setting access and trunk ports on switch

```
interface range FastEthernet 0/x
switchport access vlan z
```

> 💡 Configure interfaces in "ranges"

```
interface range FastEthernet 0/x-y
switchport access vlan z
```