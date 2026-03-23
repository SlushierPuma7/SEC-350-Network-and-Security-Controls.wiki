A new firewall for the management subnet has been introduced and is also vyos.

# Lab 03 || Segmentation
The initial setup of the Firewall needs to take place before powering it on. The firewall needs to ethernet ports, one for LAN and one for MGMT. Following this, the hostname and interface descriptions and addresses need to be configured:
```
#Hostname
set system host-name <hostname>

#Ethernet description and addresses
set interfaces ethernet ethx description <description>
set interfaces ethernet ethx address x.x.x.x/xx
commit
save
```
Next, the gateway next-hop and name server should be set to fw01's LAN interface. Plus dns forwarding needs to be set so that requests are allowed from the management subnet and management interface.
```
#Gateway next hop and name server
set protocols static route 0.0.0.0/0 next hop 172.16.150.2
set system name-server 172.16.150.2


#dns forwarding
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
```
Lastly, RIP needs to be enabled on the LAN interface and advertise the MGMT network
```
set protocols rip interface eth0
#share routes to the management entwork
set protocols rip network 172.16.200.0/28
```