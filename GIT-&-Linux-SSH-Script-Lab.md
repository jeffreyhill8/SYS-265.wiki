WOULDN'T FRICKING PULL git reset --hard origin/main error Pulling is not possible because you have unmerged files Reedit REDME 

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