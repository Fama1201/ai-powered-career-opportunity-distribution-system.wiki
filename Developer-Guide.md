
This guide describes the system architecture, major components, API structure, bot implementation, configuration, and how to build/run the project.

---

## 1) High-level architecture

Jobify CVUT consists of:
- **Spring Boot Backend**: REST API for authentication, profiles, CVs, opportunities, applications, dashboard, AI features, notifications, and HR functionality
- **Web Frontend**: responsive UI (student and HR dashboards, light/dark themes)
- **Discord Bot (JDA 5.0)**: interactive onboarding, CV processing, job matching, GPT career advisor
- **PostgreSQL (NeonDB)**: persistent storage (users, profiles, opportunities, applications, interactions, notifications, feedback, etc.)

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
- All endpoints require a JWT Bearer token in the Authorization header except public endpoints.

Authorization header format:
- `Authorization: Bearer <accessToken>`

REST behavior:
- Standard HTTP codes: 200, 201, 400, 401, 403, 404, 500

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
- `POST /api/cv/upload` (PDF only, max 5MB, multipart/form-data)
- `PUT /api/cv/update` (application/json)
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
- `GET /health` → `{"status":"UP","timestamp":"ISO-8601"}`

---

## 5) Security (JWT + RBAC)

### JWT details
- Password hashing: BCrypt (strength 12)
- Token validity:
  - access token: 24 hours
  - refresh token: 7 days
- Refresh: `POST /api/auth/refresh`

### RBAC summary (documented)
- STUDENT:
  `/api/profile/*, /api/cv/*, /api/opportunities/*, /api/applications/*, /api/dashboard/*, /api/ai/*, /api/notifications/*`
- HR:
  `/api/hr/*, /api/opportunities (POST/PUT/DELETE), /api/applications (view all for their jobs)`
- Anonymous:
  `/api/auth/*, /health, /api/opportunities (GET only)`

---

## 6) Discord bot implementation

### Bot commands
- `!start` — initialize bot interaction and show action buttons
- `!status` — check bot operational status
- `!fetch` — get top 5 personalized job matches
- `!ask <question>` — ask AI career advisor
- `!clean <number>` — delete recent messages (1–100)

### Interactive buttons
- Create Profile
- Upload CV
- Match Jobs
- Ask GPT

### CV processing (PDFBox)
Implementation file:
- `src/main/java/util/PdfUtils.java`

CV extraction includes:
- Personal info (name/email/phone/location via patterns)
- Technical skills (languages/frameworks/tools)
- Education parsing
- Experience parsing (job titles, dates, responsibilities)

### OpenAI integration
Implementation file:
- `src/main/java/bot/GPTClient.java`

Documented settings:
- Model: `gpt-4-turbo-preview`
- Max tokens: 2000
- Temperature: 0.7
- Context includes: profile data, CV content, saved jobs/preferences, and chat history

---

## 7) Environment variables

Required:
- `DISCORD_TOKEN` — Discord bot token
- `DB_URL` — PostgreSQL JDBC URL
- `DB_USER` — database username
- `DB_PASSWORD` — database password
- `JWT_SECRET` — JWT signing secret

Optional:
- `OPENAI_API_KEY` — required to enable AI features
- `SERVER_PORT` — Spring server port (default 8080)

---

## 8) Build and run

Build everything:
```bash
./gradlew clean build
