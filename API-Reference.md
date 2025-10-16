
---

## 🌐 **API Reference (C# / ASP.NET Core)**
```markdown
# API Reference (.NET / ASP.NET Core)

### 🧠 Overview
This is the official documentation of all REST API endpoints for the Fitness Tracker Web API.

> Base URL: `http://localhost:8080/api`

---

## 🔐 Authentication
### POST `/api/auth/login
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
**Authorization:** ✅ Bearer Token required
Logs a new calorie entry.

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
**Authorization:** ✅ Bearer Token required
**Query Parameters**
| Parameter | Type   | Required | Description               |
|-----------|--------|----------|---------------------------|
| startDate | string | No       | Optional start date filter (YYYY-MM-DD) |
| endDate   | string | No       | Optional end date filter (YYYY-MM-DD) |


**Response Example**
```json
[
  { "id": "c1", "date": "2025-10-15", "mealType": "breakfast", "calories": 350 },
  { "id": "c2", "date": "2025-10-15", "mealType": "lunch", "calories": 600 }
]


🏋️ Suggested Exercises
GET /api/exercises/suggest
**Authorization:** ✅ Bearer Token required

Generates workout recommendations.

**Response** 
```json
[
  { "exerciseName": "Jogging", "durationMinutes": 25, "estimatedCalories": 220 },
  { "exerciseName": "Push-ups", "durationMinutes": 15, "estimatedCalories": 100 }
]


💓 Health Check
GET /health

Confirms API status.

**Response**

Healthy






