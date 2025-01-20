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

#Setting up WKS01 Machine 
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