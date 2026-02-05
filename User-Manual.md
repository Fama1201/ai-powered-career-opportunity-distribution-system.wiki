# User Manual

Welcome to the **AI-Powered Career Opportunity Distribution System (Jobify ČVUT)**.  
This system connects **students** with relevant internships/jobs using an **AI-assisted matching engine**, and enables **HR users** to publish/manage opportunities and review applicants. Users can interact through:

- **Web Application** (Student & HR portals)
- **Discord Bot** (student onboarding + job fetching + GPT career assistant)
- **REST API** (Spring Boot backend; used by the web UI and can be used by integrators)

---

## 1) What the system does

### Core capabilities
1. **Authentication**
   - Student registration/login
   - HR registration/login
   - JWT-based authorization for protected routes

2. **Student profile & CV**
   - Students maintain a profile (skills + career interest)
   - Students upload a CV as **PDF** or **TXT**, or submit extracted text
   - CV text is stored and used for matching and AI features

3. **Opportunities (jobs/internships)**
   - Public browsing of jobs (anyone can view)
   - Students can save and apply
   - HR can create, update, open/close, and delete job postings

4. **Matching**
   - Students get personalized job matches based on:
     - skills
     - career interest
     - CV text

5. **Applications**
   - Students apply to jobs and track their applications
   - HR reviews applications per job and updates pipeline status / notes

6. **Notifications**
   - Students receive notifications and can mark them as read

7. **AI features (student only)**
   - AI chat assistant
   - CV review
   - Career advice
   - Code review
   - Learning assignments

8. **Discord bot features**
   - Bot posts a “Get Started” button in the server default channel
   - Students can onboard via DM interactions
   - Students can fetch opportunities from an external source (EXPERTS.AI)
   - Students can ask GPT questions about career choices and assigned opportunities
   - Resume upload via DM is supported (PDF parsing)

---

## 2) User roles

### Student
A student can:
- Create an account and login
- Maintain a profile (skills + career interest)
- Upload/update CV text
- Browse/search jobs
- View dashboard matches and overview
- Save and apply for opportunities
- Track applications (and withdraw)
- Read notifications
- Use AI endpoints (chat, CV review, career advice, code review, assignments)
- Use Discord commands for onboarding/help

### HR
An HR user can:
- Create an HR account and login
- Post jobs (create/update/delete)
- Open/close jobs (status change)
- View applicants for a job
- View application detail
- Update application pipeline status
- Add notes to applications
- Search students and view their profile + CV

### Admin
Admin is not a primary end-user flow in the current UI. Most functionality is Student + HR.

---

## 3) How to access the system

### A) Web application
The backend serves static web pages from:
`src/main/resources/static/pages/...`

You will typically access:
- Student:
  - `.../pages/student/*`
- HR:
  - `.../pages/hr/*`
- Auth pages:
  - `.../pages/auth/*`

> The web UI stores the JWT token in browser storage and attaches it to API requests.

### B) Discord bot
In Discord:
- When the bot is online, it posts a message with **🚀 Get Started**.
- Students can interact in DMs or via commands.

Supported commands (from current code):
- `!status` → checks if bot is online
- `!fetch` → fetches opportunities based on profile (DM only)
- `!ask <question>` → asks GPT career assistant (DM only, requires OpenAI key configured)
- `!clean <number>` → deletes recent messages (server channel, with limits)

---

## 4) Basic workflow for each role

### Student workflow (web)
1. Register / Login
2. Create / Update profile (skills + career interest)
3. Upload CV (PDF/TXT or extracted text)
4. Open dashboard (overview + matches)
5. Browse jobs, save jobs, apply
6. Track applications and notifications
7. Use AI tools (chat/CV review/career advice/etc.)

### Student workflow (Discord)
1. Click **Get Started**
2. Complete onboarding/profile through bot interaction prompts
3. Upload CV (PDF) through DM if requested
4. Use `!fetch` to receive opportunities (based on skills + interest)
5. Use `!ask` to get GPT guidance based on profile + assigned opportunities

### HR workflow (web)
1. Register / Login as HR
2. Create job postings
3. Manage job status (open/closed)
4. Review applicants and update pipeline status
5. Add notes for internal review
6. Search students and view their profile + CV

---

## 5) Common actions (quick reference)

### Students
- Update profile: skills + career interest
- Upload CV: PDF/TXT or extracted text
- View dashboard matches
- Browse/search jobs
- Save a job
- Apply to a job
- View/withdraw applications
- Read notifications
- Use AI tools (chat/CV review/career advice)

### HR
- Create job posting
- Edit job posting
- Close/open job posting
- View applicants
- Change application status
- Add application notes
- Search students
- View student profile/CV

---

## 6) Common errors and how to fix them

### Web: “401 Unauthorized” or “403 Forbidden”
Causes:
- Missing/expired token
- Wrong role (student token trying HR endpoints)
Fix:
- Log out and log back in
- Ensure you’re on the correct portal (Student vs HR)

### Web: CV upload fails
Causes:
- File too large (> 5MB)
- Unsupported file type
- Bad PDF parse
Fix:
- Use PDF or TXT only
- Keep file ≤ 5MB
- If PDF parsing fails, upload as TXT or use extracted text update flow

### Matching is poor / irrelevant
Causes:
- Missing skills/career interest
- No CV text stored
Fix:
- Fill skills with concrete technologies
- Use a clear career interest phrase (e.g., “backend internship”, “data analyst”)
- Upload a CV

### Discord: `!fetch` says profile incomplete
Cause:
- Missing Skills or Career Interest
Fix:
- Complete profile via onboarding or update profile fields (web or bot flow)

### Discord: `!ask` doesn’t work
Cause:
- OPENAI key missing or GPT client disabled
Fix:
- Configure `OPENAI_API_KEY` and restart the bot
