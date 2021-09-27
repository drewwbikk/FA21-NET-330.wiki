## Setting NAT interfaces

The key commands to set NAT interfaces is `ip nat outside` and `ip nat inside`. The 'outside' port(s) are those that traffic to and from outside the network will flow through. The 'inside' port(s) are those that traffic to and from devices inside the network will flow through. 

Example:
```
Router(config)#interface fastEthernet 0/0
Router(config-if)#ip nat inside
Router(config-if)#exit
Router(config)#interface serial 0/0/0
Router(config-if)#ip nat outside
Router(config-if)#exit
```

## Commands for Static NAT with example

```
Router(config)#ip nat inside source static <inside IP> <outside IP>
```

Example:
```
Router(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```