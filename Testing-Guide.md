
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



