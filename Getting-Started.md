# 🚀 Getting Started

### 🧠 Overview
This guide walks developers and testers through setting up the **Fitness Tracker ASP.NET Core Web API** locally for the first time.  
It includes steps for cloning the repository, configuring environment variables, restoring dependencies, and running the project in Visual Studio, VS Code, or Docker.

---

## 🧱 Prerequisites
Before you begin, make sure you have the following tools installed:

| Tool | Description | Link |
|------|--------------|------|
| **.NET SDK 8.0+** | Required to build and run the project | https://dotnet.microsoft.com/download |
| **Visual Studio 2022** or **VS Code** | IDE or text editor for development | https://visualstudio.microsoft.com/ / https://code.visualstudio.com/ |
| **Git** | For cloning the repository | https://git-scm.com/downloads |
| **Postman** or **Swagger UI** | For API testing | https://www.postman.com/ |
| **Docker Desktop** (optional) | To run the app in a container | https://www.docker.com/ |

---

## 🧩 Clone the Repository
1️⃣ Open your terminal or Git Bash and run:
```bash
git clone https://github.com/<your-username>/FitnessTracker.git
cd FitnessTracker
code .

⚙️ Configure Environment Variables

In the project root (or under /src/FitnessTracker.Api/), create a file named:

appsettings.Development.json

Add this sample configuration (adjust values as needed):

{
  "JwtSettings": {
    "Secret": "yoursecretkeyhere",
    "Issuer": "FitnessTracker",
    "Audience": "FitnessTrackerUsers"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}

🛠️ Restore and Build

Run the following commands from the root directory:

dotnet restore
dotnet build


If you’re using Visual Studio:

Open the solution file .sln

Select Build > Build Solution (Ctrl+Shift+B)

▶️ Run the API
Option 1: Using .NET CLI
dotnet run --project src/FitnessTracker.Api/FitnessTracker.Api.csproj


Then visit:

http://localhost:8080/swagger

🧪 Test the Setup

Check if the API is running by visiting:

http://localhost:8080/health


Expected response:

Healthy


