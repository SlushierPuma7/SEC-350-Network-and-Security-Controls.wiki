MGMT01 is an is an ubuntu system for simplifying remote management

# Lab 02 || Timezones & Logging
First thing as always for a new machine is the base configuration of setting up hostname, new user, password, and network configuration. Ubuntu has a similar command structure to Linux, but does not have nmtui, so the network configurations are done by editing a file.

```
#The network config file is located in the file path before. Sometimes the name can differ, but it's always a yaml file here.
#/etc/netplan/____.yaml
  network:
     version: 2
     renderer: networkd
     ethernets:
       eth0:
         addresses:
           - 172.16.150.10/29
         routes:
           - to: default
             via: 172.16.150.2
         nameservers:
           addresses: 172.16.150.2
         dhcp4: false

#need to apply changes
Sudo netplan apply
```

Thats all that was done for this machine in this lab. The lab allowed for the deployment of the machine, and the initial setup and further uses will be made later.