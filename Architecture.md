
---

## 🏗️ 6. Page 3: **Architecture**

Title: “Architecture”

```markdown
# System Architecture

## Overview
The Fitness Tracker API is built using ASP.NET Core Minimal APIs for simplicity and modularity.

Layers
- Presentation Layer – Handles HTTP requests and routing via `Program.cs`
- Business Logic Layer – Processes calorie, exercise, and progress data (to be expanded in v1.0)
- Data Access Layer – Placeholder for database integration (e.g., MongoDB or SQL)

### Key Components
| Component | Description |
|------------|-------------|
| `Program.cs` | Defines routes, endpoints, and Swagger configuration |
| `Dockerfile` | Defines build instructions for containerization |
| `FitnessTracker.Api.csproj` | Lists dependencies and build configuration |

Future Integrations
- Persistent data storage
- Suggestion engine using ML/AI logic
