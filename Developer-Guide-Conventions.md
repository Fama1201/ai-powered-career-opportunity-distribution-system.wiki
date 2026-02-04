# Coding Conventions

This Wiki describes the coding standards, naming conventions, and development rules followed in the **Jobify ČVUT** project. The project uses **Java 17** as the primary language with **Gradle (Kotlin DSL)** as the build system.

---

## Reference Standards

The project follows these industry-standard coding conventions:

| Language/Framework | Reference Document |
|-------------------|--------------------|
| Java | [Oracle Java Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html) |
| Spring Boot | [Spring Framework Code Style](https://github.com/spring-projects/spring-framework/wiki/Code-Style) |
| JDA (Discord) | [JDA Wiki Best Practices](https://jda.wiki/introduction/best-practices/) |
| Gradle | [Gradle Kotlin DSL Primer](https://docs.gradle.org/current/userguide/kotlin_dsl.html) |

---

## Naming Conventions

### Classes and Interfaces

| Type | Convention | Example |
|------|------------|---------|
| Classes | PascalCase, noun or noun phrase | `StudentDAO`, `GPTClient`, `CommandHandler` |
| Interfaces | PascalCase, adjective or noun | `UserRepository`, `Serializable` |
| Abstract Classes | PascalCase with `Abstract` prefix or `Base` suffix | `ListenerAdapter` |
| Exception Classes | PascalCase with `Exception` suffix | `AuthException` |
| Enums | PascalCase, singular noun | `UserRole` |
| Enum Constants | SCREAMING_SNAKE_CASE | `STUDENT`, `HR`, `ADMIN` |

### Methods

| Type | Convention | Example |
|------|------------|---------|
| Regular methods | camelCase, verb or verb phrase | `getStudentProfile()`, `handlePdfUpload()` |
| Boolean methods | camelCase, with `is`, `has`, `can` prefix | `isActive()`, `existsForUser()` |
| Getter methods | `get` + field name | `getEmail()`, `getFirstName()` |
| Setter methods | `set` + field name | `setEmail()`, `setActive()` |
| Factory methods | `create`, `of`, `from` prefix | `createDefault()`, `fromJson()` |

### Variables and Constants

| Type | Convention | Example |
|------|------------|---------|
| Local variables | camelCase | `userId`, `extractedText` |
| Instance fields | camelCase | `private final GPTClient gpt;` |
| Static fields | camelCase | `private static final Map<String, Integer> userSteps` |
| Constants | SCREAMING_SNAKE_CASE | `private static final String ENDPOINT` |
| Parameters | camelCase | `String discordId`, `String fullName` |

### Packages

| Layer | Convention | Example |
|-------|------------|---------|
| Root package | `com.jobifycvut.backend` or `bot` | — |
| Controllers | `.controller` | `com.jobifycvut.backend.controller` |
| Services | `.service` | `com.jobifycvut.backend.service` |
| Repositories | `.repository` | `com.jobifycvut.backend.repository` |
| Models/Entities | `.model` | `com.jobifycvut.backend.model` |
| DTOs | `.dto` | `com.jobifycvut.backend.dto` |
| Exceptions | `.exception` | `com.jobifycvut.backend.exception` |
| Utilities | `.util` or `util` | `com.jobifycvut.backend.util`, `util` |
| Configuration | `config` | `config` |
| Data Access | `storage` | `storage` |
| API Clients | `.api` or `bot.api` | `bot.api` |
| AI Integration | `bot.ai` | `bot.ai` |

---

## Code Structure Rules

### File Organization

Each Java source file should follow this order:

1. **Package statement**
2. **Import statements** (grouped and sorted)
3. **Class/Interface declaration**

```java
package com.jobifycvut.backend.service;       // 1. Package

import com.jobifycvut.backend.dto.*;           // 2. Imports (project)
import com.jobifycvut.backend.model.User;
import org.springframework.stereotype.Service; // 2. Imports (external)

import java.time.Instant;                      // 2. Imports (java.*)
import java.util.Map;

@Service                                       // 3. Class declaration
public class AuthenticationService {
    // ...
}
```

### Import Order

Imports should be grouped in this order with blank lines between groups:

1. Project imports (`com.jobifycvut.*`, `bot.*`, `storage.*`, `util.*`, `config.*`)
2. Third-party imports (`org.springframework.*`, `net.dv8tion.*`, `com.google.*`)
3. Java standard library (`java.*`, `javax.*`)

**Rules:**
- Avoid wildcard imports except for DTOs within the same module (`import com.jobifycvut.backend.dto.*;`)
- Remove unused imports
- Sort imports alphabetically within each group

### Class Member Order

Within a class, members should be ordered as follows:

1. **Static constants** (`private static final`)
2. **Static fields** (`private static`)
3. **Instance fields** (`private final`, then `private`)
4. **Constructors**
5. **Public methods**
6. **Package-private methods**
7. **Protected methods**
8. **Private methods**
9. **Inner classes/enums**

```java
public class CommandHandler extends ListenerAdapter {

    // 1. Static constants
    private static final String COMMAND_PREFIX = "!";
    
    // 2. Static fields
    private static final Map<String, Integer> userSteps = new HashMap<>();

    // 3. Instance fields
    private final GPTClient gpt;

    // 4. Constructor
    public CommandHandler(GPTClient gpt) {
        this.gpt = gpt;
    }

    // 5. Public methods
    @Override
    public void onReady(@NotNull ReadyEvent event) { ... }

    @Override
    public void onMessageReceived(@NotNull MessageReceivedEvent event) { ... }

    public static void showMainMenu(User user) { ... }

    // 8. Private methods
    private String formatOpportunity(Opportunity opp) { ... }
    
    private static List<String> toList(JsonArray array) { ... }
}
```

---

## Formatting Rules

### Indentation and Spacing

| Rule | Standard |
|------|----------|
| Indentation | 4 spaces (no tabs) |
| Line length | Maximum 120 characters |
| Blank lines | One blank line between methods |
| Trailing whitespace | Not allowed |
| File encoding | UTF-8 |

### Brace Style

Use **K&R style** (opening brace on the same line):

```java
// ✅ Correct
public void processData() {
    if (condition) {
        // code
    } else {
        // code
    }
}

// ❌ Wrong
public void processData()
{
    if (condition)
    {
        // code
    }
}
```

### Method and Statement Formatting

```java
// Method chaining with line breaks
JDABuilder builder = JDABuilder.createDefault(discordToken)
        .enableIntents(
                GatewayIntent.GUILD_MESSAGES,
                GatewayIntent.DIRECT_MESSAGES,
                GatewayIntent.MESSAGE_CONTENT
        )
        .setActivity(Activity.listening("!start"));

// SQL statements using text blocks (Java 17+)
String sql = """
    INSERT INTO student
        (name, email, skills, career_interest, discord_id)
    VALUES (?, ?, ?, ?, ?)
    ON CONFLICT (discord_id) DO UPDATE
      SET name = COALESCE(EXCLUDED.name, student.name)
    """;

// Lambda expressions
messages.forEach((key, value) -> {
    if (value != null && !value.isBlank()) {
        profileInfo.append(key).append(": ").append(value).append("\n");
    }
});
```

---

## Documentation Standards

### Javadoc Comments

All public classes and methods must have Javadoc comments:

```java
/**
 * Data Access Object for the 'student' table.
 * Provides methods to insert/update (upsert) a student,
 * retrieve profile data by Discord ID, delete a profile,
 * and update the student's resume (CV) text.
 */
public class StudentDAO {

    /**
     * Inserts a new student record or updates an existing one based on the Discord ID.
     * Only non-null fields in the upsert call will be updated; others are preserved.
     *
     * @param fullName        student's full name
     * @param email           student's email
     * @param skills          list of skills as a string
     * @param careerInterest  preferred career field
     * @param discordId       unique Discord user ID (primary key)
     * @throws Exception if the database operation fails
     */
    public static void upsertStudent(
            String fullName,
            String email,
            String skills,
            String careerInterest,
            String discordId
    ) throws Exception {
        // implementation
    }
}
```

### Inline Comments

Use inline comments sparingly to explain **why**, not **what**:

```java
// ✅ Good - explains why
if (discordToken == null || discordToken.isEmpty()) {
    System.err.println("❌ DISCORD_TOKEN is not set.");
    return; // Abort if no token is provided
}

// ❌ Bad - explains what (obvious from code)
// Check if token is null
if (discordToken == null) {
    // Print error message
    System.err.println("Error");
}
```

### Section Comments

Use numbered section comments for complex methods:

```java
public String ask(List<Map<String, String>> messages, String model) throws IOException {
    // 1) Build the JSON payload for the request
    JsonObject payload = new JsonObject();
    // ...

    // 2) Debug: print the endpoint URL and the JSON payload
    System.out.println("🔗 OpenAI URL: " + ENDPOINT);
    // ...

    // 3) Create the request body with the JSON payload
    RequestBody body = RequestBody.create(...);
    // ...
}
```

---

## Layer-Specific Conventions

### Controllers (REST API)

```java
@RestController
@RequestMapping("/api/auth")
public class AuthenticationController {
    
    private final AuthenticationService authenticationService;

    // Constructor injection (preferred over @Autowired)
    public AuthenticationController(AuthenticationService authenticationService) {
        this.authenticationService = authenticationService;
    }

    @PostMapping("/student/register")
    public ResponseEntity<AuthResponse> register(@RequestBody RegisterRequest request) {
        AuthResponse authResponse = authenticationService.register(request);
        return ResponseEntity.ok(authResponse);
    }
}
```

**Rules:**
- Use constructor injection for dependencies
- Return `ResponseEntity<T>` for consistent HTTP responses
- Use appropriate HTTP methods (`@GetMapping`, `@PostMapping`, etc.)
- Use meaningful URL paths following REST conventions

### Services

```java
@Service
public class AuthenticationService {
    
    private final UserRepository userRepository;

    public AuthenticationService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public AuthResponse register(RegisterRequest request) {
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new AuthException("Email already exists");
        }
        // Business logic...
    }
}
```

**Rules:**
- Annotate with `@Service`
- Keep business logic in services, not controllers
- Throw custom exceptions for business rule violations

### Data Access Objects (DAO)

```java
public class StudentDAO {

    public static void upsertStudent(...) throws Exception {
        String sql = """
            INSERT INTO student (...)
            VALUES (?, ?, ?, ?, ?)
            ON CONFLICT (discord_id) DO UPDATE SET ...
            """;

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement stmt = conn.prepareStatement(sql)) {
            
            stmt.setObject(1, fullName, Types.VARCHAR);
            // ... set other parameters
            stmt.executeUpdate();
        }
    }
}
```

**Rules:**
- Use try-with-resources for database connections
- Use `PreparedStatement` to prevent SQL injection
- Use text blocks for multi-line SQL
- Handle `null` values explicitly with `Types.VARCHAR`

### Repositories (Spring Data JPA)

```java
public interface UserRepository extends JpaRepository<User, Long> {
    
    Optional<User> findByEmail(String email);
    
    boolean existsByEmail(String email);
    
    Optional<User> findByPasswordResetToken(String token);
}
```

**Rules:**
- Extend `JpaRepository<Entity, ID>`
- Use Spring Data naming conventions for query methods
- Return `Optional<T>` for single-result queries

### Entities/Models

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(name = "first_name", nullable = false)
    private String firstName;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private UserRole role;

    // Default constructor (required by JPA)
    public User() {}

    // Parameterized constructor
    public User(Long id, String email, ...) { ... }

    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    // ...
}
```

**Rules:**
- Use `@Entity` and `@Table` annotations
- Map column names explicitly when different from field names
- Include both default and parameterized constructors
- Use `@Enumerated(EnumType.STRING)` for enums

### DTOs (Data Transfer Objects)

```java
public class LoginRequest {
    
    private String email;
    private String password;

    public LoginRequest() {}

    public LoginRequest(String email, String password) {
        this.email = email;
        this.password = password;
    }

    // Getters and Setters
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    // ...
}
```

**Rules:**
- Keep DTOs simple (no business logic)
- Include default constructor for JSON deserialization
- Name with `Request`/`Response` suffix to indicate purpose

---

## Error Handling

### Exception Handling

```java
// Custom exception
public class AuthException extends RuntimeException {
    public AuthException(String message) {
        super(message);
    }
}

// Global exception handler
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(AuthException.class)
    public ResponseEntity<Map<String, Object>> handleAuthException(AuthException ex) {
        return ResponseEntity
                .status(HttpStatus.FORBIDDEN)
                .body(Map.of(
                        "message", ex.getMessage(),
                        "requiresVerification", true
                ));
    }
}
```

**Rules:**
- Create custom exceptions for specific error cases
- Use `@RestControllerAdvice` for centralized exception handling
- Return meaningful error messages and appropriate HTTP status codes
- Never expose stack traces in production responses

### Try-Catch Patterns

```java
// For database operations
try (Connection conn = DBConnection.getConnection();
     PreparedStatement stmt = conn.prepareStatement(sql)) {
    // ...
} catch (Exception e) {
    e.printStackTrace();
    return false;
}

// For async operations (Discord)
attachment.downloadToFile(out)
        .thenRun(() -> {
            try {
                // processing
            } catch (Exception e) {
                e.printStackTrace();
                event.getChannel().sendMessage("⚠️ Error processing your CV.").queue();
            }
        })
        .exceptionally(ex -> {
            event.getChannel().sendMessage("❌ Error uploading PDF.").queue();
            return null;
        });
```

---

## Git Commit Conventions

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Commit Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only changes |
| `style` | Code style changes (formatting, no logic change) |
| `refactor` | Code refactoring (no feature or fix) |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks (build, CI, dependencies) |

### Examples

```
feat(auth): add email verification endpoint

- Add /api/auth/verify/{token} endpoint
- Update User entity with verification token field
- Add email sending placeholder

Closes #42
```

```
fix(bot): handle null CV text in profile upload

Previously, uploading an empty PDF caused NullPointerException.
Added null check before database update.
```

```
docs(readme): update installation instructions

- Add PostgreSQL setup steps
- Update environment variable examples
```

### Branch Naming

| Type | Format | Example |
|------|--------|---------|
| Feature | `feature/<description>` | `feature/email-verification` |
| Bug fix | `fix/<description>` | `fix/null-pointer-cv-upload` |
| Hotfix | `hotfix/<description>` | `hotfix/security-patch` |
| Release | `release/<version>` | `release/1.2.0` |

---

## Build and Dependencies

### Gradle Configuration (Kotlin DSL)

```kotlin
plugins {
    id("application")
    id("java")
    id("org.springframework.boot") version "3.2.0"
    id("io.spring.dependency-management") version "1.1.4"
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}

// UTF-8 encoding for special characters
tasks.withType<JavaCompile> {
    options.encoding = "UTF-8"
}
```

### Dependency Comments

```kotlin
dependencies {
    // Spring Boot
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    
    // Discord API
    implementation("net.dv8tion:JDA:5.0.0-beta.23")
    
    // JSON processing
    implementation("com.google.code.gson:gson:2.10.1")
    
    // HTTP client for OpenAI
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    
    // Database
    implementation("org.postgresql:postgresql:42.7.2")
    implementation("com.zaxxer:HikariCP:5.0.1")
    
    // PDF parsing
    implementation("org.apache.pdfbox:pdfbox:2.0.30")
}
```

---

## Code Quality Tools

### Static Analysis

The project uses static code analysis tools integrated into the CI/CD pipeline:

- **SonarQube** - Code quality and security analysis
- **Checkstyle** - Code style enforcement (optional)
- **SpotBugs** - Bug pattern detection (optional)

### Quality Reports

Quality reports are generated during CI/CD and should be reviewed before merging:

- Code coverage reports
- Static analysis findings
- Vulnerability scan results

---