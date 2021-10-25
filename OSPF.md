## OSPF Configuration Steps

1. Create an OSPF instance: The process ID specific to that router
    * `#(config) router ospf instance_number (usually just 1)`
    * **Do not confuse “instance” and “area”**
        * **Instance**: A router can have multiple OSPF processes running. Imagine a router connecting two totally different organizations and configuring OSPF for both
        * **Area**: Must be the same among all routers that need to share info within a particular instance
2. Add all of the Directly Connected Networks on that router
    * Network address with **wildcard mask** and **area #**
    * `#(config-router) network 192.168.3.0 0.0.0.255 area 0`

* To disable OSPF
    * Useful if OSPF needs to be reconfigured
    * `#(config) no router OSPF instance_number`