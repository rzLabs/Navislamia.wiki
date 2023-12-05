If you do not have dotnet ef installed, open project directory in your terminal and enter the command `dotnet tool install --global dotnet-ef`

1. Adding a migration
`dotnet ef migrations add Version<lastMigration + 1> -c ArcadiaContext -p .\Game\ -s .\DevConsole\`

2. Applying the migration
For this you can just compile and run Navi, the DevConsole will apply all migrations. 
You can also do it by hand with command `dotnet ef database update -c ArcadiaContext -p .\Game\ -s .\DevConsole\`

2. Deleting a migration
If you did not apply the migration you can just the command.
`dotnet ef migrations remove -c ArcadiaContext -p .\Game\ -s .\DevConsole\`

If it was already applied you need to update to a previous migration with the following command
`dotnet ef database update <name of previous migration>-c ArcadiaContext -p .\Game\ -s .\DevConsole\`
after that repeat Step 2.