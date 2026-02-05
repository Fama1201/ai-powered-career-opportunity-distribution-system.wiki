
---

```md
# Student Guide (Jobify CVUT)

This guide explains exactly how students should use Jobify CVUT: profile setup, CV upload, matching, browsing and applying for opportunities, and using AI features.

---

## 1) Create a student account

### Register
Endpoint:
- `POST /api/auth/student/register`

What it does:
- Creates a student account and initial profile data (if included in the request)

### Login
Endpoint:
- `POST /api/auth/student/login`

What it returns:
- JWT access token (used on protected requests)
- JWT refresh token (used to refresh access token)

### Token usage
For protected endpoints, include header:
`Authorization: Bearer <accessToken>`

### Refresh access token
Endpoint:
- `POST /api/auth/refresh`

---

## 2) Create / update your student profile

Your profile is essential for good matches. Complete it early.

### Profile endpoints
- `GET /api/profile/profile` — get your profile
- `PUT /api/profile/profile` — update your profile

### Profile settings endpoints
- `GET /api/profile/settings/profile` — get your profile settings/preferences
- `PUT /api/profile/settings/profile` — update profile settings/preferences

### What to include for best results
- Skills: real technologies and tools (e.g., Java, SQL, Spring, React, Docker, Git)
- Career interests: target roles/areas (e.g., backend internship, data analyst, frontend developer)
- Keep skills and interests clear, specific, and updated.

---

## 3) Upload a CV (PDF only)

Uploading a CV improves matching and enables AI CV review.

### CV endpoints
- `GET /api/cv` — get current CV data/metadata
- `POST /api/cv/upload` — upload new CV (**PDF only**, max **5MB**), multipart/form-data
- `PUT /api/cv/update` — update parsed CV data manually (application/json)
- `DELETE /api/cv` — delete current CV

### CV upload requirements
- File type: **PDF only**
- File size: **max 5MB**
- Content-Type: `multipart/form-data`

### If PDF parsing is weak
If your PDF is scanned or image-based, parsing quality may be limited.
Use a text-based PDF for best results.

---

## 4) Browse and search opportunities

Opportunities endpoints:
- `GET /api/opportunities` — paginated list (supports `page`, `size`, `sort`)
- `GET /api/opportunities/{id}` — view opportunity details
- `GET /api/opportunities/search` — search with filters:
  - `keyword`
  - `location`
  - `type`

---

## 5) Save opportunities and apply

### Save an opportunity to favorites
- `POST /api/opportunities/{id}/save`

### Apply to an opportunity
- `POST /api/opportunities/{id}/apply`
Supports:
- `id` (path)
- optional `coverLetter` (request parameter)

---

## 6) Track applications

Applications endpoints:
- `GET /api/applications` — list all your applications
- `GET /api/applications/{id}` — view one application
- `PUT /api/applications/{id}/withdraw` — withdraw application

---

## 7) Dashboard and matching

Dashboard endpoints:
- `GET /api/dashboard/overview` — dashboard summary statistics
- `GET /api/dashboard/matches` — AI-matched opportunities
- `GET /api/dashboard/jobs/new` — new job postings
- `GET /api/dashboard/applications/stats` — application status breakdown
- `GET /api/dashboard/progress` — profile completion progress

---

## 8) Notifications

Notifications endpoints:
- `GET /api/notifications` — list notifications
- `PUT /api/notifications/{id}/read` — mark one as read
- `PUT /api/notifications/mark-all-read` — mark all read

---

## 9) AI features for students

AI endpoints:
- `POST /api/ai/chat` — chat with GPT career advisor
- `GET /api/ai/chat/history` — get chat history
- `POST /api/ai/cv-review` — AI-powered CV feedback
- `POST /api/ai/career-advice` — personalized career advice

---

## 10) Discord bot usage (optional)

Commands:
- `!start` — initializes bot interaction and shows action buttons
- `!status` — checks bot status
- `!fetch` — returns top 5 AI-matched opportunities based on profile
- `!ask <question>` — GPT-powered career advice
- `!clean <number>` — deletes recent messages (1–100)

Buttons shown after `!start`:
- Create Profile
- Upload CV
- Match Jobs
- Ask GPT

---

## 11) Student tips and common issues

### Tips
- Keep skills and interests specific and aligned with roles you want.
- Upload a clean, text-based PDF CV.
- Use dashboard matches first, then search opportunities if needed.

### Common issues
**Unauthorized**
- Log in again; ensure your access token is being sent.

**CV upload rejected**
- Ensure PDF only and ≤ 5MB.

**Matches seem weak**
- Your profile may be incomplete—add more specific skills and interests and upload a CV.
