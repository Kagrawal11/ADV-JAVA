# MODULE 12: Spring Boot & Spring MVC with Thymeleaf

---

## 1. What is Spring Boot?

Spring Boot is a **module of Spring** that speeds up development.

### 1.1 Formula

```
Spring Boot = Spring Framework + Embedded Server - Configuration
```

### 1.2 Key Features

| Feature | Description |
|---------|-------------|
| **Less Configuration** | Convention over Configuration software design |
| **Embedded Server** | Embed Tomcat, Jetty, or Undertow directly — no WAR deployment |
| **Stand-alone Apps** | Creates apps started with `java -jar` |
| **Opinionated Defaults** | Auto-configuration that works out of box or needs minor changes |
| **Main Goal** | Quickly create Spring apps without boilerplate config |

---

## 2. Why MVC-based Frameworks?

**Problem with core MVC:** When application is large (many forms, beans, JSPs), the single controller becomes over-burdened and maintenance-heavy.

**Solution:** MVC frameworks (Struts, Spring MVC, JSF) provide a **pre-built controller** that works according to workflow defined in config/annotations.

### 2.1 Front Controller Design Pattern

A **structural design pattern** where ALL requests are handled by a **single handler** (DispatcherServlet), then dispatched to the appropriate specific controller.

```
Client → DispatcherServlet (Front Controller)
              │
              ├── Controller A
              ├── Controller B
              └── Controller C
```

---

## 3. Thymeleaf — Template Engine

### 3.1 What is Thymeleaf?

A **modern server-side Java template engine** for web and standalone environments.

| Feature | Detail |
|---------|--------|
| Processes | HTML, XML, JavaScript, CSS, plain text |
| Rendering | Server-side |
| File extension | `.html` |
| Expression Language | More powerful than JSP's EL |
| Generates | HTML dynamically |

### 3.2 How Thymeleaf Works

1. HTML page contains **HTML + Thymeleaf expressions**
2. **Thymeleaf Engine** parses the template
3. Replaces expressions with values from Java classes

```html
<p th:text="${name}">
<!-- Engine replaces "name" with its value from Java -->
```

### 3.3 Key Thymeleaf Expressions

| Expression | Purpose |
|-----------|---------|
| `th:text="${name}"` | Display attribute value |
| `th:each="ref : ${mylist}"` | Loop over a collection |
| `${session.val}` | Access session attribute |

---

## 4. Spring Boot MVC Project Setup

### 4.1 Creating Project (via STS)

1. File → New → **Spring Starter Project**
2. Type: Maven, Java version: 17
3. Dependencies: **Spring Web** + **Thymeleaf**
4. Optional: **Spring Boot DevTools** (auto-restart on Java file changes)

### 4.2 Creating Project (via Spring Initializr)

1. Go to `https://start.spring.io/`
2. Select Maven, Java, Spring Boot version
3. Add dependencies: Spring Web
4. Click Generate → download ZIP
5. Import in Eclipse as Existing Maven Project

### 4.3 Key Annotations

| Annotation | Purpose |
|-----------|---------|
| `@SpringBootApplication` | Starts server and deploys web application |
| `@Controller` | Returns control to View (JSP/Thymeleaf) |
| `@RestController` | Returns response directly (JSON/XML/HTML) |
| `@GetMapping("path")` | Maps HTTP GET request |
| `@PostMapping("path")` | Maps HTTP POST request |

### 4.4 application.properties (View Resolver)

```properties
spring.mvc.view.prefix="/"
spring.mvc.view.suffix=".html"    # for Thymeleaf
# OR
spring.mvc.view.suffix=".jsp"     # for JSP
```

**View files location:** `src/main/resources/templates/`

### 4.5 application.properties (JPA/Database)

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hiber
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.hibernate.ddl-auto=update
```

---

## 5. MVC Example — Book List

### 5.1 Book.java (Model)

```java
public class Book {
    private String bookName;
    private long price;
    // getters, setters, toString
}
```

### 5.2 BookNewController.java (Controller)

```java
@Controller
public class BookNewController {
    @GetMapping("book")
    public ModelAndView before() {
        Book mybook1 = new Book();
        mybook1.setBookName("Java Black Book");
        mybook1.setPrice(900);
        // ... more books

        List<Book> booklist = new ArrayList<>();
        booklist.add(mybook1);
        // ...

        return new ModelAndView("Final", "mylist", booklist);
        // "Final" = view name, "mylist" = attribute name, booklist = data
    }
}
```

### 5.3 Final.html (Thymeleaf View)

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
<table border=10>
<tr th:each="ref: ${mylist}">
    <td th:text="${ref.bookName}" />
    <td th:text="${ref.price}" />
</tr>
</table>
</body>
</html>
```

---

## 6. Server-Side Form Validation

### 6.1 Dependencies Required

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

## 7. Creating Executable JAR

1. Right-click Spring Boot project → Run As → Maven Build
2. Set Goals: `package`
3. Apply → Run → Wait for `BUILD SUCCESS`
4. Navigate to `target/` folder → find `ProjectName-0.0.1-SNAPSHOT.jar`
5. Run: `java -jar ProjectName-0.0.1-SNAPSHOT.jar`

### 7.1 Changing Tomcat Port

```properties
# In application.properties
server.port=9090
```

---

## 8. MVC with AOP in Spring Boot

"Before" and "After" advices can be applied on controller methods in Spring Boot MVC applications.

---

## 9. Assignment

**Person Form:** Create `Person` class (name, address, age), a `person.html` form (Thymeleaf), submit to `View.html` displaying the Person. Use `PersonController` with `@GetMapping` and `@PostMapping`.

---

# MODULE 13: REST Web Services with Spring Boot

---

## 1. What are Web Services?

Web services allow applications on different platforms to communicate over the internet.

### 1.1 SOAP vs REST

| Feature | SOAP | REST |
|---------|------|------|
| Protocol | XML-based protocol | Architectural style |
| Data format | XML only | JSON, XML, HTML, text |
| Weight | Heavyweight | Lightweight |

---

## 2. @RestController vs @Controller

| `@Controller` | `@RestController` |
|---------------|-------------------|
| Returns control to **View** (JSP/Thymeleaf) | Returns response **directly** to client |
| Method returns `ModelAndView` or `String` (view name) | Method returns data (JSON/XML/HTML) |

**Alternative:** `@Controller` + `@ResponseBody` = `@RestController`

---

## 3. HTTP Methods — Safety & Idempotency

| Method | Safe? | Idempotent? | Description |
|--------|-------|-------------|-------------|
| **GET** | ✅ Safe | ✅ Idempotent | Does not change state on server |
| **POST** | ❌ Unsafe | ❌ Non-Idempotent | Changes state EVERY time called |
| **PUT** | ❌ Unsafe | ✅ Idempotent | Changes state first time, same on repeat |
| **DELETE** | ❌ Unsafe | ✅ Idempotent | Changes state first time, same on repeat |

**Example:** POST with same JSON body inserts a **new record every time**.

---

## 4. Content-Type and Accept Headers

| Header | Purpose |
|--------|---------|
| `Content-Type: application/json` | Tells server: "I'm sending JSON" |
| `Accept: application/json` | Tells server: "I want JSON back" |
| `Accept: application/xml` | Tells server: "I want XML back" |

---

## 5. @Produces and @Consumes

### 5.1 @Produces

Specifies MIME types the resource can **produce and send back** to client. Applied at class or method level.

```java
@GetMapping(value="/data", produces="application/json")
```

### 5.2 @Consumes

Specifies MIME types the resource can **accept/consume** from client.

```java
@PostMapping(value="/data", consumes="application/json")
```

---

## 6. @SpringBootApplication

Applied to the class that **starts the server and deploys the web application**. It combines:
- `@Configuration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

---

## 7. CORS (Cross-Origin Resource Sharing)

### 7.1 What is CORS?

An HTTP-header based mechanism that allows a server to indicate which origins (other than its own) browsers should allow resource loading from.

### 7.2 What is Origin?

**Origin = Protocol + Domain + Port** (e.g., `http://myserver.com:8000`)

### 7.3 Default Browser Behavior

Browsers prevent **Ajax requests from different origins** by default (Same-Origin Policy).

### 7.4 Enabling CORS in Spring Boot

```java
@CrossOrigin("http://localhost:4200")
@RestController
public class MyController { ... }
```

This allows access to REST services from `http://localhost:4200` (e.g., Angular app).

---

## 8. JPA with REST — Native SQL in JPA Repository

When you want to find entities based on complex conditions (e.g., student by phone number), use **native SQL queries** inside JPA Repository.

---

## 9. Executable JAR for REST API

Same process as MVC → `maven build → package → java -jar filename.jar` → test with Postman/ARC.
