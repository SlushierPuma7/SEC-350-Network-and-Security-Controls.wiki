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