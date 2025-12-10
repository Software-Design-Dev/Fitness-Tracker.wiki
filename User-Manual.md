# 📘 **User Manual**

## 🧭 Introduction
The Fitness Tracker application allows users to log meals, track workouts, and view daily summaries. This manual explains how to install, run, and use the system from a *user’s perspective*, without needing any technical background.

---

## 💻 System Requirements
To use this application, users need:

- Windows, macOS, or Linux  
- **Docker Desktop**  
- Internet access for downloading the project  

---

## 🚀 Installing the Application

### **1️⃣ Clone the Repository**
Open a terminal and run:
git clone https://github.com/Software-Design-Dev/Fitness-Tracker.git


### **2️⃣ Move Into the Project Folder**
cd Fitness-Tracker


### **3️⃣ Build & Start the Application**
Using Docker Compose:


> This builds all containers and launches the API.

---

## 🏃‍♂️ Using the Application

Once the application is running, open your browser and go to:

### 👉 **http://localhost:8080/swagger**

Here, the user can:

- Add meals (calories + meal description)  
- Log workouts (type + duration)  
- View daily summaries  
- Track calories burned and consumed  
- Browse previous entries stored in JSON  

The Swagger UI provides buttons and forms the user can click to interact with the API.

---

## 🗂 Key User Actions

### 🍽 Add a Meal  
Navigate to **POST /meals**  
Enter:  
- meal name  
- calories  
- date  
Then click **Execute**.

---

### 🏋️ Log a Workout  
Use **POST /workouts**  
Add:  
- workout type  
- duration  
- date  

---

### 📅 View Daily Summary  
Use **GET /summary/{date}**  
This returns:  
- total calories eaten  
- total calories burned  
- list of logged items  

---

## 🛠 Troubleshooting

### ❗ Docker won’t start  
✔ Ensure Docker Desktop is running  
✔ Restart Docker if needed  

### ❗ Swagger page not loading  
Run:
docker compose down
docker compose up --build


### ❗ Repo won’t clone  
✔ Verify Git is installed  
✔ Check internet connection  

---

## 📞 Support
For additional help, refer to:

- **Developer Guide** – technical details  
- **API Reference** – endpoint documentation  

---

# 🎉 User Manual Complete!
This page provides everything a non-technical user needs to run and use the Fitness Tracker application.







