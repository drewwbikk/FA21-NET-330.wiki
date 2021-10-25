## BGP Configuration Steps

* Define Router Instance
    * `router bgp AS_Number`
    * Ex: `router bgp 1010`

* Identify Peers
    * `neighbor IP_Of_Neighbor remote-as Neighbor_AS_Number`
    * All Neighboring networks need this configuration.
    * Ex: `neighbor 192.168.2.2 remote-as 3033` & `neighbor 192.168.1.2 remote-as 2054` (for two neighbors)

* Advertise Networks
    * `network Network_Address mask Network_Mask`
    * All connected networks need this configuration. (If there's a cable coming from the router, advertise the network)
    * Ex: `network 192.168.2.0 mask 255.255.255.252` & `network 192.168.1.0 mask 255.255.255.252` (for two connected networks)

* For networks with OSPF
    * On the router, be sure to route for default gateway (`ip route 0.0.0.0 0.0.0.0 ISP_GATEWAY`)
    * In OSPF config: `default-information originate` This sends default routes to other routers in the area
    * In BGP config: `redistribute ospf INSTANCE_NUMBER` This will update BGP config to advertise internal OSPF networks