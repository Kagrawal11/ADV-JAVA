# MODULE 10: Spring Framework 6 Part 1 — IoC Container, Dependency Injection & Bean Management

---

## 1. What is Spring Framework?

- Released by **Rod Johnson in 2005**
- Version used: **Spring 6.0.9**
- Provides great support for:
  - **Object communication** (e.g., Student communicates with Course)
  - **JDBC** operations
  - **ORM** integration (Hibernate, MyBatis)
  - **MVC-based** web applications

---

## 2. Tight Coupling vs Loose Coupling

### 2.1 Tight Coupling — The Problem

```java
interface Weapon {
    void attack();
}
class Gun implements Weapon {
    public void attack() { /* ... */ }
}
class Sword implements Weapon {
    public void attack() { /* ... */ }
}

class Soldier {
    void perform() {
        Gun g = new Gun();   // TIGHT COUPLING — hardcoded dependency
        g.attack();
    }
}
```

**Problem:** If Soldier wants to use Sword instead of Gun → must **modify source code** of `perform()` method. This is **"programming to implementation"** — a maintenance drawback.

### 2.2 Loose Coupling — Without Spring

```java
class Soldier {
    void perform(Weapon ref) {   // LOOSE COUPLING — dependency via parameter
        ref.attack();
    }
}

public class MyApp {
    public static void main(String args[]) {
        Soldier s = new Soldier();
        s.perform(new Gun());     // can switch to new Sword() easily
    }
}
```

**But:** Even here, `MyApp` is **still tightly coupled** — it decides which Weapon to create.

### 2.3 Spring's Solution — Dependency Injection

Spring's **Dependency Injection (DI)** ensures that **even `MyApp` is loosely coupled**. The IoC container decides which concrete class to inject.

---

## 3. Constructor Injection vs Setter Injection

### 3.1 Definition

```java
class Soldier {
    Weapon ref;

    // CONSTRUCTOR INJECTION
    Soldier(Weapon ref) {
        this.ref = ref;
    }

    // SETTER INJECTION
    void setRef(Weapon ref) {
        this.ref = ref;
    }
}

main() {
    Soldier s1 = new Soldier(new Gun());    // Constructor Injection
    // OR
    Soldier s1 = new Soldier();
    s1.setRef(new Sword());                 // Setter Injection
}
```

---

## 4. IoC (Inversion of Control) Container

### 4.1 Core Concepts

| Term | Meaning |
|------|---------|
| **IoC** | Inversion of Control, also known as Dependency Injection |
| **Beans** | Classes that would like to work together |
| **Wiring** | Creating association between beans |
| **IoC Container** | Instantiates all configured beans and injects dependencies |

### 4.2 How IoC Container Works

1. Configure beans and their wiring inside **Spring Bean Configuration file** (XML or Java Config)
2. IoC container **instantiates** all configured beans
3. IoC container **injects** beans with the specified dependency

### 4.3 Two Types of Injection (XML)

| Type | XML Tag | Example |
|------|---------|---------|
| **Setter Injection** | `<property>` | `<property name="abn" ref="a2"/>` |
| **Constructor Injection** | `<constructor-arg>` | `<constructor-arg ref="a2"/>` |

**Important:** All beans are by default instantiated in **eager** manner — immediately after `ClassPathXmlApplicationContext` is created.

---

## 5. Complete IoC Example — Account System

### 5.1 Account.java (Interface)

```java
package mypack;
public interface Account {
    public void deposit();
}
```

### 5.2 CurrentAccountImpl.java (Implementation)

```java
package mypack;
public class CurrentAccountImpl implements Account {
    @Override
    public void deposit() {
        System.out.println("inside current deposit");
    }
}
```

### 5.3 SavingAccountImpl.java (Implementation)

```java
package mypack;
public class SavingAccountImpl implements Account {
    @Override
    public void deposit() {
        System.out.println("inside saving deposit");
    }
}
```

### 5.4 AccountBean.java (Bean with Dependency)

```java
package mypack;
public class AccountBean {
    private Account account;       // dependency

    public AccountBean() {
        System.out.println("in AccountBean no-arg constructor");
    }

    public void setAccount(Account account) {    // setter for DI
        System.out.println("inside setter method");
        this.account = account;
    }

    public void makeDeposit() {
        account.deposit();    // polymorphic call
    }
}
```

#### Line-by-Line Explanation:
- `private Account account;` — Holds a reference to any `Account` implementation (loose coupling)
- `setAccount()` — Spring calls this to inject the dependency (**setter injection**)
- `makeDeposit()` — Business method that delegates to the injected Account

### 5.5 Main.java (Application Entry Point)

```java
package mypack;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Main {
    public static void main(String[] args) {
        ClassPathXmlApplicationContext appContext =
            new ClassPathXmlApplicationContext(args[0]);  // dynamically configure
        System.out.println("ClassPathXmlApplicationContext instantiated");
        AccountBean ab = (AccountBean)appContext.getBean("accountbean");
        ab.makeDeposit();
    }
}
```

#### Execution Flow:
1. `ClassPathXmlApplicationContext` loads the XML config file → creates IoC container
2. Container instantiates all configured beans (eager by default)
3. Container calls setter methods to inject dependencies
4. `getBean("accountbean")` retrieves the `AccountBean` from container
5. `ab.makeDeposit()` calls `account.deposit()` on the injected implementation

---

## 6. Constructor Injection — Details

### 6.1 Handling Multiple Constructors

```java
public InjectConstructor(String message) {
    this.message = message;
}
public InjectConstructor(int k) {
    // ...
}
```

By default, `<constructor-arg>` invokes the **String** constructor.
To invoke the `int` constructor:

```xml
<constructor-arg type="int" value="200"/>
```

---

## 7. Bean Scope

### 7.1 Five Bean Scopes in Spring

| Scope | Description |
|-------|-------------|
| **singleton** | Only **one instance** per IoC container (DEFAULT) |
| **prototype** | Creates **new instance** every time `getBean()` is called |
| **request** | One instance per HTTP request (web apps only) |
| **session** | One instance per HTTP session (web apps only) |
| **global session** | One instance per global HTTP session (portlet apps) |

### 7.2 Singleton vs Prototype — Behavior

#### Singleton (Default):
```java
AccountBean ab1 = (AccountBean) appContext.getBean("a1");
AccountBean ab2 = (AccountBean) appContext.getBean("a1");
System.out.println(ab1 == ab2);  // TRUE — same instance
```

**Output:**
```
MyClass no-arg const          ← constructor called ONCE (at container creation)
After Context
welcome
Creating another bean
welcome
ob1 and ob2 are ==
```

#### Prototype:
```java
AccountBean ab1 = (AccountBean) appContext.getBean("a1");
AccountBean ab2 = (AccountBean) appContext.getBean("a1");
System.out.println(ab1 == ab2);  // FALSE — different instances
```

**Output:**
```
After Context                  ← constructor NOT called at container creation
MyClass no-arg const           ← called at first getBean()
prototype scope
Creating another bean
MyClass no-arg const           ← called AGAIN at second getBean()
prototype scope
ob1 and ob2 are not ==
```

**Key Difference:** Singleton beans are created **eagerly** (at container startup). Prototype beans are created **lazily** (only when requested).

---

## 8. Autowiring

### 8.1 What is Autowiring?

Wiring components **without** using `<property>` or `<constructor-arg>` tags.

### 8.2 Four Autowire Modes

| Mode | Description |
|------|-------------|
| **no** | Default — no autowiring |
| **byName** | Bean id and reference name **must be same**. Uses setter injection internally |
| **byType** | Bean id and reference name **may differ**. But only ONE bean of that type. Uses setter injection |
| **constructor** | Autowires via parameterized constructor |

### 8.3 byName

```xml
<bean id="a1" class="mypack.ParentBean" autowire="byName"/>
```

- Bean id and reference name must be same
- Internally uses **setter injection**

### 8.4 byType

```xml
<bean id="a1" class="mypack.ParentBean" autowire="byType"/>
```

- Bean id and reference name may differ
- Only **one bean of a type** must exist — otherwise throws exception
- Internally uses **setter injection**

---

## 9. Auto-Scanning (Annotation-Based Configuration)

### 9.1 What is Auto-Scanning?

No need for `<bean>` tags in XML. IoC container **automatically finds beans** via `@Component` annotation.

### 9.2 @Component Annotation

```java
@Component
public class Author {}
// equivalent to: <bean id="author" class="mypack.Author"/>

@Component(value="mybook")
public class Book {}
// equivalent to: <bean id="mybook" class="mypack.Book"/>
```

### 9.3 Component Scanning in XML

```xml
<context:component-scan base-package="mypack"/>
```

Automatically scans all classes in `mypack` where `@Component` is applied and treats them as beans.

**Note:** `<context:component-scan>` does everything `<context:annotation-config>` does, **plus** auto-scanning.

### 9.4 @Autowired — Three Ways to Apply

#### On Property (Field Injection):
```java
@Autowired
private Account account;   // injected directly — byType
```

#### On Setter Method:
```java
@Autowired
public void setAuthor(Author author) {
    this.author = author;
}
// Tells IoC container to invoke setAuthor() using byType autowiring
```

#### On Constructor:
```java
@Autowired
public Book(Author author) {
    this.author = author;
}
```

### 9.5 @Qualifier — Resolving Ambiguity

When multiple beans of the same type exist, `@Autowired` alone throws an exception. Use `@Qualifier` to specify which bean:

```java
@Component(value="accountbean")
public class AccountBean {
    @Autowired
    @Qualifier("caccount")    // specifies which Account impl to inject
    private Account account;

    public void makeDeposit() {
        account.deposit();
    }
}
```

Where `caccount` is the component name of `CurrentAccountImpl`:
```java
@Component(value="caccount")
public class CurrentAccountImpl implements Account { ... }
```

---

## 10. @Bean and @Configuration — Java-Based Configuration

### 10.1 @Configuration Class

Replaces XML configuration entirely:

```java
package mypack;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyAppConfiguration {
    @Bean    // makes MyBean a Spring-managed component
    public MyBean getMyDAOBean() {    // called only ONCE (singleton)
        System.out.println("inside getMyDAOBean method");
        return new MyBean();
    }
}
```

### 10.2 Using AnnotationConfigApplicationContext

```java
AnnotationConfigApplicationContext context =
    new AnnotationConfigApplicationContext();
context.scan("mypack");
context.refresh();    // MANDATORY — without refresh, get error:
                      // "has not been refreshed yet"
MyBean mbean = context.getBean(MyBean.class);
```

### 10.3 Two Application Context Types

| Context Type | Config Source |
|-------------|-------------|
| `ClassPathXmlApplicationContext` | XML files in classpath |
| `AnnotationConfigApplicationContext` | Java `@Configuration` classes |

---

## 11. Maven Dependencies

```xml
<properties>
    <spring.version>6.0.9</spring.version>
</properties>
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

---

## 12. Configuration Notes

- Configuration file should be inside **`src`** folder
- For Maven projects: place in **`src/main/java`**
- Create package `mypack` inside `src/main/java`
- **Resource leak warning**: Always call `context.close()` after use

---

## 13. IoC Assignments

### Assignment 1: Setter Injection

Implement Weapon/Soldier pattern using **setter injection** via XML config.

### Assignment 2: Constructor Injection

Implement Weapon/Soldier pattern using **constructor injection** via XML config.

### Assignment 3: @Autowired Property Injection

Using `@Component` and `@Autowired` on property, inject a specific Weapon to Soldier's `private Weapon weapon` reference — **no XML `<bean>` tags needed**.
