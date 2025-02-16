WOULDN'T FRICKING PULL git reset --hard origin/main error Pulling is not possible because you have unmerged files Reedit REDME 
# Main Overview 
Throughout this lab we were able to learn all about GIT as well as how we can edit it though not only Linux but also windows remotely. We are able to learn how to add configurations, source files, and scripts to your repository and how to push/pull in order to get these changes onto your actual repository. As well as that we also learned how to make SSH keys and public keys in order to do passwordless user logons using these systems. I did end up running into quite a few problems throughout this lab but I was still able top complete everything after a little bit and it was very interesting to see all the different ways to do this kind of stuff. The fact you can edit your github repository remote like this I found incredibly interesting and cool.

# Troubleshooting / Problems that Occurred
I definitely cannot say that I did not run into any problems throughout the execution of this lab but in the end I was able to figure out the solution to each, there are three main problems that I am going to list below and talk about how I fixed the issues of. 
1. Git Pull - One of the main problem I ran into throughout this lab is when I was trying to use git pull on my docker01 machine to see it pull my README.md file, whenever I did this command I kept on getting an error basically stating that pulling is not possible because you have unmerged files. Basically its looking through two different areas and finding a problem pulling in order to fix this the only thing I ended up doing was running the command. 
>     git reset --hard origin/main
This command basically forcefully resets your local branch which often fixes problems with merging 
Push 
Login 

# Notes on how Stuff was Done Throughout the Lab 
## Using Git on Linux 
- How to Install git on docker01 (Ubuntu) 
>     sudo apt update
>     sudo apt install -y git
>     git version #This is just to confirm it downloaded successfully
- Clone the git repo 
>     git clone https://github.com/<your username>/<Your Repo>
- Add, Commit, and Push 
1. You are going to want to cd into whatever section of the repository you want to add a file to 
>     echo "<Contents of File>" >> <Name of File>
>     git add .
>     git status #This should show that you created the file
>     git config user.email <Email linked to Github>
>     git config user.name <Github Username> 
>     git commit -m "<Commit Message you Want>"
>     git push #You should now have the ability to go to your github and see the changes that were made
- Recover Deleted Files 
>     rm <File you want to remove> #This removes a specific file 
>     git checkout . #This recovers locally deleted files 

## Using Git on Windows 
- Install 64-bit version of Git 
1. Go to the link [git Download](https://git-scm.com/downloads/win)
2. Select 64 bit under Standalone Installer 
3. Just click next through all the default options 
4. Go into Git Bash on your windows computer 
- Clone the git repo 
1. Use the command 
>     git clone https://github.com/<Username>/<Repo>
2. Login to your github 

## SSH Keys and Public Keys 
- Create an RSA Keypair With no passphrase Required 
1. Create the key using the following command 
>     ssh-keygen -t rsa -C "sys265"
2. Choose default options for which file to save the key and no passphrase 
>     cp ~/.ssh/id_rsa.pub

- Create an SSH key to bypass user login and Password during push and pull
1. Create and look at the created key 
>     ssh-keygen -t ed25519 -C "jeffrey.hill@mymail.champlain.edu"
>     eval "$(ssh-agent -s)"
>     ssh-add ~/.ssh/id_ed25519
>     cat ~/.ssh/id_ed25519.pub
2. Copy the created public key you can see through cat 
3. Go into Github > settings > SSH and GPG keys > New SSH key 
4. Make a name for the key as well as paste the key into the box 
5. Click Add SSH Key 
6. You can test to see if it worked using the command 
>     ssh -T git@github.com