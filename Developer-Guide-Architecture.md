# System Architecture

This Wiki describes the overall architecture of the **Jobify CVUT** system, including the main components, their interactions, and external service integrations.

---

## Overview

Jobify CVUT is an AI-powered career opportunity distribution system that connects students with job and internship opportunities. The system provides multiple access channels (web application and Discord bot) and integrates with external AI services for intelligent matching and career guidance.

### Key Architectural Principles

- **Separation of Concerns**: Each layer has distinct responsibilities
- **RESTful API Design**: Backend exposes 60+ REST endpoints
- **Stateless Authentication**: JWT-based authentication for scalability
- **External Service Integration**: Modular integration with OpenAI and EXPERTS.AI
- **Database Abstraction**: Spring Data JPA for database operations

---

## System Architecture Diagram

### High-Level Architecture

```

┌─────────────────────────────────────────────────────────────────────────────┐
│                              USER LAYER                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────────────┐              ┌──────────────────┐                    │
│   │     Student      │              │  HR Representative│                    │
│   │      User        │              │       User        │                    │
│   └────────┬─────────┘              └────────┬─────────┘                    │
│            │                                  │                              │
└────────────┼──────────────────────────────────┼──────────────────────────────┘
             │                                  │
             ▼                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           PRESENTATION LAYER                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────────────┐              ┌──────────────────┐                    │
│   │   Web Frontend   │              │   Discord Bot    │                    │
│   │   (HTML/CSS/JS)  │              │      (JDA)       │                    │
│   └────────┬─────────┘              └────────┬─────────┘                    │
│            │ HTTP/REST                       │ Discord API                   │
└────────────┼─────────────────────────────────┼───────────────────────────────┘
             │                                 │
             ▼                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           APPLICATION LAYER                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    Spring Boot Backend                               │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │   │
│   │  │ Controllers │  │  Services   │  │ Repositories│  │  Security  │  │   │
│   │  │ (REST API)  │  │  (Logic)    │  │   (JPA)     │  │   (JWT)    │  │   │
│   │  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└──────────────────────────────┬───────────────────────────────────────────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│   PostgreSQL   │  │   OpenAI API   │  │  EXPERTS.AI    │
│   Database     │  │    (GPT-4)     │  │      API       │
└────────────────┘  └────────────────┘  └────────────────┘
```

### Component Communication Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  ┌─────────┐    HTTPS/REST     ┌─────────────────┐                          │
│  │ Browser │ ◄────────────────► │  Spring Boot   │                          │
│  │(Student)│                    │    Backend     │                          │
│  └─────────┘                    │                │     ┌────────────────┐   │
│                                 │  ┌──────────┐  │────►│   PostgreSQL   │   │
│  ┌─────────┐    HTTPS/REST     │  │Controllers│  │     │    Database    │   │
│  │ Browser │ ◄────────────────► │  ├──────────┤  │     └────────────────┘   │
│  │  (HR)   │                    │  │ Services │  │                          │
│  └─────────┘                    │  ├──────────┤  │     ┌────────────────┐   │
│                                 │  │  Security│  │────►│   OpenAI API   │   │
│  ┌─────────┐   Discord API     │  └──────────┘  │     │   (GPT-4)      │   │
│  │ Discord │ ◄────────────────► │                │     └────────────────┘   │
│  │ Client  │                    └─────────────────┘                         │
│  └─────────┘                           │                                    │
│                                        │          ┌────────────────┐        │
│                                        └─────────►│  EXPERTS.AI    │        │
│                                                   │      API       │        │
│                                                   └────────────────┘        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Architecture Description

The system architecture diagram shows the main components of the application and how they interact with each other. The system is based on a **centralized backend architecture**, where all clients and external integrations communicate through the backend layer.

### User Layer

Students and HR representatives interact with the system either through a **web-based frontend** or via a **Discord bot**. Each user type has access to different functionalities:

- **Students**: Job matching, CV management, career advisor, job applications
- **HR Representatives**: Job posting, candidate management, analytics dashboard

### Presentation Layer

The presentation layer consists of two client interfaces:

1. **Web Frontend**: A responsive single-page application built with HTML, CSS, and JavaScript that communicates with the backend using REST APIs over HTTPS.

2. **Discord Bot**: A Java-based bot using the JDA (Java Discord API) library that enables students to interact with the system through Discord commands and interactive components.

### Application Layer

The **Spring Boot Backend** serves as the central component of the system. It handles:

- **REST API endpoints** for all client interactions (60+ endpoints)
- **Business logic** including job matching algorithms and user management
- **Security** through JWT-based authentication and authorization
- **Data persistence** through JPA repositories

### Data Layer

**PostgreSQL Database** (NeonDB Cloud) stores all persistent data including:
- User accounts and profiles
- Job opportunities
- Applications and interactions
- AI chat history and feedback

### External Services

The backend integrates with several external services:

- **OpenAI API (GPT-4)**: Powers the AI career advisor, CV analysis, and personalized recommendations
- **EXPERTS.AI API**: Source of job opportunities from the FIT/EDUMATCH feed
- **Discord API**: Enables bot functionality and user messaging

---

## Architectural Benefits

This architectural design ensures:

1. **Separation of Concerns**: Each layer has distinct responsibilities
2. **Scalability**: Components can be scaled independently
3. **Maintainability**: Changes in one layer have minimal impact on others
4. **Security**: All external access goes through the backend security layer
5. **Extensibility**: New channels or services can be added without major changes

---

## Backend Layer Architecture

### Component Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SPRING BOOT BACKEND                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         CONTROLLER LAYER                             │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │AuthenticationCtrl│  │  DashboardCtrl   │  │   ProfileCtrl     │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │   HrAuthCtrl     │  │   HrJobCtrl      │  │ HrCandidateCtrl   │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │    AiCtrl        │  │   CvCtrl         │  │ OpportunityCtrl   │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐                         │    │
│  │  │NotificationCtrl  │  │   HealthCtrl     │                         │    │
│  │  └──────────────────┘  └──────────────────┘                         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                       │
│                                      ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                          SERVICE LAYER                               │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │AuthenticationSvc │  │  DashboardSvc    │  │   MatchService    │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │    HrService     │  │  HrJobService    │  │HrCandidateSvc     │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │    AiService     │  │OpportunitySvc    │  │ NotificationSvc   │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐                         │    │
│  │  │StudentContextSvc │  │ ApplicationSvc   │                         │    │
│  │  └──────────────────┘  └──────────────────┘                         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                       │
│                                      ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                        REPOSITORY LAYER                              │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │  UserRepository  │  │StudentRepository │  │HrUserRepository   │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────────┐  │    │
│  │  │OpportunityRepo   │  │JobApplicationRepo│  │ SavedJobRepo      │  │    │
│  │  └──────────────────┘  └──────────────────┘  └───────────────────┘  │    │
│  │  ┌──────────────────┐  ┌──────────────────┐                         │    │
│  │  │NotificationRepo  │  │InteractionRepo   │                         │    │
│  │  └──────────────────┘  └──────────────────┘                         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                      │                                       │
│                                      ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                          MODEL LAYER                                 │    │
│  │  ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌────────────────────┐  │    │
│  │  │   User   │  │ Student  │  │  HrUser   │  │   Opportunity      │  │    │
│  │  └──────────┘  └──────────┘  └───────────┘  └────────────────────┘  │    │
│  │  ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌────────────────────┐  │    │
│  │  │SavedJob  │  │Feedback  │  │Interaction│  │  JobApplication    │  │    │
│  │  └──────────┘  └──────────┘  └───────────┘  └────────────────────┘  │    │
│  │  ┌──────────┐  ┌──────────┐                                         │    │
│  │  │Notification│ │ Company │                                         │    │
│  │  └──────────┘  └──────────┘                                         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Layer Descriptions

#### Controller Layer

Handles HTTP requests and responses. Each controller is responsible for a specific domain:

| Controller | Base Path | Responsibility |
|------------|-----------|----------------|
| AuthenticationController | `/api/auth` | Student authentication (login, register, password reset) |
| HrAuthController | `/api/hr/auth` | HR user authentication |
| DashboardController | `/api/dashboard` | Student dashboard data |
| AiController | `/api/ai` | AI chat and career advisor endpoints |
| ProfileController | `/api/profile` | User profile management |
| CvController | `/api/cv` | CV upload and management |
| OpportunityController | `/api/opportunities` | Job opportunities |
| JobApplicationController | `/api/applications` | Application tracking |
| NotificationController | `/api/notifications` | User notifications |
| HrJobController | `/api/hr/jobs` | HR job management |
| HrCandidatePipelineController | `/api/hr/applications` | Candidate pipeline |
| HrStudentController | `/api/hr/students` | Student search |
| HealthController | `/health` | System health check |

#### Service Layer

Contains business logic and orchestrates operations between controllers and repositories:

- **AuthenticationService**: Authentication logic, token management, password reset
- **AiService**: Integration with OpenAI API for AI features (chat, CV review, code review)
- **MatchService**: Job matching algorithm
- **DashboardService**: Aggregates data for dashboard views
- **OpportunityService**: Job opportunity management and EXPERTS.AI integration
- **ApplicationService**: Job application submission and tracking
- **NotificationService**: User notification management
- **HrJobService**: Job posting and management for HR users
- **HrCandidatePipelineService**: Candidate pipeline management

#### Repository Layer

JPA repositories for database access:
- Extends `JpaRepository<Entity, ID>`
- Provides CRUD operations and custom queries
- Handles data persistence through Spring Data JPA

#### Model Layer

Entity classes mapped to database tables:
- JPA annotations for ORM mapping
- Relationships between entities (OneToMany, ManyToOne)
- Data validation constraints

---

## User Flow Diagrams

### Student User Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         STUDENT USER FLOW                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                           ┌──────────────┐                                   │
│                           │   Student    │                                   │
│                           └──────┬───────┘                                   │
│                                  │                                           │
│                                  ▼                                           │
│                        ┌─────────────────┐                                   │
│                        │  Registration/  │                                   │
│                        │     Login       │                                   │
│                        └────────┬────────┘                                   │
│                                 │                                            │
│                                 ▼                                            │
│                        ┌─────────────────┐                                   │
│                        │ Create/Update   │                                   │
│                        │    Profile      │                                   │
│                        └────────┬────────┘                                   │
│                                 │                                            │
│                                 ▼                                            │
│                        ┌─────────────────┐                                   │
│                        │   Upload CV     │                                   │
│                        │   (PDF File)    │                                   │
│                        └────────┬────────┘                                   │
│                                 │                                            │
│                                 ▼                                            │
│                        ┌─────────────────┐                                   │
│                        │  AI Analysis    │                                   │
│                        │(Skills Extract) │                                   │
│                        └────────┬────────┘                                   │
│                                 │                                            │
│            ┌────────────────────┼────────────────────┐                       │
│            │                    │                    │                       │
│            ▼                    ▼                    ▼                       │
│   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐              │
│   │  Job Matching  │   │ Career Advisor │   │View Dashboard  │              │
│   │   Algorithm    │   │   (AI Chat)    │   │  (Overview)    │              │
│   └───────┬────────┘   └───────┬────────┘   └────────────────┘              │
│           │                    │                                             │
│           ▼                    ▼                                             │
│   ┌────────────────┐   ┌────────────────┐                                   │
│   │     View       │   │    Receive     │                                   │
│   │ Opportunities  │   │   CV Advice    │                                   │
│   └───────┬────────┘   └────────────────┘                                   │
│           │                                                                  │
│           ▼                                                                  │
│   ┌────────────────┐                                                        │
│   │  Save/Apply    │                                                        │
│   │   for Jobs     │                                                        │
│   └───────┬────────┘                                                        │
│           │                                                                  │
│           ▼                                                                  │
│   ┌────────────────┐                                                        │
│   │    Track       │                                                        │
│   │ Applications   │                                                        │
│   └────────────────┘                                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Student Flow Description

The user flow diagram illustrates the typical interaction of a student with the system when searching for job opportunities:

1. **Registration/Login**: The student creates an account or logs into the system using email and password.
2. **Create Profile**: The student completes their profile with personal information, career interests, and skills.
3. **Upload CV**: The student uploads their CV in PDF format. The system extracts text from the document using PDFBox.
4. **AI Analysis**: The uploaded CV is analyzed using AI-based services (OpenAI GPT-4) to extract relevant information such as skills, experience, and education.
5. **Job Matching**: Based on the profile and CV analysis, the system performs job matching by comparing the student profile with available job opportunities.
6. **Career Advisor**: Students can interact with the AI career advisor to get personalized career guidance, CV improvement suggestions, and interview preparation tips.
7. **View Opportunities**: The student can browse a list of matched opportunities and view detailed information about each position.
8. **Save/Apply**: Students can save interesting opportunities for later or apply directly using the provided application links.
9. **Track Applications**: Students can monitor the status of their job applications through the dashboard.

---

### HR User Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            HR USER FLOW                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                        ┌──────────────────┐                                  │
│                        │ HR Representative│                                  │
│                        └────────┬─────────┘                                  │
│                                 │                                            │
│                                 ▼                                            │
│                       ┌─────────────────┐                                    │
│                       │  Registration/  │                                    │
│                       │     Login       │                                    │
│                       └────────┬────────┘                                    │
│                                │                                             │
│           ┌────────────────────┼────────────────────┐                        │
│           │                    │                    │                        │
│           ▼                    ▼                    ▼                        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │    Post Job     │  │  View Pipeline  │  │ Search Talent   │              │
│  │   Opportunity   │  │                 │  │     Pool        │              │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘              │
│           │                    │                    │                        │
│           ▼                    ▼                    ▼                        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │  Manage Jobs    │  │ Review Candidates│  │ View Student   │              │
│  │(Edit/Close/Del) │  │                 │  │   Profiles      │              │
│  └─────────────────┘  └────────┬────────┘  └─────────────────┘              │
│                                │                                             │
│                                ▼                                             │
│                       ┌─────────────────┐                                    │
│                       │ Update Status   │                                    │
│                       │ (Shortlist/     │                                    │
│                       │ Interview/Hire) │                                    │
│                       └────────┬────────┘                                    │
│                                │                                             │
│                                ▼                                             │
│                       ┌─────────────────┐                                    │
│                       │ View Analytics  │                                    │
│                       │   Dashboard     │                                    │
│                       └─────────────────┘                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### HR Flow Description

1. **Registration/Login**: HR representative creates an account with company information or logs in.
2. **Post Job Opportunity**: Create new job postings with title, description, requirements, salary, and deadline.
3. **View Pipeline**: Monitor all applications received for posted jobs.
4. **Review Candidates**: View detailed candidate profiles and CVs, add notes.
5. **Update Status**: Change application status (Shortlisted, Interview, Hired, Rejected).
6. **Search Talent Pool**: Search student database by skills, major, or keywords.
7. **View Analytics**: Access hiring statistics and dashboard metrics.

---

## Data Layer

### Entity Relationship Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       ENTITY RELATIONSHIPS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────┐         ┌─────────────────┐         ┌─────────────────┐   │
│   │   users     │────────►│ student_entity  │◄────────│ job_applications│   │
│   │             │  1:1    │                 │   1:N   │                 │   │
│   └─────────────┘         └────────┬────────┘         └────────┬────────┘   │
│                                    │                           │            │
│                                    │ 1:N                       │            │
│                                    ▼                           │            │
│                           ┌─────────────────┐                  │            │
│                           │   saved_jobs    │                  │            │
│                           └─────────────────┘                  │            │
│                                                                │            │
│   ┌─────────────┐         ┌─────────────────┐                  │            │
│   │  hr_users   │────────►│  opportunities  │◄─────────────────┘            │
│   │             │  1:N    │                 │                               │
│   └─────────────┘         └────────┬────────┘                               │
│                                    │                                        │
│                                    │ 1:N                                    │
│                                    ▼                                        │
│                           ┌─────────────────┐                               │
│                           │  interactions   │                               │
│                           └─────────────────┘                               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Database Tables

| Table | Purpose |
|-------|---------|
| `users` | User authentication accounts |
| `student_entity` | Student profile data |
| `hr_users` | HR representative accounts |
| `opportunities` | Job/internship listings |
| `job_applications` | Student job applications |
| `saved_jobs` | Bookmarked opportunities |
| `notifications` | User notifications |
| `interactions` | AI chat history and activity log |
| `feedback` | User feedback and ratings |

---

## Technology Stack

### Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| Java | 17 LTS | Programming language |
| Spring Boot | 3.2.0 | Application framework |
| Spring Security | 3.2.0 | Authentication & authorization |
| Spring Data JPA | 3.2.0 | Database access layer |
| JWT (jjwt) | 0.11.5 | Token-based authentication |
| Gradle | 8.10 | Build tool |
| Lombok | 1.18.34 | Boilerplate code reduction |

### Frontend

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure |
| CSS3 | Styling (Grid, Flexbox, CSS Variables) |
| JavaScript (ES6+) | Client-side logic |
| Fetch API | HTTP requests |

### Database

| Technology | Purpose |
|------------|---------|
| PostgreSQL (NeonDB) | Cloud relational database |
| HikariCP | Connection pooling |

### External Services

| Service | Purpose |
|---------|---------|
| OpenAI GPT-4 | AI-powered features (CV review, career advice) |
| EXPERTS.AI | Job opportunity source (FIT/EDUMATCH feed) |
| Discord API (JDA 5.0) | Bot communication |

### DevOps

| Tool | Purpose |
|------|---------|
| GitHub Actions | Continuous integration |
| SonarQube | Code quality analysis |
| Docker | Containerization  |

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       DEPLOYMENT ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────┐                                                         │
│  │    GitLab      │                                                         │
│  │  Repository    │                                                         │
│  └───────┬────────┘                                                         │
│          │ push                                                              │
│          ▼                                                                   │
│  ┌────────────────┐                                                         │
│  │  GitLab CI/CD  │                                                         │
│  │   Pipeline     │                                                         │
│  │  ┌──────────┐  │                                                         │
│  │  │  Build   │  │                                                         │
│  │  ├──────────┤  │                                                         │
│  │  │  Test    │  │                                                         │
│  │  ├──────────┤  │                                                         │
│  │  │ Quality  │──┼─────────► SonarQube                                     │
│  │  ├──────────┤  │                                                         │
│  │  │ Deploy   │  │                                                         │
│  │  └──────────┘  │                                                         │
│  └───────┬────────┘                                                         │
│          │                                                                   │
│          ▼                                                                   │
│  ┌────────────────┐         ┌────────────────┐                              │
│  │  Application   │         │   Neon Cloud   │                              │
│  │    Server      │◄───────►│   PostgreSQL   │                              │
│  │  (Spring Boot) │         │   Database     │                              │
│  └────────────────┘         └────────────────┘                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### CI/CD Pipeline Stages

1. **Build**: Compile Java source code with Gradle
2. **Test**: Execute JUnit 5 unit tests and integration tests, and perform static code quality analysis using SonarQube to ensure code reliability and maintainability.
3. **Release**: Publish the successfully tested JAR artifact as an official GitHub Release, making the application available for distribution.

---

## Security Architecture

### JWT Authentication Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       JWT AUTHENTICATION FLOW                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Client                    Backend                      Database            │
│     │                          │                            │                │
│     │  1. Login Request        │                            │                │
│     │  (email, password)       │                            │                │
│     │─────────────────────────►│                            │                │
│     │                          │  2. Validate User          │                │
│     │                          │───────────────────────────►│                │
│     │                          │◄───────────────────────────│                │
│     │                          │                            │                │
│     │                          │  3. Verify Password        │                │
│     │                          │     (BCrypt)               │                │
│     │                          │                            │                │
│     │  4. JWT Tokens           │                            │                │
│     │  (access + refresh)      │                            │                │
│     │◄─────────────────────────│                            │                │
│     │                          │                            │                │
│     │  5. API Request          │                            │                │
│     │  Authorization: Bearer   │                            │                │
│     │─────────────────────────►│                            │                │
│     │                          │  6. Validate JWT           │                │
│     │                          │     (JwtAuthFilter)        │                │
│     │                          │                            │                │
│     │  7. Response             │                            │                │
│     │◄─────────────────────────│                            │                │
│     │                          │                            │                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Security Measures

| Measure | Implementation |
|---------|---------------|
| JWT Authentication | Stateless token-based authentication (24h access, 7d refresh) |
| Password Hashing | BCrypt algorithm (strength 12) |
| CORS Configuration | Configured allowed origins for frontend |
| CSRF Protection | Disabled (stateless JWT) |
| Input Validation | Spring Validation + manual checks |
| Role-Based Access | STUDENT and HR roles with different permissions |

---

## External Service Integration

### OpenAI GPT-4 Integration

**Purpose:** AI-powered CV analysis, career advice, and code review

**Configuration:**
```
Environment Variable: OPENAI_API_KEY
Model: gpt-4o-mini
Max Tokens: 2000
Temperature: 0.7
```

**Integration Points:**
- `AiService.chat()` - General career advisor chat
- `AiService.cvReview()` - CV improvement suggestions
- `AiService.codeReview()` - Code quality feedback

### EXPERTS.AI Integration

**Purpose:** Retrieve job opportunities from FIT/EDUMATCH platform

**API Endpoint:** `https://experts.ai/ai.unico.platform.rest/api/common/edumatch/318923/opportunity`

**Features:**
- Multi-keyword search with pagination
- Automatic deduplication of results
- Result parsing and mapping to Opportunity entities

### Discord API Integration

**Library:** JDA (Java Discord API) 5.0.0-beta.23

**Features:**
- Message handling via `MessageReceivedEvent`
- Interactive components (buttons, dropdown menus)
- File upload handling (CV PDFs)
- Direct message support

---

## Creating Diagrams in Enterprise Architect

When creating the architecture diagrams in Enterprise Architect, use the following diagram types:

1. **System Architecture Diagram**: Use Component Diagram or Deployment Diagram
2. **User Flow Diagram**: Use Activity Diagram or Use Case Diagram
3. **Database Schema**: Use Class Diagram with stereotypes
4. **Sequence Diagrams**: For detailed interaction flows

### Recommended Stereotypes

- `<<component>>` for system components
- `<<service>>` for backend services
- `<<controller>>` for REST controllers
- `<<repository>>` for data access
- `<<entity>>` for database entities
- `<<external>>` for external services

## Summary

The Jobify CVUT system follows a modern, layered architecture that separates concerns between presentation, business logic, and data access layers. The centralized backend approach ensures security, maintainability, and scalability while supporting multiple client interfaces and external service integrations.

---


