
Welcome to **Jobify CVUT — AI-Powered Career Opportunity Distribution System**.

Jobify CVUT is an intelligent platform designed to connect **FIT ČVUT students** with relevant internship and job opportunities using AI-assisted matching. The system combines:
- a **Web Application** (Student + HR dashboards)
- a **Spring Boot REST API**
- a **Discord Bot** for interactive onboarding, CV processing, and job matching
- a **PostgreSQL database (NeonDB in production)** for persistent storage

---

## 1) What the system does

### Student features
- Register and log in (JWT authentication)
- Create and manage a student profile (skills, education, preferences/settings)
- Upload a CV (PDF) and update parsed CV data
- Browse and search opportunities
- Save opportunities to favorites
- Apply to opportunities (optional cover letter)
- Track applications and withdraw applications
- View personalized dashboard information and AI-matched opportunities
- Receive notifications and mark them as read
- Use AI career assistant features (chat, CV review, career advice)

### HR features
- Register and log in (JWT authentication)
- Manage HR features under `/api/hr/*`
- Create/update/delete opportunities (as permitted for HR)
- Review applications related to HR job postings (as permitted for HR)

---

## 2) User roles and access

### Student role (STUDENT)
Students can access:
- Profile management: `/api/profile/*`
- CV management: `/api/cv/*`
- Opportunities browsing and actions: `/api/opportunities/*`
- Applications (student scope): `/api/applications/*`
- Dashboard: `/api/dashboard/*`
- AI services: `/api/ai/*`
- Notifications: `/api/notifications/*`

### HR role (HR)
HR users can access:
- HR routes: `/api/hr/*`
- Opportunities management: `/api/opportunities` (POST/PUT/DELETE where allowed for HR)
- Applications access: `/api/applications` (view applications for their jobs)

### Anonymous access (no login)
Anonymous users can access:
- Authentication routes: `/api/auth/*`
- Health check: `/health`
- Public job listings: `/api/opportunities` (GET only)

---

## 3) How to access the system

### A) Web Application
- Local base URL: `http://localhost:8080`
- The web frontend calls the REST API and uses JWT Bearer tokens for protected endpoints.

### B) Discord Bot
The Discord bot supports onboarding and career interaction through commands and interactive buttons.

---

## 4) Authentication and sessions (how login works)

### JWT tokens
- Login returns an **access token** and a **refresh token**
- Clients store tokens (commonly in browser localStorage)
- Protected API calls require:
  `Authorization: Bearer <accessToken>`

### Token refresh
- If the access token expires, use:
  `POST /api/auth/refresh`

### Common auth endpoints

Student auth:
- `POST /api/auth/student/register`
- `POST /api/auth/student/login`
- `POST /api/auth/refresh`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`
- `GET /api/auth/verify/{token}`
- `POST /api/auth/validate-token`

HR auth:
- `POST /api/hr/auth/register`
- `POST /api/hr/auth/login`
- `POST /api/hr/auth/logout`
- `POST /api/hr/auth/forgot-password`

---

## 5) Basic workflow by role

### Student workflow (Web)
1. Register → `POST /api/auth/student/register`
2. Login → `POST /api/auth/student/login`
3. Create/update profile → `GET/PUT /api/profile/profile`
4. Manage profile settings → `GET/PUT /api/profile/settings/profile`
5. Upload CV (PDF) → `POST /api/cv/upload`
6. Browse/search opportunities:
   - `GET /api/opportunities`
   - `GET /api/opportunities/{id}`
   - `GET /api/opportunities/search`
7. Save or apply:
   - Save: `POST /api/opportunities/{id}/save`
   - Apply: `POST /api/opportunities/{id}/apply` (optional `coverLetter`)
8. Track applications:
   - `GET /api/applications`
   - `GET /api/applications/{id}`
   - Withdraw: `PUT /api/applications/{id}/withdraw`
9. Use dashboard:
   - `GET /api/dashboard/overview`
   - `GET /api/dashboard/matches`
   - `GET /api/dashboard/jobs/new`
   - `GET /api/dashboard/applications/stats`
   - `GET /api/dashboard/progress`
10. Notifications:
   - `GET /api/notifications`
   - `PUT /api/notifications/{id}/read`
   - `PUT /api/notifications/mark-all-read`
11. AI features:
   - `POST /api/ai/chat`
   - `GET /api/ai/chat/history`
   - `POST /api/ai/cv-review`
   - `POST /api/ai/career-advice`

### HR workflow (Web)
1. Register → `POST /api/hr/auth/register`
2. Login → `POST /api/hr/auth/login`
3. Use HR routes → `/api/hr/*`
4. Manage opportunities (HR permitted):
   - Use `/api/opportunities` POST/PUT/DELETE where allowed
5. Review job applications (HR permitted):
   - Access `/api/applications` for applications related to HR job postings

### Student workflow (Discord Bot)
Commands:
- `!start` — initializes bot interaction and shows action buttons
- `!status` — checks bot status
- `!fetch` — returns top 5 AI-matched opportunities based on profile
- `!ask <question>` — asks GPT-powered career advisor
- `!clean <number>` — deletes recent messages (1–100)

Interactive buttons:
- Create Profile
- Upload CV
- Match Jobs
- Ask GPT

---

## 6) Common actions and common errors

### Common actions (Student)
- Update profile and settings
- Upload a CV (PDF only)
- Search opportunities, save favorites, apply
- Track applications and withdraw if needed
- View AI-matched opportunities on dashboard
- Use AI assistant tools
- Read notifications and mark as read

### Common actions (HR)
- Use HR routes under `/api/hr/*`
- Manage opportunities (POST/PUT/DELETE where permitted)
- Review applications related to HR job postings

### Common errors and fixes

**401 Unauthorized / 403 Forbidden**
- Cause: missing/expired token or insufficient role permissions
- Fix: log in again; ensure you are using the correct Student vs HR account and a valid token

**CV upload fails**
- Cause: CV is not PDF or is larger than 5MB
- Fix: upload a PDF only and keep it ≤ 5MB

**Access token expired**
- Use refresh endpoint: `POST /api/auth/refresh`

---

## 7) Health check
- `GET /health`

Example response:
```json
{"status":"UP","timestamp":"ISO-8601"}
