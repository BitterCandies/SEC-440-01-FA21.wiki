### MACsec - Colton Hulce & Tao Zimmerman

[Demonstration Video](https://drive.google.com/file/d/1L_e__eaHkOHdfZD4XxqcgVskicSg0g-0/view?usp=sharing)

For the network privacy project, we chose to learn about MACsec and then implement it on two linux machines on the LAN network (Colton repurposed web01 and web02). MACsec is a protocol which utilizes a form of encryption (GCM-AES-128) to secure traffic within a network limited to those you have set up to communicate with within MACsec. 

One key aspect of MACsec, is that you have to have the MAC address of both machines. During the configuration, you add the other machine's MAC address to your MACsec network, generate keys, which then have to be entered manually onto both machines, and specify MACsec IP addresses. 

Once done, there will be a new network interface on each machine, which when there is communication on the MACsec network, will appear to other machines as “macsec frames” with the protocol “MACSEC”. This gives us an extra layer of security, encrypting network traffic occurring within the MACsec network to everyone that is not in the network. 

The only requirement for MACsec to work is for both of the boxes to be on the same subnet. In our case, 10.0.5.100 and 10.0.5.101.

### Configuration
Straight to the configuration, we first began by setting up MACsec interfaces on both boxes.

On Web01:

```
Web01# ip link show eth0
Web01# ip link add link eth0 macsec0 type macsec encrypt on
Web01# ip link show macsec0
Web01# ip macsec show
```

We also repeated those commands exactly for Web02. After that, we have to add receiving channels for both machines for each other.

```
Web01# ip macsec add macsec0 rx port 1 address [Web02 MAC address]
Web01# ip macsec show
```

We repeated those two commands for Web02, but instead inserting Web01’s MAC address into the command. After setting up the interface and the receive channels, we generated keys.

```
Web01# dd if=/dev/urandom count=16 bs=1 2>/dev/null | hexdump | cut -c 9- | tr -d ' \n'
```

This command was also repeated for Web02. After that, we then configured the keys on each respective machine.

```
Web01# ip macsec add macsec0 tx sa 0 pn 1 on key 00 [Web01 key]
```

That command would have the Web02 key on Web02. The next part is where they include each other’s keys and each other’s MAC addresses. On the first machine:

```
Web01# ip macsec add macsec0 rx port 1 address [Web02 MAC] sa 0 pn 1 on key 01 [Web02 key]
Web01# ip macsec show
```

And then the reverse for Web02. Finally, enable  the MACsec interfaces and add the IP addresses for both machines. In this case, we added 10.1.0.1 to Web01 and 10.1.0.2 to Web02.

```
Web01# ip link set macsec0 up
Web01# ip addr add 10.1.0.1/24 dev macsec0
```

`ip addr add 10.1.0.2/24 dev macsec0` for Web02.

The resulting effect could be seen from wireshark. Pings between web01 and web02 on their 5.10x ip addresses could be seen, but pings between their MACsec addresses simply returned with encrypted MACsec frames.