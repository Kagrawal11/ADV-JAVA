# MODULE 06: MVC Pattern, User-Defined Custom Tags & JSP Assignments

---

## 1. MVC Architecture (Model-View-Controller)

### 1.1 What is MVC?

MVC is a **design pattern** that separates an application into three components:

| Component | Role | Java EE Equivalent |
|-----------|------|-------------------|
| **Model** | Business logic & data | POJO / JavaBean |
| **View** | Presentation / UI | JSP |
| **Controller** | Routes requests, coordinates model & view | Servlet |

### 1.2 MVC Flow

```
Client (Browser)
     │
     ▼
  Form.html ──request──► CareerServ (Controller/Servlet)
                              │
                              │ calls
                              ▼
                       CareerExpert (Model/POJO)
                              │
                              │ returns advice
                              ▼
                     CareerServ stores in request attribute
                              │
                              │ forwards
                              ▼
                    CareerDetails.jsp (View)
                              │
                              │ generates HTML
                              ▼
                        Response to Client
```

### 1.3 MVC Example — Career Advisor

**Step 1: Form.html (Client)**

```html
<form action="CareerServ" method="get">
Enter Qualification: <input type="text" name="qualification">
<input type="submit">
</form>
```

**Step 2: CareerServ (Controller)**

```
doGet:
    1. Get the value from "qualification" parameter
    2. Invoke "getAdvice()" of CareerExpert class (POJO)
    3. Collect the returned string
    4. Store it inside "request" attribute
    5. Forward the request to "CareerDetails.jsp"
```

**Step 3: CareerExpert (Model)**

```java
public String getAdvice(String qualification)
{
    if(qualification.equalsIgnoreCase("be"))
        return "DAC course";
    // other conditions...
}
```

**Step 4: CareerDetails.jsp (View)**

- Retrieves the advice string from request attribute
- Displays it as the response

### 1.4 Key MVC Takeaways

- **Servlet (Controller)** does NOT generate HTML — it only coordinates
- **POJO (Model)** contains the business logic — no web-related code
- **JSP (View)** only displays data — no business logic
- Data flows: `Form → Servlet → POJO → Servlet → JSP → Client`

---

## 2. User-Defined Custom Tags

### 2.1 Why Custom Tags?

Custom tags allow you to **encapsulate Java logic** in reusable tags, keeping JSP pages free from Java code.

### 2.2 Three Things Needed

1. **Tag Handler Class** — Java class that implements the tag logic
2. **TLD (Tag Library Descriptor)** — XML file mapping tag name to class
3. **JSP Page** — Uses the tag via `taglib` directive

### 2.3 Maven Dependency Required

```xml
<dependency>
    <groupId>jakarta.servlet.jsp</groupId>
    <artifactId>jakarta.servlet.jsp-api</artifactId>
    <version>3.1.1</version>
    <scope>provided</scope>
</dependency>
```

**Note:** If you want to compile any of the tag handler classes, set the classpath of `jsp-api.jar` or set its Maven dependency.

---

### 2.4 Simple Tag 1 — Tag Without Attributes

#### Tag Handler: TagCode1.java

```java
package tagpack;
import jakarta.servlet.jsp.JspContext;
import jakarta.servlet.jsp.JspException;
import jakarta.servlet.jsp.tagext.SimpleTagSupport;

public class TagCode1 extends SimpleTagSupport
{
    public void doTag() throws JspException, IOException
    {
        getJspContext().getOut().print("This is a first simple tag");
    }
}
```

#### How `getJspContext().getOut().print()` Works

1. `getJspContext()` — gives Java the reference of the **JSP that called this tag** (returns `JspContext`)
2. `getOut()` — returns the **output stream** to the JSP
3. `print()` — writes text to that output stream

**Note:** `JspContext` is the **parent class** of `PageContext`.

#### TLD File: hello.tld (placed in `/WEB-INF/`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<taglib xmlns="http://java.sun.com/xml/ns/j2ee"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee web-jsptaglibrary_2_0.xsd"
        version="2.0">
    <tlib-version>1.2</tlib-version>
    <short-name>simple</short-name>
    <tag>
        <name>first</name>
        <tag-class>tagpack.TagCode1</tag-class>
        <body-content>empty</body-content>
    </tag>
</taglib>
```

| Element | Meaning |
|---------|---------|
| `<name>` | Tag name used in JSP |
| `<tag-class>` | Fully qualified class name of tag handler |
| `<body-content>empty` | Tag must NOT have a body. If you give a body, exception is raised |

#### JSP Usage: UseFirst.jsp

```jsp
<%@taglib prefix="abc" uri="/WEB-INF/hello.tld"%>

Before tag starts
<br><b>
<abc:first/>
</b><br>
After tag
```

**Output:** `Before tag starts` → **This is a first simple tag** → `After tag`

#### How Does It Work?

**First time** the container encounters `<abc:first/>`:
1. Go to `hello.tld`
2. Check which Java class is designed for this tag → `TagCode1.class`
3. Load the class
4. Instantiate the class
5. Invoke `doTag()` method

**Subsequent times:**
1. Instantiate the class (already loaded)
2. Invoke `doTag()` method

---

### 2.5 Simple Tag 2 — Tag With Attributes

#### Tag Handler: TagCode2.java

```java
package tagpack;
import java.io.*;
import jakarta.servlet.jsp.JspContext;
import jakarta.servlet.jsp.JspException;
import jakarta.servlet.jsp.tagext.SimpleTagSupport;

public class TagCode2 extends SimpleTagSupport
{
    private String code;
    private String desc;
    private int price;

    // Setter and Getter methods for code, desc, price
    public void setCode(String code) { this.code = code; }
    public String getCode() { return code; }
    public void setDesc(String desc) { this.desc = desc; }
    public String getDesc() { return desc; }
    public void setPrice(int price) { this.price = price; }
    public int getPrice() { return price; }

    public void doTag() throws JspException, IOException
    {
        JspContext context = getJspContext();
        context.getOut().write(getCode() + "  " + getDesc() + "  " + getPrice());
    }
}
```

#### TLD File: hello.tld (with attributes)

```xml
<tag>
    <name>second</name>
    <tag-class>tagpack.TagCode2</tag-class>
    <body-content>empty</body-content>
    <attribute>
        <name>code</name>
        <required>true</required>
        <rtexprvalue>true</rtexprvalue>
    </attribute>
    <attribute>
        <name>desc</name>
        <required>true</required>
        <rtexprvalue>true</rtexprvalue>
    </attribute>
    <attribute>
        <name>price</name>
        <required>true</required>
        <rtexprvalue>true</rtexprvalue>
    </attribute>
</tag>
```

| Element | Meaning |
|---------|---------|
| `<required>true` | This attribute **must** be provided |
| `<rtexprvalue>true` | Allows **runtime expression values** like `<%= expr %>` |

#### JSP Usage: UseSecond.jsp

```jsp
<%@taglib prefix="abc" uri="/WEB-INF/hello.tld"%>
Before tag starts
<br><b>
<abc:second code="p1" desc="Soap" price="50"/>
</b><br>
After tag
<br>
<br>
Before tag starts
<br><b>
<abc:second code='<%="p2"%>' desc="Perfume" price="150"/>
</b><br>
After tag
```

**Output:**
```
Before tag starts
p1  Soap  50
After tag

Before tag starts
p2  Perfume  150
After tag
```

#### How Does Tag 2 Work?

**First time** the container encounters `<abc:second code="p1" desc="Soap" price="50"/>`:
1. Go to `hello.tld`
2. Check which Java class → `TagCode2.class`
3. Load the class
4. Instantiate the class
5. **Call the setter methods** for each attribute (`setCode("p1")`, `setDesc("Soap")`, `setPrice(50)`)
6. Invoke `doTag()` which calls getter methods and writes output

**Subsequent times:**
1. Instantiate the class
2. Call setter methods
3. Invoke `doTag()`

---

## 3. Custom Tag Assignments

### Assignment 1: Difference Calculator Tag

- Create a tag `diff` that takes `first` and `second` attributes
- Computes and displays their difference

```jsp
<%@taglib prefix="abc" uri="/WEB-INF/diff.tld"%>
<abc:diff first="300" second="135"/>
```

**Expected Output:** `165`

### Assignment 2: Current Date Tag

- Create a tag `today` with **no attributes** that displays the current date

```jsp
<%@taglib prefix="abc" uri="/WEB-INF/diff.tld"%>
<abc:today/>
```

### Assignment 3: String Toggle Tag

- Create a tag `convert` that takes a `val` attribute
- Toggles the case of the given string (upper ↔ lower)

```jsp
<%@taglib prefix="abc" uri="/WEB-INF/diff.tld"%>
<abc:convert val="HelLo"/>   <%-- Output: hELlO --%>
<abc:convert val="welcome"/> <%-- Output: WELCOME --%>
```

---

## 4. JSP Assignments

### Assignment 1: Login with Forward

1. `index.jsp` — Accept username and password
2. On submit → `MainServ`
3. If username=`scott` and password=`tiger` → forward to `Welcome.jsp` (display welcome)
4. If incorrect → forward back to `index.jsp`

### Assignment 2: Module Selection with Forward

1. `Module.jsp` — Dropdown with Java, C++, Oracle
2. On submit → Servlet reads the parameter
3. Forward to `j2se.jsp`, `cplusplus.jsp`, or `ora.jsp` based on selection

### Assignment 3: Student Database with JSTL

1. Create MySQL table: `student(rollno int PK, name varchar, age int, address varchar)`
2. `Student.jsp` — Accept all fields
3. On submit → `StudentServ` inserts record, then queries `SELECT rollno FROM student`
4. Store rollnos in `ArrayList`, add to request attribute, forward to `Report.jsp`
5. `Report.jsp` uses `<c:forEach>` JSTL tag to display rollnos

### Assignment 4: Product Shopping Cart (Additional)

1. `FirstServ` retrieves product names from DB → stores in `ArrayList` → request attribute → forward
2. `Shop.jsp` displays product names as checkboxes using JSTL
3. On "Add to Cart" → `SecondServ` stores selected products in `ArrayList` → session attribute
4. `Bill.jsp` retrieves from session and displays using EL + JSTL

### Assignment 5: Department Search (Additional)

1. Define `Dept` class in `mypack` with `deptno`, `dname`, `loc` + getters/setters
2. JSP with "Search by Location" text field
3. Servlet searches DB by location → creates `Dept` objects → stores in `ArrayList` → request attribute → forwards back to JSP
4. JSP displays the list using EL

---

## 5. Summary — Custom Tag Creation Steps

| Step | Action |
|------|--------|
| 1 | **Create Tag Handler** — Java class extending `SimpleTagSupport`, override `doTag()` |
| 2 | **Create TLD** — XML file in `/WEB-INF/` mapping tag name to handler class |
| 3 | **Use in JSP** — Add `taglib` directive with `uri` pointing to TLD, use tag with prefix |
| 4 | For attributes: add setter/getter in handler + `<attribute>` in TLD |
| 5 | Set `<body-content>` to `empty` for tags without body |
