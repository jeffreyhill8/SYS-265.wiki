# Main Overview 
Throughout this first lab we are going back to what we did inside of SYS255 setting up four different systems making sure they all communicate with one another. Link them all to the same Domain and make sure all of there network configurations are all correct. The only real difference this lab had from SYS-255 was the fact that the AD01 machine never ended up having a GUI so we had to use the management system in order to get some of the configurations for the domain controller. 

# Troubleshooting / Problems that Occurred 
This lab actually ended up going very smoothly for the most part, the only issue that I actually ended up coming across during the setup of this lab was when configuring the management machine. After setting up all of the network configurations for MGMT01 and adding it to the domain you are supposed to reboot and relog in logged in under the domain, I thought that I had done this but it turns out I did not so whenever I tried to access Active Directory Users and Groups it always gave me an error saying I didn't have the correct permissions. Luckily it didn't take too incredibly long for me to figure this out and everything else worked without a hitch.

# 3 Terms or Topics I Want to Learn More About - 
**Forest** - An AD Forest is the highest level of organization that you can have within Active Directory. Forests all share a single database, a single global address list, and a security boundary. While a user or administrator is in one forest it cannot access another forest. \
**Server Core** - Server Core is a minimal installation option for Microsoft Windows Server. It provides a server environment with functionality scaled back to core server features and due to limited features it has reduced servicing and management requirement, attack surface, disk and memory usage. \
**RFC1918 Private Networks** - Specifies ranges of IP addresses that will never be routable on the global internet

# Notes on How Everything Was Done 
## Setting up FW machine 
- Add a network adapter in edit settings and make it so you have both a WAN and LAN network adapter 
- Assign firewall interfaces 
1. When given the option press 1 and assign the WAN address to em0 and the LAN address to em1
- Set interface IP addresses (WAN)
1. When given the option press 2 for Set interface IP address and select 1 for your WAN 
2. When asked if you want to configure through DHCP type n 
3. Enter Your WAN address 
4. Enter 24 for your subnet bit count 
5. Input given WAN upstream gateway 
6. For the last three questions you can just type n for no for each 
- Set interface IP addresses (LAN)
1. When given the option press 2 for Set interface IP address and select 2 for your LAN 
2. When asked if you want to configure through DHCP type n 
3. Enter 10.0.5.2 for your LAN address 
4. Enter 24 for your subnet bit count 
5. Just press enter when given the option for upstream gateway, LANs don't need upstream gateways 
6. For the last three questions you can just type n for no for each 

## Setting up WKS01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Setup Local Named administrator account 
1. In the search bar type lusrmgr.msc and press enter 
2. Right-click users and select New User 
3. Input username, Description, and password 
4. Select Password never expires 
5. Now we have to add the newly created user to the administrator group so start off by double clicking your newly created user 
6. Go to the members of tab and select add 
7. Type in Administrators and select check names and then just select ok, apply, and cancel and you should now have a new local administrator account 
- Change Hostname 
1. Go into settings 
2. Select System 
3. Click About 
4. Select Rename PC and enter the hostname you want your PC to now have 
5. Restart 
- Set IP address 
1. Select the network symbol in the bottom right and select network & internet settings 
2. Click change adapter options 
3. Right click ethernet0 and select properties 
4. Click Internet Protocol Version 4 and select Properties 
5. Enter 10.0.5.100 for IP address 255.255.255.0 for subnet mask and 10.0.5.2 for both default gateway and DNS 
- Finish setting up Firewall
1. Go into a chrome browser and search https://10.0.5.2
2. Input pfsense admin credentials 
3. Click next until you get to General Information 
4. For Hostname enter fw01-firstname 
5. For Domain enter firstname.local 
6. For Primary DNS enter 8.8.8.8
7. Continue to Step 4 where you are going to uncheck Block RFC1918 Private Networks 
8. Click Continue, on step 6 you can enter a password if you'd like if not just continue until you can click finish 

## Setting up AD01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Enter a new password that you will remember 
- Change Network Settings 
1. Type sconfig 
2. Type 8 to select Network Settings 
3. Type 1 to select index and 1 again to set network adapter addresses 
4. Select s for static and type 10.0.5.5 for static ip address, 255.255.255.0 for subnet mask and 10.0.5.2 for default gateway 
5. Type 2 to set DNS servers and type 10.0.5.2
6. Type 4 to go back to sconfigs main menu 
- Change Computer Name 
1. Type 2 while in sconfigs main menu 
2. Type your new computer name 
- Install AD on Server Core 
1. While in the command line type powershell to invoke powershell  
2. Type the command "Install-WindowsFeature AD-Domain-Services -IncludeManagementTools" 
3. Install the Forest using the command "Install-ADDSForest -DomainName jeffrey.local" and enter your SafeModeAdministratorPassword
4. Click y to confirm the install
5. Once the system restarts type whoami to make sure you are now on the domain admin account 

## Setting up MGMT01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Enter a new password that you will remember 
- Change Network Settings 
1. Select the network symbol in the bottom right and select network & internet settings 
2. Click change adapter options 
3. Right click ethernet0 and select properties 
4. Click Internet Protocol Version 4 and select Properties 
5. Enter 10.0.5.10 for IP address 255.255.255.0 for subnet mask, 10.0.5.2 for default gateway and 10.0.5.5 for DNS 
- Change Hostname 
1. Go into settings 
2. Select System 
3. Click About 
4. Select Rename PC and enter the hostname you want your PC to now have 
5. Restart 
- Add Machine to the Domain 
1. Go to command prompt and enter sconfig 
2. Type 1 for Domain/Workgroup
3. Type D for Domain 
4. Enter the name of your domain as well as a privileged username and password of the domain to join 
- Install Particular Features 
1. Go into Server Manager
2. Click on Manage > Add Roles and Features 
3. In the Add Roles and Features Wizard Select Role-based or feature-based installation and click Next 
4. Select the mgmt01 server from the server pool and click Next 
5. Click next until you reach features and expand Remote Server Administration Tools 
6. Select AD DS and AD LDS Tools, DNS Server Tools, and File Services Tools
7. Click Next until you can click Install 
- Add ad01 to the list of managed servers on mgmt01
1. Go into server manager 
2. Click Manage > Add Servers 
3. Once in the Add Servers dialogue box make sure you are under the Active Directory tab and type ad01 followed by find now
4. Double click the ad01-jeffrey machine and click ok 
- Create Domain named users 
Go to server manager
1. Click on Tools > Active Directory Users and Computers 
2. Inside the jeffrey.local domain right click Users 
3. Select New > Users 
4. Input a user for jeffrey.hill as well as jeffrey.hill-adm and make passwords you'll remember for both 
5. Right click on the created user for jeffrey.hill-adm and select properties 
6. Select Member of and input Domain Admin and click add 
- DNS Setup 
1. Click on tools > DNS 
2. Have it go through AD01-jeffrey instead of your mgmt machine 
3. Right-click Reverse Lookup Zones and select New Zone 
4. Create a Primary Zone for the 10.0.5 network 
5. Go to forward lookup zones and select your domain zone 
6. Right click and select New Host (A or AAAA) 
7. Add fw01-jeffrey as your name with 10.0.5.2 as the ip address and make sure Create associated PTR record is checked click add 
8. Add PTR records for ad01 and mgmt01 
9. Right click the reverse lookup zone we previously created and choose New Pointer (PTR)
10. Add IP addresses and hostnames for both machines 
