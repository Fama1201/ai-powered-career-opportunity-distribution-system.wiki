# System Architecture

This document describes the overall architecture of the **Jobify CVUT** system, including the main components, their interactions, and external service integrations.

---

## Overview

Jobify CVUT is an AI-powered career opportunity distribution system that connects students with job and internship opportunities. The system provides multiple access channels (web application and Discord bot) and integrates with external AI services for intelligent matching and career guidance.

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

- **REST API endpoints** for all client interactions
- **Business logic** including job matching algorithms and user management
- **Security** through JWT-based authentication and authorization
- **Data persistence** through JPA repositories

### Data Layer

**PostgreSQL Database** stores all persistent data including:
- User accounts and profiles
- Job opportunities
- Applications and interactions
- AI chat history and feedback

### External Services

The backend integrates with several external services:

- **OpenAI API (GPT-4)**: Powers the AI career advisor, CV analysis, and personalized recommendations
- **EXPERTS.AI API**: Source of job opportunities and internship listings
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
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Layer Descriptions

#### Controller Layer
Handles HTTP requests and responses. Each controller is responsible for a specific domain:
- `AuthenticationController`: Student authentication (login, register, password reset)
- `HrAuthController`: HR user authentication
- `DashboardController`: Student dashboard data
- `AiController`: AI chat and career advisor endpoints
- `ProfileController`: User profile management
- `CvController`: CV upload and management

#### Service Layer
Contains business logic and orchestrates operations between controllers and repositories:
- `AuthenticationService`: Authentication logic, token management
- `AiService`: Integration with OpenAI API for AI features
- `MatchService`: Job matching algorithm
- `DashboardService`: Aggregates data for dashboard views
- `HrJobService`: Job posting and management for HR users

#### Repository Layer
JPA repositories for database access:
- Extends `JpaRepository<Entity, ID>`
- Provides CRUD operations and custom queries
- Handles data persistence through Spring Data JPA

#### Model Layer
Entity classes mapped to database tables:
- JPA annotations for ORM mapping
- Relationships between entities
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

3. **Upload CV**: The student uploads their CV in PDF format. The system extracts text from the document.

4. **AI Analysis**: The uploaded CV is analyzed using AI-based services to extract relevant information such as skills, experience, and education.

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
│                        ┌─────────────────┐                                   │
│                        │  Registration/  │                                   │
│                        │     Login       │                                   │
│                        └────────┬────────┘                                   │
│                                 │                                            │
│                                 ▼                                            │
│                        ┌─────────────────┐                                   │
│                        │  Company Setup  │                                   │
│                        │    (Profile)    │                                   │
│                        └────────┬────────┘                                   │
│                                 │                                            │
│          ┌──────────────────────┼──────────────────────┐                     │
│          │                      │                      │                     │
│          ▼                      ▼                      ▼                     │
│ ┌────────────────┐    ┌────────────────┐    ┌────────────────┐              │
│ │  Post New Job  │    │View Candidates │    │ View Analytics │              │
│ │   Opening      │    │   Pipeline     │    │   Dashboard    │              │
│ └───────┬────────┘    └───────┬────────┘    └────────────────┘              │
│         │                     │                                              │
│         ▼                     ▼                                              │
│ ┌────────────────┐    ┌────────────────┐                                    │
│ │ Manage Active  │    │ Review Student │                                    │
│ │    Jobs        │    │   Profiles/CVs │                                    │
│ └───────┬────────┘    └───────┬────────┘                                    │
│         │                     │                                              │
│         ▼                     ▼                                              │
│ ┌────────────────┐    ┌────────────────┐                                    │
│ │Receive Student │    │Update Candidate│                                    │
│ │ Applications   │    │    Status      │                                    │
│ └────────────────┘    └────────────────┘                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### HR Flow Description

1. **Registration/Login**: HR representatives register with their company email and create an account.

2. **Company Setup**: HR completes the company profile with organization details.

3. **Post Job Opening**: HR creates new job postings with requirements, description, and application deadline.

4. **Manage Jobs**: HR can edit, activate, or deactivate job postings.

5. **View Candidates**: HR browses through the candidate pipeline of applicants.

6. **Review Profiles**: HR reviews student profiles and CVs for each application.

7. **Update Status**: HR updates application status (reviewing, interview, hired, rejected).

8. **Analytics**: HR accesses analytics dashboard with hiring metrics and insights.

---

## Database Schema Overview

### Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DATABASE SCHEMA                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────┐         ┌─────────────────┐         ┌──────────────┐       │
│  │   users     │         │ job_applications│         │opportunities │       │
│  ├─────────────┤         ├─────────────────┤         ├──────────────┤       │
│  │ id (PK)     │◄────────│ user_id (FK)    │         │opportunity_id│       │
│  │ email       │         │ opportunity_id  │────────►│ discord_id   │       │
│  │ password    │         │ status          │         │ title        │       │
│  │ first_name  │         │ applied_at      │         │ description  │       │
│  │ last_name   │         │ notes           │         │ job_type     │       │
│  │ role        │         └─────────────────┘         │ company      │       │
│  │ is_active   │                                     └──────────────┘       │
│  │ created_at  │                                                            │
│  └──────┬──────┘                                                            │
│         │                                                                    │
│         │ 1:N                                                                │
│         │                                                                    │
│         ▼                                                                    │
│  ┌─────────────┐         ┌─────────────────┐         ┌──────────────┐       │
│  │ saved_jobs  │         │  notifications  │         │ interactions │       │
│  ├─────────────┤         ├─────────────────┤         ├──────────────┤       │
│  │ id (PK)     │         │ id (PK)         │         │ id (PK)      │       │
│  │ user_id(FK) │         │ user_id (FK)    │         │ user_id (FK) │       │
│  │opportunity_id         │ message         │         │ action       │       │
│  │ saved_at    │         │ type            │         │ prompt       │       │
│  └─────────────┘         │ read            │         │ response     │       │
│                          │ created_at      │         │ created_at   │       │
│                          └─────────────────┘         └──────────────┘       │
│                                                                              │
│  ┌─────────────┐         ┌─────────────────┐                                │
│  │     hr      │         │    student      │                                │
│  ├─────────────┤         ├─────────────────┤                                │
│  │ id (PK)     │         │ id (PK)         │                                │
│  │ email       │         │ name            │                                │
│  │password_hash│         │ email           │                                │
│  │ full_name   │         │ skills          │                                │
│  │company_name │         │career_interest  │                                │
│  │ created_at  │         │ discord_id      │                                │
│  └─────────────┘         │ cv_text         │                                │
│                          └─────────────────┘                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Main Entities

| Entity | Purpose |
|--------|---------|
| `users` | Student user accounts for web application |
| `hr` | HR representative accounts |
| `student` | Student profiles (Discord bot integration) |
| `opportunities` | Job/internship listings |
| `job_applications` | Student job applications |
| `saved_jobs` | Bookmarked opportunities |
| `notifications` | User notifications |
| `interactions` | AI chat history |
| `feedback` | User feedback and ratings |

---

## Technology Stack

### Backend
| Technology | Purpose |
|------------|---------|
| Java 17 | Programming language |
| Spring Boot 3.2 | Application framework |
| Spring Security | Authentication & authorization |
| Spring Data JPA | Database access layer |
| JWT | Token-based authentication |
| Gradle | Build tool |

### Frontend
| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure |
| CSS3 | Styling |
| JavaScript (ES6+) | Client-side logic |
| Fetch API | HTTP requests |

### Database
| Technology | Purpose |
|------------|---------|
| PostgreSQL | Relational database |
| HikariCP | Connection pooling |

### External Services
| Service | Purpose |
|---------|---------|
| OpenAI GPT-4 | AI-powered features |
| EXPERTS.AI | Job opportunity source |
| Discord API (JDA) | Bot communication |

### DevOps
| Tool | Purpose |
|------|---------|
| GitLab CI/CD | Continuous integration |
| SonarQube | Code quality analysis |
| Docker | Containerization |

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

---

## Security Architecture

### Authentication Flow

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
│     │                          │                            │                │
│     │  4. JWT Tokens           │                            │                │
│     │  (access + refresh)      │                            │                │
│     │◄─────────────────────────│                            │                │
│     │                          │                            │                │
│     │  5. API Request          │                            │                │
│     │  Authorization: Bearer   │                            │                │
│     │─────────────────────────►│                            │                │
│     │                          │  6. Validate JWT           │                │
│     │                          │                            │                │
│     │  7. Response             │                            │                │
│     │◄─────────────────────────│                            │                │
│     │                          │                            │                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Security Measures

1. **JWT Authentication**: Stateless token-based authentication
2. **Password Hashing**: BCrypt algorithm for secure password storage
3. **CORS Configuration**: Cross-origin resource sharing protection
4. **Input Validation**: Request validation on all endpoints
5. **Role-Based Access**: Different permissions for students and HR users

---

## Summary

The Jobify CVUT system follows a modern, layered architecture that separates concerns between presentation, business logic, and data access layers. The centralized backend approach ensures security, maintainability, and scalability while supporting multiple client interfaces and external service integrations.