# Run Instructions

## 1️⃣ Open the Project
Open the Fitness Tracker project in **Visual Studio 2022** or **VS Code**.

---

## 2️⃣ Check .NET SDK
Make sure .NET 8.0+ is installed:

```bash
dotnet --version

3️⃣ Build and Run
dotnet restore
dotnet build
dotnet run --project src/FitnessTracker.Api/FitnessTracker.Api.csproj

4️⃣ Run Tests
dotnet test

5️⃣ Manual API Testing

Use Swagger or Postman to test endpoints:

GET /health → returns "Healthy"

POST /api/auth/login → returns JWT

POST /api/calories → logs calories (requires JWT)

GET /api/exercises/suggest → retrieves exercise suggestions (requires JWT)

6️⃣ Run with Docker
docker build -t fitness-tracker-api .
docker run -p 8080:8080 fitness-tracker-api

