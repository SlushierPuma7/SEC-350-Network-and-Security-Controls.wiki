web01 is being used at the web server.
# Lab01 || Routing and DMZ
commands:
* hostname: command used to change the hostname of the system
* nmtui: command used to open up a GUI where network configuration can be done
* adduser: command used to add a new user
* usermod: command used to assign a user to a group
* passwd: command used to change the password of a user
* dnf install: command used to install services, tools, etc.
* Systemctl: command used to check the status, restart, start, and stop a service
* logger: command used in tandem with rsyslog to run a test
* firewall-cmd: command used to make changes to the firewall, be it adding or removing a port/service.

What was done during the lab:\
For this lab, basic network and system configuration was done. New user added, passwords changed, hostname changed, new user added to a group, network configuration, and services installed. HTTPD was installed since it wasn't already. httpd is the service that is being used to operate the web server. Also, there was some firewall configuration that needed to be done to allow traffic through certain ports. Additionally, a test was conducted to see if log01, the log server, was receiving traffic from web01.

We started off by making sure the interface was set to the right zone, the DMZ. Next was some basic configuration setting up the hostname, sudo user, and network configuration:
'''
# Command to change the hostname of the machine
hostnamectl set-hostname <enter hostname>

# Command to add a new user
adduser <username>

# Command to change the password of a user
passwd <username>

# Command to assign a user to a group
usermod -aG <group> <username>

# Command to open a GUI to change the network configuration
nmtui
'''
Following the initial configuration of the web server, we configured NAT and DNS forwarding on fw01 for web01. Then httpd <web server> was installed if it wasn't already and make sure it was enabled at bootup and started:
'''
# Command to run installations on Rocky Linux. If you are installing multiple things, add a space in between to install them in one go.
sudo dnf install <what you are installing>

# Command to manage services. 
systemctl <enable, disable, start, stop> <service>
'''
Finally, we checked for connectivity by navigating to the web server from rw01 and ran a test to see if log was, well, receiving logs.