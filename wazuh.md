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

# Lab 04 || Wazuh
This lab is specificall for the installation of Wazuh. But first, wazuh needs to be installed onto wazuh:
```
curl =sO https://packages.wazuh.com/4.3/wazuh-install.ssh && sudo bash ./wazuh-install.sh -a -i
```
This command installs the installation file onto wazuh and then runs the installation. -i ignores the minimum requirements. Make sure to take note of the password, you don't want to lose it. 

Now, login into wazuh through mgmt01 by going to the web browser and typing in wazuhs IP. Insert the username and password and navigate to the group screen and creat a new group called Linux. Find the agents screen and deploy a new agent with:
- RedHat/CentoS
- CentOS 6 or higher (onlyt works on rocky)
- x86_64
- (IP of machine being added)
- Linux

This will output a command that can be used to install wazuh client on the designated machine. It will also give you systemctl commands to start the wazuh agent. All thats left is to run the commands on the agent.