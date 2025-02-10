# Main Overview 
Throughout this lab we end up going through a decent amount of content. For starters we ended up setting up and configuring our Ubuntu VM like we have done previously with all of our other machines. After that we ended up downloading docker onto our ubuntu machines and testing a decent amount of functionality with Docker itself. Past that we set up our own wordpress blogs using docker and learned how to configure them exactly how we want them in the end. 

# Troubleshooting / Problems that Occurred
In this lab I never ended up running into an overly high amount of problems, the only place where I did end up struggling with is for deliverable 9. When entering in the command that given that is supposed to make the Hello World page that we are supposed to use the port of to enter the command does not actually function the way it is supposed to. To fix this I ended up going forward into deliverable 10 and made my wordpress site, I ended up using the port given to me with the wordpress site and used that to show that I can find and use port numbers to enter these sites even though its not the site actually given with the command.

# Useful Docker Commands 
- 'docker ___ up' Turns on specified container 
- 'docker ___ down' Turns off specified container 
- 'docker ps' Shows a list of docker containers you currently have activated 
# Notes on how Stuff was Done Throughout the Lab 
## Setting up Docker01 VM: 
- How to configure your static IP using Netplan 
1. Edit Netplan yaml file using the command 'sudo nano /etc/netplan/00-installer-config.yaml'
2. Change dhcp4 from yes to no 
3. Under dhcp4 add sections for addresses:, routs:, and nameservers:
4. Under addresses indent and enter - 10.0.5.12/24, this is your IP address under routes add - to: 0.0.0.0/0 enter and type via: 10.0.5.2 since this is our default gateway and under nameservers tab and type addresses: and under that tab and type - 10.0.5.5 since this is our DNS address. 
5. Now we can do ctrl x and type Y to save the changes 
6. Enter the command 'sudo netplan apply' to save changes and now you should have your static address set using Netplan 
- Set your Hostname and update cloud.cfg to save the new hostname 
1. Enter the command 'sudo hostnamectl set-hostname docker01-jeffrey' in order to set up a temporary hostname 
2. In order to save the previous hostname we have to enter cloud.cfg, in order to do this type 'sudo nano /etc/cloud/cloud.cfg'
3. Next to preserve_hostname: change it to true 
4. Press ctrl x and Y to save the changes 
- Manually Update Hosts File 
1. Enter the command 'sudo nano /etc/hosts' in order to enter the hosts file 
2. Change the 127.0.0.1 hostname to docker01-jeffrey and change 127.0.1.1 to 10.0.5.12 docker01-jeffrey 
3. Click ctrl x and type y to save changes 
- Add a User named Jeffrey 
1. Type the command 'sudo useradd jeffrey' this creates the user named jeffrey 
2. Type the command 'sudo usermod -aG sudo jeffrey' this gives the jeffrey user proper permissions 
3. Type the command 'sudo passwd jeffrey' and enter the password you want to give it in order to change the password 
4. Now you can type exit and enter using your newly created account rather then champuser 
- Disable remote root SSH 
1. Use the command 'sudo nano /etc/ssh/sshd_config' to get into SSH config files 
2. Find the comment that says PermitRootLogin prohibit-password 
3. Uncomment it and change prohibit-password to no 
4. Click ctrl x and press y to save changes in the file 
## Download Docker 
- Here is a list of commands that will allow you to download docker on Ubuntu 20.04 and check if its running 
1. sudo apt update 
2. sudo apt install apt-transport-https ca-certificates curl software-properties-common
3. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
4. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
5. apt-cache policy docker-ce
6. sudo apt install docker-ce
7. sudo systemctl status docker
- Install Docker Compose 
1. sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
2. sudo chmod +x /usr/local/bin/docker-compose
3. docker-compose --version