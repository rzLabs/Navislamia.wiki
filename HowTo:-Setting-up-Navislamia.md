1. [Install Docker](https://docs.docker.com/engine/install/) and [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Pull the project into your working directory with command `git clone https://github.com/rzLabs/Navislamia.git`
3. Open your terminal and navigate into your <workingdirectory>/Navislamia
4. Set up your docker containers with command `docker compose up db` and if you don't have a universal database IDE like DataGrip, I prepared another docker container for pgAdmin4. [You can install pgAdmin4 yourself](https://www.pgadmin.org/download/) or set up the container with `docker compose up pgAdmin`. This will set up pgAdmin4, and you can access it via your web browser with http://localhost:5050/browser/.
5. Open pgAdmin4 or if you used the container, visit http://localhost:5050/browser/ 
5.1 You will have to log in. The credentials are in the "docker-compose.yaml", the default username is "postgres@navislamia.com" and passwort is "N@vislam1a".
5.2. Add a new server
![image](https://github.com/rzLabs/Navislamia/assets/38442981/2009c0ed-07dd-44d0-bfb1-12c9ebaf1544)
The first tab “General” doesn't matter, you can enter any name you want to display it as. We are interested in the tab “Connection”. There you will need an IP, to get the IP of the container run the command `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' navislamia-db-1` and paste this into "Host name/address". In my case this is 172.19.0.2
![image](https://github.com/rzLabs/Navislamia/assets/38442981/f1370047-c131-422b-a902-0a2fa1c11b44).

If you changed the name of the containers you can run your containers and check with `docker ps` which name your database uses — this is db-1 by default.
![image](https://github.com/rzLabs/Navislamia/assets/38442981/9dd0f8ce-9d43-4060-8251-d3f77afa4f84)
