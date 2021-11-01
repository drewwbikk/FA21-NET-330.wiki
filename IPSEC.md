## Router Config

Be sure to configure `ip route 0.0.0.0 0.0.0.0 next_hop_ip` for default routes.

## IPSEC Site-to-Site Config

### 1. Identify traffic to send through tunnel with an access-list

From config mode, an access-list is needed to identify traffic that needs to be sent through the tunnel

```
R1(config)# access-list number permit ip src_net src_mask_wildcard dst_net dst_mask_wildcard 
```

* source network is source private network
* destination network is destination private network
* number can be any number **above 100** - used to identify the list when you assign to a VPN tunnel.

### 2. Configure IKE Phase 1 ISAKMP Policy on Champlain Router

Remember - IPsec site-to-site VPN's require parameters for 2 tunnels.  This first one is to set up for a secure key exchange - so that session keys can be securely set-up for the bulk data transfer in the second tunnel.

You will configure the crypto ISAKMP policy identified with the number "10" and the shared authentication key "AUTHKEY" . You will configure the encryption method, key exchange method, and DH method. Note: The highest DH group currently supported by Packet Tracer is group 5. In a production network, you would configure at least DH 14.

```
R1(config)# crypto isakmp policy 10
R1(config-isakmp)# encryption aes 256
R1(config-isakmp)# authentication pre-share
R1(config-isakmp)# group 5
R1(config-isakmp)# exit
R1(config)# crypto isakmp key AUTHKEY address public_ip_of_destination_network
```

### 3. Configure the IKE Phase 2 IPsec policy

This sets the parameters for the internal tunnel - the one that will transfer data between the two sites

a. Create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings:

```
R1(config)# crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
```

b. Create the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. We will use sequence number 10 and identify it as an ipsec-isakmp map.

```
R1(config)# crypto map VPN-MAP 10 ipsec-isakmp
R1(config-crypto-map)# description VPN connection to Middlebury
R1(config-crypto-map)# set peer pub_ip_middlebury_router
R1(config-crypto-map)# set transform-set VPN-SET
R1(config-crypto-map)# match address number_of_access-list_set_above
R1(config-crypto-map)# exit
```

### 4. Configure the "crypto map" on the outgoing interface

You can bind the "VPN-MAP" crypto map you created  to the outgoing  interface (likely FastEthernet 0/0 in our lab)

```
R1(config)# interface FastEthernet 0/0
R1(config-if)# crypto map VPN-MAP
```

The first side of the site-to-site VPN should be done now.

### Configure Other Router

Perform the same steps/commands on the other router - but make sure to change the address and other settings to reflect the reversed direction of the connection. 

### Verification

Use the following command to view whether the SA (security associations) are set up correctly in both directions:

```
R1# show crypto ipsec sa
```

Ping/generate traffic between the two networks in both directions. If the VPN is set up correctly, traffic will flow. 

The above command, if run again, should now show encrypted and decrypted packets in the stats. 