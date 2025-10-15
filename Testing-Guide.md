
---

## 🧪 **Testing Guide (C# Version)**
```markdown
# Testing Guide (.NET / C#)

### 🧠 Overview
This page describes how to run and structure tests for the Fitness Tracker API.

---

## 🧩 Test Framework
The project uses **xUnit** for unit and integration testing, located in:


Each test class corresponds to a feature (e.g., AuthenticationTests, CalorieTests).

---

## 🧪 Run All Tests
From the solution root, run:
```bash
dotnet test

Test Run Successful.
Total tests: 8
Passed: 8

🧠 Example: Health Endpoint Test
[Fact]
public async Task Health_Endpoint_Returns_OK()
{
    var client = _factory.CreateClient();
    var response = await client.GetAsync("/health");
    response.EnsureSuccessStatusCode();
}

🔍 Manual API Testing

Use Swagger or Postman to manually test endpoints:

GET /health → returns “Healthy”

POST /api/auth/login → returns JWT

POST /api/calories → logs calories

GET /api/exercises/suggest → retrieves exercise suggestions

⚙️ Troubleshooting Tests
Problem:                      Solution:
Test Project not found       Check .csproj path in test command
Failing HTTP test            Ensure API project is running or use WebApplicationFactory
JWT token expired            Generate new token via /auth/login

## 🔐 Authentication
### POST `/api/auth/login`
Authenticates a user and returns a JWT token.

**Request Body**
```json
{
  "email": "demo@example.com",
  "password": "password"
}
Response

json
Copy code
{
  "success": true,
  "token": "<JWT_TOKEN>"
}

🍎 Calorie Logging
POST /api/calories

Logs a new calorie entry.

Auth Required: ✅ Bearer Token
Request Body

{
  "mealType": "lunch",
  "calories": 600,
  "notes": "Chicken wrap"


{
  "id": "c1",
  "message": "Entry created"
}

GET /api/calories

Retrieves calorie history for the current user.

Auth Required: ✅ Bearer Token
Query Parameters

[
  { "id": "c1", "date": "2025-10-15", "mealType": "breakfast", "calories": 350 }
]

🏋️ Suggested Exercises
GET /api/exercises/suggest

Generates workout recommendations.

Auth Required: ✅ Bearer Token
Response

[
  { "exerciseName": "Jogging", "durationMinutes": 25, "estimatedCalories": 220 }
]

💓 Health Check
GET /health

Confirms API status.

Response

Healthy
