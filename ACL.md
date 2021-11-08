## Commands to configure Standard and Extended ACLs

### Standard Access-Lists

To create a standard access-list:
```
Router(config)#ip access-list standard <NAME_OF_LIST>
```

Add permit/deny rules:

```
Router(config-std-nacl)#permit <IP_ADDRESS> <WILDCARD_MASK>
Router(config-std-nacl)#deny <IP_ADDRESS> <WILDCARD_MASK>
```

Apply the access-list to an interface (in or out)

```
Router(config)#interface <INTERFACE>
Router(config-if)#ip access-group <NAME_OF_LIST> <in/out>
```

### Extended Access-Lists

To create an extended access-list:
```
Router(config)#ip access-list extended <NAME_OF_LIST>
```

Add permit/deny rules:

```
Router(config-ext-nacl)#permit <PROTOCOL> <SOURCE_IP_ADDRESS> <WILDCARD_MASK> <DEST_IP_ADDRESS> <WILDCARD_MASK> [PORT]
Router(config-ext-nacl)#deny <PROTOCOL> <SOURCE_IP_ADDRESS> <WILDCARD_MASK> <DEST_IP_ADDRESS> <WILDCARD_MASK> [PORT]

Router(config-ext-nacl)#permit <PROTOCOL> host <SOURCE_IP_ADDRESS> host <DEST_IP_ADDRESS> [PORT]
Router(config-ext-nacl)#deny <PROTOCOL> host <SOURCE_IP_ADDRESS> <DEST_IP_ADDRESS> <WILDCARD_MASK> [PORT]
```

Apply the access-list to an interface (in or out)

```
Router(config)#interface <INTERFACE>
Router(config-if)#ip access-group <NAME_OF_LIST> in/out
```

## Issue uncovered - troubleshooting steps and commands

Rules are applied in order. There is no way to change the order after the fact. Therefore, if you mess up the order, you must delete the list and start over. 

To delete an access-list:

Use `no` in front of both the creation and application commands to delete the access list and un-apply it from the interface.

Ex:

```
Router(config-if)#no ip acccess-group <NAME_OF_LIST> in/out

Router(config)#no ip access-list <standard/extended> <NAME_OF_LIST>
```

There is a hidden "deny all" rule by default on all access-lists at the bottom. If you need to deny some traffic and permit all traffic, use a `permit any` at the end of the access-list.

Ex Standard:

```
Router(config-std-nacl)#permit any
```

Ex Extended:

```
Router(config-ext-nacl)#permit ip any any
```

Think carefully about INs and OUTs (packet flow). IN is entering the interface, OUT is leaving the interface. 