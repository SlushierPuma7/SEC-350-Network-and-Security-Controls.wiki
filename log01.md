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