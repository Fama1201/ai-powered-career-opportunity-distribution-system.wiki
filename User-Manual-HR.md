
This guide explains how HR users access Jobify CVUT and manage HR workflows via `/api/hr/*`.

---

## 1) HR access and authentication

HR authentication endpoints:
- `POST /api/hr/auth/register` — register HR account (includes company info)
- `POST /api/hr/auth/login` — login, returns JWT tokens
- `POST /api/hr/auth/logout` — logout (invalidate tokens)
- `POST /api/hr/auth/forgot-password` — request password reset

All HR functionality is protected by role-based access and is available under:
- `/api/hr/*`

Clients must send:
`Authorization: Bearer <accessToken>`

---

## 2) HR responsibilities in the platform

HR users are responsible for:
- Managing HR account and company details
- Managing job opportunities through HR portal features
- Reviewing applicants and progressing candidates through the hiring pipeline

Students apply through:
- `POST /api/opportunities/{id}/apply` (optional coverLetter)

Students may withdraw using:
- `PUT /api/applications/{id}/withdraw`

---

## 3) Candidate pipeline overview (expected HR workflow)

Typical HR workflow:
1. Register and login as HR
2. Use HR portal features under `/api/hr/*`
3. Publish and manage opportunities through HR tools
4. Review applicants as they apply
5. Update candidate progression and record internal notes (as supported by HR implementation)
6. Monitor outcomes in the HR dashboard

---

## 4) Limitations and expected behavior

### Role separation
- Student routes are not accessible with HR token.
- HR routes (`/api/hr/*`) are not accessible with student token.

### Matching quality depends on student data
The quality of candidate matching depends heavily on:
- completeness of student profile
- presence and quality of student CV PDF
- clarity of job descriptions and requirements

### Communication expectations
The platform manages opportunities and applications.
If direct messaging is not part of your current build, contact with students happens externally (email/LinkedIn) using information provided by candidates.

---

## 5) Common HR issues and fixes

**401/403 Unauthorized**
- Ensure you are logged in as HR and sending the HR access token for `/api/hr/*` routes.

**No applicants**
- Confirm the opportunity exists and is visible.
- Students must apply via the student flow.

**Student CV missing**
- CV upload is optional, and students must upload a PDF for CV-based features.
