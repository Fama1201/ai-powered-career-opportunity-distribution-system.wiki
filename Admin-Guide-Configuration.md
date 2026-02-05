# ⚙️ Configuration Guide - Jobify CVUT

This document outlines the configuration mechanisms used in the Jobify CVUT backend. The application is built with **Spring Boot** and follows standard configuration practices, prioritizing environment variables for sensitive data.

## 1. Configuration Overview

The application configuration is managed through the `application.properties` file located in the resource classpath.

To ensure security and portability across different environments (local development, testing, production), the application is designed to read values from **Environment Variables**. This prevents sensitive credentials (like database passwords and API tokens) from being hardcoded into the source code.

## 2. Configuration Files

* **Path:** `src/main/resources/application.properties`
* **Role:** This is the primary configuration file. It defines the default behavior of the application and maps environment variables to Spring Boot properties.

## 3. Environment Variables

The following environment variables must be set in your operating system or deployment environment (e.g., Docker, IDE run configuration) for the application to start correctly.

| Variable Name | Description | Mandatory | Example Value |
| :--- | :--- | :--- | :--- |
| `DB_URL` | The JDBC connection URL for the PostgreSQL database. | **Yes** | `jdbc:postgresql://localhost:5432/jobify_db` |
| `DB_USER` | The username for the database connection. | **Yes** | `postgres` |
| `DB_PASSWORD` | The password for the database connection. | **Yes** | `securePassword123` |
| `DISCORD_TOKEN` | The bot token provided by the Discord Developer Portal. | **Yes** | `MTIzNDU2N...` |
| `OPENAI_API_KEY`| The API Key for OpenAI (GPT services). | **Yes** | `sk-proj-1234...` |

## 4. Example Configuration

Below is an example of how the `application.properties` file maps these variables.

**File:** `src/main/resources/application.properties`

```properties
# ===============================
# DATABASE CONFIGURATION
# ===============================
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

# Hibernate Settings
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

# ===============================
# EXTERNAL API KEYS
# ===============================
# Discord Bot Token
discord.token=${DISCORD_TOKEN}

# OpenAI API Key
openai.api.key=${OPENAI_API_KEY}

# ===============================
# SERVER CONFIGURATION
# ===============================
server.port=8080