
Welcome to **Jobify CVUT — AI-Powered Career Opportunity Distribution System**.

Jobify CVUT connects **FIT ČVUT students** with relevant internships and jobs sourced from **EXPERTS.AI (FIT/EDUMATCH feed)** and provides HR users with tools to publish and manage job opportunities and applications. :contentReference[oaicite:7]{index=7}

---

## 1) What the system provides

### Key platform components
- **Spring Boot Backend (REST API)**: 60+ endpoints for authentication, job matching, applications, HR management, notifications, and AI features. :contentReference[oaicite:8]{index=8}  
- **Web Frontend**: responsive UI (landing, student & HR dashboards, dark/light theme). :contentReference[oaicite:9]{index=9}  
- **Discord Bot**: student interaction, CV processing (PDFBox), job fetching, AI career advice. :contentReference[oaicite:10]{index=10}  
- **PostgreSQL (NeonDB)**: persistent storage for users, students, HR, opportunities, applications, interactions, notifications, feedback. :contentReference[oaicite:11]{index=11}  

### What users can do
- Students: create profile, upload CV, receive AI-matched opportunities, apply and track applications, view notifications, use AI advisor tools. :contentReference[oaicite:12]{index=12}  
- HR: register/login, publish/manage jobs, review applicants and update statuses, manage hiring pipeline. :contentReference[oaicite:13]{index=13}  

---

## 2) User Roles

### Student
Student functionality includes:
- Registration & login
- Profile creation and updates
- CV upload and management
- Viewing opportunities (including matches)
- Saving and applying for opportunities
- Tracking applications
- Using AI endpoints (chat, CV review, career advice)
- Notifications

### HR (Human Resources)
HR functionality includes:
- HR registration & login
- Job creation and job management
- Candidate pipeline and application review

---

## 3) Accessing the system

### Web App
- Base URL (local): `http://localhost:8080`
- Most API endpoints require a JWT Bearer token in the `Authorization` header, except public auth endpoints. :contentReference[oaicite:14]{index=14}  

### Discord Bot
The Discord bot supports commands and interactive buttons for onboarding and job matching.

---

## 4) Basic workflow by role

### Student workflow
1. Register: `POST /api/auth/student/register` :contentReference[oaicite:15]{index=15}  
2. Login: `POST /api/auth/student/login` :contentReference[oaicite:16]{index=16}  
3. Complete profile:
   - Get profile: `GET /api/profile/profile`
   - Update profile: `PUT /api/profile/profile` :contentReference[oaicite:17]{index=17}  
4. Upload CV (PDF only, max 5MB): `POST /api/cv/upload` :contentReference[oaicite:18]{index=18}  
5. Browse opportunities: `GET /api/opportunities` or search `GET /api/opportunities/search` :contentReference[oaicite:19]{index=19}  
6. View matches on dashboard:
   - `GET /api/dashboard/matches` :contentReference[oaicite:20]{index=20}  
7. Save or apply:
   - Save: `POST /api/opportunities/{id}/save`
   - Apply: `POST /api/opportunities/{id}/apply` (optional coverLetter) :contentReference[oaicite:21]{index=21}  
8. Track applications: `GET /api/applications`, withdraw: `PUT /api/applications/{id}/withdraw` :contentReference[oaicite:22]{index=22}  
9. Notifications:
   - `GET /api/notifications`
   - `PUT /api/notifications/{id}/read`
   - `PUT /api/notifications/mark-all-read` :contentReference[oaicite:23]{index=23}  
10. AI tools:
   - Chat: `POST /api/ai/chat`
   - Chat history: `GET /api/ai/chat/history`
   - CV review: `POST /api/ai/cv-review`
   - Career advice: `POST /api/ai/career-advice` :contentReference[oaicite:24]{index=24}  

### HR workflow
1. Register: `POST /api/hr/auth/register` :contentReference[oaicite:25]{index=25}  
2. Login: `POST /api/hr/auth/login` :contentReference[oaicite:26]{index=26}  
3. Publish/manage job opportunities using `/api/hr/*` (HR dashboard feature set) :contentReference[oaicite:27]{index=27}  
4. Review applications and manage pipeline using `/api/hr/*` routes :contentReference[oaicite:28]{index=28}  

---

## 5) Common actions & errors

### Common actions
- Students: update profile, upload CV, search opportunities, apply, view matches, check notifications, use AI advisor. :contentReference[oaicite:29]{index=29}  
- HR: publish and manage job postings, review applicants and update pipeline status. :contentReference[oaicite:30]{index=30}  

### Common errors & fixes
**401 Unauthorized / 403 Forbidden**
- Cause: missing/expired token or wrong role access
- Fix: login again; ensure you use the correct user type

**CV upload fails**
- Cause: file > 5MB, not PDF, PDFBox extraction error
- Fix: upload PDF only, ensure size ≤ 5MB :contentReference[oaicite:31]{index=31}  

**Token expired**
- Use refresh: `POST /api/auth/refresh` :contentReference[oaicite:32]{index=32}  

---

## 6) Health check
- `GET /health` returns system status. :contentReference[oaicite:33]{index=33}
