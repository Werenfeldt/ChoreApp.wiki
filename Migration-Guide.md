## Add New Migration
1. Navigate to ChoreBank/Infrastructure and run the following command in a powershell terminal with a fitting name for the migration

```powershell
dotnet ef migrations add SomeFittingName -s ../Web
```

2. Run the following command 

```powershell
dotnet ef database update -s ../Web 
```

## RollBack/Delete Migration 
1. Navigate to ChoreBank/Infrastructure and run the following command in a powershell terminal with the name of the previous migration

```powershell 
dotnet ef database update [Last migration] -s ../Web  
```    

2. Run the following command 

```powershell 
dotnet ef migrations remove -s ../Web        
```  

Then follow "Add Migration"

