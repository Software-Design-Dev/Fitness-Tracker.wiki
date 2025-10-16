# 💡 Developer Notes

### 🧠 Overview
This page provides technical details and insights for developers contributing to the **Fitness Tracker ASP.NET Core Web API** project.  
It includes the project structure, key files, environment configuration, coding practices, and future improvement ideas.

---

## 🧱 Project Structure
```text
FitnessTracker/
├── src/
│   └── FitnessTracker.Api/
│       ├── Program.cs
│       ├── Controllers/
│       │   ├── AuthController.cs
│       │   ├── CaloriesController.cs
│       │   ├── ExercisesController.cs
│       │   └── HealthController.cs
│       ├── Services/
│       │   ├── AuthService.cs
│       │   ├── CalorieService.cs
│       │   └── ExerciseService.cs
│       ├── Models/
│       │   ├── User.cs
│       │   ├── CalorieEntry.cs
│       │   └── ExerciseSuggestion.cs
│       ├── appsettings.json
│       └── FitnessTracker.Api.csproj
└── tests/
    └── FitnessTracker.Tests/
        └── Test.cs

🧩 Key Development Concepts
🧠 Dependency Injection

ASP.NET Core automatically injects dependencies via the built-in DI container.
Services are registered inside Program.cs like this:

builder.Services.AddScoped<IAuthService, AuthService>();
builder.Services.AddScoped<ICalorieService, CalorieService>();
builder.Services.AddScoped<IExerciseService, ExerciseService>();

🧠 Middleware Configuration

The app uses middleware to handle routing, authentication, and cross-origin requests:

app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

🧠 Authentication

JWT Bearer authentication is configured using Microsoft.AspNetCore.Authentication.JwtBearer.
Tokens are validated against the secret key in appsettings.json.
🧪 Testing

All automated tests are located in the FitnessTracker.Tests project.

To run them:

dotnet test


Example test in Test.cs:

[Fact]
public async Task Health_Endpoint_Returns_OK()
{
    var client = _factory.CreateClient();
    var response = await client.GetAsync("/health");
    response.EnsureSuccessStatusCode();
}

🐳 Docker Deployment

To build and run the containerized API:

docker build -t fitness-tracker-api .
docker run -p 8080:8080 fitness-tracker-api


The API will be available at:

http://localhost:8080


Swagger documentation (if enabled) will be at:

http://localhost:8080/swagger

💡 Coding Standards

Language: C# (.NET 8.0)

Style Guide: Follow standard .NET naming conventions.

Namespaces: Organized by feature (e.g., FitnessTracker.Api.Controllers).

Error Handling: Use try-catch blocks in service logic with proper HTTP responses.

Comments: XML-style documentation for methods and public classes.

Version Control: Commit frequently with descriptive messages. Example:

git commit -m "Added CalorieService and fixed JWT validation bug"

🧭 Future Improvements

✅ Add persistent database integration with Entity Framework Core.

✅ Implement full user registration and password hashing.

✅ Expand test coverage with integration tests for each controller.

✅ Add a frontend UI using React or .NET MAUI.

✅ Deploy to Azure App Service or AWS ECS using CI/CD pipelines.

✅ Add caching and performance metrics with Redis and Application Insights.

👨‍💻 Maintainers

Technical Writer & Developer: Jordan Broomfield

Instructor: Mr. Benjamin Standfield

Course: CSCI 487 – Software Design & Development

