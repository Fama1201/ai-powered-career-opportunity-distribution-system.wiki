<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Coding Conventions</h1>
<p>This document defines the coding standards and conventions followed in the <strong>Jobify CVUT</strong> project. The project consists of a Java Spring Boot backend, a JavaScript frontend, and a Discord bot component.</p>
<hr>
<h2>Standard Conventions Reference</h2>
<p>The project follows established industry-standard coding conventions:</p>
<h3>Java (Backend &amp; Discord Bot)</h3>
<p><strong>Primary Reference:</strong><br>
<a href="https://www.oracle.com/java/technologies/javase/codeconventions-contents.html">Oracle Java Code Conventions</a></p>
<p><strong>Additional Reference:</strong><br>
<a href="https://google.github.io/styleguide/javaguide.html">Google Java Style Guide</a></p>
<h3>JavaScript (Frontend)</h3>
<p><strong>Primary Reference:</strong><br>
<a href="https://github.com/airbnb/javascript">Airbnb JavaScript Style Guide</a></p>
<hr>
<h2>Project-Specific Conventions</h2>
<h3>Java Conventions</h3>
<h4>Naming Conventions</h4>

Element | Convention | Example
-- | -- | --
Package names | Lowercase, dot-separated | com.jobifycvut.backend.service
Class names | PascalCase (nouns) | AuthenticationService, UserRepository
Interface names | PascalCase (nouns or adjectives) | JobSearchClient, OpenAiClient
Method names | camelCase (verbs) | getUserById(), validateToken()
Variable names | camelCase | accessToken, refreshToken
Constants | UPPER_SNAKE_CASE | EMAIL_VERIFICATION_ENABLED, MAX_RETRY_ATTEMPTS
Entity classes | PascalCase (singular) | User, Opportunity, StudentEntity
DTO classes | PascalCase with suffix | AuthResponse, LoginRequest, CvUpdateRequest


<h3>Workflow</h3>
<ol>
<li>Development happens in iteration branches</li>
<li>Main/master contains only released versions</li>
<li>Merge via merge request after code review</li>
<li>Create tags for releases: <code>v1.0</code>, <code>v2.0</code>, <code>v3.0</code></li>
</ol>
<hr>
<h2>Summary</h2>
<p>Following these conventions ensures:</p>
<ul>
<li><strong>Consistency</strong> across the codebase</li>
<li><strong>Readability</strong> for all team members</li>
<li><strong>Maintainability</strong> for future development</li>
<li><strong>Quality</strong> through automated checks</li>
</ul>
<p>All team members are expected to follow these conventions. Code reviews should verify compliance before merging.</p></body></html><!--EndFragment-->
</body>
</html># Coding Conventions

This document defines the coding standards and conventions followed in the **Jobify CVUT** project. The project consists of a Java Spring Boot backend, a JavaScript frontend, and a Discord bot component.

---

## Standard Conventions Reference

The project follows established industry-standard coding conventions:

### Java (Backend & Discord Bot)

**Primary Reference:**  
[[Oracle Java Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)

**Additional Reference:**  
[[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)](https://google.github.io/styleguide/javaguide.html)

### JavaScript (Frontend)

**Primary Reference:**  
[[Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)](https://github.com/airbnb/javascript)

---

## Project-Specific Conventions

### Java Conventions

#### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Package names | Lowercase, dot-separated | `com.jobifycvut.backend.service` |
| Class names | PascalCase (nouns) | `AuthenticationService`, `UserRepository` |
| Interface names | PascalCase (nouns or adjectives) | `JobSearchClient`, `OpenAiClient` |
| Method names | camelCase (verbs) | `getUserById()`, `validateToken()` |
| Variable names | camelCase | `accessToken`, `refreshToken` |
| Constants | UPPER_SNAKE_CASE | `EMAIL_VERIFICATION_ENABLED`, `MAX_RETRY_ATTEMPTS` |
| Entity classes | PascalCase (singular) | `User`, `Opportunity`, `StudentEntity` |
| DTO classes | PascalCase with suffix | `AuthResponse`, `LoginRequest`, `CvUpdateRequest` |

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

#### Class Structure

Classes should be organized in the following order:

1. Static fields (constants)
2. Instance fields
3. Constructors
4. Public methods
5. Private/helper methods
6. Getters and setters

**Example:**
```java
@Service
public class AuthenticationService {

    // 1. Constants
    private static final boolean EMAIL_VERIFICATION_ENABLED = false;

    // 2. Instance fields (dependencies)
    private final UserRepository userRepository;
    private final JwtUtil jwtUtil;

    // 3. Constructor (dependency injection)
    public AuthenticationService(UserRepository userRepository, JwtUtil jwtUtil) {
        this.userRepository = userRepository;
        this.jwtUtil = jwtUtil;
    }

    // 4. Public methods
    public AuthResponse register(RegisterRequest request) {
        // ...
    }

    // 5. Private helper methods
    private void validateRequest(RegisterRequest request) {
        // ...
    }
}
```

#### Dependency Injection

- Use **constructor injection** for required dependencies
- Avoid field injection with `@Autowired`
- Mark dependencies as `final`

**Correct:**
```java
private final UserRepository userRepository;

public AuthenticationService(UserRepository userRepository) {
    this.userRepository = userRepository;
}
```

**Avoid:**
```java
@Autowired
private UserRepository userRepository;
```

#### Exception Handling

- Use custom exceptions for domain-specific errors
- Handle exceptions at the controller level using `@RestControllerAdvice`
- Log exceptions with appropriate detail levels

```java
// Custom exception
public class AuthException extends RuntimeException {
    public AuthException(String message) {
        super(message);
    }
}

// Global handler
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(AuthException.class)
    public ResponseEntity<Map<String, Object>> handleAuthException(AuthException ex) {
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(Map.of("message", ex.getMessage(), "error", "AUTH_ERROR"));
    }
}
```

#### REST API Conventions

| HTTP Method | Purpose | URL Pattern | Example |
|-------------|---------|-------------|---------|
| GET | Retrieve resource(s) | `/api/{resource}` | `GET /api/jobs` |
| GET | Retrieve single resource | `/api/{resource}/{id}` | `GET /api/jobs/123` |
| POST | Create resource | `/api/{resource}` | `POST /api/auth/login` |
| PUT | Update resource | `/api/{resource}/{id}` | `PUT /api/profile` |
| DELETE | Delete resource | `/api/{resource}/{id}` | `DELETE /api/cv` |

**Controller naming:**
- Use `@RestController` annotation
- Use `@RequestMapping` for base path
- Method names should describe the action

```java
@RestController
@RequestMapping("/api/auth")
public class AuthenticationController {
    
    @PostMapping("/student/register")
    public ResponseEntity<AuthResponse> register(@RequestBody RegisterRequest request) {
        // ...
    }
}
```

#### Comments and Documentation

- Use Javadoc for public classes and methods
- Use inline comments sparingly and only when necessary
- Self-documenting code is preferred over comments

```java
/**
 * This is the main entry point for the Discord bot.
 * It initializes the bot with necessary API keys, registers event listeners,
 * and starts the bot session using the JDA library.
 */
public class BotMain {
    // ...
}
```

---

### JavaScript Conventions

#### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Variables | camelCase | `accessToken`, `userEmail` |
| Functions | camelCase | `getUserProfile()`, `handleLogin()` |
| Constants | UPPER_SNAKE_CASE | `API_BASE_URL`, `MAX_RETRY_ATTEMPTS` |
| Object keys | camelCase | `firstName`, `lastName` |
| CSS classes | kebab-case | `main-container`, `btn-primary` |
| HTML IDs | kebab-case | `login-form`, `user-profile` |

#### API Module Structure

API calls are organized in module objects:

```javascript
const StudentAPI = {
    async request(endpoint, options = {}) {
        // Base request method
    },

    // ========== DASHBOARD ==========
    async getDashboardOverview() {
        return this.request(CONFIG.ENDPOINTS.DASHBOARD_OVERVIEW);
    },

    // ========== JOBS ==========
    async getJobMatches() {
        return this.request(CONFIG.ENDPOINTS.DASHBOARD_MATCHES);
    }
};
```

#### Configuration Management

Centralize configuration in a dedicated file:

```javascript
const CONFIG = {
    API_BASE_URL: '/api',
    
    ENDPOINTS: {
        STUDENT_LOGIN: '/auth/student/login',
        DASHBOARD_OVERVIEW: '/dashboard/overview'
    },
    
    STORAGE_KEYS: {
        ACCESS_TOKEN: 'accessToken',
        USER_TYPE: 'userType'
    },
    
    ERROR_MESSAGES: {
        NETWORK_ERROR: 'Network error. Please check your connection.'
    }
};
```

#### Async/Await Pattern

Use `async/await` for asynchronous operations:

```javascript
async function loadDashboard() {
    try {
        const overview = await StudentAPI.getDashboardOverview();
        renderDashboard(overview);
    } catch (error) {
        console.error('Failed to load dashboard:', error);
        showErrorMessage(CONFIG.ERROR_MESSAGES.SERVER_ERROR);
    }
}
```

#### Error Handling

- Always wrap API calls in try-catch blocks
- Log errors to console for debugging
- Display user-friendly error messages

```javascript
try {
    const response = await fetch(url, options);
    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }
    return await response.json();
} catch (error) {
    console.error('API Request Error:', error);
    throw error;
}
```

---

### Database Conventions

#### Table Naming

- Use **snake_case** for table names
- Use **plural** names for tables
- Use **singular** names for entity classes

| Table Name | Entity Class |
|------------|--------------|
| `users` | `User` |
| `opportunities` | `Opportunity` |
| `job_applications` | `JobApplicationEntity` |
| `saved_jobs` | `SavedJob` |

#### Column Naming

- Use **snake_case** for column names
- Map to **camelCase** in Java using `@Column` annotation

```java
@Column(name = "first_name")
private String firstName;

@Column(name = "created_at")
private Instant createdAt;
```

---

### Testing Conventions

#### Test Class Naming

- Test classes: `{ClassName}Test`
- Example: `AuthenticationServiceTest`, `UserRepositoryTest`

#### Test Method Naming

Use descriptive names following the pattern: `{method}_{scenario}_{expectedResult}`

```java
@Test
void register_whenEmailExists_throws() {
    // ...
}

@Test
void login_success_returnsTokens() {
    // ...
}

@Test
void refreshToken_valid() {
    // ...
}
```

#### Test Structure (AAA Pattern)

```java
@Test
void login_success_returnsTokens() {
    // Arrange
    when(userRepository.findByEmail("user@example.com")).thenReturn(Optional.of(user));
    when(jwtUtil.generateAccessToken(user)).thenReturn("access");
    
    // Act
    LoginRequest req = new LoginRequest("user@example.com", "pass");
    AuthResponse response = service.login(req);
    
    // Assert
    assertEquals("access", response.getAccessToken());
    assertEquals("Bearer", response.getTokenType());
}
```

---

## Git Commit Message Conventions

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `style` | Code style changes (formatting, no logic change) |
| `refactor` | Code refactoring |
| `test` | Adding or updating tests |
| `chore` | Build, CI/CD, or tooling changes |

### Scope (Optional)

Indicates the affected area: `auth`, `api`, `frontend`, `bot`, `db`, `ci`

### Examples

```
feat(auth): add JWT refresh token endpoint

fix(api): resolve null pointer in job matching service

docs: update README with deployment instructions

test(service): add unit tests for AuthenticationService

chore(ci): configure SonarQube quality gate
```

### Rules

1. Use imperative mood in the subject line ("add" not "added")
2. Keep subject line under 50 characters
3. Capitalize the first letter of the subject
4. Do not end the subject with a period
5. Separate subject from body with a blank line
6. Use the body to explain *what* and *why* (not *how*)

---

## Code Quality Tools

### SonarQube

The project uses SonarQube for static code analysis. Quality gates include:
- Code coverage threshold
- No critical/blocker issues
- Code duplication limits
- Technical debt ratio

### Checkstyle (Recommended)

For enforcing Java code style, Checkstyle can be integrated with the following configuration based on Google Java Style.

---

## Version Control Workflow

### Branch Naming

| Branch Type | Pattern | Example |
|-------------|---------|---------|
| Feature | `feature/{ticket-id}-{description}` | `feature/SP2-15-add-notifications` |
| Bugfix | `fix/{ticket-id}-{description}` | `fix/SP2-22-login-error` |
| Iteration | `iteration-{number}` | `iteration-1`, `iteration-2` |

### Workflow

1. Development happens in iteration branches
2. Main/master contains only released versions
3. Merge via merge request after code review
4. Create tags for releases: `v1.0`, `v2.0`, `v3.0`

---

## Summary

Following these conventions ensures:

- **Consistency** across the codebase
- **Readability** for all team members
- **Maintainability** for future development
- **Quality** through automated checks

All team members are expected to follow these conventions. Code reviews should verify compliance before merging.