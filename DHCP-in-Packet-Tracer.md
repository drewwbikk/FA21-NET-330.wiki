## How to create pools

![image](https://user-images.githubusercontent.com/70914096/133112632-843a5efd-d816-423f-8449-e1b9e6799750.png)

* The **Default Gateway** is the Router/Default Gateway IP for the specific VLAN/subnet.

* The **Start IP Address** is the IP address you want the pool to start. 

* The **Maximum Number of Users** is the max amount of IPs that can be given out from the Start IP, automatically naming your End IP (Start IP + max users). 

* Click "Add" to add the serverPool.

A list of pools may look similar to the following: 

![image](https://user-images.githubusercontent.com/70914096/133113946-f49eda52-799e-4eb5-82cc-2c9a95334537.png)

## Working with serverPool

serverPool is the default pool and it cannot be removed. Using this for the administration/management VLAN/subnet is useful because it is the default pool.

When configuring serverPool, use "Save" instead of "Add," even when configuring for the first time. 

## Assigning IP helper addresses

An IP helper address is the IP address of the DHCP server that a router or layer 3 switch can forward DHCP packets to. To set this, use the `ip helper-address` command. To set this for a VLAN, do the following:

```
configure terminal
interface vlan <VLAN NUMBER>
ip helper-address <DHCP SERVER ADDRESS>
```

## Issues

For once, I actually didn't encounter an issue during the lab. Wow.