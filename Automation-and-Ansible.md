## Setting up Controller machine
- Add a network adapter in edit settings and make it so you have both a WAN and LAN network adapter
- Set Network Configurations 
1. sudo nano /etc/netplan/01-netcfg.yaml
2. Input the following 
>     network:
>       version: 2
>       renderer: networkd
>       ethernets:
>         addresses:
>           - 10.0.5.90/24
>         routes:
>           - to: default
>             via: 10.0.5.2
>         nameservers:
>           addresses:
>             - 10.0.5.5
## Setting up Ansible1 machine
- Add a network adapter in edit settings and make it so you have both a WAN and LAN network adapter
- Set Network Configurations 
1. Got to nmtui
2. Set Hostname to ansible1-jeffrey
3. Go to Edit a Connection 
4. Select ens192 and go down to IPv4 configuration and change it to Manual
5. Change the IP address to 10.0.5.91/24 the Gateway to 10.0.5.2 and the DNS servers to 10.0.5.5 and you can click ok to nmtui and leave

## Setting up Ansible2 machine
- Add a network adapter in edit settings and make it so you have both a WAN and LAN network adapter
- Set Network Configurations 
1. Got to nmtui
2. Set Hostname to ansible2-jeffrey
3. Go to Edit a Connection 
4. Select ens192 and go down to IPv4 configuration and change it to Manual
5. Change the IP address to 10.0.5.92/24 the Gateway to 10.0.5.2 and the DNS servers to 10.0.5.5 and you can click ok to nmtui and leave
