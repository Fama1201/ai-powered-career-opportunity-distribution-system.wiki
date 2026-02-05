
This guide describes the system architecture, major components, API structure, bot implementation, configuration, and how to build/run the project.

---

## 1) High-level architecture

Jobify CVUT consists of:
- **Spring Boot Backend**: REST API for auth, profile, CV, opportunities, applications, dashboard, AI, notifications, HR functionality
- **Web Frontend**: responsive UI (student and HR dashboards, light/dark themes)
- **Discord Bot (JDA 5.0)**: interactive onboarding, CV processing, job matching, GPT career advisor
- **PostgreSQL (NeonDB)**: persistent data storage for users, profiles, opportunities, applications, interactions, notifications, feedback, etc.

---

## 2) Technology stack

Core technologies:
- Java 17
- Spring Boot 3.2.0
- Spring Security
- Spring Data JPA
- PostgreSQL
- JDA 5.0 (Discord API)
- Apache PDFBox (CV text extraction)
- OkHttp + Gson (HTTP + JSON)
- Lombok
- Gradle

---

## 3) REST API conventions

Base URL (local):
- `http://localhost:8080`

Auth requirement:
- Most endpoints require:
  `Authorization: Bearer <accessToken>`
- Public endpoints include authentication routes and `/health`.

REST behavior:
- Uses standard HTTP codes:
  200, 201, 400, 401, 403, 404, 500

---

## 4) API endpoint groups (documented)

### Authentication (`/api/auth`)
- `POST /api/auth/student/register`
- `POST /api/auth/student/login`
- `POST /api/auth/refresh`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`
- `GET /api/auth/verify/{token}`
- `POST /api/auth/validate-token`

### HR Authentication (`/api/hr/auth`)
- `POST /api/hr/auth/register`
- `POST /api/hr/auth/login`
- `POST /api/hr/auth/logout`
- `POST /api/hr/auth/forgot-password`

### Profile (`/api/profile`)
- `GET /api/profile/profile`
- `PUT /api/profile/profile`
- `GET /api/profile/settings/profile`
- `PUT /api/profile/settings/profile`

### CV (`/api/cv`)
- `GET /api/cv`
- `POST /api/cv/upload` (PDF only, max 5MB)
- `PUT /api/cv/update`
- `DELETE /api/cv`

### Opportunities (`/api/opportunities`)
- `GET /api/opportunities` (page, size, sort)
- `GET /api/opportunities/{id}`
- `GET /api/opportunities/search` (keyword, location, type)
- `POST /api/opportunities/{id}/save`
- `POST /api/opportunities/{id}/apply` (coverLetter optional)

### Applications (`/api/applications`)
- `GET /api/applications`
- `GET /api/applications/{id}`
- `PUT /api/applications/{id}/withdraw`

### Dashboard (`/api/dashboard`)
- `GET /api/dashboard/overview`
- `GET /api/dashboard/matches`
- `GET /api/dashboard/jobs/new`
- `GET /api/dashboard/applications/stats`
- `GET /api/dashboard/progress`

### AI (`/api/ai`)
- `POST /api/ai/chat`
- `GET /api/ai/chat/history`
- `POST /api/ai/cv-review`
- `POST /api/ai/career-advice`

### Notifications (`/api/notifications`)
- `GET /api/notifications`
- `PUT /api/notifications/{id}/read`
- `PUT /api/notifications/mark-all-read`

### Health
- `GET /health` → returns `{"status":"UP","timestamp":"ISO-8601"}`

---

## 5) Security (JWT + RBAC)

### JWT flow
- Passwords are hashed using BCrypt (strength 12).
- Login generates:
  - access token (24h validity)
  - refresh token (7d validity)
- Client stores tokens and sends access token on protected routes.

### RBAC summary
- STUDENT accesses:
  `/api/profile/*, /api/cv/*, /api/opportunities/*, /api/applications/*, /api/dashboard/*, /api/ai/*, /api/notifications/*`
- HR accesses:
  `/api/hr/*`
- Public access:
  auth endpoints and `/health` (and any explicitly public GET routes such as opportunities listing, depending on backend configuration).

---

## 6) Discord bot implementation

### Commands
- `!start` — initialize bot interaction and show action buttons
- `!status` — operational check
- `!fetch` — top 5 personalized AI-matched opportunities based on profile
- `!ask <question>` — GPT-powered career advice
- `!clean <number>` — delete recent messages (1–100)

### Interactive components (buttons)
- Create Profile: multi-step workflow (collects name/email/skills/education)
- Upload CV: prompts user to upload PDF CV; processes with PDFBox; extracts skills/education/experience
- Match Jobs: runs matching and returns top 5 with scores
- Ask GPT: opens GPT-based guidance chat and uses saved context/history

### CV processing (PDFBox)
Implementation file:
- `src/main/java/util/PdfUtils.java`

The PDF parsing supports extraction of:
- personal information (regex patterns)
- technical skills (languages, frameworks, tools)
- education information
- experience segments (dates, roles, companies, bullet responsibilities)

### OpenAI integration (GPT-4)
Implementation file:
- `src/main/java/bot/GPTClient.java`

Documented parameters:
- model: `gpt-4-turbo-preview`
- max tokens: 2000
- temperature: 0.7
- context includes: profile data, CV content, saved jobs, and previous chat history

---

## 7) Environment variables

Required:
- `DISCORD_TOKEN` — Discord bot authentication token
- `DB_URL` — PostgreSQL JDBC URL
- `DB_USER` — database username
- `DB_PASSWORD` — database password
- `JWT_SECRET` — signing secret for JWT

Optional:
- `OPENAI_API_KEY` — enable AI features via OpenAI

Optional:
- `SERVER_PORT` — Spring Boot server port (default 8080)

---

## 8) Build and run

### Build and test
```bash
./gradlew clean build
./gradlew test



