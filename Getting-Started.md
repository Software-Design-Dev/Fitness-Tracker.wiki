Getting Started (Setup & Run)

Prerequisites
- .NET 8.0 SDK
- Visual Studio 2022 or VS Code
- Git installed
- Optional: Docker Desktop

Clone the Repository
```bash
git clone https://github.com/<JordanB04>/FitnessTracker.git
cd FitnessTracker

docker build -t fitnesstracker-api .
docker run -p 8080:8080 fitnesstracker-api

