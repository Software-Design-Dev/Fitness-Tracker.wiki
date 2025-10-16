
---

## 🌐 **API Reference (C# / ASP.NET Core)**
```markdown
# API Reference (.NET / ASP.NET Core)

### 🧠 Overview
This is the official documentation of all REST API endpoints for the Fitness Tracker Web API.

> Base URL: `http://localhost:8080/api`

---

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
{
  "success": true,
  "token": "<JWT_TOKEN>"
}


🍎 Calorie Logging
POST /api/calories
Logs a new calorie entry.

Auth Required: ✅ Bearer Token
Request Body

json
Copy code
{
  "mealType": "lunch",
  "calories": 600,
  "notes": "Chicken wrap"
}

Response

{
  "id": "c1",
  "message": "Entry created"
}

GET /api/calories

Retrieves calorie history for the current user.

Auth Required: ✅ Bearer Token
Query Parameters

startDate string Optional filter start date
endDate   string Optional filter start date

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






