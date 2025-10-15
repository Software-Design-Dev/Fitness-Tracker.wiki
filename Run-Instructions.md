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

Error:                     Cause:                            Fix:
Port Already in use     Another App using port 8080   Change port in launch.settings.json
Dotnet not recognized      .NET SDK not installed  https://dotnet.microsoft.com/download  
Build Failed               Missing NuGet packages  Run dotnet restore


