initialization

The migrations need to be in the same assembly as your [ApplicationDbContext] 

You need to run the command from the [DataAccess] directory:

dotnet ef migrations add InitialCreate --startup-project "..\WebAPI\SmartCityWebAPI.csproj"

dotnet ef database update --startup-project "..\WebAPI\SmartCityWebAPI.csproj"

dotnet ef migrations remove --startup-project ..\WebAPI\SmartCityWebAPI.csproj

-----------------------

AuthType
Admin
Staff
Contractor
Concillor

Designation
TechnicalOfficer
Manager
Developer
Tester
Administractor
Coordinator

User seed

