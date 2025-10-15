# Run Instructions (.NET / C#)

### 🧠 Overview
This page explains how to run the Fitness Tracker ASP.NET Core Web API locally or inside Docker.

---

## 🚀 Running Locally

1️⃣ Open the project in **Visual Studio** or **VS Code**  
2️⃣ Make sure the **.NET SDK 8.0+** is installed:  
```bash
dotnet --version

dotnet restore
dotnet build
dotnet run --project src/FitnessTracker.Api/FitnessTracker.Api.csproj
http://localhost:8080

🧪 Run with Docker

docker build -t fitness-tracker-api .
docker run -p 8080:8080 fitness-tracker-api

<html>
<body>
<!--StartFragment--><html><head></head><body>
Error | Cause | Fix
-- | -- | --
Port already in use | Another app is using port 8080 | Change port in launchSettings.json
dotnet not recognized | .NET SDK not installed | Install from https://dotnet.microsoft.com/download
Build failed | Missing NuGet packages | Run dotnet restore

</body></html><!--EndFragment-->
</body>
</html>



