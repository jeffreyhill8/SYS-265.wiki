Welcome to the SYS-265 wiki!
# Setting up FW machine 
br \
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