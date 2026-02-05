
This guide explains how HR users access the web system, publish opportunities, manage applicants, and what limitations to expect.

---

## 1) HR access and authentication

### Register (HR)
- `POST /api/hr/auth/register`

### Login (HR)
- `POST /api/hr/auth/login`

### Verify token
- `GET /api/hr/auth/verify-token`

### Logout
- `POST /api/hr/auth/logout`

### Forgot password
- `POST /api/hr/auth/forgot-password`

> HR endpoints require the role: `ROLE_HR` and a valid JWT token.

---

## 2) Publishing job opportunities (HR job management)

Base path: `/api/hr/jobs`

### Create a job
- `POST /api/hr/jobs`

The job creation request supports fields typically used in the UI:
- title
- description
- job type
- application deadline
- URL
- wage
- home office
- benefits
- formal requirements
- technical requirements
- contact person
- company

### List your jobs
- `GET /api/hr/jobs`

### View a job
- `GET /api/hr/jobs/{jobId}`

### Update a job
- `PUT /api/hr/jobs/{jobId}`

### Change job status (open/closed)
- `PATCH /api/hr/jobs/{jobId}/status`

### Delete a job
- `DELETE /api/hr/jobs/{jobId}`

Expected behavior:
- Jobs created by HR appear in the global opportunities list.
- Students can browse jobs publicly and apply if authenticated.

---

## 3) Viewing applicants and managing the pipeline

HR pipeline routes are under `/api/hr`:

### List applications for a job
- `GET /api/hr/jobs/{jobId}/applications`

### View application detail
- `GET /api/hr/applications/{applicationId}`

### Update application status
- `PATCH /api/hr/applications/{applicationId}/status`

### Add notes to an application
- `POST /api/hr/applications/{applicationId}/notes`

Recommended HR workflow:
1. Publish a job
2. Monitor applications
3. Update status as the candidate progresses
4. Add notes for internal collaboration

---

## 4) Searching students and reviewing profiles/CVs

Base path: `/api/hr/students`

### Search students
- `GET /api/hr/students/search`

### View a student profile
- `GET /api/hr/students/{studentId}/profile`

### View a student CV text
- `GET /api/hr/students/{studentId}/cv`

Expected behavior:
- HR can review student profile keywords and CV text to understand fit.
- Matching scores are primarily shown to students (dashboard matches), but HR can still evaluate students manually.

---

## 5) Limitations and expected behavior

### 1) Role separation
- HR endpoints (`/api/hr/**`) are HR-only.
- Student tokens cannot access HR routes.

### 2) Candidate communication
- The system supports applications, statuses, and notes.
- Direct messaging inside the platform may be limited depending on deployment.
- HR typically contacts students externally using contact details if provided in CV/profile.

### 3) Matching
- Matching is keyword-based; quality depends on:
  - student skills
  - student career interest
  - CV text quality and presence
  - job description completeness

### 4) Job quality signals
- The matching score includes a small bonus if jobType is present.
- Poorly filled job descriptions reduce match quality.

---

## 6) Common HR issues

### “401/403 unauthorized”
- Ensure you're logged in as HR and your JWT is stored correctly in the HR portal.

### Jobs not visible to students
- Ensure job status is set to open/active.
- Ensure the students are viewing the right list (public `/api/jobs`).

### No applicants appear
- Students must apply using the student portal (or API).
- Confirm that the job exists and is accessible.

### Student CV missing
- Student may not have uploaded a CV (CV is optional).
- Encourage students to upload PDF/TXT for best matching.
