## Configuring PAT

#### Configure Routing

Configure router interfaces.

Configure routing.

### Configure PAT:

Define "Inside" and "Outside" interfaces. See [[Static NAT]].

#### Create an Address Pool:

```
Router(config)#ip nat pool <pool_name> <public_ip_range_lower> <public_ip_range_higher> netmask <netmask>
```

For example, on a network with one public IP in the pool:

```
Router(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

For example, on a network with more than one public IP in the pool:

```
Router(config)#ip nat pool test 30.0.0.120 30.0.0.125 netmask 255.0.0.0
```

#### Create an access-list

This defines which internal IP address can use the public pool.

```
Router(config)#access-list <access_list_number> permit <network address to permit> <wildcard_mask>
```

Example:

```
Router(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```

#### Assign pool and access rule to interface

This tells the router that the access-list can be translated to the PAT IP from the pool when going from inside to outside. Overload states that the IP can be used by many (up to 64,000) clients.

```
Router(config)#ip nat inside source list <access_list_number> pool <pool_name> overload
```

Example:
```
Router(config)#ip nat inside source list 1 pool test overload
```

#### Verifying PAT

On the router, use the `sh ip nat translations` command. It shows how TCP ports are used to track connections inside the NAT table:

```
Router#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 30.0.0.120:1        192.168.0.7:1      20.0.0.2:1         20.0.0.2:1
icmp 30.0.0.120:2        192.168.0.7:2      20.0.0.2:2         20.0.0.2:2
icmp 30.0.0.120:3        192.168.0.7:3      20.0.0.2:3         20.0.0.2:3
icmp 30.0.0.120:4        192.168.0.7:4      20.0.0.2:4         20.0.0.2:4
```