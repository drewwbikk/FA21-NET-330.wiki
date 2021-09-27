## Tips for Packet Tracer

### Auto File Backup

Options -> Preferences -> Miscellaneous

Set Auto File Backup Interval to 1 Minute

Save the File. Auto backup doesn't start until the file is saved for the first time. 

### Enable Routing

When using routing on layer-3 switches or routers, don't forget to enable routing!! Use the command `ip routing` to enable routing.

### Cable Types

Use Copper Straight Through cables when connecting to end-devices, and Copper Cross Over Cables when connecting between network management devices like switches and routers.

### VLAN 1

Don't forget to use `no shutdown` on the default VLAN in order for it to stay "active."

### DHCP and DNS

If setting DNS up after DHCP, don't forget to add the DNS server address in DHCP pools. 