**New Current VyOS Configuration:**

```
set interfaces ethernet eth0 address 10.0.17.27/24
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 address 10.0.5.1/24
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 address 10.0.6.1/24
set interfaces ethernet eth2 description OPT

set nat destination rule 10 description "PortForward HTTP from WAN to OPT"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.6.100
set nat destination rule 10 translation port 80

set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
set nat source rule 12 outbound-interface eth0
set nat source rule 12 source address 10.0.6.0/24
set nat source rule 12 translation address masquerade

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding listen-address 10.0.17.27
set service dns forwarding listen-address 10.0.6.1
set service dns forwarding system

set service ssh listen-address 10.0.5.1

set system host-name tao-vyos01
set system name-server 10.0.17.2
set system login user tao
set system login user tao authentication plaintext-password {password}
```

The following is about the same for both VyOS configurations because of redundancy requiring consistency across the two. This is the **old** configuration for VyOS1 specifically.

```
set high-availability vrrp group wangroup17 interface eth0
set high-availability vrrp group wangroup17 priority 200
set high-availability vrrp group wangroup17 virtual-address 10.0.17.117/24
set high-availability vrrp group wangroup17 vrid 167
set high-availability vrrp group langroup17 interface eth1
set high-availability vrrp group wangroup17 priority 200
set high-availability vrrp group langroup17 virtual-address 10.0.5.1/24
set high-availability vrrp group langroup17 vrid 10
set high-availability vrrp group optgroup17 interface eth2
set high-availability vrrp group optgroup17 priority 200
set high-availability vrrp group optgroup17 virtual-address 10.0.6.1/24
set high-availability vrrp group optgroup17 vrid 20

delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
set interfaces ethernet eth0 address 10.0.17.27/24
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 address 10.0.6.2/24
set interfaces ethernet eth2 description OPT

set nat destination rule 10 description "PortForw HTTP from WAN to OPT"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.6.10
set nat destination rule 10 translation port 80
set nat destination rule 10 translation port 22

set nat destination rule 12 description "PortForw SSH from WAN to Web01"
set nat destination rule 12 destination port 22
set nat destination rule 12 inbound-interface eth0
set nat destination rule 12 protocol tcp
set nat destination rule 12 translation address 10.0.5.100

set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade

set nat source rule 12 outbound-interface eth0
set nat source rule 12 source address 10.0.6.0/24
set nat source rule 12 translation address masquerade

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.5.2
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding listen-address 10.0.17.27
set service dns forwarding listen-address 10.0.17.117
set service dns forwarding listen-address 10.0.6.2
set service dns forwarding listen-address 10.0.6.1

set service dns forwarding system
set service ssh listen-address 10.0.5.2
set system host-name tao-vyos01
set system name-server 10.0.17.2
set system login user tao
set system login user tao authentication plaintext-password {password}
```

| Network Adapter | Interface | Network | IP
|-|-|-|-|
| Network Adapter 1 | eth0 | WAN | 10.0.17.27
| Network Adapter 2 | eth1 | LAN | 10.0.5.2
| Network Adapter 3 | eth2 | OPT | 10.0.6.2

The settings are different respectively for VyOS2.