
This guide explains everything a **student** needs to do: create a profile, upload a CV, understand matching, and apply for jobs.

---

## 1) Create a student account (Web)

### Register
Use the Student registration page in the web UI (under `static/pages/auth/`).

API used by the UI:
- `POST /api/auth/student/register`

You will provide at least:
- email
- password
- first name
- last name (if enabled in the UI)

### Login
API:
- `POST /api/auth/student/login`

After login:
- You receive a JWT access token.
- The web UI stores the token and includes it in future requests as:
  `Authorization: Bearer <token>`

---

## 2) Create / update your profile (Skills + Career Interest)

Your profile is the **main driver** of job matching.

### What to include
- **Skills:** specific technologies and tools  
  Example: `Java, Spring Boot, SQL, Docker, Git, REST`
- **Career Interest:** target roles/areas  
  Example: `Backend internship`, `Data analyst`, `AI internship`

### Profile endpoints (student-only)
- `GET /api/profile`
- `PUT /api/profile`

There is also a settings alias:
- `GET /api/settings/profile`
- `PUT /api/settings/profile`

### Tips for best results
- Use real keywords that appear in job descriptions.
- Avoid vague skills like “programming”; use “Java”, “Python”, “React”, etc.
- Keep career interest concise but clear.

---

## 3) Upload a CV (PDF / TXT / extracted text)

Uploading a CV significantly improves matches because CV text is used as matching keywords.

### Upload methods supported
**A) Upload a PDF**
- The backend extracts text from the PDF using PDFBox.

**B) Upload a TXT**
- The backend stores the text directly.

**C) Send extracted text**
- If you already extracted your CV text client-side, you can send it directly.

### CV endpoints (student-only)
- `GET /api/cv`
  - returns:
    - `hasCv` (true/false)
    - `cvText` (stored text)
- `POST /api/cv/upload`  (multipart/form-data)
  - parts:
    - `file` (optional; PDF or TXT)
    - `extractedText` (optional; string)
  - Rules:
    - If `extractedText` is provided, it is preferred over file upload.
    - Max file size is **5MB**.
    - Allowed types: **PDF** and **TXT** only.
- `PUT /api/cv/update` (application/json)
  - body:
    ```json
    { "cvText": "..." }
    ```
  - Cannot be empty.
- `DELETE /api/cv`
  - clears the stored CV.

### Common CV upload issues
- **File too large**: must be ≤ 5MB
- **Scanned PDF**: text extraction may fail (use a text-based PDF or convert to TXT)
- **Unsupported format**: only PDF/TXT allowed

---

## 4) How job matching works (exact behavior)

Matching is implemented in `MatchService`.

### Student keywords
The system builds a keyword set from:
- skills
- career interest
- CV text

Tokenization rules:
- lowercased
- non-alphanumeric characters removed
- split into tokens
- only tokens with length > 2 are kept

### Opportunity keywords
The system extracts keywords from:
- technical requirements + formal requirements
- title
- description

### Scoring
The system calculates:

1) **Skills overlap score (0–100)**  
Uses Jaccard similarity:
- intersection(studentKeywords, oppKeywords) / union(studentKeywords, oppKeywords)

2) **Career interest score (0–100)**  
- If the full career interest string appears in the job text → 100
- Otherwise, computes partial word containment

3) **Keyword match percent (0–100)**  
- checks how many student keywords appear in title/description text

Final weighted score:
- 50% skills overlap
- 30% interest match
- 20% keyword match
- +5 bonus if jobType is present
- if score is >0 but <30, it is bumped up to 30
- capped at 100

### Fallback behavior
If the student has **no keywords** (empty profile and no CV):
- system returns **recent opportunities** (not personalized)

---

## 5) View opportunities, matches, and dashboard

### Public browsing (no login required)
- `GET /api/jobs`
- `GET /api/jobs/{id}`
- `GET /api/jobs/search`

### Student dashboard (login required)
- `GET /api/dashboard/overview`
- `GET /api/dashboard/matches`
- `GET /api/dashboard/jobs/new`
- `GET /api/dashboard/applications/stats`
- `GET /api/dashboard/progress`

---

## 6) Save jobs and apply

### Save a job (student-only)
- `POST /api/jobs/{id}/save`

### Apply to a job (student-only)
- `POST /api/jobs/{id}/apply`

### Track applications (student-only)
- `GET /api/applications`
- `GET /api/applications/{applicationId}`
- `PUT /api/applications/{applicationId}/withdraw`

---

## 7) Notifications (student-only)
- `GET /api/notifications`
- `PUT /api/notifications/{id}/read`
- `PUT /api/notifications/mark-all-read`

---

## 8) AI tools available to students (student-only)

Base path: `/api/ai`

- `POST /api/ai/chat`
- `GET /api/ai/chat/history`
- `POST /api/ai/cv-review`
- `POST /api/ai/career-advice`
- `POST /api/ai/code-review`
- `POST /api/ai/assignments`
- `GET /api/ai/assignments`

Recommended use:
- Upload CV → run CV review
- Fill profile → ask career advice
- Use chat for opportunity decision support

---

## 9) Discord bot usage for students

### Getting started
- Click **🚀 Get Started** when the bot posts the message in your Discord server.

### Commands (DM recommended)
- `!status` → bot health
- `!fetch` → fetch opportunities based on your skills + career interest
- `!ask <question>` → GPT guidance using:
  - your profile data (if available)
  - opportunities assigned/saved for your Discord ID
- Resume upload:
  - send a PDF in DM when the bot prompts or when you’re in the upload step

Common Discord issues:
- `!fetch` says profile incomplete → fill skills and career interest first
- `!ask` fails → OPENAI_API_KEY is missing or GPTClient disabled
