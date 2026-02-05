
This guide explains how HR users access Jobify CVUT and manage HR workflows.

---

## 1) HR access and authentication

HR authentication endpoints:
- `POST /api/hr/auth/register` — Register HR account (includes company info)
- `POST /api/hr/auth/login` — Login, returns JWT tokens
- `POST /api/hr/auth/logout` — Logout endpoint (requires authentication)
- `POST /api/hr/auth/forgot-password` — Request password reset

All protected requests must include:
- `Authorization: Bearer <accessToken>`

---

## 2) HR permissions (what HR users can access)

HR users can access:
- `/api/hr/*` — HR-specific routes and features
- `/api/opportunities` — HR can create/update/delete opportunities (POST/PUT/DELETE where allowed)
- `/api/applications` — HR can view applications for their job postings (as permitted)

---

## 3) Managing job opportunities (publishing workflow)

Opportunities are visible to students through:
- `GET /api/opportunities` (public listings are available as GET-only)
- `GET /api/opportunities/{id}`
- `GET /api/opportunities/search`

HR opportunity management is done via HR permissions:
- Create/update/delete opportunities via `/api/opportunities` where permitted for HR
- HR workflows may also use `/api/hr/*` routes depending on the backend implementation

---

## 4) Student matching and applications (how HR receives candidates)

Students apply using:
- `POST /api/opportunities/{id}/apply` (optional `coverLetter`)

Students can withdraw:
- `PUT /api/applications/{id}/withdraw`

HR can review applications for their postings using:
- `/api/applications` (HR scope: applications for their jobs)

---

## 5) Limitations and expected behavior

### Role separation
- Student tokens cannot access HR endpoints.
- HR tokens cannot access student-only endpoints unless explicitly permitted by RBAC.

### Matching quality depends on data
Matching quality is influenced by:
- completeness of student profiles
- presence/quality of uploaded student CV PDFs
- clarity and completeness of opportunity descriptions and requirements

---

## 6) Common HR issues and fixes

401/403 Unauthorized:
- Ensure you are logged in as HR and sending a valid HR access token.

No applicants:
- Confirm the opportunity exists and is visible.
- Students must apply via the student flow (`/api/opportunities/{id}/apply`).

Missing CV data:
- CV upload is optional for students.
- CV features require a PDF upload and must meet size/type limits.
