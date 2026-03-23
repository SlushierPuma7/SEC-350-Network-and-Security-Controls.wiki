web01 is being used at the web server.
# Lab01 || Routing and DMZ

What was done during the lab:\
For this lab, basic network and system configuration was done. New user added, passwords changed, hostname changed, new user added to a group, network configuration, and services installed. HTTPD was installed since it wasn't already. httpd is the service that is being used to operate the web server. Also, there was some firewall configuration that needed to be done to allow traffic through certain ports. Additionally, a test was conducted to see if log01, the log server, was receiving traffic from web01.

We started off by making sure the interface was set to the right zone, the DMZ. Next was some basic configuration setting up the hostname, sudo user, and network configuration:

```
#Command to change the hostname of the machine
hostnamectl set-hostname <enter hostname>

#Command to add a new user
adduser <username>

#Command to change the password of a user
passwd <username>

#Command to assign a user to a group
usermod -aG <group> <username>

#Command to open a GUI to change the network configuration
nmtui
```

Following the initial configuration of the web server, we configured NAT and DNS forwarding on fw01 for web01. Then httpd <web server> was installed if it wasn't already and make sure it was enabled at bootup and started:

```
#Command to run installations on Rocky Linux. If you are installing multiple things, add a space in between to install them in one go.
sudo dnf install <what you are installing>

#Command to manage services. 
systemctl <enable, disable, start, stop> <service>
```

Additionally, the firewall needed to be configured to allow ports 870 and 514 TCP and the services http/https through the firewall:
```
#Command to change firewall rules and configuration
sudo firewall-cmd --permanent --add-port=<80/514>/TCP
Sudo firewall-cmd --permanet --add-service=<htt/https>
sudo firewall-cmd --reload or restart
```
Finally, we checked for connectivity by navigating to the web server from rw01 and ran a test to see if log was, well, receiving logs.

# Lab 02 || Timezone & Logging
Same thing as rw01, the rsyslog.conf file needs to be edited to change the timezone/offset information to show more fidelity. Next, the client config for rsyslog needs to be changed so that authentication events are forwarded to the log server. A frowarding rule needs to be added to rsyslog.conf:
```
#Forwarding rule
auth,authpriv.*    @@192.168.1.50:514 (Your IP and port)
```
To test this, ssh into web01 from rw01 and make sure to fail the password attempt a few times. This is also stated in rw01.

# Lab 03 || Segmentation
Only thing done was removing the rsyslog configrations from /etc/ryslog.d since log01 is no more.