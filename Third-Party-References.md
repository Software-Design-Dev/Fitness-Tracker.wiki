# Third-Party References

These tools, libraries, and services are used by the Fitness Tracker (**C# / .NET**) project.

| Library / Tool | Purpose | Link |
|---|---|---|
| **.NET SDK (8.0)** | Build, run, and publish the app | https://learn.microsoft.com/dotnet/core/ |
| **ASP.NET Core Web API** | Web framework for REST endpoints | https://learn.microsoft.com/aspnet/core/?view=aspnetcore-8.0 |
| **Microsoft.AspNetCore.Authentication.JwtBearer** | JWT bearer authentication middleware | https://www.nuget.org/packages/Microsoft.AspNetCore.Authentication.JwtBearer/ |
| **Microsoft.AspNetCore.Identity** | Password hashing & identity helpers (optional) | https://learn.microsoft.com/aspnet/core/security/authentication/identity |
| **Entity Framework Core** (provider optional) | Data access ORM (if used) | https://learn.microsoft.com/ef/core/ |
| • EF Core Provider: **SqlServer** / **Npgsql** / **Sqlite** | Database provider (choose what your app uses) | https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/ • https://www.nuget.org/packages/Npgsql.EntityFrameworkCore.PostgreSQL/ • https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.Sqlite/ |
| **Swashbuckle.AspNetCore (Swagger)** | Interactive API docs (OpenAPI) | https://github.com/domaindrivendev/Swashbuckle.AspNetCore |
| **xUnit** (or **NUnit** / **MSTest**) | Unit testing framework | https://xunit.net/ |
| **FluentAssertions** (optional) | Clean, readable test assertions | https://fluentassertions.com/ |
| **Serilog** (optional) | Structured logging | https://serilog.net/ |
| **AutoMapper** (optional) | Object–object mapping | https://automapper.org/ |
| **Docker** 🐳 | Containerization and reproducible runtime | https://www.docker.com/ |
| **Visual Studio 2022** / **VS Code** | IDE / editor | https://visualstudio.microsoft.com/ • https://code.visualstudio.com/ |
| **Postman / Swagger UI** | API testing and visualization | https://www.postman.com/ |
| **Git / GitHub** | Version control and docs hosting | https://git-scm.com/ |

---

## 🐳 Docker Usage
Docker is used to containerize the ASP.NET Core Web API for consistent deployment.

**Build & Run (single container):**
```bash
docker build -t fitness-tracker-api .
docker run -p 8080:8080 fitness-tracker-api

# Restore packages
dotnet restore

# Build
dotnet build -c Release

# Run (API project)
dotnet run --project src/FitnessTracker.Api/FitnessTracker.Api.csproj

```dockerfile
# -------- Build stage --------
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# copy solution and restore
COPY . .
# Restore (adjust path to your .csproj)
RUN dotnet restore src/FitnessTracker.Api/FitnessTracker.Api.csproj

# Build & publish
RUN dotnet publish src/FitnessTracker.Api/FitnessTracker.Api.csproj -c Release -o /app/publish

# -------- Runtime stage --------
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish ./

# ASP.NET Core in container typically binds to a single port
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "FitnessTracker.Api.dll"]


bash
Copy code
**/bin/
**/obj/
**/.vs/
**/.vscode/
**/*.user
**/*.suo
*.env
.git
.gitignore
Dockerfile.*
README.md
