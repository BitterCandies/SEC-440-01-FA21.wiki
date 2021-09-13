# Journal
## 09/06/2021
* Configured VyOS1- IP Addresses added, admin user Tao created, hostname changed, gateway and DNS set to 10.0.17.2
* Configured VYyOS2- IP Addresses added, admin user Tao created, hostname changed, gateway and DNS set to 10.0.17.2
* Configured Xubuntu-WAN - IP Address added, admin user Tao created, deleted champuser, hostname changed, gateway and DNS set to 10.0.17.2
* Configured Xubuntu-LAN - IP Address added, admin user Tao created, deleted champuser, hostname changed, gateway and DNS set to 10.0.5.2 (Later changed to 5.1 when the redundant gateway IP was configured)
* Configured web01 - IP address added, admin user Tao created, hostname changed, gateway and DNS set to 10.0.5.2 (Later changed to 5.1 when the redundant gateway IP was configured)
## 09/11/2021
* Configured the redundant virtual address for the WAN interfaces of VyOS1 and VYyOS2
* Configured the redundant virtual address for the LAN gateway interfaces of VyOS1 and VYyOS2
* Redundant WAN interface is now set to port forward HTTP and SSH to Web01's LAN
* Edited sshd.conf to disallow root login via SSH on Web01
### The Problem
I couldn't figure out how to actually connect LAN to the internet. Web01 and Xubuntu-LAN were both able to ping 10.0.5.1, 5.2, 5.3, 10.0.17.27, 17.87, and 17.117. They are not able to ping 10.0.17.2 ATM. Because of this, I've been unable to configure MFA on Web01 since it requires downloading things from the internet.
# Inventory