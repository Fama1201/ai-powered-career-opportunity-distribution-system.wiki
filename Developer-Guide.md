
This document explains the system architecture, core components, data flow, and development principles.

---

## 1) High-level overview

The project is a **Spring Boot** application that serves:
- A **REST API** under `/api/**`
- A **static web UI** (Student & HR portals) from `src/main/resources/static/`
- A **Discord bot** (JDA) for onboarding + opportunity fetching + GPT assistant

It uses:
- **PostgreSQL** for persistence
- **PDFBox** for CV text extraction
- **OpenAI** (optional) for GPT-based guidance
- **EXPERTS.AI** integration (Discord fetch flow)

---

## 2) Main components and responsibilities

### A) Web UI (static frontend)
Location:
- `src/main/resources/static/pages/`
  - `auth/` → login/register pages
  - `student/` → student portal pages
  - `hr/` → HR portal pages
- JS/CSS under:
  - `src/main/resources/static/js/`
  - `src/main/resources/static/css/`

Responsibilities:
- Provide forms and dashboards for Student and HR
- Store JWT tokens client-side
- Call backend endpoints via fetch/XHR

---

### B) Backend (Spring Boot REST API)
Namespace:
- `com.jobifycvut.backend.*`

Key layers:
- `controller/` → REST endpoints
- `service/` → business logic
- `model/` → entities
- `repository/` → persistence

Important controllers (API surface):
- `AuthenticationController` → `/api/auth/*`
- `HrAuthController` → `/api/hr/auth/*`
- `ProfileController` → `/api/profile`, `/api/settings/profile`
- `CvController` → `/api/cv/*`
- `OpportunityController` → `/api/jobs/*`
- `JobApplicationController` → `/api/applications/*`
- `DashboardController` → `/api/dashboard/*`
- `NotificationController` → `/api/notifications/*`
- `AiController` → `/api/ai/*`
- `HrJobController` → `/api/hr/jobs/*`
- `HrCandidatePipelineController` → `/api/hr/*` (pipeline)
- `HrStudentController` → `/api/hr/students/*`

---

### C) Security and authorization
File:
- `SecurityConfig`

Rules:
- Public:
  - `OPTIONS /**`
  - `/error`
  - `/api/status`
  - `/api/auth/**`
  - `/api/hr/auth/**`
  - `GET /api/jobs/**`
- Student-only:
  - `POST /api/jobs/*/apply`
  - `POST /api/jobs/*/save`
  - `/api/dashboard/**`
  - `/api/applications/**`
  - `/api/ai/**`
  - `/api/profile/**`
  - `/api/notifications/**`
  - `/api/cv/**`
- HR-only:
  - `/api/hr/**`
- Any other `/api/**`:
  - requires authentication

A custom JWT filter (`JwtAuthenticationFilter`) is installed before `UsernamePasswordAuthenticationFilter`.

---

### D) Matching engine
File:
- `MatchService`

Behavior:
- Extract keywords from:
  - student skills + career interest + CV text
  - job tech/formal requirements + title + description
- Score with weighted formula:
  - 50% skills overlap (Jaccard)
  - 30% interest match
  - 20% keyword match in title/description
  - +5 bonus if jobType exists
  - floor: if score is >0 but <30, bump to 30
  - cap at 100
- If student has no keywords:
  - returns recent opportunities as fallback

---

### E) CV ingestion
File:
- `CvController`

Supported input:
- multipart upload:
  - `file` (PDF/TXT)
  - `extractedText` (string, preferred if present)
Constraints:
- Max size: 5MB
- Types: PDF/TXT only
Storage:
- text saved in `StudentEntity.cvText`

---

### F) Discord bot (JDA)
Namespace:
- `bot.*`

Key files:
- `BotMain` → entry point
- `CommandHandler` → handles commands (`!status`, `!fetch`, `!ask`, `!clean`)
- `InteractionHandler` → button/select/menu/modals flows

Key features:
- OnReady: posts “🚀 Get Started” button to default guild channel
- `!fetch`: uses Student profile and calls EXPERTS.AI API client
- `!ask`: constructs a prompt including student profile and assigned opportunities, sends to GPTClient
- Resume upload in DMs is supported (PDF parsing)

External integration:
- `bot.api.OpportunityClient` (EXPERTS.AI)
- `bot.ai.GPTClient` (OpenAI)

---

## 3) Data flow between components

### Student (web) – profile + CV + matching
1. Student registers/logs in → receives JWT
2. Student updates profile via `/api/profile`
3. Student uploads CV via `/api/cv/upload` or `/api/cv/update`
4. Student opens dashboard:
   - `/api/dashboard/overview`
   - `/api/dashboard/matches` → calls `MatchService.findMatches`

### Student (web) – applying/saving
1. Student browses jobs via `GET /api/jobs`
2. Student saves job via `POST /api/jobs/{id}/save`
3. Student applies via `POST /api/jobs/{id}/apply`
4. Student tracks applications via `/api/applications`

### HR – job publishing + pipeline
1. HR registers/logs in → receives HR JWT
2. HR creates jobs via `POST /api/hr/jobs`
3. Students apply
4. HR reviews apps:
   - `GET /api/hr/jobs/{jobId}/applications`
   - `PATCH /api/hr/applications/{applicationId}/status`
   - `POST /api/hr/applications/{applicationId}/notes`

### Discord – fetch and GPT assistance
1. Bot posts “Get Started”
2. Student completes onboarding/profile via bot prompts (and DB/DAO writes)
3. Student runs `!fetch` in DM
4. Bot calls EXPERTS.AI API and stores opportunities for that Discord user
5. Student asks `!ask ...`
6. Bot includes:
   - student profile
   - assigned opportunities
   - question
   → sends to OpenAI (if configured)

---

## 4) Development principles (recommended for this repo)

### Keep controllers thin
Controllers should:
- validate input
- handle auth context
- call services
Services hold business logic.

### Centralize business rules in services
- Matching changes → `MatchService`
- HR workflow changes → HR services
- CV parsing rules → CV controller/service

### Be strict about security boundaries
- Never expose HR endpoints to students
- Verify ownership in HR pipeline operations where applicable

### Make external integrations resilient
- Wrap EXPERTS.AI failures (timeouts, empty results)
- Wrap OpenAI calls and provide a fallback message
- Log failures clearly

### Maintain stable API contracts for the UI
- Changes to request/response DTOs require corresponding UI updates

### Logging and debugging
- Log auth failures and invalid token errors
- Log CV upload parsing failures
- Log external API fetch results count and failures

---

## 5) Quick “where to edit” map

- API routes: `com/jobifycvut/backend/controller/*`
- Matching: `com/jobifycvut/backend/service/MatchService.java`
- Security rules: `com/jobifycvut/backend/security/SecurityConfig.java`
- CV extraction: `com/jobifycvut/backend/controller/CvController.java`
- Student UI: `src/main/resources/static/pages/student/*`
- HR UI: `src/main/resources/static/pages/hr/*`
- UI JS: `src/main/resources/static/js/*`
- Discord bot: `src/main/java/bot/*`
- EXPERTS.AI client: `src/main/java/bot/api/OpportunityClient.java`
- OpenAI client: `src/main/java/bot/ai/GPTClient.java`

---

## 6) Environment & run (developer quickstart)

### Requirements
- Java 17+
- PostgreSQL
- Discord bot token
- Optional: OpenAI API key

### Environment variables (bot/AI)
- `DISCORD_TOKEN`
- `OPENAI_API_KEY` (optional)

### Database
- Configure DB connection in Spring configuration (`application.properties` or env vars used by your setup).
- Ensure schema is present (tables for students, opportunities, applications, HR users, etc., depending on your DB migrations/scripts).

### Run
From the Gradle project:
- `./gradlew run`

(Ensure both the Spring Boot app and Discord bot entry wiring match your current `mainClass` configuration.)

---

If you change endpoints/DTOs, update:
1) controllers/services  
2) the static web JS that calls the API  
3) any Discord bot flow that depends on those structures
