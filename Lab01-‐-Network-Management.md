# Main Overview 
Throughout this lab we set up SNMP Services on a majority of the machines that we have on our network. We went through and configured each machine and tested to make sure SNMP Services worked as they should, as well as that we also set up two brand new machines being our web as well as our nmon machines. 

# Troubleshooting / Problems that Occurred 
There were two small problems that I occurred while going through this lab which were both very stupid small things that I just should have known. For starters I struggled for a decent while with figuring out how to download PuTTY on my mgmt01 machine since there was no web browser. I never realized that if you went into the C drive you can go into program files and just enter internet explorer that way. The other main issue I ran into was more to the fact that I didn't read the lab in its entirety. During the section of the lab where you are supposed to install SNMPD on web01 I only read install SNMPD and since we had been working so much with the nmon01 machine I did all the steps on that instead of web and then was wondering why the command wasn't working for me in the end. They were both pretty stupid mistakes but luckily I was able to fix both without to many issues. 

# 3 Terms or Topics I Want to Learn More About 
**SNMP -** SNMP stands for Simple Network Management Protocol, it is an application layer protocol included in the internet protocol suit. Today it is considered one of the most widely accepted protocols for network monitoring. The main use for SNMP is to collect data related to network changes or to determine the status of network connected devices. <br />
**tcpdump -** Tcpdump is a command line utility that allows you to capture as well as analyze network traffic going through your system. It is often used to help troubleshoot network issues, as well as a security tool. <br />
**Community String -** A community string is a password that allows access to a network devices statistics using the Simple Network Management Protocol (SNMP)

# Notes on How Everything Was Done
## Setting up Web01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Set Network Configuration 
1. Type nmtui 
2. Click on Edit a connection 
3. Click on ens192
4. Change IPv4 Configuration to manual and click show 
5. Enter 10.0.5.200/24 for your IP address, 10.0.5.2 for your default gateway, and 10.0.5.5 for your DNS server 
6. Click ok and back 
- Change Hostname 
1. Go into nmtui if not already in it 
2. Click on Set system hostname 
3. Enter the hostname that you would like 

## How to Enable SNMP services on pfSense 
1. Go into your wk01 machine 
2. In a Browser go into https://10.0.5.2
3. Log into your pfsense account with your username and password 
4. Click on the Services Drop Down and Select SNMP 
5. Add a Check Mark to 'Enable the SNMP Daemon and its controls" 
6. Input a System location, System Contact, as well as Read Community String 
7. Lastly just bind only the LAN interface and click save 

## Setting up nmon01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Set Network Configuration 
1. Type nmtui 
2. Click on Edit a connection 
3. Click on ens192
4. Change IPv4 Configuration to manual and click show 
5. Enter 10.0.5.11/24 for your IP address, 10.0.5.2 for your default gateway, and 10.0.5.5 for your DNS server
6. Next to Search Domains type jeffrey.local 
7. Click ok and back 
- Change Hostname 
1. Go into nmtui if not already in it 
2. Click on Set system hostname 
3. Enter the hostname that you would like 
- Create New Sudo User 
1. Type adduser jeffrey 
2. passwd jeffrey 
3. Enter the password that you would like the account to have 
4. usermod -aG wheel jeffrey
- Disable root SSH 
1. Type the command sudo vi /etc/ssh/sshd_config
2. Find where is says PermitRootLogin yes
3. Change the yes to a no 
4. Save Changes 
- Domain Join 
1. Since you earlier put jeffrey.local in the domain address in nmtui 
2. Go into DNS Manager for your ad01 machine 
3. Right Click Jeffrey.local and click New Host (A or AAAA) 
4. Input name and ip address of nmon machine and make sure add PTR records is checked 

## Install SNMPD on web01 machine 
- Go into web01 machine through a putty shell using mgmt machine
- Run the command 'sudo yum install net-snmp-utils net-snmp'
- Change default snmp configurations 
1. Make a backup of original configuration by running 'sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.backup'
2. Clear original configuration with the command 'sudo sh -c '> /etc/snmp/snmpd.conf''
3. Using vi write the new configuration being <br />
com2sec myNetwork 10.0.5.0/24 SYS265 <br />
group myROGroup v2c myNetwork <br />
view all included .1 80 <br />
access myROGroup "" any noauth exact all none none 
- Enable, start and check status of the snmpd service 
1. Run the command 'sudo systemctl enable snmpd'
2. Run the command 'sudo systemctl start snmpd'
3. Run the command 'sudo systemctl status snmpd'
- Allow port 161/udp through the firewall permanently
1. Run the command 'sudo firewall-cmd --permanent --add-port=161/udp'
2. Run the command 'sudo firewall-cmd --reload' 
3. Run the command 'sudo firewall-cmd --list-all'

## Installing SNMP Features on AD01 
1. Go into server manager on your mgmt machine 
2. Click Manage in the top right of server manager 
3. Go into Add Roles and Features 
4. Go into server selection and select you AD01 Machine 
5. Go into select features and find SNMP services 
6. Check mark it and click next until you see the install page where you can install it

## Install SNMP Tools on MGMT01
1. Go into server manager on your mgmt machine 
2. Click Manage in the top right of server manager 
3. Go into Add Roles and Features 
4. Go into server selection and select you MGMT01 Machine 
5. Go into select features and expand Remote Server Administration Tools 
6. Expand Feature administration tools 
7. Select SNMP Tools
6. Click next until you see the install page where you can install it

## Enable Remote Management on AD01 
- We need to change a firewall rule in AD so that we no longer get an error 
1. Invoke a remote powershell session with AD01 from mgmt by running the command 'Enter-PSSession -ComputerName ad01-jeffrey -Credential (Get-Credential)
2. Run the command 'Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True'
- Go into Server manager 
- Select All Servers 
- Right Click your AD01 Machine and select Computer Management