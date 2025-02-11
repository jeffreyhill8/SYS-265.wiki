## Make Sure Docker as well as Docker Compose is downloaded 
### Install Docker 
>     sudo apt update 

>     sudo apt install apt-transport-https ca-certificates curl software-properties-common

>     curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - 

>     sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

>     apt-cache policy docker-ce

>     sudo apt install docker-ce

>     sudo systemctl status docker

### Install Docker-Compose 
>     sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

>     sudo chmod +x /usr/local/bin/docker-compose

## Create Directories and Files 
### Use the following commands to create the required directories and files needed for the project 
>     mkdir weather-dashboard 

>     cd weather-dashboard 

>     mkdir backend db_data 

>     touch backend/{app.py,requirements.txt}

>     touch docker-compose.yml .env

>     touch backend/Dockerfile

>     touch backend/init_db.py

## Get yourself a Weather API Key 
1. Go to openweathermap.org
2. Make an account 
3. Click on your username in the top right and press My API keys
4. Enter a name and click Generate to make yourself an API Key
5. Keep this key for the next step 

## Edit .env File 
### Enter the .env file using either nano or vi and enter the following text 
>     POSTGRES_USER=weatheruser 
>     POSTGRES_PASSWORD=weatherpass 
>     POSTGRES_DB=weatherdb 
>     API_KEY=(Your Personal API Key) 

Replace Your Personal API Key with whatever your API KEY is

## Edit backen/app.py
### Enter the backend/app.py file using either nano or vi and enter the following text 
>     from fastapi import FastAPI
>     import requests
>     import os
>     import psycopg2
>     
>     app = FastAPI()
>     
>     API_KEY = os.getenv("API_KEY")
>     DB_HOST = "db"
>     DB_NAME = os.getenv("POSTGRES_DB")
>     DB_USER = os.getenv("POSTGRES_USER")
>     DB_PASS = os.getenv("POSTGRES_PASSWORD")
>     
>     def get_db_connection():
>         return psycopg2.connect(
>             dbname=DB_NAME, user=DB_USER, password=DB_PASS, host=DB_HOST
>         )
>     
>     @app.get("/weather/{city}")
>     def get_weather(city: str):
>         url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=imperial"
>         response = requests.get(url)
>         if response.status_code != 200:
>             return {"error": "City not found"}
>     
>         weather_data = response.json()
>     
>         conn = get_db_connection()
>         cur = conn.cursor()
>         cur.execute(
>             "INSERT INTO weather_log (city, temperature) VALUES (%s, %s);",
>             (city, weather_data["main"]["temp"]),
>         )
>         conn.commit()
>         cur.close()
>         conn.close()
>     
>         return {
>             "city": city,
>             "temperature": weather_data["main"]["temp"],
>             "condition": weather_data["weather"][0]["description"]
>         }

## Edit backend/requirements.txt
### Enter the backend/requirements.txt file using either nano or vi and enter the following text 
>     fastapi
>     uvicorn
>     requests
>     psycopg2

## Edit docker-compose.yml
### Enter the docker-compose.yml file using either nano or vi and enter the following text 
>     version: '3.8'
>     
>     services:
>       backend:
>         command: >
>           sh -c "python /app/init_db.py && uvicorn app:app --host 0.0.0.0 --port 8000"
>         command: >
>           uvicorn app:app --host 0.0.0.0 --port 8000 --reload
>         build: ./backend
>         ports:
>           - "8000:8000"
>         depends_on:
>           - db
>         environment:
>           - API_KEY=${API_KEY}
>           - POSTGRES_USER=${POSTGRES_USER}
>           - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
>           - POSTGRES_DB=${POSTGRES_DB}
>     
>       db:
>         image: postgres:13
>         restart: always
>         environment:
>           - POSTGRES_USER=${POSTGRES_USER}
>           - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
>           - POSTGRES_DB=${POSTGRES_DB}
>         volumes:
>           - ./db_data:/var/lib/postgresql/data

## Edit backend/Dockerfile
### Enter the backend/Dockerfile file using either nano or vi and enter the following text 
>     FROM python:3.9
>     WORKDIR /app
>     COPY . .
>     
>     RUN pip install --no-cache-dir -r requirements.txt
>     
>     EXPOSE 8000
>     
>     CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
