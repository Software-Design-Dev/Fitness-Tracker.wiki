## 🛠 QA & CI/CD Responsibilities

This section details the responsibilities and workflow for Quality Assurance and Continuous Integration / Continuous Deployment (CI/CD).

### 🧪 Testing Responsibilities
- Write and maintain **unit tests** and **integration tests** for API endpoints.
- Ensure all tests pass before code is merged into the develop or main branches.
- Use **xUnit** framework for automated testing.
- Run tests from the solution root:
```bash
dotnet test

CI/CD Integration

The project is integrated with a CI/CD pipeline (e.g., GitHub Actions).

Pipeline automatically:

Runs all tests on every pull request to the develop branch.

Blocks merges if tests fail.

Builds and deploys Docker images to the registry when a Git tag is pushed to main/master.

Docker build commands:

docker build -t fitness-tracker-api .
docker run -p 8080:8080 fitness-tracker-api