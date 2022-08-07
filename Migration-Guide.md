1. Navigate to ProjectBank/Infrastructure and run the following command in a powershell terminal with a fitting name for the migration

```powershell
dotnet ef migrations add SomeFittingName -s ../Server
```

2. Run the following command 

```powershell
dotnet ef database update -s ../Server 
```