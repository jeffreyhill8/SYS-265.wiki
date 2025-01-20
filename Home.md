Realized that even though I thought I was logged into mgmt01 under the domain I actually wasn't so it was not allowing e into the active directory

Welcome to the SYS-265 wiki!
# Setting up FW machine 
- Add a network adapter in edit settings and make it so you have both a WAN and LAN network adapter 
- Assign firewall interfaces 
When given the option press 1 and assign the WAN address to em0 and the LAN address to em1
- Set interface IP addresses (WAN)
When given the option press 2 for Set interface IP address and select 1 for your WAN 
When asked if you want to configure through DHCP type n 
Enter Your WAN address 
Enter 24 for your subnet bit count 
Input given WAN upstream gateway 
For the last three questions you can just type n for no for each 
- Set interface IP addresses (LAN)
When given the option press 2 for Set interface IP address and select 2 for your LAN 
When asked if you want to configure through DHCP type n 
Enter 10.0.5.2 for your LAN address 
Enter 24 for your subnet bit count 
Just press enter when given the option for upstream gateway, LANs don't need upstream gateways 
For the last three questions you can just type n for no for each 

# Setting up WKS01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Setup Local Named administrator account 
In the search bar type lusrmgr.msc and press enter 
Right-click users and select New User 
Input username, Description, and password 
Select Password never expires 
Now we have to add the newly created user to the administrator group so start off by double clicking your newly created user 
Go to the members of tab and select add 
Type in Administrators and select check names and then just select ok, apply, and cancel and you should now have a new local administrator account 
- Change Hostname 
Go into settings 
Select System 
Click About 
Select Rename PC and enter the hostname you want your PC to now have 
Restart 
- Set IP address 
Select the network symbol in the bottom right and select network & internet settings 
Click change adapter options 
Right click ethernet0 and select properties 
Click Internet Protocol Version 4 and select Properties 
Enter 10.0.5.100 for IP address 255.255.255.0 for subnet mask and 10.0.5.2 for both default gateway and DNS 
- Finish setting up Firewall
Go into a chrome browser and search https://10.0.5.2
Input pfsense admin credentials 
Click next until you get to General Information 
For Hostname enter fw01-firstname 
For Domain enter firstname.local 
For Primary DNS enter 8.8.8.8
Continue to Step 4 where you are going to uncheck Block RFC1918 Private Networks 
Click Continue, on step 6 you can enter a password if you'd like if not just continue until you can click finish 

# Setting up AD01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Enter a new password that you will remember 
- Change Network Settings 
Type sconfig 
Type 8 to select Network Settings 
Type 1 to select index and 1 again to set network adapter addresses 
Select s for static and type 10.0.5.5 for static ip address, 255.255.255.0 for subnet mask and 10.0.5.2 for default gateway 
Type 2 to set DNS servers and type 10.0.5.2
Type 4 to go back to sconfigs main menu 
- Change Computer Name 
Type 2 while in sconfigs main menu 
Type your new computer name 
- Install AD on Server Core 
While in the command line type powershell to invoke powershell  
Type the command "Install-WindowsFeature AD-Domain-Services -IncludeManagementTools" 
Install the Forest using the command "Install-ADDSForest -DomainName jeffrey.local" and enter your SafeModeAdministratorPassword
Click y to confirm the install
Once the system restarts type whoami to make sure you are now on the domain admin account 

# Setting up MGMT01 Machine 
- Edit settings in Vcenter and change the network adapter from WAN to LAN 
- Enter a new password that you will remember 
- Change Network Settings 
Select the network symbol in the bottom right and select network & internet settings 
Click change adapter options 
Right click ethernet0 and select properties 
Click Internet Protocol Version 4 and select Properties 
Enter 10.0.5.10 for IP address 255.255.255.0 for subnet mask, 10.0.5.2 for default gateway and 10.0.5.5 for DNS 
- Change Hostname 
Go into settings 
Select System 
Click About 
Select Rename PC and enter the hostname you want your PC to now have 
Restart 
- Add Machine to the Domain 
Go to command prompt and enter sconfig 
Type 1 for Domain/Workgroup
Type D for Domain 
Enter the name of your domain as well as a privelaged username and password of the domain to join 
-Install Particular Features 
Go into Server Manager
Click on Manage > Add Roles and Features 
In the Add Roles and Features Wizard Select Role-based or feature-based installation and click Next 
Select the mgmt01 server from the server pool and click Next 
Click next until you reach features and expand Remote Server Administration Tools 
Select AD DS and AD LDS Tools, DNS Server Tools, and File Services Tools
Click Next until you can click Install 
- Add ad01 to the list of managed servers on mgmt01
Go into server manager 
Click Manage > Add Servers 
Once in the Add Servers dialogue box make sure you are under the Active Directory tab and type ad01 followed by find now
Double click the ad01-jeffrey machine and click ok 
- Create Domain named users 
Go to server manager
Click on Tools > Active Directory Users and Computers 
Inside the jeffrey.local domain right click Users 
Select New > Users 
Input a user for jeffrey.hill as well as jeffrey.hill-adm and make passwords you'll remember for both 
Right click on the created user for jeffrey.hill-adm and select properties 
Select Member of and input Domain Admin and click add 
