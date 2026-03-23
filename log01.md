log01 is the log server for this environment.
# Lab01 || Routing and DMZ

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

# Lab 02 || Timezones & Logging
Similar to rw01, the timezone information was updated to use high-precision timestamps, and the file is located in the same area as rw01. Next we backed out of the changes made and create a custom drop-in config file. The code for this cna be seen below:
```
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}
```
The file needs to be saved to /etc/rsyslog.d/ and needs to have a file extension of .conf. After this, rsyslog needs to be restarted.

# Lab 03 || Segmentation
Log01 is going bye-bye. It is getting recycled.