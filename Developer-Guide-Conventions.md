# Coding Conventions

This Wiki describes the coding standards and conventions followed in the Jobify CVUT project. All team members are expected to follow these guidelines to maintain code consistency and quality.

---

## Standard Conventions Reference

This project follows established industry-standard coding conventions:

| Language/Technology | Standard Reference |
|---------------------|-------------------|
| **Java** | [Oracle Java Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html) |
| **JavaScript** | [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) |
| **CSS** | [CSS Guidelines by Harry Roberts](https://cssguidelin.es/) |
| **REST API** | [RESTful API Design Best Practices](https://restfulapi.net/) |

---

## Java Conventions (Backend)

#### Package Structure

```
com.jobifycvut.backend/
├── controller/          # REST API controllers
├── service/             # Business logic services
├── repository/          # Data access interfaces (JPA)
├── model/               # Entity classes
├── dto/                 # Data Transfer Objects (Request/Response)
├── exception/           # Custom exceptions
├── security/            # Security configuration and filters
└── util/                # Utility classes

bot/
├── ai/                  # AI/GPT integration
├── api/                 # External API clients
├── storage/             # DAO classes for database access
└── util/                # Utility classes
```

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| **Package** | lowercase, dot-separated | `com.jobifycvut.backend.controller` |
| **Class** | PascalCase, noun | `StudentEntity`, `AiService` |
| **Interface** | PascalCase, adjective or noun | `JobSearchClient`, `OpenAiClient` |
| **Method** | camelCase, verb | `getJobMatches()`, `findByEmail()` |
| **Variable** | camelCase | `studentId`, `accessToken` |
| **Constant** | UPPER_SNAKE_CASE | `TEST_EMAIL`, `API_BASE_URL` |
| **Entity class** | PascalCase + `Entity` suffix | `StudentEntity`, `InteractionEntity` |
| **Repository** | PascalCase + `Repository` suffix | `StudentRepository`, `UserRepository` |
| **Service** | PascalCase + `Service` suffix | `AiService`, `AuthenticationService` |
| **Controller** | PascalCase + `Controller` suffix | `AiController`, `ProfileController` |
| **DTO** | PascalCase + `Request`/`Response` suffix | `ChatRequest`, `ChatResponse` |

### Class Structure

Classes should be organized in the following order:

```java
package com.jobifycvut.backend.service;

// 1. Import statements (grouped: java.*, jakarta.*, org.*, com.*)
import java.util.List;
import org.springframework.stereotype.Service;
import com.jobifycvut.backend.dto.ChatResponse;

// 2. Class declaration with annotations
@Service
public class AiService {

    // 3. Static fields and constants
    private static final int MAX_TOKENS = 2000;

    // 4. Instance fields (final first, then mutable)
    private final InteractionRepository interactionRepository;
    private final StudentContextService studentContextService;

    // 5. Constructor(s) - prefer constructor injection
    public AiService(InteractionRepository interactionRepository,
                     StudentContextService studentContextService) {
        this.interactionRepository = interactionRepository;
        this.studentContextService = studentContextService;
    }

    // 6. Public methods
    public ChatResponse chat(Long userId, String message) {
        // implementation
    }

    // 7. Private helper methods
    private String safeTrim(String s) {
        return s == null ? "" : s.trim();
    }
}
```

### Entity Classes

Entity classes follow JPA conventions:

```java
@Entity
@Table(name = "student")  // Explicit table mapping
public class StudentEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Use @Column for snake_case database columns
    @Column(name = "career_interest")
    private String careerInterest;

    @Column(name = "cv_text", columnDefinition = "TEXT")
    private String cvText;

    // Getters and setters (or use Lombok @Data)
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
}
```

### Repository Interfaces

```java
@Repository
public interface StudentRepository extends JpaRepository<StudentEntity, Long> {

    // Method naming follows Spring Data JPA conventions
    Optional<StudentEntity> findByDiscordId(String discordId);
    Optional<StudentEntity> findByEmail(String email);

    // Custom queries use @Query annotation
    @Query("""
        SELECT s FROM StudentEntity s
        WHERE LOWER(s.skills) LIKE LOWER(CONCAT('%', :skills, '%'))
        """)
    List<StudentEntity> search(@Param("skills") String skills);
}
```

### Controller Classes

```java
@RestController
@RequestMapping("/api/ai")
public class AiController {

    private final AiService aiService;

    // Constructor injection (no @Autowired needed with single constructor)
    public AiController(AiService aiService) {
        this.aiService = aiService;
    }

    @PostMapping("/chat")
    public ResponseEntity<ChatResponse> chat(@RequestBody ChatRequest req) {
        Long userId = SecurityUtil.requireUserId();
        ChatResponse reply = aiService.chat(userId, req.getMessage());
        return ResponseEntity.ok(reply);
    }
}
```

### Exception Handling

Use `ResponseStatusException` for HTTP error responses:

```java
if (cvText.isEmpty()) {
    throw new ResponseStatusException(
            HttpStatus.BAD_REQUEST,
            "CV is empty. Please upload your CV first."
    );
}
```

---

## JavaScript Conventions (Frontend)

### File Organization

```
website-frontend/
├── js/
│   ├── api.js           # API client layer
│   ├── config.js        # Configuration constants
│   ├── main.js          # Global utilities
│   ├── utils.js         # Helper functions
│   └── [page-name].js   # Page-specific scripts
├── css/
│   ├── style.css        # Global styles
│   └── [page-name].css  # Page-specific styles
└── pages/
    └── *.html           # HTML pages
```

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| **File** | kebab-case | `hr-dashboard.js`, `career-advisor.js` |
| **Variable** | camelCase | `accessToken`, `jobMatches` |
| **Function** | camelCase, verb prefix | `getJobMatches()`, `handleSubmit()` |
| **Constant** | UPPER_SNAKE_CASE | `API_BASE_URL`, `MAX_FILE_SIZE` |
| **API Object** | PascalCase | `StudentAPI`, `HrAPI` |
| **CSS Class** | kebab-case | `.nav-link`, `.job-card` |
| **ID** | camelCase | `#loginForm`, `#submitButton` |

### JavaScript Code Style

```javascript
/**
 * API Layer - Real Backend Integration
 * Uses actual backend endpoints from Spring Boot controllers
 */

const StudentAPI = {
    /**
     * Make authenticated API request
     * @param {string} endpoint - API endpoint path
     * @param {Object} options - Fetch options
     * @returns {Promise<Object>} Response data
     */
    async request(endpoint, options = {}) {
        const token = getAccessToken();
        if (!token) {
            throw new Error('Not authenticated');
        }

        const defaultOptions = {
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${token}`
            }
        };

        const mergedOptions = {
            ...defaultOptions,
            ...options,
            headers: {
                ...defaultOptions.headers,
                ...(options.headers || {})
            }
        };

        try {
            const response = await fetch(
                `${CONFIG.API_BASE_URL}${endpoint}`,
                mergedOptions
            );
            
            if (!response.ok) {
                const error = await response.json()
                    .catch(() => ({ message: response.statusText }));
                throw new Error(error.message || `HTTP ${response.status}`);
            }

            return await response.json();
        } catch (error) {
            console.error('API Request Error:', error);
            throw error;
        }
    },

    // Method naming: verb + noun
    async getDashboardOverview() {
        return this.request(CONFIG.ENDPOINTS.DASHBOARD_OVERVIEW);
    },

    async getJobMatches() {
        return this.request(CONFIG.ENDPOINTS.DASHBOARD_MATCHES);
    }
};
```

### Error Handling

```javascript
try {
    const data = await StudentAPI.getProfile();
    renderProfile(data);
} catch (error) {
    console.error('Failed to load profile:', error);
    showErrorNotification(error.message);
}
```

---

## CSS Conventions

### CSS Variables (Custom Properties)

Define theme colors and common values as CSS variables:

```css
:root {
    /* Color Palette */
    --primary-blue: #2563EB;
    --secondary-purple: #7C3AED;
    --accent-orange: #F59E0B;
    --success-green: #10B981;
    --error-red: #EF4444;

    /* Background Colors */
    --dark-bg: #0F172A;
    --dark-secondary: #1E293B;
    --card-bg: rgba(255, 255, 255, 0.05);

    /* Text Colors */
    --text-primary: #FFFFFF;
    --text-secondary: #CBD5E1;

    /* Borders */
    --border-color: rgba(255, 255, 255, 0.1);
}
```

### Class Naming

Use kebab-case and follow a consistent naming pattern:

```css
/* Component name */
.job-card { }

/* Component element */
.job-card-header { }
.job-card-body { }
.job-card-footer { }

/* Component modifier */
.job-card-featured { }
.job-card-expired { }

/* State classes */
.is-active { }
.is-loading { }
.is-hidden { }
```

### Selector Specificity

Keep specificity low and avoid deep nesting:

```css
/* Good: Low specificity */
.nav-link { }
.nav-link:hover { }
.nav-link.is-active { }

/* Avoid: High specificity */
.navbar .nav-links .nav-link.active:hover { }
```

---

## Database Conventions

### Table Naming

- Use **snake_case** for table and column names
- Table names are **singular** (e.g., `student`, `opportunity`)
- Use `_id` suffix for foreign keys

```sql
CREATE TABLE student (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(id),
    career_interest TEXT,
    cv_text TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### Column Mapping

Map snake_case database columns to camelCase Java fields:

```java
@Column(name = "career_interest")
private String careerInterest;

@Column(name = "cv_text")
private String cvText;
```

---

## Git Commit Conventions

This project follows the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Commit Message Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Commit Types

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(api): add job search endpoint` |
| `fix` | Bug fix | `fix(auth): resolve JWT expiration handling` |
| `docs` | Documentation only | `docs: update API documentation` |
| `style` | Code formatting (no logic change) | `style: apply code formatting rules` |
| `refactor` | Code refactoring | `refactor(db): optimize query performance` |
| `test` | Adding or fixing tests | `test: add HR auth controller tests` |
| `chore` | Build/tooling changes | `chore: update Spring Boot to 3.2.0` |
| `perf` | Performance improvement | `perf: optimize database queries` |

### Commit Examples

```bash
# Feature
git commit -m "feat(profile): add CV upload functionality"

# Bug fix
git commit -m "fix(auth): handle token refresh edge case"

# Documentation
git commit -m "docs: add coding conventions to wiki"

# Tests
git commit -m "test(service): add unit tests for AiService"

# Refactoring
git commit -m "refactor(api): extract common request logic"
```

---

## Testing Conventions

### Test Class Naming

```
[ClassName]Test.java
```

Examples: `HrAuthControllerTest.java`, `AiServiceTest.java`

### Test Method Naming

Use descriptive names that indicate what is being tested:

```java
// Pattern: test[Number]_[MethodName]_[Scenario]
@Test
@Order(1)
public void test1_Register_Success() throws Exception {
    // test implementation
}

// Alternative pattern: methodName_scenario_expectedResult
@Test
void chat_emptyCV_throwsBadRequest() {
    // test implementation
}
```

### Test Organization

```java
@SpringBootTest(classes = JobifyBackendApplication.class)
@AutoConfigureMockMvc
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
public class HrAuthControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    // Constants for test data
    private static final String TEST_EMAIL = "hr_test_" + UUID.randomUUID() + "@example.com";
    private static final String TEST_PASSWORD = "StrongPassword123!";

    @Test
    @Order(1)
    public void test1_Register_Success() throws Exception {
        HrRegisterRequest request = new HrRegisterRequest();
        request.setEmail(TEST_EMAIL);
        request.setPassword(TEST_PASSWORD);

        mockMvc.perform(post("/api/hr/auth/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.message").value("HR User registered successfully"));
    }
}
```

---

## API Design Conventions

### RESTful Endpoint Naming

| Operation | HTTP Method | Endpoint Pattern | Example |
|-----------|-------------|------------------|---------|
| List all | GET | `/api/{resources}` | `GET /api/jobs` |
| Get one | GET | `/api/{resources}/{id}` | `GET /api/jobs/123` |
| Create | POST | `/api/{resources}` | `POST /api/jobs` |
| Update | PUT | `/api/{resources}/{id}` | `PUT /api/jobs/123` |
| Partial update | PATCH | `/api/{resources}/{id}` | `PATCH /api/jobs/123` |
| Delete | DELETE | `/api/{resources}/{id}` | `DELETE /api/jobs/123` |
| Custom action | POST | `/api/{resources}/{id}/{action}` | `POST /api/jobs/123/apply` |

### Response Format

Successful responses:
```json
{
    "id": 123,
    "name": "Software Developer",
    "status": "OPEN"
}
```

Error responses:
```json
{
    "message": "Resource not found",
    "status": 404,
    "timestamp": "2026-02-05T10:30:00Z"
}
```

---

## Code Documentation

### Java Documentation (Javadoc)

Document public classes and methods:

```java
/**
 * Represents the 'student' table in the PostgreSQL database.
 * Each instance of this class corresponds to one row in the table.
 * This is the "Model" in the MVC architecture.
 */
@Entity
@Table(name = "student")
public class StudentEntity {
    // ...
}
```

### JavaScript Documentation (JSDoc)

```javascript
/**
 * Make authenticated API request
 * @param {string} endpoint - API endpoint path
 * @param {Object} options - Fetch options
 * @returns {Promise<Object>} Response data
 * @throws {Error} When not authenticated or request fails
 */
async request(endpoint, options = {}) {
    // implementation
}
```

---

## Code Quality Tools

### Static Analysis

- **SonarQube**: Integrated in CI/CD pipeline for code quality checks
- **Checkstyle**: Java code style verification (optional)

### Continuous Integration

All code must pass the following CI checks before merging:

1. **Build**: `./gradlew build`
2. **Tests**: `./gradlew test`
3. **Code Quality**: SonarQube analysis (if configured)

---

## Summary

Following these conventions ensures:

- **Consistency** across the codebase
- **Readability** for all team members
- **Maintainability** for future development
- **Quality** through standardized practices


---


