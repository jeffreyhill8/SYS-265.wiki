# Main Overview 
This lab was quite the endeavor, having everyone set up three brand new machines including controller, ansible1, and ansible2. As well as configuring SSH setting throughout all of them as well as mgmt01 and wks01. As well as that we were able to get into ansible throughout this lab learning all about ansible-galaxy playbooks for Linux as well as chocolatey playbooks for windows. This lab introduced us to automation and allowed us the opportunity to have a much higher understanding of each of your machines because I can guarantee a majority of this lab is probably troubleshooting. 

# Troubleshooting / Problems that Occurred
## MGMT01 SSH 
- The ability to SSH into mgmt01 from my controller was almost the end to me, no matter what I did it felt like it would ask for the password of jeffrey.hill-adm but even if the entered password was correct nothing would end up working. 
- I spent so damn long troubleshooting this issue with no evail but eventually the issue did end up showing itself and it was INCREDIBLY stupid 
- If you look inside registry keys you can go to local machine > software > OpenSSH > DefaultShell this should be stating that the default shell is powershell for SSH but instead of it stating C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe. Instead it said C:|Windows\System32...
- ALL IT WAS WAS A STUPID PIPE INSTEAD OF BACKSLASH 
## The First Ansible Galaxy Playbook Execution
- When entering the given playbook inside the lab and trying to execute it you will continue to get an error 
- There is a configuration that needs to be made within the yml that was used to originally install the service 
- First 'cd roles/semuadmin.webmin/tasks/
- nano the webmin.yml file and change the when: ansible os family == "Redhat" to be Rocky instead of Redhat
- Now when you retry to run the playbook everything should run smoothly 
## Initial Network Configurations 
- The last big time waster I had in this lab was the initial network configurations with ansible1, ansible2, and especially controller 
- for some apparent reason even with all normal configurations some commands such as nslookup ad01 and commands to that degree did not work 
- I don't have any exact config files to change but I ended up having to do this twice due to when trying to delete snapshots to make new ones when I clicked delete instead of deleting the snapshot they reverted me to the original
- This made me have to fix these issues twice and both times I continued altering config files until I eventually got the right outputs for all the commands. 
## Other Issues 
- There were of course some other smaller issues but these three above are the three issues that I spent a real good amount of time trying to troubleshoot and fix 

# Notes on How Everything was Done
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
3. Ctrl X and save the yaml file 
4. Run the command 'Sudo netplan apply'
5. Now your network configurations should be finished 
- Change Hostname 
1. Set the hostname to controller-jeffre
>     sudo hostnamectl set-hostname controller-jeffrey
2. We are then going to want to change /etc/hosts
>     sudo nano /etc/hosts
3. Change the 127.0.1.1 line to 127.0.1.1 controller
- Create two users one with your name and one deployer 
1. Create the user using this command 
>     sudo adduser your_name
>     sudo adduser deployer
2. Create Passwords for your created user using these commands
>     sudo passwd your_name
>     sudo passwd deployer 
3. Make them sudo users using this command
>     sudo usermod -aG sudo your_name
>     sudo usermod -aG sudo deployer
4. You should now have two new sudo accounts one named your_name and one named deployer run 'sudo reboot' just to make sure everything is saved correctly 

## Setting up Ansible1 machine
- Add a network adapter in edit settings and make it so you have both a WAN and LAN network adapter
- Set Network Configurations 
1. Got to nmtui
2. Set Hostname to ansible1-jeffrey
3. Go to Edit a Connection 
4. Select ens192 and go down to IPv4 configuration and change it to Manual
5. Change the IP address to 10.0.5.91/24 the Gateway to 10.0.5.2 and the DNS servers to 10.0.5.5 and you can click ok to nmtui and leave
- Create a deployer user on this account
1. Create the user using this command 
>     sudo useradd deployer
2. Create Passwords for your created user using these commands
>     sudo passwd deployer 
3. Make them sudo users using this command
>     sudo usermod -aG wheel deployer

## Setting up Ansible2 machine
- Add a network adapter in edit settings and make it so you have both a WAN and LAN network adapter
- Set Network Configurations 
1. Got to nmtui
2. Set Hostname to ansible2-jeffrey
3. Go to Edit a Connection 
4. Select ens192 and go down to IPv4 configuration and change it to Manual
5. Change the IP address to 10.0.5.92/24 the Gateway to 10.0.5.2 and the DNS servers to 10.0.5.5 and you can click ok to nmtui and leave
- Create a deployer user on this account
1. Create the user using this command 
>     sudo useradd deployer
2. Create Passwords for your created user using these commands
>     sudo passwd deployer 
3. Make them sudo users using this command
>     sudo usermod -aG wheel deployer

## Passwordless SSH 
- Create deployer sudo user elevation privelages without password 
1. On each machine run the command 
>     sudo nano /etc/sudoers.d/sys265
2. Once in nano on each machine enter
>     deployer  ALL=(ALL) NOPASSWORD: ALL
- Create an RSA Keypair 
1. Start Key Encryption
>     eval $(ssh-agent)
>     ssh-add -t 14400
2. Here you should be able to press default for location and enter a passphrase if wanted 
3. SSH into ansible1 or ansible2 and you should not need a password for login 

## Fun Ansible Commands 
- Ansible installation command 
>     sudo apt install ansible sshpass python3-paramiko
- To assure installation run 
>     sudo ansible --verion

## Run an ansible galaxy role 
1. In your deployer account on controller create a directory for ansible and roles inside of ansible 
>     mkdir -p ansible/roles
2. Put both your ansible machines in an inventory.txt dock 
>     cd ansible/
>     echo ansible1-jeffrey >> inventory.txt
>     echo ansible2-jeffrey >> inventory.txt
3. Find a role you want to install using the website galaxy.andible.com
4. Install the role
5. Change inventory.txt so that whichever machine you want to put the role on is labeled correlating to that role 
6. Create a playbook for the role the example for webmin is shown below 
>     ---
>     - name: webmin SYS265
>       hosts: webmin
>       become: true
>       vars:
>         install_utilities: false
>         firewalld_enable: true
>       roles:
>       - semuadmin.webmin
>     
>       tasks:
>       - name: add firewall rule
>         firewalld
>           port: 10000/tcp
>           permanent: true
>           state: enabled
7. In order to run the playbook run the command 
>     ansible-playbook -i inventory.txt roles/webmin.yml
8. If everything was configured correctly you should not get an error 
