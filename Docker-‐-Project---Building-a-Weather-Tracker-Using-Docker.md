# Make Sure Docker as well as Docker Compose is downloaded 
### Install Docker 
> sudo apt update

> sudo apt install apt-transport-https ca-certificates curl software-properties-common

> curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - 

> sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

> apt-cache policy docker-ce

> sudo apt install docker-ce

> sudo systemctl status docker

### Install Docker-Compose 
> sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

> sudo chmod +x /usr/local/bin/docker-compose

# Create Directories and Files 
### Create a directory for weather-dashboard with sub directories backend, db_data, docker-compose.yml, and a .env file (The backend directory should also have a app.py and requirements.txt files in it as well) 
> mkdir weather-dashboard && cd weather-dashboard 

> mkdir backend db_data 

> touch backend/{app.py,requirements.txt}

> touch docker-compose.yml .env

# Get yourself a Weather API Key 
1. Go to openweathermap.org
2. Make an account 
3. Click on your username in the top right and press My API keys
4. Enter a name and click Generate to make yourself an API Key
5. Keep this key for the next step 

# Edit .env File 
### Enter the .env file using either nano or vi and enter the following text 
> POSTGRES_USER=weatheruser \
> POSTGRES_PASSWORD=weatherpass \
> POSTGRES_DB=weatherdb \
> API_KEY=(Your Personal API Key) 

Replace Your Personal API Key with whatever your API KEY is

