# MODULE 07: Hibernate ORM 6.2 — Part 1 (Introduction, Configuration & Persistence)

---

## 1. Why ORM? — The Problem Without It

### 1.1 Manual Persistence (Without ORM)

Without ORM, you must manually:
1. Create a POJO class (e.g., `Product` with id, name, price, qty)
2. Create a matching database table
3. Write JDBC code to **persist** (save) each field one by one
4. Write JDBC code to **retrieve** each field one by one

```java
// Manual persistence (tedious)
Product p1 = new Product();
p1.setId(1); p1.setName("Soap"); p1.setPrice(100); p1.setQty(24);

PreparedStatement pst = con.prepareStatement("insert into product values(?,?,?,?)");
pst.setInt(1, p1.getId());
pst.setString(2, p1.getName());
pst.setDouble(3, p1.getPrice());
pst.setInt(4, p1.getQty());
int k = pst.executeUpdate();

// Manual retrieval (equally tedious)
pst = con.prepareStatement("select * from product");
ResultSet rs = pst.executeQuery();
Product ref = new Product();
rs.next();
ref.setId(rs.getInt(1));
ref.setName(rs.getString(2));
ref.setPrice(rs.getDouble(3));
ref.setQty(rs.getInt(4));
System.out.println(ref);
```

### 1.2 Problems with Manual Approach

- Repetitive boilerplate code for every entity
- Tight coupling with SQL queries
- Error-prone — every column must be manually mapped
- No automatic table creation
- No caching

### 1.3 What We Want (ORM Solution)

With ORM (Hibernate), we simply write:

```java
session.persist(productObject);     // INSERT
session.get(Product.class, id);     // SELECT
session.merge(productObject);       // UPDATE
session.remove(productObject);      // DELETE
```

Hibernate handles ALL the SQL generation automatically!

---

## 2. What is Hibernate?

Hibernate is an **ORM (Object-Relational Mapping) framework** that provides:

| Feature | Description |
|---------|-------------|
| **Automatic SQL** | Generates SQL for your database dialect |
| **Object Mapping** | Maps Java objects to database tables |
| **Automatic Table Creation** | Can create/update tables from entities |
| **First-Level Cache** | Session-level caching |
| **Database Independence** | Change database by changing dialect only |
| **Lazy Loading** | Loads data only when needed |

### 2.1 What is Hibernate Dialect?

`hibernate.dialect` property makes Hibernate generate the **appropriate SQL** for the chosen database.

For MySQL 8: `org.hibernate.dialect.MySQLDialect`

---

## 3. Hibernate Architecture

### 3.1 Core Components

```
hibernate.cfg.xml [url, user, password, entity class/classes]
    │
    ▼
SessionFactory
    │
    ▼
Session [save, load, query, update, delete etc.]
    │
    ▼
Transaction [commit / rollback]
```

### 3.2 hibernate.cfg.xml — Configuration File

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
        "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
        "http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
    <session-factory>
        <property name="show_sql">true</property>
        <property name="hibernate.connection.driver_class">com.mysql.cj.jdbc.Driver</property>
        <property name="hibernate.connection.password">root</property>
        <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/hiber</property>
        <property name="hibernate.connection.username">root</property>
        <property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
        <property name="hibernate.hbm2ddl.auto">update</property>
        <mapping class="mypack.Employee"/>
    </session-factory>
</hibernate-configuration>
```

| Property | Purpose |
|----------|---------|
| `show_sql` | Shows generated SQL in console |
| `connection.driver_class` | JDBC driver class |
| `connection.url` | Database URL (e.g., `jdbc:mysql://localhost:3306/mydb`) |
| `connection.username` / `password` | DB credentials |
| `dialect` | SQL dialect for the chosen DB |
| `hbm2ddl.auto` | Table management: `update`, `create`, `create-drop`, `validate` |
| `mapping class` | Entity class to be managed |

**Location:** `hibernate.cfg.xml` should be inside **`src`** folder (or `resources` in Maven projects).

### 3.3 SessionFactory

- The **main contract** is the creation of `Session` instances
- Usually an application has a **single** `SessionFactory` instance
- Its internal state is **immutable** — once created, it includes all O/R mapping metadata
- **Implementors must be thread-safe**

### 3.4 Session

- The **main runtime interface** between Java application and Hibernate
- Central API class abstracting the persistence service
- Lifecycle bounded by beginning and end of a **logical transaction**
- Also:
  - **Encapsulates database connection**
  - **Provides First-Level Cache**
- **NOT thread-safe** — each thread should get its own Session from SessionFactory

#### Three Entity States

| State | Description |
|-------|-------------|
| **Transient** | Never persistent, NOT associated with any Session |
| **Persistent** | Associated with a **unique Session** |
| **Detached** | Previously persistent, NOT associated with any Session |

#### State Transitions

| From → To | Method(s) |
|-----------|-----------|
| Transient → Persistent | `save()`, `persist()`, `saveOrUpdate()` |
| Persistent → Transient | `delete()` |
| Detached → Persistent | `update()`, `saveOrUpdate()`, `lock()`, `replicate()`, `merge()` |

#### SQL Mapping

| Method | SQL Generated |
|--------|--------------|
| `save()` / `persist()` | `INSERT` |
| `delete()` | `DELETE` |
| `update()` / `merge()` | `UPDATE` |
| Changes to persistent instances at flush time | `UPDATE` |

### 3.5 Transaction

- Wraps a unit of work
- Called via `session.beginTransaction()`
- Must call `tr.commit()` to save or `tr.rollback()` to undo

---

## 4. Entity Class — Annotations

### 4.1 Complete Entity Example: Employee.java

```java
package mypack;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name="employee")
public class Employee {

    @Id
    @GeneratedValue(strategy=GenerationType.IDENTITY)
    @Column(name="empid", nullable=false)
    public int getEmpid() { return empid; }

    public Employee() { super(); }

    public void setEmpid(int empid) { this.empid = empid; }

    @Column(name="empname")
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    @Column(name="desig")
    public String getDesig() { return desig; }
    public void setDesig(String desig) { this.desig = desig; }

    @Column(name="salary")
    public double getSalary() { return salary; }
    public void setSalary(double salary) { this.salary = salary; }

    private int empid;
    private String name, desig;
    private double salary;

    @Override
    public String toString() {
        return "Employee [empid=" + empid + ", name=" + name +
               ", desig=" + desig + ", salary=" + salary + "]";
    }
}
```

### 4.2 Annotation Details

| Annotation | Purpose |
|-----------|---------|
| `@Entity` | Marks the class as a Hibernate entity (mapped to a table) |
| `@Table(name="employee")` | Specifies the table name (optional if class name = table name) |
| `@Id` | Marks the primary key field |
| `@GeneratedValue(strategy=...)` | Auto-generates the primary key value |
| `@Column(name="empname")` | Maps Java property to a specific column name |

### 4.3 Important Rules for Annotations

1. **`@Id` must be on getter method** or variable declaration — NOT on setter. Putting on setter causes exception.
2. **`@Column` is NOT compulsory** — only needed if Java property name differs from column name.
3. Other annotations like `@Column` can be on **either getter or setter**.
4. **Setter method for primary key is always required** — even with `@GeneratedValue`, because Hibernate uses reflection to set the auto-generated ID after persistence.

### 4.4 GenerationType Constants

| Strategy | Description |
|----------|-------------|
| `IDENTITY` | Uses database auto-increment (recommended for MySQL) |
| `AUTO` | Hibernate picks the best strategy for the DB |
| `SEQUENCE` | Uses DB sequence (Oracle, PostgreSQL) |
| `TABLE` | Uses a separate table to simulate sequences |

---

## 5. Complete Hibernate Workflow — Main.java

```java
package mypack;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.hibernate.cfg.Configuration;

public class Main {
    public static void main(String[] args) {
        // Step 1: Load configuration
        Configuration cfg = new Configuration();
        cfg.configure("hibernate.cfg.xml");

        // Step 2: Build SessionFactory
        SessionFactory factory = cfg.buildSessionFactory();

        // Step 3: Open Session
        Session session = factory.openSession();

        // Step 4: Begin Transaction
        Transaction tr = session.beginTransaction();

        // Step 5: Create and populate entities
        Employee e1 = new Employee();
        e1.setName("abc");
        e1.setDesig("officer");
        e1.setSalary(30000);

        Employee e2 = new Employee();
        e2.setName("xyz");
        e2.setDesig("manager");
        e2.setSalary(40000);

        // Step 6: Persist (INSERT)
        session.persist(e1);
        session.persist(e2);

        System.out.println("Before Commit");
        // Table is created, queries are READY but NOT YET FIRED

        // Step 7: Commit — NOW SQL is executed
        tr.commit();
        System.out.println("After Commit");

        // Step 8: Cleanup
        factory.close();
        System.out.println("done with employees");
    }
}
```

**Key Insight:** After `persist()`, the SQL INSERT is **prepared but not executed**. It is only fired **when `commit()` is called**.

---

## 6. Hibernate Mapping File (HBM) — Legacy Approach

Before annotations, mapping was done via XML files:

```xml
<?xml version="1.0"?>
<!DOCTYPE hibernate-mapping PUBLIC
    "-//Hibernate/Hibernate Mapping DTD 3.0//EN"
    "http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">
<hibernate-mapping package="mypack">
 <class entity-name="Person" table="Person">
    <meta attribute="description">This class saves user info</meta>
    <id column="id" name="id" type="int"/>
    <property column="name" name="name" type="string"/>
    <property column="age" name="age" type="int"/>
 </class>
</hibernate-mapping>
```

**Note:** Annotation-based mapping is the **modern and recommended** approach.

---

## 7. Dirty Checking — Automatic Update

Hibernate performs **dirty checking** — if a persistent object's state changes, Hibernate automatically fires an `UPDATE` query on commit.

```java
// Persist and commit
session.persist(p);
tr.commit();

// Start new transaction
tr = session.beginTransaction();
p.setPrice(190);  // CHANGE THE STATE (dirty)
tr.commit();       // Hibernate fires UPDATE automatically!
session.close();
```

**Key Rule:** Hibernate will fire an UPDATE query **only if the state actually changed**. If you don't modify anything, no UPDATE is fired.

---

## 8. Reverse Engineering

Reverse Engineering means generating Java Entity classes **from existing database tables** (opposite of the normal flow where entities create tables).

**Steps:**
1. Create table in MySQL: `CREATE TABLE dept(deptno int(3) PRIMARY KEY AUTO_INCREMENT, dname varchar(20), loc varchar(30));`
2. Insert records
3. Use Hibernate Tools to generate entity class from this table

---

## 9. Maven Dependencies

```xml
<properties>
    <hibernate.version>6.2.3.Final</hibernate.version>
</properties>
<dependencies>
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>${hibernate.version}</version>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.29</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>jakarta.persistence</groupId>
        <artifactId>jakarta.persistence-api</artifactId>
        <version>3.1.0</version>
    </dependency>
</dependencies>
```

---

## 10. Troubleshooting

| Problem | Solution |
|---------|----------|
| `ClassNotFoundException: net.bytebuddy...` | Close project → delete `net` folder from `.m2/repository` → reopen |
| Dependencies not applied after adding to pom.xml | Right-click project → Maven → Update Project → Force Update |
| `ClassNotFoundError` in web application | Properties → Deployment Assembly → Java Build Path Entries → Maven Dependencies |
| Changes to entity not reflected | **Drop the table** and re-run your application |
| `hibernate.cfg.xml not found` | Place it inside `src` folder (or `resources` in Maven) |

---

## 11. IDE Tips

### IntelliJ IDEA
- Download IntelliJ IDEA Ultimate
- `sout` + Tab → `System.out.println`
- Change font: File → Settings → Editor → Font
- Select "Maven" while creating new project
- Copy `hibernate.cfg.xml` inside `resources` folder
- On file editor: select "Add to hibernate facet configuration"

---

## 12. Assignments

### Assignment 1: Student Entity

Create entity `Student` with `rollno (int, PK)`, `name`, `age`, `address`. Persist it inside the database using Hibernate.

### Assignment 2: Registration Web App

Create entity `Register` with `id (int, PK)`, `name`, `address`, `email`, `login`, `password`. Build:
- `Home.jsp` — Welcome page with "Register" hyperlink
- `Register.jsp` — Form to accept all fields
- `RegisterServ` — Servlet that instantiates and persists `Register` entity using Hibernate
