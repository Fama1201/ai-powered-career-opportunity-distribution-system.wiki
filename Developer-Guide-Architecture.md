# System Architecture

This document describes the system architecture of the Jobify CVUT project. It provides an overview of the main components, their interactions, and the technologies used to build the AI-powered career opportunity distribution system.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [High-Level Architecture](#high-level-architecture)
3. [Component Diagram](#component-diagram)
4. [Technology Stack](#technology-stack)
5. [Layer Description](#layer-description)
6. [External Service Integration](#external-service-integration)
7. [Data Flow](#data-flow)
8. [User Flows](#user-flows)
9. [Database Design](#database-design)
10. [Security Architecture](#security-architecture)
11. [Deployment Architecture](#deployment-architecture)

---

## Architecture Overview

Jobify CVUT follows a **three-tier architecture** with clear separation between presentation, business logic, and data access layers. The system supports multiple client interfaces (web frontend and Discord bot) that communicate with a centralized Spring Boot backend.

### Key Architectural Principles

- **Separation of Concerns**: Each layer has distinct responsibilities
- **RESTful API Design**: Backend exposes 60+ REST endpoints
- **Stateless Authentication**: JWT-based authentication for scalability
- **External Service Integration**: Modular integration with OpenAI and EXPERTS.AI
- **Database Abstraction**: Spring Data JPA for database operations

---

## High-Level Architecture

The following diagram shows the main components of the application and how they interact with each other:

```
                    ┌─────────────────┐
                    │  Student / HR   │
                    │      User       │
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼
    ┌─────────────────┐           ┌─────────────────┐
    │  Web Frontend   │           │  Discord Bot    │
    │  (HTML/CSS/JS)  │           │   (JDA 5.0)     │
    └────────┬────────┘           └────────┬────────┘
             │                             │
             │      REST API / JSON        │
             └──────────────┬──────────────┘
                            ▼
              ┌─────────────────────────┐
              │    Backend API Layer    │
              │   (Spring Boot 3.2.0)   │
              │                         │
              │  ┌───────────────────┐  │
              │  │   Controllers     │  │
              │  │   (REST API)      │  │
              │  └─────────┬─────────┘  │
              │            │            │
              │  ┌─────────▼─────────┐  │
              │  │     Services      │  │
              │  │ (Business Logic)  │  │
              │  └─────────┬─────────┘  │
              │            │            │
              │  ┌─────────▼─────────┐  │
              │  │   Repositories    │  │
              │  │  (Data Access)    │  │
              │  └─────────┬─────────┘  │
              └────────────┼────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
┌─────────────────┐ ┌─────────────┐ ┌─────────────────┐
│     NeonDB      │ │  OpenAI API │ │  EXPERTS.AI API │
│   PostgreSQL    │ │   (GPT-4)   │ │  (Job Feed)     │
└─────────────────┘ └─────────────┘ └─────────────────┘
```

### Architecture Explanation

The system architecture is based on a **centralized backend design** where all clients and external integrations communicate through the backend layer:

1. **Students and HR representatives** interact with the system either through a **web-based frontend** or via a **Discord bot**

2. **The frontend** communicates with the backend using **REST APIs over HTTP/HTTPS**

3. **The backend** handles all business logic, including:
   - User authentication and authorization
   - Profile and CV management
   - Job matching algorithms
   - Application processing
   - Coordination of external services

4. **Persistent data** is stored in a centralized **NeonDB PostgreSQL** database that is accessed only by the backend

5. **External service integrations**:
   - **OpenAI API** for AI-based CV analysis and career advice
   - **EXPERTS.AI API** for retrieving job opportunities from the FIT/EDUMATCH feed
   - **Discord API** for bot messaging and user interaction

This architectural design ensures a **clear separation of concerns**, improves **maintainability**, and allows the system to be **extended** with additional services or communication channels in the future.

---

## Component Diagram

### Backend Components

```
┌────────────────────────────────────────────────────────────────┐
│                    Spring Boot Backend                          │
├────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     Controllers                          │   │
│  │  AuthController | ProfileController | AiController       │   │
│  │  OpportunityController | ApplicationController           │   │
│  │  DashboardController | NotificationController            │   │
│  │  HrAuthController | HrJobController | HrStudentController│   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      Services                            │   │
│  │  AuthenticationService | AiService | OpportunityService  │   │
│  │  ApplicationService | DashboardService | MatchService    │   │
│  │  NotificationService | HrService | HrJobService          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Repositories                          │   │
│  │  UserRepository | StudentRepository | HrUserRepository   │   │
│  │  OpportunityRepository | ApplicationRepository           │   │
│  │  NotificationRepository | InteractionRepository          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                      Security                            │   │
│  │  SecurityConfig | JwtAuthenticationFilter | JwtUtil      │   │
│  └─────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────┘
```

### Discord Bot Components

```
┌────────────────────────────────────────────────────────────────┐
│                      Discord Bot (JDA 5.0)                      │
├────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   BotMain    │  │ CommandHandler│  │InteractionHandler│     │
│  │  (Entry)     │  │  (!start etc.)│  │(Buttons/Menus)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                              │                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  GPTClient   │  │OpportunityClient│ │   PdfUtils   │        │
│  │ (OpenAI API) │  │ (EXPERTS.AI)   │  │(CV Extraction)│       │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                              │                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                        DAOs                               │  │
│  │     StudentDAO | OpportunityDAO | FeedbackDAO             │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

### Backend Technologies

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| Framework | Spring Boot | 3.2.0 | RESTful API and application framework |
| Language | Java | 17 LTS | Primary programming language |
| Web | Spring Web | 3.2.0 | HTTP request handling |
| Security | Spring Security | 3.2.0 | JWT authentication & authorization |
| ORM | Spring Data JPA | 3.2.0 | Database abstraction layer |
| Database | PostgreSQL (NeonDB) | 42.7.2 | Cloud-hosted primary data storage |
| Connection Pool | HikariCP | 5.0.1 | Database connection management |
| Discord | JDA | 5.0.0-beta.23 | Discord bot framework |
| AI | OpenAI GPT-4 | Latest | CV review, job matching, career advice |
| JSON | Gson | 2.10.1 | JSON parsing and serialization |
| HTTP | OkHttp | 4.12.0 | External API calls |
| PDF | Apache PDFBox | 2.0.30 | CV text extraction |
| Code Gen | Lombok | 1.18.34 | Boilerplate code reduction |
| Build | Gradle | 8.10 | Dependency & build management |
| Testing | JUnit 5 | 5.9.3 | Unit testing framework |
| Mocking | Mockito | 5.3.1 | Test mocking framework |

### Frontend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| HTML5 | Latest | Structure and semantics |
| CSS3 | Latest | Styling (Grid, Flexbox, CSS Variables) |
| JavaScript | ES6+ | Client-side logic (Fetch API, async/await) |
| LocalStorage | HTML5 | Token and preference storage |

### External Services

| Service | Purpose | Integration Method |
|---------|---------|-------------------|
| NeonDB PostgreSQL | Cloud database | JDBC/JPA |
| OpenAI GPT-4 | AI analysis & advice | HTTP REST API |
| EXPERTS.AI | Job opportunity feed | HTTP REST API |
| Discord API | Bot messaging | WebSocket (JDA) |

---

## Layer Description

### 1. Presentation Layer (Frontend)

The frontend consists of two interfaces:

**Web Application:**
- Single-page application with HTML/CSS/JavaScript
- Responsive design with dark/light theme support
- Separate dashboards for Students and HR professionals
- RESTful API communication via `fetch()`

**Discord Bot:**
- Interactive bot using JDA library
- Commands: `!start`, `!ask`, `!fetch`, `!status`
- Button and dropdown interactions
- CV upload and parsing via PDF

### 2. API Layer (Controllers)

Controllers handle HTTP requests and route them to appropriate services:

| Controller | Base Path | Responsibility |
|------------|-----------|----------------|
| AuthenticationController | `/api/auth` | Student authentication |
| HrAuthController | `/api/hr/auth` | HR authentication |
| ProfileController | `/api/profile` | Profile management |
| CvController | `/api/cv` | CV upload and management |
| OpportunityController | `/api/opportunities` | Job opportunities |
| JobApplicationController | `/api/applications` | Application tracking |
| DashboardController | `/api/dashboard` | Dashboard data |
| AiController | `/api/ai` | AI services |
| NotificationController | `/api/notifications` | Notifications |
| HrJobController | `/api/hr/jobs` | HR job management |
| HrCandidatePipelineController | `/api/hr/applications` | Candidate pipeline |
| HrStudentController | `/api/hr/students` | Student search |
| HealthController | `/health` | Health check |

### 3. Service Layer (Business Logic)

Services contain the core business logic:

- **AuthenticationService**: User registration, login, password reset
- **AiService**: OpenAI integration, CV review, career advice
- **OpportunityService**: Job fetching, searching, matching
- **ApplicationService**: Application submission and tracking
- **DashboardService**: Dashboard statistics aggregation
- **NotificationService**: Notification management
- **MatchService**: AI-powered job matching algorithm
- **HrService**: HR-specific operations
- **StudentContextService**: Current user context management

### 4. Data Access Layer (Repositories)

Repositories provide database access using Spring Data JPA:

- **UserRepository**: User entity operations
- **StudentRepository**: Student profile operations
- **HrUserRepository**: HR user operations
- **OpportunityRepository**: Job opportunity CRUD
- **JobApplicationRepository**: Application CRUD
- **NotificationRepository**: Notification operations
- **InteractionRepository**: User interaction logging
- **SavedJobRepository**: Saved jobs management

---

## External Service Integration

### OpenAI GPT-4 Integration

**Purpose:** AI-powered CV analysis, career advice, and code review

**Integration Points:**
- `AiService.chat()` - General career advisor chat
- `AiService.cvReview()` - CV improvement suggestions
- `AiService.codeReview()` - Code quality feedback
- `GPTClient` (Discord Bot) - Bot-based AI interaction

**Configuration:**
```
Environment Variable: OPENAI_API_KEY
Model: gpt-4o-mini (or gpt-4-turbo-preview)
Max Tokens: 2000
Temperature: 0.7
```

### EXPERTS.AI Integration

**Purpose:** Retrieve job opportunities from FIT/EDUMATCH platform

**API Endpoint:** `https://experts.ai/ai.unico.platform.rest/api/common/edumatch/318923/opportunity`

**Integration Points:**
- `OpportunityClient.searchMultipleKeywords()` - Keyword-based search
- `OpportunityService` - Backend opportunity fetching

**Features:**
- Multi-keyword search with pagination
- Automatic deduplication
- Result caching

### Discord API Integration

**Purpose:** Bot-based user interaction

**Library:** JDA (Java Discord API) 5.0.0-beta.23

**Features:**
- Message handling via `MessageReceivedEvent`
- Interactive components (buttons, dropdowns)
- File upload handling (CV PDFs)
- Direct message support

---

## Data Flow

### Job Application Flow

```
1. Student browses job matches
   Frontend → GET /api/dashboard/matches → DashboardService → AI scoring

2. Student views job details
   Frontend → GET /api/opportunities/{id} → OpportunityService → Database

3. Student submits application
   Frontend → POST /api/opportunities/{id}/apply → ApplicationService → Database

4. System sends notification
   ApplicationService → NotificationService → Database → Frontend polling

5. HR reviews application
   HR Frontend → GET /api/hr/applications/{id} → HrCandidatePipelineService

6. HR updates status
   HR Frontend → PATCH /api/hr/applications/{id}/status → Database → Notification
```

### AI Chat Flow

```
1. Student sends message
   Frontend → POST /api/ai/chat { message: "..." }

2. Backend prepares context
   AiService → StudentContextService → Get student profile & CV

3. Fetch relevant jobs
   AiService → JobSearchClient → EXPERTS.AI API

4. Call OpenAI
   AiService → OpenAiClient → OpenAI API (GPT-4)

5. Parse and respond
   AiService → Parse JSON → Save to InteractionRepository → Return ChatResponse
```

---

## User Flows

### Student User Flow

The following diagram illustrates the typical interaction of a student with the system:

```
┌──────────┐
│  Student │
└────┬─────┘
     │
     ▼
┌────────────────┐
│ Create Profile │
└────────┬───────┘
         │
         ▼
┌────────────────┐
│   Upload CV    │
└────────┬───────┘
         │
         ▼
┌────────────────┐
│  AI Analysis   │◄─────┐
│  (GPT-4)       │      │
└────────┬───────┘      │
         │              │
         ▼              │
┌────────────────┐      │
│  Job Matching  │      │
└────────┬───────┘      │
         │              │
         ▼              │
┌────────────────┐      │
│View Opportunities│    │
└────────┬───────┘      │
         │              │
         ▼              │
┌────────────────┐      │
│     Apply      │──────┘
│  (or refine)   │ Ask AI Advisor
└────────────────┘
```

**Flow Description:**

1. **Create Profile**: Student registers and fills in personal information, skills, and career interests
2. **Upload CV**: Student uploads a PDF CV which is processed by PDFBox to extract text
3. **AI Analysis**: The CV is analyzed using OpenAI GPT-4 to extract skills and provide improvement suggestions
4. **Job Matching**: The system matches the student profile against available opportunities using AI scoring
5. **View Opportunities**: Student browses matched jobs, filtered and ranked by relevance
6. **Apply**: Student applies to selected opportunities, or asks the AI advisor for guidance

### HR User Flow

```
┌──────────────────┐
│  HR Professional │
└────────┬─────────┘
         │
         ▼
┌────────────────┐
│ Register/Login │
└────────┬───────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐ ┌────────────┐
│Post Job│ │View Pipeline│
└───┬────┘ └─────┬──────┘
    │            │
    ▼            ▼
┌────────┐ ┌────────────┐
│Manage  │ │Review      │
│Jobs    │ │Applications│
└────────┘ └─────┬──────┘
                 │
                 ▼
          ┌────────────┐
          │Update Status│
          │ SHORTLISTED │
          │ INTERVIEW   │
          │ HIRED       │
          └────────────┘
```

---

## Database Design

### Entity Relationship Overview

```
┌──────────┐       ┌──────────────┐
│  users   │───────│student_entity│
└──────────┘       └──────┬───────┘
                          │
                          │ submits
                          ▼
┌──────────────┐   ┌────────────────┐
│ opportunities│◄──│job_applications│
└──────┬───────┘   └────────────────┘
       │
       │ posted by
       ▼
┌──────────────┐
│   hr_users   │
└──────────────┘
```

### Main Tables

| Table | Purpose | Key Columns |
|-------|---------|-------------|
| users | User accounts | id, username, email, role |
| student_entity | Student profiles | id, user_id, skills, cv_text |
| hr_users | HR accounts | id, email, company_name |
| opportunities | Job listings | id, title, company, requirements |
| job_applications | Applications | id, student_id, opportunity_id, status |
| notifications | User notifications | id, student_id, title, is_read |
| interaction_entity | Activity log | id, student_id, action, prompt |

---

## Security Architecture

### Authentication Flow

```
┌────────┐  1. Login Request   ┌────────────┐
│ Client │──────────────────►  │AuthController│
└────────┘                     └──────┬─────┘
    ▲                                 │
    │                                 │ 2. Validate
    │                                 ▼
    │                          ┌──────────────┐
    │                          │AuthService   │
    │                          │BCrypt verify │
    │                          └──────┬───────┘
    │                                 │
    │  4. JWT Tokens                  │ 3. Generate tokens
    │  (access + refresh)             ▼
    │◄────────────────────────┌──────────────┐
    │                         │   JwtUtil    │
    │                         └──────────────┘
    │
    │  5. Request with Bearer token
    │─────────────────────────────────────────►
    │                         ┌──────────────────┐
    │                         │JwtAuthFilter     │
    │                         │- Validate token  │
    │                         │- Extract userId  │
    │                         │- Set SecurityCtx │
    │                         └──────────────────┘
```

### Security Features

| Feature | Implementation |
|---------|---------------|
| Password Hashing | BCrypt (strength 12) |
| Token Authentication | JWT (24h access, 7d refresh) |
| Role-Based Access | STUDENT, HR roles |
| CORS | Configured allowed origins |
| CSRF | Disabled (stateless JWT) |
| Input Validation | Spring Validation, manual checks |

---

## Deployment Architecture

### CI/CD Pipeline (GitHub Actions)

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Developer   │────►│   GitHub     │────►│ GitHub       │
│  Push/PR     │     │  Repository  │     │ Actions      │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                 │
                                    ┌────────────┴────────────┐
                                    │                         │
                                    ▼                         ▼
                            ┌──────────────┐         ┌──────────────┐
                            │  Build JAR   │         │  Run Tests   │
                            │ (Gradle)     │         │ (JUnit 5)    │
                            └──────────────┘         └──────────────┘
```

### Production Deployment

```
┌─────────────────────────────────────────────────────────────┐
│                      Production Environment                  │
│  ┌─────────────────┐       ┌─────────────────┐              │
│  │  Web Server     │       │  Discord Bot    │              │
│  │  (Spring Boot)  │       │  (JDA)          │              │
│  │  Port: 8080     │       │                 │              │
│  └────────┬────────┘       └────────┬────────┘              │
│           │                         │                        │
│           └─────────┬───────────────┘                        │
│                     ▼                                        │
│           ┌─────────────────┐                                │
│           │  NeonDB Cloud   │                                │
│           │  PostgreSQL     │                                │
│           └─────────────────┘                                │
└─────────────────────────────────────────────────────────────┘
```

### Environment Variables

| Variable | Required | Purpose |
|----------|----------|---------|
| `DISCORD_TOKEN` | Yes | Discord bot authentication |
| `OPENAI_API_KEY` | Optional | OpenAI API access |
| `DB_URL` | Yes | PostgreSQL connection URL |
| `DB_USER` | Yes | Database username |
| `DB_PASSWORD` | Yes | Database password |
| `JWT_SECRET` | Yes | JWT signing secret |
| `SERVER_PORT` | No | Server port (default: 8080) |

---

## Diagram Files

The following PlantUML diagram files are available for this project:

| Diagram | File | Description |
|---------|------|-------------|
| High-Level Architecture | `high-level-architecture.puml` | Overview of system components |
| System Architecture | `system-architecture.puml` | Detailed component view |
| Component Diagram | `component-diagram.puml` | Internal component structure |
| Use Case Diagram | `use-case-diagram.puml` | User interactions with system |
| Student User Flow | `student-user-flow.puml` | Student workflow |
| HR User Flow | `hr-user-flow.puml` | HR workflow |
| Sequence Diagram | `sequence-job-application.puml` | Job application flow |
| ER Diagram | `entity-relationship-diagram.puml` | Database schema |

To generate diagrams:
1. Use [PlantUML Online Server](https://www.plantuml.com/plantuml)
2. Or install PlantUML locally and run: `plantuml filename.puml`
3. Or import into Enterprise Architect

---

## Summary

The Jobify CVUT system architecture provides:

- **Scalability**: Stateless backend design allows horizontal scaling
- **Maintainability**: Clear separation of concerns between layers
- **Extensibility**: Modular design allows easy addition of new features
- **Security**: JWT-based authentication with role-based access control
- **Integration**: Well-defined interfaces for external services

---
