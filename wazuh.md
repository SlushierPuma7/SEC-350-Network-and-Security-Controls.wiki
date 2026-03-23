Wazuh is a new ubuntu server that is located on the mgmt network and is replacing log as the logging server.

# Lab 03 || Segmentation
To begin with, as with every new system, a new admin user needs to be created, hostname changed, and network configured. As this is an Ubuntu machine,the network config file is located in /etc/netplan and is a yaml file.
```
#/etc/netplan/____.yaml
  network:
     version: 2
     renderer: networkd
     ethernets:
       eth0:
         addresses:
           - 172.16.200.10/28
         routes:
           - to: default
             via: 172.16.200.2
         nameservers:
           addresses: 172.16.200.2
         dhcp4: false

#need to apply changes
Sudo netplan apply
```
This is all that is done for this lab, it was really just the base setup of the vm so that we can jump straight into the configuration of the machine in the next lab.