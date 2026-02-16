# MODULE 08: Hibernate Part 2 — HQL, Caching & Entity Associations

---

## 1. HQL (Hibernate Query Language)

### 1.1 What is HQL?

HQL is an **object-oriented query language** similar to SQL but works on **entity classes** instead of database tables.

| Feature | SQL | HQL |
|---------|-----|-----|
| Operates on | Tables & Columns | Classes & Properties |
| Case sensitive | No (for keywords) | Yes (for class/property names) |
| Uses | Table names | Entity class names |

### 1.2 HQL Query Types

#### Retrieve All Objects

```java
Query<?> query = session.createQuery("from Person");
List<Person> mylist1 = (List<Person>) query.list();
```

#### Select Specific Property  

```java
query = session.createQuery("select c.name from Person c");
List<String> mylist2 = (List<String>) query.list();
```

#### Select Multiple Properties

```java
query = session.createQuery("select c.name, c.age from Person c");
List<Object[]> mylist3 = (List<Object[]>) query.list();
```

### 1.3 Native SQL Query

```java
Query<Person> query = session.createNativeQuery("SELECT * FROM person", Person.class);
List<Person> mylist1 = query.getResultList();
```

### 1.4 executeUpdate()

- Returns how many records were updated
- If `commit()` is NOT called, it will still **show** the count but will **not hit the database**

### 1.5 query.list() — Internal Behavior (Secret!)

When `query.list()` is called:
1. Fires the SQL query
2. Gets records from database
3. **If session already contains matching objects** → creates list with references to existing session objects
4. **If session does NOT contain matching objects** → creates new objects, stores references in session, then creates list pointing to them

---

## 2. Hibernate Caching

### 2.1 Cache Levels

| Level | Scope | Default | Implementation |
|-------|-------|---------|---------------|
| **First-Level** | Per Session | Always ON | Built into Session |
| **Second-Level** | Per SessionFactory (shared across sessions) | OFF | Requires ehcache or similar |
| **Query Cache** | Caches query results | OFF | Requires explicit enablement |

### 2.2 Second-Level Cache

#### Cache Concurrency Strategies

| Strategy | Behavior |
|----------|----------|
| `READ_ONLY` | Cannot update entities in cache. Throws `UnsupportedOperationException` on update attempt |
| `READ_WRITE` | On commit, updates entity inside cache **as well as** database |

#### Example: READ_ONLY Throws Exception

```java
@Cache(usage = CacheConcurrencyStrategy.READ_ONLY)

// In Main.java
session.save(p);
tr.commit();
session.close();

Session session1 = factory.openSession();
Product emp2 = (Product)session1.load(Product.class, 1);
emp2.setName("dddd");
tr.commit(); // EXCEPTION: Can't update readonly object
```

#### Example: READ_WRITE Works

```java
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)

// Same code but commit succeeds
// Updates entity inside cache AND database
```

### 2.3 Query Cache

```java
query.setCacheable(true);
```

This allows the query to **look for existing cache results** or **add its results to the cache** when executed.

#### ehcache Configuration

`<defaultCache>` attributes:
- **maxElementsInMemory** — max objects stored in memory (e.g., 1000)
- **eternal** — if `true`, objects never expire
- **timeToIdleSeconds** — how long an object can be idle before expiring
- **timeToLiveSeconds** — overall max time an object can be cached
- Overflow objects are **spooled to disk**

---

## 3. Entity Associations (Relationships)

### 3.1 Association Types

| Type | Example | Direction |
|------|---------|-----------|
| **@OneToMany** (Uni) | Question → many Answers | One direction only |
| **@OneToMany + @ManyToOne** (Bi) | Question ↔ Answers | Both directions |
| **@OneToOne** (Bi) | Person ↔ Passport | Both directions |
| **@ManyToMany** | Employee ↔ Project | Both directions (join table) |

### 3.2 @OneToMany — Unidirectional

Question has multiple Answers (one direction only).

```java
@Entity
public class Question {
    @OneToMany(cascade=CascadeType.ALL)
    private List<Answer> ans;
}
```

Without `@JoinColumn`, Hibernate creates an **association table** (e.g., `question_answer`).

### 3.3 @JoinColumn

```java
@JoinColumn(name = "sid", referencedColumnName="STUDENT_ID")
```

- Creates additional column `sid` inside child table (e.g., Phone table)
- `referencedColumnName` references the parent's column name
- **Without @JoinColumn** → Hibernate creates an **extra association table**

### 3.4 @OneToMany + @ManyToOne — Bidirectional

```java
@Entity
public class Question {
    @OneToMany(cascade=CascadeType.ALL, mappedBy="question")
    private List<Answer> ans;
}

@Entity
public class Answer {
    @ManyToOne
    private Question question;
}
```

**Result in DB:**
```
question table: | qid | quest           |
answer table:   | ansid | reply | question_qid |  ← FK column
```

### 3.5 mappedBy — KEY Concept

- `mappedBy` signals Hibernate that the **key for the relationship is on the OTHER side**
- Only ONE table has the foreign key constraint
- Must be set on the **parent-side** (`@OneToMany` side i.e. Question)
- The child-side (`@ManyToOne` i.e. Answer) **manages the FK column**
- **Without mappedBy** → Hibernate creates **extra join table** (e.g., `question_answer`)
- **With mappedBy** → No extra table; FK is in child table

### 3.6 @ManyToMany

```java
@Entity
public class Employee {
    @ManyToMany
    private List<Project> projects;   // OWNING side
}

@Entity
public class Project {
    @ManyToMany(mappedBy="projects")
    private List<Employee> employees; // INVERSE side
}
```

- **Requires a join table** (auto-created: `employee_project`)
- Join table has two FK columns: `employees_eid` and `projects_pid`
- Owning side (Employee) manages the join table
- Inverse side (Project) uses `mappedBy`

---

## 4. Assignments

### Assignment: Registration Web App (Continued)

Extend the Register entity app:
- Add "View" hyperlink on `Home.jsp`
- `ViewServ` (doGet) → query ALL records using Hibernate
- Store resulting List in request attribute → forward to `ViewRegister.jsp`
- `ViewRegister.jsp` displays all register objects using EL + JSTL

---

# MODULE 09: Hibernate Part 3 — Lazy/Eager Fetching, HCQL & DAO Pattern

---

## 1. Lazy vs Eager Fetching

### 1.1 Default Behavior

By default, Hibernate uses **Lazy Fetching Strategy**: `default-lazy="true"`

| Strategy | Behavior |
|----------|----------|
| **LAZY** | Associated collections are loaded **only when accessed** |
| **EAGER** | Associated collections are loaded **immediately** with the parent |

### 1.2 Configuration

```java
@OneToMany(fetch = FetchType.LAZY)    // Default
@OneToMany(fetch = FetchType.EAGER)   // Load immediately
```

### 1.3 Fetch Assignment (Proof of Lazy)

```java
public class Book {
    private int id;
    private String title;
    private int cost;
    private Set<Author> authors;  // @OneToMany
}
```

With **LAZY**: Retrieve Book only → SQL query fires ONLY for Book, NOT for Authors.
With **EAGER**: Retrieve Book → SQL fires for BOTH Book AND Authors.

---

## 2. HCQL (Hibernate Criteria Query Language)

HCQL provides a **programmatic way** to build queries using Java API rather than string-based HQL.

### 2.1 Advantages

- Type-safe queries
- No string-based queries → fewer typos
- Dynamic query construction at runtime

---

## 3. DAO (Data Access Object) Pattern

### 3.1 What is DAO?

DAO is a **structural design pattern** that separates persistence logic from business logic.

| Aspect | Description |
|--------|-------------|
| **Purpose** | Decouple business layer from persistence mechanism |
| **Benefit** | Business logic doesn't know if data goes to file, database, etc. |
| **Structure** | Interface + multiple implementations |

### 3.2 DAO Example — Student Persistence

```java
// DAO Interface
public interface StudentDAO {
    void addStudent(Student s);
}

// Implementation 1: File persistence
public class StudentDAOFileImpl implements StudentDAO {
    public void addStudent(Student s) {
        // Persist using serialization to file
    }
}

// Implementation 2: Database persistence
public class StudentDAODataImpl implements StudentDAO {
    public void addStudent(Student s) {
        // Persist using Hibernate
    }
}
```

### 3.3 DAO in Web App

```
Add.jsp (Select: file or database)
       │
       ▼
  AddServlet
       │
       │ StudentDAO sdao;
       │
       ├─ if "file" → sdao = new StudentDAOFileImpl()
       └─ if "data" → sdao = new StudentDAODataImpl()
       │
       │ sdao.addStudent(student);  ← Polymorphic call
```

---

## 4. Hibernate + Servlet + JSP Assignments

### Assignment 1: Search by Location

1. Generate `Dept` entity using reverse engineering
2. `Data.jsp` → enter location → `DataServlet`
3. `DataServlet` uses HQL: `FROM Dept WHERE loc = :loc`
4. Store List in request attribute → forward to `Data.jsp`
5. Display using EL + JSTL

### Assignment 2: DAO-based Student App

1. Entity `Student` (rollno, name, address)
2. Interface `StudentDAO` with `addStudent(Student)`
3. Two implementations: `StudentDAOFileImpl` (serialization) and `StudentDAODataImpl` (Hibernate)
4. `Add.jsp` → select persistence store (dropdown: file / database)
5. `AddServlet` → instantiate appropriate DAO → call `addStudent()` polymorphically
