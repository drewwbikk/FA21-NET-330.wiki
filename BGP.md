## BGP Configuration Steps

* Define Router Instance
    * `#(config) router bgp AS_Number`
    * Ex: `#(config) router bgp 1010`

* Identify Peers
    * `#(config-router) neighbor IP_Of_Neighbor remote-as Neighbor_AS_Number`
    * All Neighboring networks need this configuration.
    * Ex: `#(config-router) neighbor 192.168.2.2 remote-as 3033` & `#(config-router) neighbor 192.168.1.2 remote-as 2054` (for two neighbors)

* Advertise Networks
    * `#(config-router) network Network_Address mask Network_Mask`
    * All connected networks need this configuration. (If there's a cable coming from the router, advertise the network)
    * Ex: `#(config-router) network 192.168.2.0 mask 255.255.255.252` & `#(config-router) network 192.168.1.0 mask 255.255.255.252` (for two connected networks)

* For networks with OSPF
    * On the router, be sure to route for default gateway (`#(config) ip route 0.0.0.0 0.0.0.0 ISP_GATEWAY`)
    * In OSPF config: `#(config-router) default-information originate` This sends default routes to other routers in the area
    * In BGP config: `#(config-router) redistribute ospf INSTANCE_NUMBER` This will update BGP config to advertise internal OSPF networks