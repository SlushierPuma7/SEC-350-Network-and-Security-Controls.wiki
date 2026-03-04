log01 is the log server for this environment.
# Lab01 || Routing and DMZ
commands:
* hostname: command used to change the hostname
* adduser: command used to add a new user
* usermod: command used to assign a user to a group
* passwd: command used to change the password of a user
* nmtui: command used to open a GUI where network configuration can be done
* firewall-cmd: command used to change firewall rules
* dnf install: command used to install services and tools
* netstat: command used to check network statistics, part of thenet-tools package.
* systemctl: command used to check the status, start, stop, or restart a service.
* tail: a command used to follow the changes of a log file.

What was done in the lab:\
In the lab, basic configuration was done to set up the machine. The hostname was changed, new user added, new user was added to a group, passwords changed, and network configuration was done. After the basic configuring was done, firewall rules were changed to allow traffic through port 514 tcp and udp. following that, rsyslog was checked to see if it was installed and then changes were made to the rsyslog.conf file to unmark lines for UDP and TCP traffic.

To start with, like for every new machine, base configurations were done:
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
Following this, rsyslog needed to be set up on log. rsyslog is a service that processes and collects log data. For this, the firewall had to be configured to allow UDP and TCP 514 traffic.
```
#Command to change the firewall rules and configuration
firewall-cmd <reload or --permanent (both not required)> <--add-port=(port) or --add-service=(service)>

#Command to install rsyslog if it is not installed.
sudo dnf install rsyslog -y

#Command to manage services
systemctl <enable, disable, start, stop> <service>
```
Also, the rsyslog files need to be configured to recieve syslog reports over port 514, refer to the screenshot:
<img width="642" height="308" alt="image" src="https://github.com/user-attachments/assets/62ca1bce-1726-4567-8a95-f84a06ee357e" />

Finally, a test to make sure log was recieving logs was to use web01 and a command called logger and on log01, listening to /var/log/messages using tail -f.