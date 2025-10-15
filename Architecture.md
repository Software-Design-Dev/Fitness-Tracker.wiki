# 🏗️ Architecture

### 🧠 Overview
The Fitness Tracker system is built as a modular **ASP.NET Core Web API** designed to track calories, store user data, and recommend exercises.  
The application follows a **three-layer architecture** pattern that separates presentation, business logic, and data access to improve maintainability and scalability.

---

## 🧩 System Overview
The application’s core layers are:

1. **API Layer (Controllers)** — Handles incoming HTTP requests and routes them to services.  
2. **Business Logic Layer (Services)** — Contains the main logic for authentication, calorie tracking, and exercise suggestions.  
3. **Data Layer (Models / Repositories)** — Defines entity models and interacts with the database or in-memory collections.

---

## ⚙️ Architectural Diagram
```text
 ┌───────────────────────────┐
 │     Client Interface      │
 │ (Postman / Swagger / App) │
 └─────────────┬─────────────┘
               │ HTTP
 ┌─────────────▼─────────────┐
 │     ASP.NET Core API      │
 │    (Controllers Layer)    │
 ├─────────────┬─────────────┤
 │    Services / Logic       │
 │ (Auth, Calories, Exercise)│
 ├─────────────┬─────────────┤
 │ Models / Data Access      │
 │ (Entity Framework / JSON) │
 └─────────────┬─────────────┘
               │
       ┌───────▼────────┐
       │   Database /    │
       │  Local Storage  │
       └─────────────────┘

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


🔄 Request Flow

Client (Swagger, Postman, or Mobile App) sends an HTTP request.

The Controller receives the request and validates input.

The request is passed to a Service (business logic).

The Service reads/writes data via Models or a repository.

The response is serialized to JSON and sent back to the client.

💡 Design Principles

Separation of Concerns: Each layer handles a single responsibility.

Dependency Injection: Services are registered and injected via Program.cs.

RESTful Design: Endpoints follow standard HTTP verbs and return structured JSON.

Scalability: Architecture allows adding new features (e.g., goals, steps, or profiles) without major refactoring.

Testability: Controllers and services can be tested independently.

Client (POST /api/calories)
        │
        ▼
CaloriesController.cs → CalorieService.cs → CalorieEntry.cs
        │
        ▼
     Response JSON → { "id": "c1", "message": "Entry created" }


🧠 Future Improvements
Integrate Entity Framework Core with SQL or PostgreSQL for persistent storage.

Add user registration and password hashing for secure onboarding.

Implement caching (Redis) for frequently accessed endpoints.

Build a mobile or web client that consumes the API.

Deploy the Dockerized app to Azure App Service or AWS ECS.



