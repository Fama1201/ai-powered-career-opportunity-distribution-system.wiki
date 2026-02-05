logging_documentation: |
  📝 Logging Strategy – Jobify CVUT

  This document describes the logging infrastructure for the Jobify CVUT backend.
  The application uses Spring Boot’s default logging configuration, which relies on
  SLF4J with Logback as the default implementation.

  ------------------------------------------------------------------------------

  1. Logging Overview

  Logging is used throughout the system to:

  - Monitor application lifecycle events (startup, shutdown)
  - Track incoming HTTP requests and API interactions
  - Debug business logic execution (e.g. matchmaking algorithms, Discord bot commands)
  - Capture application errors and exception stack traces

  As no custom logback.xml or log4j2.xml configuration file is defined, the system
  relies entirely on Spring Boot’s opinionated default logging setup.

  ------------------------------------------------------------------------------

  2. Log Output

  By default, all application logs are written to the console (standard output / stdout).

  Accessing logs:

  - Local development:
    Logs are visible directly in the terminal or IDE console where the application
    is running (for example when using ./gradlew bootRun).

  - Server / deployment:
    Logs can be captured by redirecting the standard output of the Java process or
    by using container logging drivers when running the application in Docker.

  Log format:

  YYYY-MM-DD HH:mm:ss.SSS  LEVEL [Thread Name] LoggerName : Log Message

  ------------------------------------------------------------------------------

  3. Log Levels

  The application supports the standard logging levels provided by Spring Boot.
  The default level for the root logger is INFO.

  ERROR  - Critical failures that interrupt normal operation
  WARN   - Potential issues that do not stop the application but should be reviewed
  INFO   - Standard operational messages (application startup, successful actions)
  DEBUG  - Detailed information useful for development and troubleshooting
  TRACE  - Extremely detailed information, mainly for framework internals

  ------------------------------------------------------------------------------

  4. Logging Configuration

  Logging levels can be adjusted using the
  src/main/resources/application.properties file or via environment variables.

  Common configuration examples:

  logging.level.root=INFO
  logging.level.com.jobifycvut=DEBUG
  logging.level.org.springframework.security=DEBUG
  logging.level.org.hibernate.SQL=DEBUG
  logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE

  ------------------------------------------------------------------------------

  5. Operational Notes

  Troubleshooting:

  - Startup issues:
    If the application fails to start, check the console output immediately for
    ERROR log entries.

  - Logic errors:
    Temporarily set logging.level.com.jobifycvut=DEBUG in application.properties
    and restart the application to trace the execution flow of specific services.

  Best practices for production:

  - Log rotation:
    In production environments, log rotation should be configured to prevent disk
    space exhaustion. The current setup relies on the operating system or container
    platform to handle console output.

  - Sensitive data:
    Sensitive information such as passwords, API tokens, and personal data must
    never be logged. Developers must ensure that custom log messages do not expose
    sensitive data.
