# System Architecture

This Wiki describes the technical architecture of the **Jobify ČVUT** system, including component diagrams, data flow, and integration patterns.

---

## Overview

Jobify ČVUT is a multi-channel career opportunity distribution system that connects FIT ČVUT students with job and internship opportunities. The system consists of:

- **Discord Bot** - Primary user interface for students
- **Web Application** - Secondary interface (planned) for students and HR
- **Backend API** - Centralized business logic and data management
- **External Integrations** - AI services and job opportunity APIs

---

## System Architecture Diagram

The following diagram shows the main components of the application and how they interact with each other.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              EXTERNAL USERS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌──────────────┐                              ┌──────────────┐           │
│    │   Student    │                              │      HR      │           │
│    │    User      │                              │    User      │           │
│    └──────┬───────┘                              └──────┬───────┘           │
│           │                                             │                   │
└───────────┼─────────────────────────────────────────────┼───────────────────┘
            │                                             │
            ▼                                             ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            CLIENT INTERFACES                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌──────────────┐         ┌──────────────┐         ┌──────────────┐      │
│    │   Discord    │         │  Web App     │         │  Mobile App  │      │
│    │    Client    │         │  (React)     │         │   (Future)   │      │
│    │              │         │              │         │              │      │
│    └──────┬───────┘         └──────┬───────┘         └──────┬───────┘      │
│           │                        │                        │              │
└───────────┼────────────────────────┼────────────────────────┼──────────────┘
            │                        │                        │
            │ Discord API            │ REST/HTTP              │ REST/HTTP
            ▼                        ▼                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            APPLICATION LAYER                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌──────────────────────┐              ┌──────────────────────┐          │
│    │    Discord Bot       │              │    Spring Boot       │          │
│    │    (JDA Library)     │              │    Backend API       │          │
│    │                      │              │                      │          │
│    │  ┌────────────────┐  │              │  ┌────────────────┐  │          │
│    │  │ CommandHandler │  │              │  │  Controllers   │  │          │
│    │  ├────────────────┤  │              │  ├────────────────┤  │          │
│    │  │ InteractionHdlr│  │◄────────────►│  │   Services     │  │          │
│    │  ├────────────────┤  │   Shared     │  ├────────────────┤  │          │
│    │  │   GPTClient    │  │   Database   │  │  Repositories  │  │          │
│    │  └────────────────┘  │              │  └────────────────┘  │          │
│    │                      │              │                      │          │
│    └──────────┬───────────┘              └──────────┬───────────┘          │
│               │                                     │                      │
└───────────────┼─────────────────────────────────────┼──────────────────────┘
                │                                     │
                ▼                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              DATA LAYER                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌──────────────────────────────────────────────────────────────┐        │
│    │                      PostgreSQL Database                      │        │
│    │                                                               │        │
│    │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │        │
│    │   │   student   │  │opportunities│  │  feedback   │         │        │
│    │   │   table     │  │   table     │  │   table     │         │        │
│    │   └─────────────┘  └─────────────┘  └─────────────┘         │        │
│    │                                                               │        │
│    │   ┌─────────────┐                                            │        │
│    │   │   users     │  (Spring Boot / Web App)                   │        │
│    │   │   table     │                                            │        │
│    │   └─────────────┘                                            │        │
│    │                                                               │        │
│    └──────────────────────────────────────────────────────────────┘        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          EXTERNAL SERVICES                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌──────────────┐         ┌──────────────┐         ┌──────────────┐      │
│    │  OpenAI API  │         │ EXPERTS.AI   │         │  Discord     │      │
│    │  (GPT-3.5)   │         │    API       │         │    API       │      │
│    │              │         │              │         │              │      │
│    │  CV Analysis │         │ Job Listings │         │  Messaging   │      │
│    │  Career Tips │         │ Matching     │         │  Buttons     │      │
│    └──────────────┘         └──────────────┘         └──────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Architecture Description

The system is based on a **centralized backend architecture** where all clients and external integrations communicate through the backend layer.

**Key architectural decisions:**

1. **Multi-channel access**: Students can interact via Discord bot or web application
2. **Shared database**: Both Discord bot and web backend share the same PostgreSQL database
3. **Service isolation**: External API integrations (OpenAI, EXPERTS.AI) are encapsulated in dedicated client classes
4. **Stateless backend**: REST API follows stateless design principles with JWT authentication

---

## Component Descriptions

### Client Layer

| Component | Technology | Purpose |
|-----------|------------|---------|
| Discord Client | Discord App | Primary interface for students to interact via commands and buttons |
| Web Application | React (planned) | Secondary interface for students and HR representatives |
| Mobile App | React Native (future) | Mobile access for on-the-go job searching |

### Application Layer

| Component | Technology | Purpose |
|-----------|------------|---------|
| Discord Bot | Java 17 + JDA 5.0 | Handles Discord events, commands, and user interactions |
| Spring Boot API | Spring Boot 3.2 | RESTful API for web/mobile clients, authentication, and business logic |
| GPT Client | OkHttp + Gson | Communicates with OpenAI API for CV analysis and career advice |
| Opportunity Client | HTTP Client | Fetches job opportunities from EXPERTS.AI API |

### Data Layer

| Component | Technology | Purpose |
|-----------|------------|---------|
| PostgreSQL | PostgreSQL 15+ | Primary data store for all application data |
| HikariCP | Connection Pool | Efficient database connection management |

### External Services

| Service | Purpose | Integration Method |
|---------|---------|-------------------|
| OpenAI API | CV analysis, career recommendations, profile extraction | REST API (HTTPS) |
| EXPERTS.AI API | Job opportunity sourcing and matching | REST API (HTTPS) |
| Discord API | User messaging, buttons, slash commands | WebSocket + REST (JDA) |

---

## Data Flow Diagrams

### Student Registration Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Student │     │ Discord  │     │ Command  │     │ Student  │     │ Database │
│          │     │   Bot    │     │ Handler  │     │   DAO    │     │          │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │                │                │
     │  !start        │                │                │                │
     │───────────────>│                │                │                │
     │                │  onMessage     │                │                │
     │                │───────────────>│                │                │
     │                │                │                │                │
     │                │<───────────────│                │                │
     │  Show Menu     │  Send DM       │                │                │
     │<───────────────│                │                │                │
     │                │                │                │                │
     │  Upload CV     │                │                │                │
     │───────────────>│                │                │                │
     │                │  handlePdfUpload                │                │
     │                │───────────────>│                │                │
     │                │                │  upsertStudent │                │
     │                │                │───────────────>│                │
     │                │                │                │  INSERT/UPDATE │
     │                │                │                │───────────────>│
     │                │                │                │                │
     │                │                │                │<───────────────│
     │                │                │<───────────────│                │
     │                │<───────────────│                │                │
     │  Confirmation  │                │                │                │
     │<───────────────│                │                │                │
     │                │                │                │                │
```

### CV Analysis Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Student │     │ Command  │     │   GPT    │     │  OpenAI  │     │ Student  │
│          │     │ Handler  │     │  Client  │     │   API    │     │   DAO    │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │                │                │
     │  Upload PDF    │                │                │                │
     │───────────────>│                │                │                │
     │                │                │                │                │
     │                │  Extract Text (PdfUtils)        │                │
     │                │─────────────────────────────────────────────────>│
     │                │                │                │                │
     │                │  ask(cvText)   │                │                │
     │                │───────────────>│                │                │
     │                │                │  POST /chat/   │                │
     │                │                │  completions   │                │
     │                │                │───────────────>│                │
     │                │                │                │                │
     │                │                │  JSON Response │                │
     │                │                │<───────────────│                │
     │                │  Parsed Profile│                │                │
     │                │<───────────────│                │                │
     │                │                │                │                │
     │                │  upsertStudent(name, email, skills, positions)   │
     │                │─────────────────────────────────────────────────>│
     │                │                │                │                │
     │  Profile +     │                │                │                │
     │  CV Rating     │                │                │                │
     │<───────────────│                │                │                │
     │                │                │                │                │
```

### Job Matching Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Student │     │ Command  │     │Opportunity│    │EXPERTS.AI│     │Opportunity│
│          │     │ Handler  │     │  Client  │     │   API    │     │   DAO    │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │                │                │
     │  !fetch        │                │                │                │
     │───────────────>│                │                │                │
     │                │                │                │                │
     │                │  Get Profile   │                │                │
     │                │  (StudentDAO)  │                │                │
     │                │                │                │                │
     │                │  searchMultiple│                │                │
     │                │  Keywords      │                │                │
     │                │───────────────>│                │                │
     │                │                │  GET /search   │                │
     │                │                │───────────────>│                │
     │                │                │                │                │
     │                │                │  Opportunities │                │
     │                │                │<───────────────│                │
     │                │  Results       │                │                │
     │                │<───────────────│                │                │
     │                │                │                │                │
     │                │  insertForUser │                │                │
     │                │─────────────────────────────────────────────────>│
     │                │                │                │                │
     │  Matched Jobs  │                │                │                │
     │  (Embeds)      │                │                │                │
     │<───────────────│                │                │                │
     │                │                │                │                │
```

---

## Use Case Diagram

### Student Use Cases

```
                                    ┌─────────────────────────────────────┐
                                    │           Jobify ČVUT               │
                                    │             System                  │
┌─────────┐                         │                                     │
│         │                         │    ┌─────────────────────────┐     │
│         │    ─────────────────────┼───>│    Create Profile       │     │
│         │                         │    └─────────────────────────┘     │
│         │                         │                                     │
│         │                         │    ┌─────────────────────────┐     │
│         │    ─────────────────────┼───>│    Upload CV (PDF)      │     │
│         │                         │    └───────────┬─────────────┘     │
│         │                         │                │ <<include>>       │
│ Student │                         │                ▼                   │
│         │                         │    ┌─────────────────────────┐     │
│         │                         │    │    AI CV Analysis       │     │
│         │                         │    └─────────────────────────┘     │
│         │                         │                                     │
│         │                         │    ┌─────────────────────────┐     │
│         │    ─────────────────────┼───>│    View Profile         │     │
│         │                         │    └─────────────────────────┘     │
│         │                         │                                     │
│         │                         │    ┌─────────────────────────┐     │
│         │    ─────────────────────┼───>│    Match Jobs           │     │
│         │                         │    └───────────┬─────────────┘     │
│         │                         │                │ <<include>>       │
│         │                         │                ▼                   │
│         │                         │    ┌─────────────────────────┐     │
│         │                         │    │  Fetch from EXPERTS.AI  │     │
│         │                         │    └─────────────────────────┘     │
│         │                         │                                     │
│         │                         │    ┌─────────────────────────┐     │
│         │    ─────────────────────┼───>│    Ask GPT (Career Q&A) │     │
│         │                         │    └─────────────────────────┘     │
│         │                         │                                     │
│         │                         │    ┌─────────────────────────┐     │
│         │    ─────────────────────┼───>│    Delete Profile       │     │
│         │                         │    └─────────────────────────┘     │
│         │                         │                                     │
│         │                         │    ┌─────────────────────────┐     │
│         │    ─────────────────────┼───>│    Submit Feedback      │     │
└─────────┘                         │    └─────────────────────────┘     │
                                    │                                     │
                                    └─────────────────────────────────────┘
```

### Student Flow Description

The user flow diagram illustrates the typical interaction of a student with the system:

1. **Create Profile** - Student initiates contact via `!start` command
2. **Upload CV** - Student uploads PDF resume which triggers automatic AI analysis
3. **AI Analysis** - System extracts name, email, skills, and positions using GPT
4. **View Profile** - Student can view their extracted profile information
5. **Match Jobs** - System queries EXPERTS.AI API based on student's skills and interests
6. **Ask GPT** - Student can ask career-related questions to the AI advisor
7. **Delete Profile** - Student can remove their data from the system
8. **Submit Feedback** - Student can rate the system and provide suggestions

---

## Technology Stack

### Backend Technologies

| Layer | Technology | Version |
|-------|------------|---------|
| Language | Java | 17 (LTS) |
| Framework | Spring Boot | 3.2.0 |
| Discord Library | JDA | 5.0.0-beta.23 |
| Build Tool | Gradle (Kotlin DSL) | 8.x |
| Database | PostgreSQL | 15+ |
| Connection Pool | HikariCP | 5.0.1 |

### Libraries and Dependencies

| Purpose | Library | Version |
|---------|---------|---------|
| JSON Processing | Gson | 2.10.1 |
| HTTP Client | OkHttp | 4.12.0 |
| PDF Parsing | Apache PDFBox | 2.0.30 |
| JPA | Spring Data JPA | 3.2.x |
| Security | JWT (custom impl) | - |

### External APIs

| Service | Endpoint | Authentication |
|---------|----------|----------------|
| OpenAI | `https://api.openai.com/v1/chat/completions` | Bearer Token |
| EXPERTS.AI | Custom endpoint | API Key |
| Discord | WebSocket + REST | Bot Token |

---

## Database Schema

### Entity Relationship Diagram

```
┌─────────────────────┐          ┌─────────────────────┐
│       student       │          │    opportunities    │
├─────────────────────┤          ├─────────────────────┤
│ PK discord_id TEXT  │──────┐   │ PK opportunity_id   │
│    name TEXT        │      │   │ PK discord_id TEXT  │◄──┐
│    email TEXT       │      │   │    title TEXT       │   │
│    skills TEXT      │      └──►│    description TEXT │   │
│    career_interest  │          │    job_type TEXT    │   │
│    cv_text TEXT     │          │    deadline DATE    │   │
└─────────────────────┘          │    url TEXT         │   │
                                 │    wage TEXT        │   │
                                 │    home_office TEXT │   │
┌─────────────────────┐          │    benefits TEXT    │   │
│      feedback       │          │    formal_req TEXT  │   │
├─────────────────────┤          │    tech_req TEXT    │   │
│ PK id SERIAL        │          │    contact TEXT     │   │
│    feedback_text    │          └─────────────────────┘   │
│    stars INTEGER    │                                    │
│ FK discord_id TEXT  │────────────────────────────────────┘
└─────────────────────┘

┌─────────────────────┐
│       users         │  (Web Application)
├─────────────────────┤
│ PK id BIGSERIAL     │
│    email TEXT       │
│    password TEXT    │
│    first_name TEXT  │
│    last_name TEXT   │
│    role ENUM        │
│    is_active BOOL   │
│    created_at TS    │
│    last_login_at TS │
│    email_verified   │
│    reset_token TEXT │
│    verify_token     │
└─────────────────────┘
```

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Production Environment                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌─────────────────┐        ┌─────────────────┐                   │
│   │   Docker Host   │        │   Docker Host   │                   │
│   │                 │        │                 │                   │
│   │  ┌───────────┐  │        │  ┌───────────┐  │                   │
│   │  │ Discord   │  │        │  │ Spring    │  │                   │
│   │  │ Bot       │  │        │  │ Boot API  │  │                   │
│   │  │ Container │  │        │  │ Container │  │                   │
│   │  └─────┬─────┘  │        │  └─────┬─────┘  │                   │
│   │        │        │        │        │        │                   │
│   └────────┼────────┘        └────────┼────────┘                   │
│            │                          │                            │
│            └──────────┬───────────────┘                            │
│                       │                                            │
│                       ▼                                            │
│            ┌─────────────────┐                                     │
│            │   PostgreSQL    │                                     │
│            │   Container     │                                     │
│            │                 │                                     │
│            │   Port: 5432    │                                     │
│            └─────────────────┘                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Security Considerations

### Authentication

- **Discord Bot**: Uses Discord OAuth2 via bot token
- **Web API**: JWT-based authentication with access and refresh tokens
- **Password Storage**: Bcrypt hashing via custom `PasswordHasher`

### Data Protection

- All API communications use HTTPS
- Database credentials stored in environment variables
- No sensitive data logged in production

### API Security

- Rate limiting on external API calls
- Input validation on all endpoints
- SQL injection prevention via PreparedStatements

---