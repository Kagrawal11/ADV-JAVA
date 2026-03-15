# MODULE 14: Spring Security & JWT Authentication

---

## 1. Spring Security — Overview

Spring Security is a **powerful and highly customizable** authentication and access-control framework. It focuses on providing both **authentication** (who are you?) and **authorization** (what can you do?) to Java applications.

### 1.1 Two Authentication Techniques

| Type | Description |
|------|-------------|
| **Basic Authentication** | Uses HTTP headers, no cookies/sessions, no logout — EVERY request carries credentials |
| **Form-Based Authentication** | Uses cookies, sessions, login forms — DEFAULT in Spring Boot |

---

## 2. SecurityFilterChain

A **chain of filters** responsible for processing incoming requests to enforce security policies. Essential for configuring and customizing security behavior.

---

## 3. CSRF (Cross-Site Request Forgery)

Attacker tries to perform actions on behalf of user **without consent**. Example: tricking user to fill a form that performs unwanted actions.

```java
http.csrf().disable();  // Disable CSRF for REST APIs (typically)
```

---

## 4. ResponseEntity

Represents the **whole HTTP response**: status code, headers, and body.

```java
return new ResponseEntity<>(data, HttpStatus.OK);
```

---

## 5. Database-Based Security — UserDetails

### 5.1 Why Entity Implements UserDetails

Spring Security needs: **username, password, account status, roles/authorities**

```java
public class User implements UserDetails {
    // Key methods:
    getUsername()              // returns login name
    getPassword()             // returns encoded password
    getAuthorities()          // returns roles (can be empty list)
    isAccountNonLocked()      // is account locked?
    isEnabled()               // is account enabled?
    isAccountNonExpired()     // is account expired?
    isCredentialsNonExpired() // is password expired?
}
```

---

## 6. JWT (JSON Web Token)

### 6.1 What is JWT?

A compact, URL-safe token for securely transmitting claims between parties. Use [https://jwt.io/](https://jwt.io/) to encode/decode JWT tokens.

### 6.2 Token Types

| Token | Purpose | Expiry |
|-------|---------|--------|
| **Access Token** | Normal JWT token for API access | Shorter (e.g., 10 mins) |
| **Refresh Token** | Used to get new access token | Longer (e.g., 30 mins) |

### 6.3 Refresh Token Flow

1. User sends credentials → receives **access token + refresh token**
2. Access token expires (10 min) → **don't** send credentials again
3. Send **refresh token** → get **new access token + same refresh token**
4. This continues until refresh token expires
5. When refresh token expires → must send credentials again

### 6.4 Secret Key

Secret key is stored inside `application.properties` file. Key length must be sufficient or you get an error.

---

# MODULE 15: Actuator, Profiles, Logging, Validation, SSO & Email

---

## 1. Spring Boot Actuator

Provides special features to **monitor and manage** your application in production.

### 1.1 What It Shows

- Application **health**
- Application **info** (beans, mappings, etc.)
- **Endpoints** for specific tasks (heap dump, shutdown, etc.)

### 1.2 How to Enable

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

---

## 2. Spring Boot Profiles

### 2.1 Purpose

Manage different configurations for different environments (dev, prod, test).

### 2.2 Configuration Files

| File | Purpose |
|------|---------|
| `application.properties` | **Common** configuration for ALL environments |
| `application-dev.properties` | Dev-specific config |
| `application-prod.properties` | Production-specific config |
| `application-test.properties` | Test-specific config |

**Rule:** Any config common to all environments goes in `application.properties`.

---

## 3. Logging with Log4j

### 3.1 Log Level Hierarchy (Highest → Lowest)

```
Fatal → Error → Warn → Info → Debug
```

Setting a log level means that level **and all levels above it** are captured.

---

## 4. Validation in Spring Boot REST

### 4.1 Dependencies

```xml
<dependency>
    <groupId>jakarta.validation</groupId>
    <artifactId>jakarta.validation-api</artifactId>
</dependency>
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-validator</artifactId>
    <version>8.0.0.Final</version>
</dependency>
```

---

## 5. SSO (Single Sign-On) with Google OAuth2

### 5.1 Steps to Get Client ID and Secret from Google

1. Go to `https://console.cloud.google.com`
2. Create new project → give name (e.g., "For-Spring-boot")
3. Go to **API and Services → OAuth2 Consent Screen**
4. Configure App Information (name, email, user type: External)
5. Create **OAuth Client ID** → Application Type: Web Application
6. Set **Authorized redirect URI**: `http://localhost:8080/login/oauth2/code/google`
7. Copy **Client ID** and **Client Secret** — store safely

### 5.2 Configuration in application.yml

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: YOUR_CLIENT_ID
            client-secret: YOUR_CLIENT_SECRET
```

---

# MODULE 16: I18N, JUnit, Mockito & Excel Upload

---

## 1. I18N (Internationalization)

### 1.1 What is Locale?

`Locale` class represents a specific geographical, political, or cultural region — used for language-based content rendering.

### 1.2 Spring Boot I18N

Uses `LocaleResolver` and `MessageSource` to resolve messages based on locale. Multiple `messages_xx.properties` files for different languages.

---

## 2. JUnit — Unit Testing

### 2.1 Running Test Cases

Two ways to run test cases:
1. Right-click test class → Run As → JUnit Test
2. Using `JUnitCore` class programmatically

### 2.2 Unit Testing in Spring Boot

- Test classes location: same package structure in `src/test/java`
- Assert library: standard JUnit 5 assertions
- Reference site: JUnit 5 official documentation

---

## 3. Mockito

### 3.1 What is Mockito Mock?

Mockito creates mock objects that simulate the behavior of real objects, allowing isolated testing of business logic without actual dependencies (database, services, etc.).

---

## 4. Excel Upload to MySQL

### 4.1 MultipartFile

`MultipartFile` is the interface for uploaded file data in Spring — provides methods to read file content, filename, size, etc.

---

# MODULE 17: Annotations, Gradle & Microservices

---

## 1. Custom Annotations in Java

### 1.1 Key Rule

**Annotations applied to a class are NOT inherited by its child class** (by default).

### 1.2 Reflection on Annotations

Use Java Reflection API to inspect annotation implementations at runtime.

---

## 2. Gradle — Build Tool

### 2.1 What is Gradle?

An **open-source build automation tool** for building, testing, and deploying software projects. Like Maven but more flexible.

### 2.2 Maven vs Gradle

| Maven | Gradle |
|-------|--------|
| Simple, structured, widely adopted | Fast, flexible, handles complex builds |
| Can be slow for complex projects | Steeper learning curve |
| Less flexible | More complex for small projects |
| Uses `pom.xml` | Uses `build.gradle` |

---

## 3. Microservices Architecture

### 3.1 Example 1: Single Service (No Communication)

One service running on one server on a particular port. Doesn't communicate with any other service.

### 3.2 Example 2: Inter-Service Communication with RestTemplate

One service calls other service(s) using **`RestTemplate`**. Services run on different servers with different ports.

```java
RestTemplate restTemplate = new RestTemplate();
String result = restTemplate.getForObject("http://localhost:8081/api/data", String.class);
```

### 3.3 Example 3: Eureka Server & API Gateway

#### @LoadBalanced Annotation

Distributes traffic among different instances of the same application. Allows using **logical identifiers** (service names like `CONTACTSERVICE`) instead of actual URLs with `RestTemplate`.

```java
@Bean
@LoadBalanced
public RestTemplate restTemplate() {
    return new RestTemplate();
}
// Now use: restTemplate.getForObject("http://CONTACTSERVICE/api/contacts", ...)
```

#### Running Order

Start in sequence:
1. **Eureka Server** (service registry)
2. **Individual Services** (register with Eureka)
3. **API Gateway** (routes requests to services)

---

# MODULE 18: Docker

---

## 1. What is Docker?

An **open platform** for developing, shipping, and running applications. Docker packages an application and **all its dependencies** together in the form of **containers**.

### 1.1 Problem Docker Solves

Packages your project so you can carry it anywhere — contains not only your application but also all dependencies including required software.

---

## 2. Docker Workflow — 5 Steps

```
1. Create a Dockerfile
2. Add instructions to create Docker image
3. Run Dockerfile to create Docker image
4. Run Docker image to create Docker container
5. Access the application running inside Docker container
```

```
Dockerfile → docker build → Image → docker run → Container
```

---

## 3. Base Image

A base image is the **starting point** for building your Docker image — like the foundation of a house.

- Provides a **pre-configured foundation** with essential tools, libraries, and OS components
- Saves time — you don't build everything from scratch

---

## 4. Docker Networking

Containers communicate using their **own IP addresses and DNS names**. They also have access to host's network (internet and LAN).

---

## 5. Docker Volumes

Volumes persist data outside the container lifecycle. Without volumes, data is **lost when container is destroyed**.

---

## 6. Docker Compose

A tool for creating and running **multi-container applications**.

### 6.1 Key Features

| Feature | Description |
|---------|-------------|
| Define containers as code | YAML file (`docker-compose.yml`) |
| Single command | Start ALL containers with one Compose command |
| Automatic network | Creates Docker network for project — containers can communicate |
| Volume management | Automatically reattaches volumes after restart |
| Bridge network | Uses bridge network by default for container communication |

### 6.2 How It Works

```yaml
# docker-compose.yml
services:
  app:
    build: .
    ports:
      - "8080:8080"
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
```

```bash
docker-compose up    # Start all services
docker-compose down  # Stop all services
```
