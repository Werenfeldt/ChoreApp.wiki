# Setup
1. Pull the main branch. 
2. Start your Docker App
3. You have to choose a password for your database and put it inside a .local folder. This folder has to be in the root project (at the same level as the solution file as seem below.) Put the password inside the db_password file and put the following connectionstring inside the connection_string file.

!**Remember to put your own password in the connectionstring**!

Server=127.0.0.1;Database=ChoreApp;User Id=sa;Password=[YourSuperCoolPassword]


3. Inside VSCode navigate to ProjectBank/Server and write this: 

```powershell
$connectionString = "Your Connectionstring from your connection_string file"
```

```powershell
dotnet user-secrets set "ConnectionStrings:ChoreApp" "$connectionString"
```

```powershell
docker compose up
```

4. Open up your Azure Data Studio


5. Add a new connection: 
> - Connection Type: Microsoft sql server
> - Server: 127.0.0.1
> - Auth type: SQL login
> - User name: sa
> - Password: Your Password

6. Verify that you can open the connection. 

7. In VSCode Open a new powershell, navigate to ChoreApp/Infrastructure and write:
```powershell
dotnet ef database update -s ../Web 
```
If it throws an error saying something like "the dotnet command doesnt exist" do this: 
```powershell
dotnet tool install --global dotnet-ef
```

If it throws an error saying that the tool is outdated do this: 
```powershell
dotnet tool update --global dotnet-ef
```

8. In VSCode Open a new powershell, navigate to ChoreApp.Web and write:
```powershell
dotnet run
```

If the app does not run it cause is probably that the latest migration is outdated. Follow the [[Migration Guide|Migration Guide]] and then start from step 8 and continue. 

9. Go to Azure Data Studio, refesh the database and verify that test data exists. 

Our Entities are not correct so the tables have not migrated correctly. 

10. From now on you do not need to run the docker compose to run the database. 

To start the database run: 
```powershell
docker start choreapp_db_1
```

To stop the database run: 
```powershell
docker stop choreapp_db_1
```
