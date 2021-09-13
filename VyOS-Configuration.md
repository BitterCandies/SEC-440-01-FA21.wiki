The following is about the same for both VyOS configurations because of redundancy requiring consistency across the two. This is the configuration for VyOS1 specifically.

```
set system host-name tao-vyos01
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
set interfaces ethernet eth0 address 10.0.17.27/24
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth1 description LAN
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
set nat destination rule 10 description "PortForw HTTP from WAN to Web01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 12 description "PortForw SSH from WAN to Web01"
set nat destination rule 12 destination port 22
set nat destination rule 12 inbound-interface eth0
set nat destination rule 12 protocol tcp
set nat destination rule 12 translation address 10.0.5.100
set system login user tao
set system login user tao authentication plaintext-password {password}
set high-availability vrrp group wangroup17 interface eth0
set high-availability vrrp group wangroup17 virtual-address 10.0.17.117/24
set high-availability vrrp group wangroup17 vrid 167
set high-availability vrrp group wangroup17 priority 200
set high-availability vrrp group langroup17 interface eth1
set high-availability vrrp group langroup17 virtual-address 10.0.5.1/24
set high-availability vrrp group langroup17 vrid 176
set high-availability vrrp group langroup17 priority 200
```

| Network Adapter | Interface | Network | IP
|-|-|-|-|
| Network Adapter 1 | eth0 | WAN | 10.0.17.27
| Network Adapter 2 | eth1 | LAN | 10.0.5.2

The settings are different respectively for VyOS2.