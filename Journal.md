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
* Installed the MFA. It took a bit to properly configure it. [This](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7) is the guide I used. This was for web01, web02 not included.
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
* Configured VyOS1 to take OPT 10.0.6.2 as an ip for eth2. This includes adding 6.0 as a masquerade nat source rule 12 and adding it as an allow-from and listen-address for dns forwarding. 
* Configured ha01 by adding admin user tao and edited 00-installer-config.yaml to add the network configurations. Then used `netplan apply` to apply these configurations. Changed the hostname as well.
* Configured VyOS2 and ha02 the exact same as their respective twins (with respective changes).
* Configured VyOS1 and VyOS2 for 6.0 gateway redundancy.
* Configured ha01 and ha02 for 6.0 redundancy via keepalived.
* Configured ha01 and ha02 for load-balancing for web01 and web02 via Nginx.
### Configuration Files for the HA0# Machines
* [IP Netplan Configuration](https://github.com/BitterCandies/SEC-440-01-FA21/blob/main/00-installer-config.yaml)
* [KeepAliveD Configuration](https://github.com/BitterCandies/SEC-440-01-FA21/blob/main/keepalived.conf)
* [Nginx Load-Balancer Configuration](https://github.com/BitterCandies/SEC-440-01-FA21/blob/main/load-balancer.conf)
### The following links were used to guide me in this process
* [How to Use the Netplan Networking Configuration Tool on Linux](https://www.linux.com/topic/distributions/how-use-netplan-network-configuration-tool-linux/)
* [Using the History Command](https://mediatemple.net/community/products/dv/204404624/using-the-history-command) (This one was just useful to make sure I was keeping track of the progress between Ha01 and Ha02)
* [How to Setup IP Failover with KeepAlived on Ubuntu & Debian](https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/)
* [How to configure load balancing using Nginx](https://upcloud.com/community/tutorials/configure-load-balancing-nginx/)
* ["http" directive is not allowed here](https://stackoverflow.com/questions/43643829/nginx-emerg-http-directive-is-not-allowed-here-in-etc-nginx-sites-enabled) (I ran into a problem while restarting Nginx following the other instructions. It was because the nginx.conf already contains the http stuff, which already points to conf.d. This meant that the code would end up being)
```
http {
   http {
      foo
   }
}
```
So it just helped me figure it out.

## 10/04/2021
* Configured u1, u2, and u3. Gave all of them respective hostnames, LAN IPs, admin user tao, and deleted champuser. (adduser)
* Accidentally thought that 5.0/24 wouldn't need nat masquerading, but it does. Corrected that.
* Snapshots were created at the time for u1, u2, and u3.

## 11/18/2021
* Renamed the HA machines, web machines, u# machines and vyos2 to delete them (for now).
* Updated the VyOS1 configuration to reflect the loss of VyOS2 and any redundancy or forwarding settings.
* Updated any respective vms that I'm keeping to reflect the loss and update of VyOS2 and VyOS1.
* Configured Rocky01 to have its ip address, gateway, dns, custom host-name, and a personal admin user (tao).
* Installed nginx with guidance from [this](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-centos-7).
* Rocky01 had the same problem as web01 and web02. I used `systemctl restart NetworkManager` because Rhel 8/CentOS 8 do not have the normal Network.service. 
* Then I used `ifup ens192` which returned with Connection successfully activated. I wasn't sure what that meant, and still am not but I got it to connect to the internet.
* As such, the VyOS Configuration on the wiki and the inventory have both been updated to reflect the new inventory.

## 11/22/2021
* Started the wireguard lab, which included following the lab instructions in the sample documentation. This took a step by step of going through the AWS website. 
* The connection between 101.1 and 101.2 has been iffy at best, and I'm unsure what is causing the problem but sometimes they can't ping each other and sometimes they can. I initially thought I simply had to repeat the 

`ip link set wg0 up` 

on both machines, or maybe the 

`wg set wg0 peer [publickey] allowed-ips [ip] endpoint [ip:port]` 

command that it says to do to configure the boxes as each other's peers. I have not found a conclusion as to whether repeating those commands helps with the possible connection issues. 

Besides that, the commands are as follows:

For both machines:

```
sudo apt-get update
sudo apt-get install wireguard
sudo -i
cd /etc/wireguard
umask 077; wg genkey | tee privatekey | wg pubkey > publickey
```

On AWS specifically:
```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key [privatekey]
wg set wg0 listen-port 51900
ip link set wg0 up
```

It's the same for xubuntu-lan except the ip is 10.0.101.2 and the privatekey is xubuntu-lan's privatekey.

On AWS:

`wg set wg0 peer [xubuntu-lan publickey] allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900`

On xubuntu-lan:

`wg set wg0 peer [AWS publickey] allowed-ips 10.0.101.1/32 endpoint ec2-3-93-197-229.compute-1.amazonaws.com:51900`

Then I added a UDP 51900 inbound security rule and saved the configurations for AWS and xubuntu-lan.

The final wg0.conf files looked like this:

![wireguard](https://github.com/BitterCandies/SEC-440-01-FA21/blob/main/wireguardlab.jpg)

I had added the 10.0.6.0/24 to AWS so that it could reach rocky01, and also the PostUp/PostDown rules for both AWS and xubuntu-lan so that xubuntu-lan could forward rocky01 (and thus AWS would reach rocky01 through xubuntu-lan).

I also turned on forwarding in xubuntu-lan by using

```
sysctl -w net.ipv4.ip_forward=1
sysctl -p
```

I was able to check that it maintained the '1' by using `sysctl -n net.ipv4.ip_forward`.

## 11/29/2021
* I had encountered the connection issue when attempting the Connectivity Test of ssh'ing from AWS to the xubuntu-lan box, but it appeared to magically fix itself as I re-checked the wg0.conf's and the other commands that I input before the test. I was successful also in the xubuntu-lan to aws-peer arbitrary port connection. I am now struggling more with the xubuntu-lan forwarding of rocky1. The instructions are less clear for this only because it says:

* "on xubuntu-lan create a post up and down rules" and then it says what to input. However, checking the final wg0.conf's shows that the rules should also be on the aws-peer. It should just say "on both boxes" if it's supposed to be on both boxes.
* I found a little mistake in aws's wg0.conf but that didn't fix the problem.

### Mini 12/09/2021 Update
* Devin looked at the wg0.conf's with me and neither of us found any problems with any of the things, but aws still couldn't curl rocky1, he simply allowed me to skip that.

## 12/09/2021
* I took a break from the Wireguard Lab to do the SELinux Deep Dive Lab.
* I learned about SELinux users, roles, and types (shown as, for example, `unconfined_u:object_r:user_home_dir_t:s0`). U for user, r for role, and t for type.
* There are also Process Contexts. User and Role are the same, but types for processes are actually called domains (still referred to with a t, however). i.e. `httpd_t`.
* `ls -lZ` can show the SELinux Contexts for a directory.
* `ps -efZ` can show SELinux Process Contexts.
* Copying a file to another location will change the file's SELinux Type appropriately. Moving a file will maintain its original Type.
* `restorecon` may be able to change the SELinux Type to the proper type (in the lab, this was used to change userhost.txt's user_home_t Type to httpd_sys_content_t.
* One deliverable required being able to connect to an html file in a user's home directory via a web browser. 
* This required the following steps:
* `[user@box]$ cd /home/user/` > `[user@box]$ mkdir public_html`
* `[user@box]$ echo 'hello' > public_html/index.html`
* `[root@box]$ chmod 711 /home/user`
* `[root@box]$ chmod 755 /home/user/public_html`
* `[root@box]$ vi /etc/httpd/conf.d/userdir.conf` > edit `UserDir disabled` change to `UserDir enabled` > uncomment `UserDir public_html`
* `[root@box]$ setsebool httpd_enable_homedirs on -P`
* `[root@box]$ semanage fcontext -a -t httpd_sys_content_t -s unconfined_u /home/user/public_html`
* `[root@box]$ semanage fcontext -a -t httpd_sys_content_t -s unconfined_u /home/user/public_html/index.html`
* `[root@box]$ restorecon -R -v -F /home/user`
* From Xubuntu-Lan, on a web browser, access **http://10.0.6.100:8080/~user**

* The most important takeaways in general from this lab are the SELinux commands that were learned.

`getsebool` allows one to see the boolean settings (i.e. httpd_enable_homedirs). One can change them to on/off and then add `-P` if they want it to be permanent (on reboot).

`setsebool [boolean setting] [on/off]` is the command to change them (i.e. `setsebool httpd_enable_homedirs on -P`).

`semanage fcontext -a -t [SELinux Type] [path]` allows one to change the SELinux Type of a directory/file's context. Adding `-s [SELinux User]` changes the SELinux User in addition to the type. (i.e. `-t httpd_sys_content_t -s unconfined_u /home/user/public_html`.

`restorecon -v [path]` updates the contexts if the admin has changed any. Adding `-R` does it recursively and adding `-F` forces the change.

`semanage port -l` lists the ports and their SELinux contexts (i.e. `semanage port -l | grep ssh`). 

`semanage port -a -t [port context] -p [protocol] [number]` changes the context for a port, but only adds the port number on top of the default. (i.e. `semanage port -a -t ssh_port_t -p tcp 2222` changes the `ssh_port_t` to `tcp 2222,22` because the default is already 22.

`semanage login -l` lists all of the users and their mapped SELinux user.

`semanage login -a -s [SELinux user] [Linux user]` changes a user's mapped SELinux user (i.e. `semanage login -a -s guest_u guestuser` the result would be `guest_u:guest_r:guest_t:s0`). 

`setsebool guest_exec_content off -P` is a version of `setsebool` that will stop SELinux user 'guest_u' from executing content.

Or, for example, changing a user account that is a sudo user to a 'user_u' via `semanage login -a -s user_u user` will automatically stop that sudo user from being able to use 'su'.

## 12/12/2021
* I started and finished the Federated Identity lab. It was surprisingly confusing, but only because it seemed a little bit out of order? Either way, the first step was setting up the Flask venv on xubuntu-lan. 

```
$ sudo apt update
$ sudo apt install -y build-essential python3-pip libffi-dev python3-dev python3-setuptools libssl-dev
$ sudo apt install python3.8-venv
$ mkdir oauth-lab
$ cd oauth-lab/
$ python3 -m venv venv
$ source venv/bin/activate
$ pip3 install wheel
$ vi requirements.txt
```

[Requirements.txt](https://github.com/BitterCandies/SEC-440-01-FA21/tree/main/oauth-lab/requirements.txt):
```
requests==2.21.0
Flask==1.0.2
oauthlib==3.0.1
requests_oauthlib
pyOpenSSL==19.0.0
Flask-Login==0.4.1
```

`$ pip3 install -r requirements.txt`

Once that is done, go to Github > Settings > Developer Settings > OAuth Apps > Create a new OAuth App

Fill in the Application name (for xubuntu-lan, I named mine oauth-f21-tao-dev), the Homepage URL (https://127.0.0.1:5000), and the Authorization callback URL (https://127.0.0.1:5000/callback).

Generate a new Client Secret. MAKE SURE YOU WRITE IT DOWN OR SAVE IT SOMEWHERE, YOU CAN'T SEE IT AGAIN ONCE YOU'RE DONE WITH EVERYTHING.

After that, on xubuntu-lan, in the oauth-lab directory, create the directory 'source'. Inside [Source](https://github.com/BitterCandies/SEC-440-01-FA21/tree/main/oauth-lab/source) are the most important files, [app.py](https://github.com/BitterCandies/SEC-440-01-FA21/tree/main/oauth-lab/source/app.py) and creds.json. creds.json can't be shared on here, but I'll put in the example that Devin had:

```
{
   "client_id": "potato"
   "client_secret": "carrot"
   "authorization_base_url": "https://github.com/login/oauth/authorize",
   "token_url": "https://github.com/login/oauth/access_token"
}
```

Replace potato with the client_id from the OAuth App that you created for xubuntu-lan (the development app). Replace carrot with the client_secret. If you did not save it the first time, you'll have to delete the old one and remake it, this time saving it so you can enter it into creds.json.

Now do `$ python3 app.py`. It should start hosting something. On a private Firefox browser, use the Homepage URL that you set earlier in the OAuth App. This should just be "https://127.0.0.1:5000". It will request a github login (with or without 2FA). Once you're logged in, it should show the proper profile text information. 

As for AWS Peer, create a new Ubuntu 20.04 instance with default everything and the free version t2 micro. Save the ec2-blahblahblah-compute-1.amazonaws.com information. In the security group, add custom TCP 5000 for the Inbound rules. On xubuntu-lan, ssh to the new AWS box. Everything that  you did for the xubuntu-lan box, do now for the AWS box. There are only two changes to make. In app.py, the last line of the file says `app.run(ssl_context="adhoc")`. Change it to instead say `app.run(ssl_context="adhoc", host="0.0.0.0")`. Additionally, when creating the OAuth App for AWS, change the Homepage URL and Authorization Callback URL to `https://ec2-blahblahblah-compute-1.amazonaws.com:5000` (add the `/callback` respectively). This way when you host app.py and access the Firefox page from xubuntu-lan, you'll be using the ec2 information and it will properly connect.

I probably missed something but this is all I can think of. I had a surprising problem trying to push my github repo from xubuntu-lan because github doesn't take password authorization. This meant that I had to login to github on firefox on xubuntu-lan and create a personal access token from Settings > Developer Settings > Personal Access Tokens > New Token. I copied the token and pasted it into the 'password' portion of the credentials for pushing the github repo changes.

* I also did the Kerberos Lab today.

## 12/13/2021
* I started and finished the Windows Admin Center lab. There's not much to say on it. I downloaded the file on mgmt01, used the fileshare to get it onto fs01, and then installed it and added the servers and pcs (fs01, mgmt01, and wks01). To get Active Directory and DNS, I went to the settings (gear icon) and then extensions, and then I installed the 2 extensions for those services. To try to get it to connect to wks01, I tried to enable the remote desktop and also the Windows Remote Management firewall rules on wks01, but that didn't help?
* I needed to enable psremoting via powershell (run as admin) `Enable-PSRemoting`.
* then I needed to log back in with the proper credentials (TAO\tao-adm specifically and then my password)
* And then after that I needed to connect to wks01 and go to settings to change the remote desktop settings so it would allow connections.
* As for how I feel about Windows Admin Center, I don't really care for it. It doesn't seem any more secure, and if anything, it has the potential to be worse. I can understand the convenience but convenience can come at a cost.