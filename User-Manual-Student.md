
This guide explains exactly how students should use Jobify CVUT: profile setup, CV upload, matching, browsing opportunities, and applying for jobs/internships.

---

## 1) Create a student account

### Register
Endpoint:
- `POST /api/auth/student/register`

What it does:
- Creates a student account (and initial profile data if included in the request).

### Login
Endpoint:
- `POST /api/auth/student/login`

What it returns:
- JWT access token (used on protected requests)
- JWT refresh token (used to refresh the access token)

### Token usage
For protected endpoints, include this header:
- `Authorization: Bearer <accessToken>`

### Refresh access token
If the access token expires, refresh it using:
- `POST /api/auth/refresh`

---

## 2) Create / update your student profile

Your profile is essential for good job matching. Complete it as early as possible and keep it updated.

### Profile endpoints
- `GET /api/profile/profile` — Get your profile
- `PUT /api/profile/profile` — Update your profile

### Profile settings endpoints
- `GET /api/profile/settings/profile` — Get profile settings/preferences
- `PUT /api/profile/settings/profile` — Update profile settings/preferences

### What to include (recommended)
- Skills: list real technologies/tools (example: Java, SQL, Spring, React, Docker, Git)
- Career interests: describe the roles/areas you want (example: backend internship, data analyst, frontend developer)

Tip: The more specific your skills and interests are, the better your matches will be.

---

## 3) Upload your CV (PDF only)

Uploading a CV improves matching and enables AI CV review.

### CV endpoints
- `GET /api/cv` — Get current CV data/metadata
- `POST /api/cv/upload` — Upload a new CV (multipart/form-data)
- `PUT /api/cv/update` — Update CV data manually (application/json)
- `DELETE /api/cv` — Delete your current CV

### CV upload requirements (important)
- File type: PDF only
- File size: max 5MB
- Upload format: multipart/form-data

### Tips for best CV parsing
- Use a text-based PDF (not a scanned image)
- Keep formatting simple (clear headings, consistent sections)

---

## 4) Browse and search opportunities

### Browse opportunities
- `GET /api/opportunities` — Paginated list (supports `page`, `size`, `sort`)
- `GET /api/opportunities/{id}` — Opportunity details

### Search opportunities
- `GET /api/opportunities/search` — Search/filter opportunities using parameters such as:
  - `keyword`
  - `location`
  - `type`

---

## 5) Save opportunities and apply

### Save an opportunity (favorites)
- `POST /api/opportunities/{id}/save`

### Apply to an opportunity
- `POST /api/opportunities/{id}/apply`
- Supports an optional `coverLetter` parameter

---

## 6) Track your applications

Application endpoints:
- `GET /api/applications` — List all your applications
- `GET /api/applications/{id}` — View one application
- `PUT /api/applications/{id}/withdraw` — Withdraw an application

---

## 7) Dashboard and matching

Your dashboard includes an overview of activity and matched opportunities.

Dashboard endpoints:
- `GET /api/dashboard/overview` — Summary statistics
- `GET /api/dashboard/matches` — AI-matched opportunities
- `GET /api/dashboard/jobs/new` — Newly added opportunities
- `GET /api/dashboard/applications/stats` — Application status breakdown
- `GET /api/dashboard/progress` — Profile completion progress

Tip: If your matches look weak, improve your profile skills/interests and upload a CV.

---

## 8) Notifications

Notification endpoints:
- `GET /api/notifications` — List notifications
- `PUT /api/notifications/{id}/read` — Mark one notification as read
- `PUT /api/notifications/mark-all-read` — Mark all as read

---

## 9) AI features for students

AI endpoints available to students:
- `POST /api/ai/chat` — Chat with the AI career assistant
- `GET /api/ai/chat/history` — View chat history
- `POST /api/ai/cv-review` — AI CV review and improvement suggestions
- `POST /api/ai/career-advice` — Personalized career advice

---

## 10) Discord bot usage (optional)

If you use the Discord bot, these commands are available:

- `!start` — Initializes bot interaction and shows action buttons
- `!status` — Checks bot status
- `!fetch` — Returns top 5 matched opportunities based on your profile
- `!ask <question>` — Ask the GPT-powered career advisor
- `!clean <number>` — Deletes recent messages (1–100)

Buttons shown after `!start`:
- Create Profile
- Upload CV
- Match Jobs
- Ask GPT

---

## 11) Student tips and common issues

### Tips
- Use specific skills (e.g., Spring Boot, PostgreSQL, React) instead of generic terms.
- Keep your career interest clear (e.g., backend internship, data engineering).
- Upload a clean PDF CV (text-based) for best matching and CV review.

### Common issues

Unauthorized (401/403):
- Log in again and ensure your token is being sent.

CV upload rejected:
- Confirm it is PDF only and ≤ 5MB.

Matches are not relevant:
- Add more specific skills, update career interests, and upload a CV.
