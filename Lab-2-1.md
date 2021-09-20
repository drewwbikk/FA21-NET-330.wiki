# Lab 2-1 Subnet Design

> 💡 Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in

`enable` | Enters Privileged EXEC mode from User EXEC

`configure terminal` | Enter Global Configuration from Privileged EXEC mode

`exit` | Exit whatever mode or configuration user is currently in.

You can use Up and Down arrows to go through recently typed commands. 

Typing a question mark `?` will show what options you can type in the current mode or to complete a command. 

Using the Tab key will autocomplete a command or option.

> 💡 Commands to create VLANS on switch

```
enable
vlan database
vlan VLAN_NUM name VLAN_NAME
```

> 💡 Setting access and trunk ports on switch

```
enable
config terminal
interface range FastEthernet 0/x
switchport access/trunk vlan z
```

> 💡 Configure interfaces in "ranges"

```
enable
config terminal
interface range FastEthernet 0/x-y
switchport access vlan z
```

> 💡 Routing VLANS on Layer 3 Switch

```
enable
config terminal
ip routing (turns on routing)
interface vlan <NUMBER>
ip address <IP> <SUBNET MASK>
```