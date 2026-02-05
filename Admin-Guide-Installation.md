# 🛠️ Installation Guide – Jobify CVUT

This document describes the steps required to configure and run the **Jobify CVUT** system in a local environment.

---

## 📋 1. System Requirements

Before starting, ensure you have the following installed:

- **Java Development Kit (JDK):** Version **17**  
  (Required by `build.gradle.kts`)
- **Database:** PostgreSQL (version **14** or higher recommended)
- **Operating System:** Windows, macOS, or Linux

> **Note:** Node.js and Docker are **not required** for basic execution, as the frontend is served statically by the backend.

---

## ⚙️ 2. Environment Configuration

The project uses `application.properties` for configuration.  
You must define the following environment variables or configure them directly in  
`src/main/resources/application.properties`.

### Mandatory Variables

| Variable | Description | Example |
|--------|-------------|---------|
| `DB_URL` | JDBC connection URL | `jdbc:postgresql://localhost:5432/jobify_db` |
| `DB_USER` | PostgreSQL username | `postgres` |
| `DB_PASSWORD` | PostgreSQL password | `password123` |
| `DISCORD_TOKEN` | Discord bot token | `MTIzND...` |
| `OPENAI_API_KEY` | OpenAI API key | `sk-proj-...` |

---

## 🗄️ 3. Database Setup

1. Ensure the PostgreSQL service is running.
2. Create an empty database (for example: `jobify_db`).
3. Execute the initial schema script to create the required tables (`student`, `opportunities`, `feedback`, etc.).

**Schema file location:**
- `database-schema.sql`  
  (Located in the project root or in `src/main/resources/`)

**Example command:**
```bash
psql -U postgres -d jobify_db -f database-schema.sql
🚀 4. Running the Project (Backend + Frontend)
The frontend is integrated into the backend and served as static content by Spring Boot.
Only the Java service needs to be started.

Option A: Using Gradle Wrapper (Recommended)
Linux / macOS:

./gradlew bootRun
Windows:

gradlew.bat bootRun
Option B: Build JAR and Run Manually
# Build the project (skip tests for faster build)
./gradlew build -x test

# Run the application
java -jar build/libs/discord-ai-bot-java-0.0.1-SNAPSHOT.jar
✅ 5. Verification
Once the log message
Started JobifyBackendApplication in ... seconds
appears, verify that the system is running correctly.

Backend Status
Open in browser:
http://localhost:8080/api/status

Expected response:
✅ Jobify Backend is online...

Frontend (Web UI)
Open:
http://localhost:8080/
or
http://localhost:8080/index.html

You should see the Jobify landing or login page.

🛠️ 6. Basic Troubleshooting
Database connection refused
Ensure PostgreSQL is running on port 5432 and credentials in application.properties are correct.

Java version mismatch
Run java -version and verify that Java 17 is installed and active.

Port already in use
Change the server port in application.properties:

server.port=8081
