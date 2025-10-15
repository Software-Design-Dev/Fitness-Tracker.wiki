
---

## 🧪 **Testing Guide**
```markdown
# Testing Guide

### 🧠 Purpose
This page describes how to test the Fitness Tracker API and verify that endpoints are functioning correctly.

---

## 🧩 Run Automated Tests
A placeholder test script is already included:
```bash
npm test

---

✅ Login Test

POST /api/auth/login
{
  "email": "demo@example.com",
  "password": "password"
}

Expected Response:
{
  "success": true,
  "token": "<JWT_TOKEN>"
}

---
✅ Log Calories

POST /api/calories
Headers:

Authorization: Bearer <JWT_TOKEN>

{
  "mealType": "breakfast",
  "calories": 320,
  "notes": "Eggs and toast"
}

---✅ View History

GET /api/calories
Headers:

Authorization: Bearer <JWT_TOKEN>

---
✅ Suggest Exercises

GET /api/exercises/suggest
Headers:

Authorization: Bearer <JWT_TOKEN>

Response:
[
  { "exerciseName": "Brisk Walk", "durationMinutes": 30, "estimatedCalories": 120 }
]


---

## 🌐 **API Reference**
```markdown
# API Reference

### 🧠 Overview
Below are all REST API endpoints used in the Fitness Tracker app, including methods, parameters, authentication, and example responses.

> Base URL: `http://localhost:3000/api`

---

## 🔐 Authentication
### POST `/auth/login`
**Description:** Logs in a user and returns a JWT token.  
**Method:** POST  
**Body:**
```json
{
  "email": "demo@example.com",
  "password": "password"
}

{
  "success": true,
  "token": "<JWT_TOKEN>"
}

POST /calories

Description: Logs a new calorie entry for the current day.
Auth: Required (Bearer <token>)
Body:

{
  "mealType": "lunch",
  "calories": 600,
  "notes": "Chicken wrap and fruit"
}

{
  "id": "c1",
  "message": "Entry created"
}

GET /calories

Description: Retrieves the user’s calorie history.
Auth: Required (Bearer <token>)
Query Parameters:

startDate — filter results after this date

endDate  — filter results before this date

Response:

[
  {
    "id": "c1",
    "date": "2025-10-15",
    "mealType": "breakfast",
    "calories": 300,
    "notes": "Oatmeal"
  }
]

🏋️ Suggested Exercises
GET /exercises/suggest

Description: Provides exercise suggestions based on user profile.
Auth: Required (Bearer <token>)
Response:

[
  {
    "exerciseName": "Jogging",
    "durationMinutes": 25,
    "estimatedCalories": 220
  }
]





