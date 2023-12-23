1. [Install Docker](https://docs.docker.com/engine/install/) and [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Pull the project into your working directory with command `git clone https://github.com/rzLabs/Navislamia.git`
3. Open your terminal and navigate into the project (working-directory/Navislamia)
4. Set up your docker containers with command `docker compose up db`
5. Connect the database to your IDE. Username by default is “postgres” and the default password is “N@vislam1a”
    5.1 If you do not have an universal IDE for database connections, continue with step x.x to set up pgAdmin4 and connect the db-container
6. Run Navislamia once so the migrations have run and created required databases and tables for your environment
7. Configure MigrationTool to match your MSSQL and PSQL data. Run the MigrationTool to transfer your MSSQL Database to PSQL (at a later stage we will seed updated data directly into PSQL without the need for the MigrationTool)
8. At the current completed stage (stage - 1) we do not create an Auth database for PSQL but use the MSSQL Auth and accounts table. Make sure to update the accounts table to match the account of the transfered Character 


If you don't have a universal database IDE like DataGrip, I prepared another docker container for pgAdmin4.
[You can install pgAdmin4 yourself](https://www.pgadmin.org/download/) or set up the container with `docker compose up pgAdmin`. You can then access it via your web browser by visiting http://localhost:5050/browser/.

6. Open pgAdmin4 or if you used the container, visit http://localhost:5050/browser/
6.1 The credentials are in the “docker-compose.yaml”, the default username is “postgres@navislamia.com” and passwort is “N@vislam1a”.
6.2 Add a new server
![image](https://github.com/rzLabs/Navislamia/assets/38442981/2009c0ed-07dd-44d0-bfb1-12c9ebaf1544)
In tab “General” you can enter any name you want to display the server as. Switch to tab “Connection”, there you will need an IP.
To get the IP of the container run the command `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' navislamia-db-1` and paste this into “Host name/address”. In my case this is 172.19.0.2. 
This is how it should look like.

![image](https://github.com/rzLabs/Navislamia/assets/38442981/f1370047-c131-422b-a902-0a2fa1c11b44)

If you changed the name of the containers you can run your containers and check with `docker ps` which name your database uses — this is db-1 by default.

![image](https://github.com/rzLabs/Navislamia/assets/38442981/9dd0f8ce-9d43-4060-8251-d3f77afa4f84)
