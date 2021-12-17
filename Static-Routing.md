# Individual command
```
ip route

Actual command for starting the route

destination_network_#[subnet_mask]

This is the first parameter. It specifies the destination network address. We need to provide subnet mask if we are using sub-network. Sub-networks are the smaller network created from one large network in subnetting. If we are not using sub-network then we can omit the subnet mask value. It will parse automatically.

IP_address_of_next_hop_neighbor / interface_to_exit

This parameter provides a way to reach the destination network. Both commands use separate way to assign this value. First command provides the IP address of next hop neighbor. It tells router that if it receives a packet for destination [that we set in previous parameter], forward that packet to this next hop neighbor IP address.

Second command also do the same job but in different way. It specifies exit interface instead of next hop IP address. It tells router that if it receives a packet for the destination specified by previous parameter then exits that packet from this interface. Device attached on other end of this interface will take care of the packet.
```

# Full Command
```
Router(config)# ip route destination_network_# [subnet_mask] IP_address_of_next_hop_neighbor
```

# Necessities
```
Say you had a router connected to several networks/routers with different addresses,use multiple routers
Router one is connected to Router 2 and Router 3
*ip route* 192.168.10.0 255.255.255.252 10.10.20.1
*ip route* 10.10.10.0 255.255.255.252 10.10.20.1
*ip route* 192.168.20.0 255.255.255.252 10.10.20.1