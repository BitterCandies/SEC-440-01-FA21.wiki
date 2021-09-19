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
### Problem #1
I couldn't figure out how to actually connect LAN to the internet. Web01 and Xubuntu-LAN were both able to ping 10.0.5.1, 5.2, 5.3, 10.0.17.27, 17.87, and 17.117. They are not able to ping 10.0.17.2 ATM. Because of this, I've been unable to configure MFA on Web01 since it requires downloading things from the internet.
## 09/12/2021
* I ended up figuring out the answer to problem #1 which was that I was still missing some configuration in my VyOS settings that did end up letting LAN reach the internet. The second problem was getting LAN to reach WAN.
## 09/13/2021
* This ended up being solved by simply doing `systemctl restart network` for Web01. Still no defined answer why it required that to happen, but it probably had something to do with editing the `firewall-cmd` or `nmtui`.
* Added 80/tcp, http, ssh, and 22/tcp to the web01 firewall permanently.
* Edited the VyOS configurations to include a little bit more and ensure connection between LAN, WAN, and the internet.
* Edited Web01's DNS Servers to include the base IPs for the redundant routers.
* Installed the MFA. It took a bit to properly configure it. [This](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7) is the guide I used.
### MFA on CentOS7
* Install the EPEL repo
* Install google-authenticator
* Go to the main user account (in this case tao) and, not in root, use the `google-authenticator` to set up. Say yes to the first prompt.
* I had to use the given link instead of scanning the QR Code to set up the google authenticator for this account.
* Yes, Yes, No, Yes.
* Edit `/etc/pam.d/sshd`. Add `auth required pam_google_authenticator.so` to the bottom of the file.
* Edit `/etc/ssh/sshd_config`. Find `ChallengeResponseAuthentication` and switch it from no to yes. 
* The source tells us to comment out a line in pam and then add one in ssh but that didn't work for me and these settings gave me the correct results.
* `systemctl restart sshd`.
* Test ssh.
## 09/18/2021
* Configured Web02 to have httpd, ip address, admin user tao, dns, gateway, hostname. Added http and 80/tcp to the firewall permanently. Similarly added multiple name servers of 5.1, 5.2, and 5.3. 
* Configured VyOS1 to take OPT 10.0.6.2 for an ip. This includes adding 6.0 as a masquerade nat source rule 12 and adding it as an allow-from and listen-address for dns forwarding. 
* Configured ha01 by adding admin user tao and edited 00-installer-config.yaml to add the network configurations found here. Then used `netplan apply` to apply these configurations. Changed the hostname as well.
* Configured VyOS2 and ha02 the exact same as their respective twins (with respective changes).
* Configured VyOS1 and VyOS2 for 6.0 gateway redundancy.
* Configured ha01 and ha02 for 6.0 redundancy via keepalived.
* Configured ha01 and ha02 for load-balancing for web01 and web02 via Nginx.

# NEEDS THE NETPLAN IP CONFIGURATION, NGINX LOAD-BALANCER CONFIGURATION, AND THE KEEPALIVED CONFIGURATION