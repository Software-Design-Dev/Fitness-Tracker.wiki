# 🏋️‍♀️ Fitness Tracker Application

### 👨‍💻 Created by: Jordan Broomfield  
**Course:** CSCI 487 – Software Design & Development  
**Instructor:** Mr. Benjamin Standfield  
**Semester:** Fall 2025  

---

## 🧠 Overview
The **Fitness Tracker** is a health-focused application that helps users monitor their calorie intake, log meals, and receive personalized exercise recommendations based on their profile.  
This project demonstrates backend design, API documentation, Docker deployment, and proper technical documentation using the **ASP.NET Core Web API** framework.

The system was developed as part of the **CSCI 487 Midterm Project** to showcase skills in backend development, software documentation, and collaborative workflow through GitHub.

---

## 🚀 Key Features
- 🔐 **User Authentication** – Secure login with JWT tokens  
- 🍎 **Calorie Logging** – Track daily meals and calories  
- 📈 **Progress History** – View stored calorie entries over time  
- 🏋️ **Exercise Suggestions** – Auto-generated workout plans  
- 💾 **Data Models** – Manage user profiles and food logs  
- 🧪 **Testing** – Includes automated `Test.cs` and `/health` endpoint checks  
- 🐳 **Docker Integration** – Runs in a containerized environment for easy deployment  

---

## 🧱 Technology Stack
| Layer | Technology | Description |
|-------|-------------|-------------|
| **Backend** | ASP.NET Core 8.0 (C#) | RESTful Web API architecture |
| **Language** | C# / .NET 8.0 SDK | Core programming and runtime environment |
| **Testing** | xUnit + FluentAssertions | Unit and integration testing |
| **Documentation** | Swagger (OpenAPI 3.0) | Auto-generated API docs |
| **Containerization** | Docker | For consistent deployment and runtime |
| **IDE** | Visual Studio 2022 / VS Code | Development & debugging |
| **Version Control** | Git / GitHub | Collaboration and Wiki documentation |

---

## 🧩 Project Objectives
1. Design and implement a working REST API backend in C#.  
2. Demonstrate authentication, CRUD operations, and JSON responses.  
3. Apply structured software architecture using controllers, services, and models.  
4. Containerize the application with Docker for consistent deployment.  
5. Produce clear API documentation, a user manual, and a developer guide on GitHub Wiki.

---

## 🧭 Architecture Summary
The system follows a **three-layer architecture**:
1. **Controllers** – Handle HTTP requests and responses.  
2. **Services** – Business logic for calorie tracking and exercises.  
3. **Models / Data Access** – Defines entities (User, CalorieEntry, ExerciseSuggestion).  

📖 See the full [[Architecture]] page for details and a diagram.

---

## 🧪 API Testing
The backend includes a dedicated **Health Endpoint (`/health`)** and unit tests under the `FitnessTracker.Tests` project.  
Endpoints are verified using **xUnit**, **Swagger**, and **Postman**.

---
📦 Deliverables

✅ API Documentation – Endpoints, methods, and responses
✅ User Manual – Step-by-step guide (PDF & Word)
✅ Developer Guidelines – Setup + run instructions on GitHub Wiki
✅ Docker Deployment – Reproducible runtime
✅ Testing Documentation – xUnit and manual tests

📚 Wiki Navigation

[[Getting Started]]

[[Architecture]]

[[Run Instructions]]

[[Testing Guide]]

[[API Reference]]

[[Third-Party References]]

[[Developer Notes]]

[[User Manual]]

📫 Contact / Credits

Technical Writer & Developer: Jordan Broomfield
Instructor: Mr. Benjamin Standfield
Course: CSCI 487 – Software Design & Development

Quality Assurance: Ethan Johnson
Instructor: Mr. Benjamin Standfield
Course: CSCI 487 – Software Design & Development

## 🐳 Deployment

**Commands:**
```bash
docker build -t fitness-tracker-api .
docker run -p 8080:8080 fitness-tracker-api


