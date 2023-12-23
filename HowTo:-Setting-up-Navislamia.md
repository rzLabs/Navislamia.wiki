1. [Install Docker](https://docs.docker.com/engine/install/) and [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Pull the project into your working directory with command `git clone https://github.com/rzLabs/Navislamia.git`
3. Open your terminal and navigate into the project (working-directory/Navislamia)
4. Set up your docker containers with command `docker compose up db`
5. Connect the database to your IDE. Username by default is “postgres” and the default password is “N@vislam1a”
    5.1 If you do not have an universal IDE for database connections, follow [HowTo: Set up pgAdmin](https://github.com/rzLabs/Navislamia/wiki/HowTo:-Setup-pgAdmin) to set up pgAdmin and the database connection
6. Run Navislamia once so the migrations have run and created required databases and tables for your environment
7. Configure MigrationTool to match your MSSQL and PSQL data. Run the MigrationTool to transfer your MSSQL Database to PSQL (at a later stage we will seed updated data directly into PSQL without the need for the MigrationTool)
8. At the current completed stage (stage - 1) we do not create an Auth database for PSQL but use the MSSQL Auth and accounts table. Make sure to update the accounts table to match the account of the transfered Character 
