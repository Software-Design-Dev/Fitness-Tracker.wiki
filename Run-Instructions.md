# Run Instructions

### 🧠 Overview
This page explains how to run the Fitness Tracker backend server after completing the setup steps.

---

## 🚀 Start the Server
From the project root:
```bash
cd server
npm install
npm run start

Automatic Restart Development:
npm run dev

Server Starts on:
http://localhost:3000

---

## 🔑 Demo Login
email: demo@example.com
password: password

---

#API URL Prefix
🧩 API URL Prefix

All endpoints are under the /api prefix, for example:

-POST /api/auth/login

-POST /api/calories

-GET /api/calories

-GET /api/exercises/suggest

---


## 🧠Common Errors
Error: Missing Token - Add Authorization: Bearer <token>
Invalid Credentials  - Use Demo Account or register new user
Port Already in Use  - Change PORT in .env