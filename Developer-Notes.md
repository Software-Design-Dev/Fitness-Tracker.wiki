
---

## 💡 **Developer Notes (.NET / C# Version)**
```markdown
# Developer Notes (.NET / C#)

### 🧠 Overview
This page documents the structure, configuration, and development practices for the Fitness Tracker API.

---

## 🧱 Project Structure


---

## ⚙️ Key Files
| File | Description |
|------|--------------|
| **Program.cs** | Main entry point — configures middleware and endpoints |
| **Controllers/** | Defines each REST API endpoint |
| **Models/** | Defines data structures used by the API |
| **Services/** | Business logic layer |
| **Test.cs** | Contains automated xUnit tests |
| **Dockerfile** | Containerizes the app for deployment |

---

## ⚙️ Environment Variables
| Variable | Description |
|-----------|--------------|
| `ASPNETCORE_ENVIRONMENT` | Set to `Development` or `Production` |
| `ASPNETCORE_URLS` | URL binding for API (e.g. `http://+:8080`) |
| `JWT_SECRET` | Secret key for token signing |
| `ConnectionStrings__Default` | Database connection string (if used) |

---

## 🧩 Future Improvements
- Add registration & password hashing
- Integrate a SQL or PostgreSQL database
- Implement calorie goal tracking
- Build a mobile client app with MAUI or React Native
- Add CI/CD pipeline with GitHub Actions

---

## 👨‍💻 Maintainers
- **Technical Writer:** Jordan Broomfield  
- **Instructor:** Mr. Benjamin Standfield  
- **Course:** CSCI 487 — Software Design & Development

