initialization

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

