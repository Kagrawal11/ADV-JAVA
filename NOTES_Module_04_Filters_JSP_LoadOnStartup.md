# MODULE 04: Servlet Filters, JSP Introduction, Load-on-Startup, Attributes, Thread Safety & More

---

## 1. Load-on-Startup

### 1.1 What is "Load on Startup"?

**Definition:** Load-on-Startup is a servlet configuration feature that tells the web container to **load (instantiate and initialize) a servlet when the application starts**, rather than waiting for the first client request.

**Purpose:** It exists because some servlets perform critical tasks that must happen **before any client request** arrives. Without this feature, a servlet is only loaded when the first request is made to it.

### 1.2 Default Servlet Loading Behavior

By default, a servlet gets loaded **only when the first request comes** for that servlet. **Not before that.**

This means:
1. Web application starts (Tomcat starts)
2. Servlets are **NOT loaded** yet
3. First request comes for `MyServ1`
4. **Only then** `MyServ1` is loaded (class loaded → constructor called → `init()` called)
5. Then `doGet()`/`doPost()` is called

### 1.3 Why Would You Want Load-on-Startup?

Because a particular servlet performs some **very important task from the point of view of the entire web application**. That task needs to be performed **even before the first request comes**.

**Real-World Example:** In Spring Architecture, `DispatcherServlet` (an in-built servlet of Spring) needs to be loaded on startup as it does an important job for the entire application — it initializes the Spring application context, loads all beans, sets up handler mappings, etc.

### 1.4 How to Configure Load-on-Startup

#### Method 1: Using web.xml (Deployment Descriptor)

```xml
<servlet>
    <servlet-name>LoadServ1</servlet-name>
    <servlet-class>LoadServ1</servlet-class>
    <load-on-startup>1</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>LoadServ1</servlet-name>
    <url-pattern>/LS1</url-pattern>
</servlet-mapping>

<servlet>
    <servlet-name>LoadServ2</servlet-name>
    <servlet-class>LoadServ2</servlet-class>
    <load-on-startup>2</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>LoadServ2</servlet-name>
    <url-pattern>/LS2</url-pattern>
</servlet-mapping>
```

**Explanation of the `<load-on-startup>` value:**
- The value is an **integer** that specifies the **order** in which servlets should be loaded.
- **Lower number = loaded first**. So `<load-on-startup>1</load-on-startup>` loads before `<load-on-startup>2</load-on-startup>`.
- If two servlets have the **same value**, the container decides the order.
- A **negative value** or **no value** means the servlet is loaded when the first request comes (default behavior).

#### Method 2: Using Annotation (Eclipse / Modern Approach)

```java
@WebServlet(value="/MyServ1", loadOnStartup=1)
public class MyServ1 extends HttpServlet {
    // ...
}
```

**Note:** When using annotations, **no need to write anything in web.xml** for that servlet.

### 1.5 LoadServ1.java — Load-on-Startup Example

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class LoadServ1 extends HttpServlet
{
    static
    {
        System.out.println("LoadServ1 has been loaded");
    }
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            pw.println("Welcome to LoadServ1");
            pw.println("<br>"); // generating html dynamically
            pw.println("All the very best");
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `import java.io.*;` | Imports I/O classes including `PrintWriter` |
| `import javax.servlet.*;` | Imports core servlet API |
| `import javax.servlet.http.*;` | Imports HTTP-specific servlet API |
| `public class LoadServ1 extends HttpServlet` | Defines a servlet by extending `HttpServlet` |
| `static { System.out.println("LoadServ1 has been loaded"); }` | **Static block** — executes when the class is **loaded** into memory. This is used here as proof that the servlet has been loaded by the container. The message appears on the **server console**, not in the browser. |
| `response.setContentType("text/html")` | Sets the MIME type of the response |
| `PrintWriter pw = response.getWriter()` | Gets the character output stream to write response |
| `pw.println("Welcome to LoadServ1")` | Writes text to the response |
| `pw.println("<br>")` | Generates HTML line break dynamically |

#### Execution Flow

1. **Without Load-on-Startup:** Tomcat starts → nothing happens → when you hit `/LS1`, **then** "LoadServ1 has been loaded" appears on console → response is sent.
2. **With Load-on-Startup:** Tomcat starts → **immediately** "LoadServ1 has been loaded" appears on console → now when you hit `/LS1`, response is sent (no loading needed, it's already loaded).

### 1.6 LoadServ2.java — Second Load-on-Startup Servlet

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class LoadServ2 extends HttpServlet
{
    static
    {
        System.out.println("LoadServ2 has been loaded");
    }
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            pw.println("Welcome to LoadServ2");
            pw.println("<br>"); // generating html dynamically
            pw.println("All the very best");
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

**Behavior with both configured:**
When Tomcat starts, the console will show:
```
LoadServ1 has been loaded
LoadServ2 has been loaded
```
(LoadServ1 first because `load-on-startup=1`, LoadServ2 second because `load-on-startup=2`)

### 1.7 MyServ1.java — Annotation-Based Load-on-Startup (Eclipse)

```java
import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class MyServ1
 */
@WebServlet(value="/MyServ1",loadOnStartup=1)
public class MyServ1 extends HttpServlet {
    private static final long serialVersionUID = 1L;
    
    static
    {
        System.out.println("inside static block of MyServ1");
    }
    
    /**
     * Default constructor. 
     */
    public MyServ1() {
        // TODO Auto-generated constructor stub
    }
    /**
     * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        // TODO Auto-generated method stub
        PrintWriter pw=response.getWriter();
        pw.println("in doget of MyServ1");
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `@WebServlet(value="/MyServ1", loadOnStartup=1)` | **Annotation-based configuration.** `value="/MyServ1"` sets the URL pattern. `loadOnStartup=1` means this servlet loads when the application starts, with priority 1. **No web.xml entry needed.** |
| `private static final long serialVersionUID = 1L;` | Standard serialization UID for `Serializable` classes |
| `static { System.out.println("inside static block of MyServ1"); }` | Proof of loading — this prints on the server console when class is loaded |
| `public MyServ1() {}` | Default constructor |
| `protected void doGet(...)` | Handles HTTP GET requests |

### 1.8 Load-on-Startup with JDBC (ThirdServ.java)

A practical example where **load-on-startup** is crucial — establishing a database connection during initialization so it's ready before any request.

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.sql.*;
public class ThirdServ extends HttpServlet
{
    private Connection con;
    public void init()
    {
        try
        {
            Class.forName("com.mysql.jdbc.Driver");
            String url="jdbc:mysql://localhost:3306/mydb";
            con=DriverManager.getConnection(url,"root","root");
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
    public void doPost(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            String name=request.getParameter("name");
            int age=Integer.parseInt(request.getParameter("age").trim());
            PreparedStatement pst=con.prepareStatement("insert into person values(?,?)");
            pst.setString(1,name);
            pst.setInt(2,age);
            int k=pst.executeUpdate();
            if(k>0)
            {
                pw.println("Record has been added");
            }
            else
            {
                pw.println("cannot add");
            }
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `private Connection con;` | **Instance variable** to hold the database connection. Shared across all requests. |
| `public void init()` | Called **once** when the servlet is loaded. This is where the DB connection is established. |
| `Class.forName("com.mysql.jdbc.Driver")` | Loads the MySQL JDBC driver class into memory |
| `con=DriverManager.getConnection(url,"root","root")` | Establishes a connection to the MySQL database `mydb` on `localhost:3306` with username `root` and password `root` |
| `request.getParameter("name")` | Retrieves the `name` parameter from the HTML form |
| `Integer.parseInt(request.getParameter("age").trim())` | Retrieves the `age` parameter, trims whitespace, and converts to `int` |
| `con.prepareStatement("insert into person values(?,?)")` | Creates a `PreparedStatement` with placeholders `?` for safe parameterized query |
| `pst.setString(1,name)` | Sets the first `?` to the `name` value |
| `pst.setInt(2,age)` | Sets the second `?` to the `age` value |
| `pst.executeUpdate()` | Executes the INSERT query; returns the number of rows affected |
| `if(k>0)` | Checks if at least one row was inserted |

#### Execution Flow

1. **Application starts** → `init()` is called → JDBC driver loaded → connection established to `mydb`
2. User fills in an HTML form with `name` and `age` → submits via POST
3. `doPost()` is called → retrieves parameters → creates `PreparedStatement` → inserts record
4. If insertion succeeds → "Record has been added"
5. If insertion fails → "cannot add"

**Why use init() for DB connection?** Because you want to establish the connection **once** (when the servlet loads), not on every request. This is both efficient and a perfect use case for `load-on-startup`.

---

## 2. Welcome Files Configuration

### 2.1 What are Welcome Files?

Welcome files are the **default pages** that the web container shows when a user accesses the root URL of the web application (e.g., `http://localhost:8080/myapp/`) without specifying any particular resource.

### 2.2 How to Configure Welcome Files

Inside `web.xml`, within the `<web-app>` tag:

```xml
<welcome-file-list>
    <welcome-file>welcome.html</welcome-file>
</welcome-file-list>
```

**Explanation:**
- When a user hits `http://localhost:8080/myapp/`, the container automatically looks for `welcome.html` and serves it.
- You can list **multiple** welcome files. The container tries them **in order** — the first one found is served.

**Example with multiple welcome files:**

```xml
<welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.jsp</welcome-file>
    <welcome-file>default.htm</welcome-file>
</welcome-file-list>
```

The container checks: Does `index.html` exist? If yes, serve it. If no, check `index.jsp`. If no, check `index.htm`. And so on.

---

## 3. Servlet Attributes

### 3.1 What are Attributes?

Attributes are **name-value pairs** that can be stored and retrieved programmatically within different scopes in a servlet-based web application. Unlike parameters, attributes can store **Java objects** (not just strings).

### 3.2 Parameters vs Attributes

| Feature | Parameters | Attributes |
|---------|-----------|------------|
| **Data type** | Always **Strings** | Can be **Java objects** (any type) |
| **How set** | Set in DD (web.xml) only (except request parameters which are set implicitly by the client) | Set **programmatically** only (using `setAttribute()`) |
| **Types** | Request, Init/Config, Context | Request, Session, Context |

### 3.3 Three Types of Attributes in Servlet

| Type | Scope | Lifetime | Set Using | Get Using |
|------|-------|----------|-----------|-----------|
| **Request** | Accessible only till the request is available | Dies when the request completes | `request.setAttribute(name, obj)` | `request.getAttribute(name)` |
| **Session** | Accessible till the session is alive | Dies when session expires or is invalidated | `session.setAttribute(name, obj)` | `session.getAttribute(name)` |
| **Context** | Accessible to **all servlets/JSPs** of the context (e.g., `myapp`) | Dies when the application stops (Tomcat stops) | `context.setAttribute(name, obj)` | `context.getAttribute(name)` |

### 3.4 Attribute Behavior Trials — Understanding Scope

#### Trial 1 & 2: Request Attribute — Separate Requests

```java
// Trial1 - doGet
request.setAttribute("book", "java");
```

```java
// Trial2 - doGet
pw.println(request.getAttribute("book"));
```

**Steps:** First run `Trial1`, then run `Trial2` (separately from browser).

**Result:** `null`

**Why?** Because `Trial1` and `Trial2` are called by **different requests**. When you run `Trial1`, it sets the attribute in **that particular request**. When you run `Trial2`, it is a **completely new request** — that request has no attribute called "book". Request attributes do **not persist** across separate requests.

---

#### Trial 3 & 4: Request Attribute — Forward (Same Request)

```java
// Trial3 - doGet
request.setAttribute("book", "java");
// create RequestDispatcher
rd.forward(request, response);
```

```java
// Trial4 - doGet
pw.println(request.getAttribute("book"));
```

**Steps:** Run `Trial3` (which internally forwards to `Trial4`).

**Result:** `"java"` ✅

**Why?** Because `forward` sends the **same request** to `Trial4`. The attribute set in `Trial3` is still available because the request object is the **same**.

---

#### Trial 5 & 6: Request Attribute — Redirect (Different Requests)

```java
// Trial5 - doGet
request.setAttribute("book", "java");
response.sendRedirect("Trial6");
```

```java
// Trial6 - doGet
pw.println(request.getAttribute("book"));
```

**Steps:** Run `Trial5` (which redirects to `Trial6`).

**Result:** `null`

**Why?** Because `redirect` makes the **client send a completely new request** to `Trial6`. The original request (where "book" was set) is **gone**. The new request has no such attribute.

---

#### Trial 7 & 8: Context Attribute — Shared Across Servlets

```java
// Trial7
ServletContext context = getServletContext();
context.setAttribute("database", "oracle");
```

```java
// Trial8
ServletContext context = getServletContext();
pw.println(context.getAttribute("database"));
```

**Steps:** Run `Trial7`, then run `Trial8`.

**Result:** `"oracle"` ✅

**Why?** Context attributes are stored in the `ServletContext`, which is **shared by all servlets** in the web application. They persist as long as the application is running.

**Important:** If you **stop Tomcat** and then run `Trial8`, you will get `null`. Because when Tomcat stops, the `ServletContext` is destroyed, and all context attributes are lost.

---

## 4. Servlet Filters

### 4.1 What is a Filter?

**Definition:** Filters are **pluggable components** that can intercept requests and responses. They can perform preprocessing (before the request reaches the servlet) or postprocessing (after the servlet has processed the request but before the response reaches the client).

**Purpose:** The main advantage of filters is **maintenance**. You don't have to make changes inside your servlet for every new requirement given by the client. You simply plug in a new filter.

"Pluggable" means they can be **easily plugged in or out** using the Deployment Descriptor (web.xml) or annotations.

### 4.2 Two Types of Filters

| Type | When Invoked | Purpose |
|------|-------------|---------|
| **Request Filter** | Called **before** the request goes to the servlet | Preprocessing — logging, authentication, validation, data modification |
| **Response Filter** | Called **after** servlet execution but **before** the response goes to the client | Postprocessing — appending data, modifying response, adding headers |

### 4.3 How to Create a Filter

Derive a class from the `Filter` interface and define its **3 methods**:

```java
public void init(FilterConfig filterConfig)
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
public void destroy()
```

| Method | Purpose |
|--------|---------|
| `init(FilterConfig)` | Called **once** when the filter is loaded. Used for one-time initialization. |
| `doFilter(ServletRequest, ServletResponse, FilterChain)` | This is **the main method** where you write the logic for which the filter has been created. Called for every request that matches the filter mapping. |
| `destroy()` | Called **once** when the filter is being taken out of service. Used for cleanup. |

### 4.4 What is FilterChain?

**Definition:** `FilterChain` represents the **filter chain** — i.e., the sequence of filters to be invoked along with the Servlet or JSP.

**Critical Rule:** The **last component** inside the filter chain is always a **Servlet or JSP**.

#### What does `chain.doFilter(req, res)` mean?

```java
public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
{
    try
    {
        // logic to be performed
        chain.doFilter(req, res);
    }
}
```

When a filter invokes `chain.doFilter(req, res)`, it indicates to the web container that:
1. "**I have done my job**"
2. "**The next component (another filter / servlet / JSP) should be invoked.**"

Once the filter indicates this, the container invokes the **next component** inside the FilterChain.

### 4.5 Filter Order

The order in which filters are invoked is determined by the **order of `<filter-mapping>` elements in web.xml**. The first `<filter-mapping>` listed is invoked first.

---

### 4.6 Request Filter — Complete Example

#### login.html

```html
<html>
<body>
<form action="LoginServ" method="post">
Enter name:<input type=text name="nm">
<br><br>
Enter age:<input type=text name="ag">
<br><br>
<input type=submit>
</form>
</body>
</html>
```

**Explanation:** A simple HTML form that accepts a user's name and age, and submits them via POST to `LoginServ`.

---

#### FirstFilter.java — Saves Login Data to File

```java
package mypack;
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.*;
public class FirstFilter implements Filter
{
    public void init(FilterConfig conf)
    {
    }
    public void doFilter(ServletRequest req,ServletResponse res,FilterChain chain)
    {
        try
        {
        String name=req.getParameter("nm");
        String age=req.getParameter("ag");
        FileWriter fw=new FileWriter("d:\\loginfile.txt");
        fw.write(name);
        fw.write(age);
        fw.close();
        PrintWriter pw=res.getWriter();
        pw.println("<br>Data saved in a file<br>");	
            chain.doFilter(req,res);
        }
        catch(Exception e)
        {
            System.out.println("in first"+e);
        }
    }
    public void destroy()
    {
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `package mypack;` | Filter belongs to `mypack` package |
| `public class FirstFilter implements Filter` | Creates a filter by implementing the `Filter` interface |
| `public void init(FilterConfig conf) {}` | Initialization — empty here, no setup needed |
| `String name=req.getParameter("nm")` | Retrieves the `nm` parameter from the request (the name input by the user) |
| `String age=req.getParameter("ag")` | Retrieves the `ag` parameter from the request (the age input by the user) |
| `FileWriter fw=new FileWriter("d:\\loginfile.txt")` | Creates a FileWriter to write login data to a file on the D drive |
| `fw.write(name); fw.write(age);` | Writes the name and age to the file |
| `fw.close()` | Closes the file writer |
| `pw.println("<br>Data saved in a file<br>")` | Writes a message to the response output |
| `chain.doFilter(req,res)` | **Critical:** Tells the container "I'm done, pass the request to the next component in the chain" |
| `public void destroy() {}` | Cleanup — empty here |

#### Execution Flow (FirstFilter)

1. User submits form from `login.html`
2. Request is intercepted by `FirstFilter` **before** reaching `LoginServ`
3. Filter extracts name and age from request
4. Filter writes them to `d:\loginfile.txt`
5. Filter writes "Data saved in a file" to the response
6. `chain.doFilter(req,res)` → passes control to the next component (could be `SecondFilter` or `LoginServ`)

---

#### SecondFilter.java — Age Validation Filter

```java
package mypack;
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.*;
public class SecondFilter implements Filter
{
    public void init(FilterConfig conf)
    {
    }
    public void doFilter(ServletRequest req,ServletResponse res,FilterChain chain)
    {
        try
        {
            int age=Integer.parseInt(req.getParameter("ag"));
            PrintWriter pw=res.getWriter();
            if(age<18)
            {
                pw.println("voting not allowed<br>");
            }
            else
            {
                pw.println("voting allowed<br>");
            }

            chain.doFilter(req,res);

        }
        catch(Exception e)
        {
            System.out.println("in first"+e);
        }
    }
    public void destroy()
    {
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `int age=Integer.parseInt(req.getParameter("ag"))` | Gets the age parameter and converts it from String to int |
| `if(age<18)` | Checks if the user's age is below 18 |
| `pw.println("voting not allowed<br>")` | If age < 18: prints "voting not allowed" in the response |
| `pw.println("voting allowed<br>")` | If age >= 18: prints "voting allowed" in the response |
| `chain.doFilter(req,res)` | Passes control to the next component in the chain |

---

#### LoginServ.java — The Target Servlet

```java
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.*;
public class LoginServ extends HttpServlet
{
    public void doPost(HttpServletRequest req,HttpServletResponse res)
    {
        try
        {
            String name=req.getParameter("nm");
            String age=req.getParameter("ag");
            res.setContentType("text/html");
            PrintWriter pw=res.getWriter();
            pw.println("<br>");
            pw.println("in side login servlet<br>");
            pw.println("<br>"+name+"    "+age);
        }
        catch(Exception ee)
        {
            System.out.println("in catch     "+ee);
        }
    }
}
```

The servlet simply retrieves the same parameters and displays them.

---

#### web.xml — Filter Configuration

```xml
<servlet>
    <servlet-name>LoginServ</servlet-name>
    <servlet-class>LoginServ</servlet-class>
</servlet>
<servlet-mapping>
    <servlet-name>LoginServ</servlet-name>
    <url-pattern>/LoginServ</url-pattern>
</servlet-mapping>
<filter>
    <filter-name>SecondFilter</filter-name>
    <filter-class>mypack.SecondFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>SecondFilter</filter-name>
    <url-pattern>/LoginServ</url-pattern>
</filter-mapping>
<filter>
    <filter-name>FirstFilter</filter-name>
    <filter-class>mypack.FirstFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>FirstFilter</filter-name>
    <url-pattern>/LoginServ</url-pattern>
</filter-mapping>
```

#### Configuration Explanation

| Element | Explanation |
|---------|-------------|
| `<filter>` | Declares a filter with a name and its fully qualified class name |
| `<filter-name>` | Logical name for the filter |
| `<filter-class>` | Fully qualified class name (including package) |
| `<filter-mapping>` | Maps the filter to a URL pattern (or servlet name) |
| `<url-pattern>/LoginServ</url-pattern>` | This filter will intercept all requests going to `/LoginServ` |

**Important:** The **order of `<filter-mapping>` elements** determines the order of filter execution. In this web.xml:
1. `SecondFilter` mapping appears first → `SecondFilter` runs first
2. `FirstFilter` mapping appears second → `FirstFilter` runs second
3. Then `LoginServ` runs last

#### Complete Execution Flow (Request Filter Chain)

1. User fills in `login.html` and submits
2. Request goes to `/LoginServ`
3. Container sees two filters mapped to `/LoginServ`
4. **SecondFilter** runs first → checks age → prints "voting allowed" or "voting not allowed" → calls `chain.doFilter()`
5. **FirstFilter** runs second → saves data to file → prints "Data saved in a file" → calls `chain.doFilter()`
6. **LoginServ** runs last → prints name and age

**Final output in browser:**
```
voting allowed
Data saved in a file
in side login servlet
Scott    25
```

### 4.7 How to Apply a Filter to Multiple Servlets

Add multiple `<url-pattern>` elements inside the same `<filter-mapping>`:

```xml
<filter>
    <filter-name>SecondFilter</filter-name>
    <filter-class>mypack.SecondFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>SecondFilter</filter-name>
    <url-pattern>/LoginServ</url-pattern>
    <url-pattern>/First</url-pattern>
</filter-mapping>
```

This means `SecondFilter` will intercept requests going to **both** `/LoginServ` and `/First`.

---

### 4.8 Response Filter — Complete Example

A Response Filter executes **after** the servlet has finished but **before** the response is sent to the client. The key difference is: `chain.doFilter()` is called **first** (letting the servlet run), and the filter logic comes **after** `chain.doFilter()`.

#### HelloServlet.java (Target Servlet)

```java
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;

/**
 * Servlet implementation class HelloServlet
 */
public class HelloServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    /**
     * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        PrintWriter pw=response.getWriter();
        pw.println("Hello From Servlet");
    }
}
```

A simple servlet that prints "Hello From Servlet".

#### ResponseFilter.java

```java
import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import java.io.IOException;
import java.io.PrintWriter;

public class ResponseFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, 
                         ServletResponse response,
                         FilterChain chain) throws IOException, ServletException {

        // Let the request continue to the servlet
        chain.doFilter(request, response);

        // After servlet has written the response → filter adds footer
        PrintWriter out = response.getWriter();
        out.println("<br><br>---- Response Modified by Filter ----");
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `chain.doFilter(request, response)` | **Called FIRST** in a response filter. This lets the servlet execute and write its response. |
| `PrintWriter out = response.getWriter()` | Gets the writer to append to the response |
| `out.println("<br><br>---- Response Modified by Filter ----")` | **Appends** additional content to the response **after** the servlet has already written "Hello From Servlet" |

#### Execution Flow (Response Filter)

1. Request comes for `HelloServlet`
2. `ResponseFilter.doFilter()` is called
3. `chain.doFilter(request, response)` → `HelloServlet.doGet()` runs → writes "Hello From Servlet"
4. Control returns to `ResponseFilter` (the line **after** `chain.doFilter()`)
5. Filter appends "---- Response Modified by Filter ----"
6. Final response goes to client

**Final output in browser:**
```
Hello From Servlet

---- Response Modified by Filter ----
```

#### web.xml for Response Filter

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xmlns="https://jakarta.ee/xml/ns/jakartaee" 
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_5_0.xsd" 
         id="WebApp_ID" version="5.0">
  <display-name>response_filter</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.jsp</welcome-file>
    <welcome-file>default.htm</welcome-file>
  </welcome-file-list>
  <servlet>
    <description></description>
    <display-name>HelloServlet</display-name>
    <servlet-name>HelloServlet</servlet-name>
    <servlet-class>HelloServlet</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>HelloServlet</servlet-name>
    <url-pattern>/HelloServlet</url-pattern>
  </servlet-mapping>
  <filter>
    <display-name>ResponseFilter</display-name>
    <filter-name>ResponseFilter</filter-name>
    <filter-class>ResponseFilter</filter-class>
  </filter>
  <filter-mapping>
    <filter-name>ResponseFilter</filter-name>
    <servlet-name>HelloServlet</servlet-name>
  </filter-mapping>
</web-app>
```

**Note:** The `<filter-mapping>` here uses `<servlet-name>` instead of `<url-pattern>`. Both are valid:
- `<url-pattern>/HelloServlet</url-pattern>` — maps to a URL pattern
- `<servlet-name>HelloServlet</servlet-name>` — maps directly to a specific servlet by name

#### Maven Dependencies for Response Filter (Jakarta EE)

```xml
<dependencies>
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>jakarta.annotation</groupId>
        <artifactId>jakarta.annotation-api</artifactId>
        <version>2.1.1</version>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.29</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

| Dependency | Purpose |
|-----------|---------|
| `jakarta.servlet-api` | Servlet API. Scope is `provided` because Tomcat already has it. |
| `jakarta.annotation-api` | For annotations like `@WebServlet`, `@WebFilter` |
| `mysql-connector-java` | MySQL JDBC driver. Scope is `runtime` because it's needed only at runtime. |

### 4.9 Creating a Filter in Eclipse (Step-by-Step)

1. Right click on project
2. New → Package → name it `mypack`
3. Right click on `mypack` → New → Filter
4. Enter filter name: `FirstFilter`
5. Click Next
6. You will see "URL pattern" of `FirstFilter` as `/FirstFilter`
7. Click on "Add"
8. Select `MyServ` (the servlet)
9. Click on "Request" (means you want to apply `FirstFilter` on `MyServ`)
10. Click OK

---

## 5. Thread Safety and Servlets

### 5.1 The Problem

- `service()`, `doGet()`, or `doPost()` are always called by **threads**.
- All threads share the **same instance** of the servlet class.
- This means if you have instance variables, multiple threads can access them simultaneously, leading to a **race condition**.

### 5.2 How to Handle Thread Safety

You need to take care of avoiding race condition inside `service()`, `doGet()`, or `doPost()` methods.

#### Approach 1: Synchronized Methods (Not Recommended)

```java
public synchronized void doGet(HttpServletRequest request, HttpServletResponse response) {
    // ...
}
```

**Problem:** Making the entire method synchronized means only **one thread at a time** can execute the method. This **severely degrades performance**.

#### Approach 2: SingleThreadModel (Deprecated)

```java
public class MyServ implements SingleThreadModel
```

`SingleThreadModel` is a **marker interface** which ensures that your servlet will be executed by one thread at a time.

**Status:** This approach is **deprecated**. It is no longer recommended.

**Why deprecated?** It degrades servlet performance because it forces single-threaded execution.

#### Approach 3: Synchronized Block (Recommended) ✅

```java
doGet(HttpServletRequest request, HttpServletResponse response)
{
    synchronized(this)
    {
        // critical code only
    }
}
```

Synchronize **only the critical section** of code (the part that accesses shared resources), not the entire method.

### 5.3 Key Rules for Thread Safety

| Rule | Explanation |
|------|-------------|
| **Avoid member variables** | Try to avoid instance variables inside servlet. Use local variables instead. |
| **Synchronized block** | If you must use member variables, access them inside a `synchronized(this)` block. |
| **request and response are thread-safe** | You need **not worry** about `request` and `response` objects — they are **local to each thread** (each thread gets its own request and response objects). |

---

## 6. Accessing Business Logic (POJO / Java Bean)

### 6.1 Why Separate Business Logic?

If we write business logic inside the servlet:
- **Drawback 1:** Poor **maintenance** — changing business logic requires modifying the servlet
- **Drawback 2:** No **reusability** — the logic cannot be used by other servlets

If we write business logic **separately** (in a POJO class):
- **Advantage 1:** Easy **maintenance** — change business logic without touching the servlet
- **Advantage 2:** **Reusability** — multiple servlets can use the same business logic

### 6.2 What is POJO?

**POJO** stands for **Plain Old Java Object**. It is a simple Java class with no special framework requirements — no need to extend any class or implement any interface.

### 6.3 Method 1: Business Logic in the Same Project (Package)

#### PojoClass.java (in `mypack` package)

```java
package mypack;
public class PojoClass   //  POJO - Plain old java object
{
    public String getMessage()
    {
        return "hello from PojoClass";
    }
}
```

**Explanation:** A simple POJO class in package `mypack` with a method `getMessage()` that returns a string.

#### CallPojoServ.java — Servlet That Uses the POJO

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import mypack.*;
public class CallPojoServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            pw.println("Welcome to CallPojoServ");
            pw.println("<br>"); // generating html dynamically
            PojoClass ref=new PojoClass();
            pw.println(ref.getMessage());
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `import mypack.*;` | Imports all classes from the `mypack` package (where `PojoClass` lives) |
| `PojoClass ref = new PojoClass()` | Creates an instance of the POJO class |
| `pw.println(ref.getMessage())` | Calls the business logic method and prints the result |

#### Execution Flow

1. Client sends GET request to `CallPojoServ`
2. Servlet creates an instance of `PojoClass`
3. Calls `getMessage()` → returns `"hello from PojoClass"`
4. Servlet prints: `"Welcome to CallPojoServ"` and `"hello from PojoClass"`

### 6.4 Method 2: Business Logic from a Different Project (JAR)

**Scenario:** The POJO or Java bean is designed by another developer. How will you use that?

#### PojoClass1.java (in a separate Java project, package `mypack1`)

```java
package mypack1;
public class PojoClass1
{
    public String wish()
    {
        return "All the very best from PojoClass1";
    }
}
```

#### Steps to Use External Business Logic as JAR

1. Create a **separate Java project** (not web project)
2. Create a package `beanpack` (or `mypack1`)
3. Create class `SomeClass` (or `PojoClass1`) with business methods
4. Right-click on the package (`beanpack`) → **Export** → **JAR file**
5. Name it `myjar.jar`, choose a save location
6. In your **web project**, copy `myjar.jar` inside the `lib` folder (usually `WEB-INF/lib`)
7. Now your servlet can import and use the class

#### CallPojoServ1.java — Servlet That Uses JAR-Based POJO

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import mypack1.*;
public class CallPojoServ1 extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            pw.println("Welcome to CallPojoServ1");
            pw.println("<br>"); // generating html dynamically
            PojoClass1 ref=new PojoClass1();
            pw.println(ref.wish());
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

**Important:** Do not forget to copy `myjar.jar` inside the `lib` folder of your web project. Without it, you'll get a `ClassNotFoundException`.

---

## 7. Common Error Page for Servlet/JSP

### 7.1 What is a Common Error Page?

Instead of showing ugly stack traces or default error pages to the user when an exception occurs, you can configure a **common error page** in web.xml that will be displayed for all errors/exceptions.

### 7.2 TrialErrorServ.java — A Servlet with a Bug

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
public class TrialErrorServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)throws ServletException,IOException
    {
        PrintWriter pw=response.getWriter();
        pw.println("Trial Servlet");
        int arr[]=new int[3];
        arr[3]=10;
        pw.println("done");
    }
}
```

#### Line-by-Line Explanation

| Line | Explanation |
|------|-------------|
| `int arr[] = new int[3]` | Creates an array of size 3 (valid indices: 0, 1, 2) |
| `arr[3] = 10` | ⚠️ **ArrayIndexOutOfBoundsException!** Index 3 is out of bounds for an array of size 3 |
| `pw.println("done")` | This line will **never execute** because the exception occurs on the previous line |

**Without error page config:** The browser shows a generic Tomcat error page with a stack trace — ugly and unprofessional.

### 7.3 web.xml — Error Page Configuration

```xml
<error-page>
    <exception-type>java.lang.Exception</exception-type>
    <location>/Err.html</location>
</error-page>
```

#### Explanation

| Element | Explanation |
|---------|-------------|
| `<error-page>` | Defines a custom error page mapping |
| `<exception-type>java.lang.Exception</exception-type>` | Catches **all exceptions** (since `Exception` is the parent of all checked and unchecked exceptions). You can also specify more specific exception types like `java.lang.ArrayIndexOutOfBoundsException`. |
| `<location>/Err.html</location>` | The page to display when the exception occurs. `Err.html` should be placed in the `webapp` folder. |

**Now when `TrialErrorServ` throws an exception:** Instead of a stack trace, the user sees the content of `Err.html` — a clean, user-friendly error page.

---

## 8. JSP — Introduction and Comments

### 8.1 What is JSP?

**JSP (JavaServer Pages)** is a server-side technology that helps create dynamic web content. JSP pages are essentially HTML pages with embedded Java code. The web container converts JSP into a servlet internally.

### 8.2 JSP Comments

There are **two types of comments** in JSP:

#### HTML Comment

```html
<!-- this is html comment -->
```

- This comment is **visible** in the browser's "View Source" — it is sent to the client as part of the HTML response.
- It is **not a secure** way to hide information.

#### JSP Comment

```jsp
<%-- this is jsp comment --%>
```

- This comment is **NOT sent** to the client's browser at all.
- It is **stripped out** during the translation phase (when JSP is converted to servlet).
- It is **secure** — the client cannot see it even in "View Source".

#### Comparison

| Feature | HTML Comment `<!-- -->` | JSP Comment `<%-- --%>` |
|---------|------------------------|-------------------------|
| Visible in browser source? | ✅ Yes | ❌ No |
| Sent to client? | ✅ Yes | ❌ No |
| Security | Not secure | Secure |
| Processed by server? | No (passed through) | Yes (removed during translation) |

### 8.3 Changing JSP Font in Eclipse

To change the font size for JSP files in Eclipse:

1. Go to **Preferences** → **General** → **Appearance** → **Colors and Fonts**
2. Expand the **"Basic"** folder
3. Select **"Text Font"**
4. Change it to whatever size you prefer
5. Save and restart Eclipse

### 8.4 Where Does Eclipse Store Generated Servlet of JSP?

When you write a JSP file, Eclipse/Tomcat internally converts it to a Java servlet. This generated servlet is stored in Eclipse's workspace directory, typically under:

```
<workspace>/.metadata/.plugins/org.eclipse.wst.server.core/tmp0/work/Catalina/localhost/<app-name>/org/apache/jsp/
```

---

## 9. Cluster and Load Balancing

### 9.1 One Servlet Instance Per JVM

In a **distributed web application**, each JVM (on each server or container) instantiates the servlet **only once**. This means there is **one servlet instance per JVM**.

Key points:
- Multiple JVMs can exist in a distributed system
- Each JVM will handle its own incoming requests using its **own servlet instance**
- The servlet instance is **NOT shared** across JVMs — each server has its own copy
- **Load balancing** ensures that requests are distributed across multiple servers, each with its own servlet instance

### 9.2 What is Load Balancing?

Load balancing is a technique where incoming client requests are **distributed across multiple servers** (nodes) to ensure:
- **No single server is overloaded**
- **Better performance** and response time
- **High availability** — if one server goes down, others can handle requests
- **Scalability** — add more servers to handle more load

### 9.3 Web Application Clustering

A cluster is a group of servers (nodes) working together as a single system. In the context of web applications:
- Multiple Tomcat instances run on different servers
- A **load balancer** sits in front of all Tomcat instances
- When a client request comes, the load balancer decides which Tomcat instance should handle it
- Sessions can be **replicated** across the cluster so that if one server fails, another can take over

---

## 10. Debugging Java EE Applications

Debugging in Java EE follows a systematic process:

1. **Set Breakpoints:** Click on the left margin of the line where you want execution to pause. A blue dot appears.
2. **Debug As → Debug on Server:** Instead of "Run As", choose "Debug As" → "Debug on Server".
3. **Step Through:** Use F5 (Step Into), F6 (Step Over), F7 (Step Return) to move through code.
4. **Inspect Variables:** In the Debug perspective, the Variables view shows the current values of all variables.
5. **Watch Expressions:** You can watch specific expressions to see their values change as you step through.

---

## 11. Assignments

### Assignment 1: User Filter

**Requirements:**
- `user.html`: Accept a user name
- `UserServ`: Display the entered user name
- `UserFilter`: Should append "123" to the user name entered AND store it inside `user.txt`. The file should **go on appending** user names as and when `user.html` is run.

### Assignment 2: Number Square (Package in Same Project)

**Requirements:**
- `number1.html`: Accept a number
- `NumberServ1`: Use `NumberPojo1` to get the **square** of the number entered and display it
- `NumberPojo1` should be part of package `numpack1`
- **Manually** create `numpack1` inside the project and access it from `NumberServ1`

### Assignment 3: Number Square (Package via JAR)

**Requirements:**
- `number2.html`: Accept a number
- `NumberServ2`: Use `NumberPojo2` to get the **square** of the number entered and display it
- `NumberPojo2` should be part of package `numpack2`
- Create `numpack2` as a part of a **JAR file** and access it from `NumberServ2`
- Do NOT create `numpack2` folder manually inside `classes` folder

### Assignment 4: Attributes with Forward

**Requirements:**
- `Servlet1`: Retrieve the `loc` from `dept` table, store the locations in an `ArrayList`, store the `ArrayList` inside a **request attribute**, and **forward** the request to `Servlet2`
- `Servlet2`: Retrieve the `ArrayList` from the request attribute and display its contents

---

## 12. Summary — Quick Reference Table

| Topic | Key Takeaway |
|-------|-------------|
| **Load-on-Startup** | Loads servlet when app starts, before any request. Use `<load-on-startup>N</load-on-startup>` in web.xml or `@WebServlet(loadOnStartup=N)` |
| **Welcome Files** | Default pages shown for root URL. Configured via `<welcome-file-list>` in web.xml |
| **Request Filters** | Execute **before** servlet; code logic comes before `chain.doFilter()` |
| **Response Filters** | Execute **after** servlet; `chain.doFilter()` comes first, then filter logic |
| **FilterChain** | Represents the chain of filters + servlet. Last component is always servlet/JSP |
| **chain.doFilter()** | "I'm done, invoke next component" |
| **Attributes vs Parameters** | Attributes = Java objects, set programmatically. Parameters = Strings, set in DD |
| **Request Attributes** | Available only within the same request (forward ✅, redirect ❌) |
| **Session Attributes** | Available till session is alive |
| **Context Attributes** | Available to all servlets/JSPs; die when app stops |
| **Thread Safety** | Use synchronized blocks for critical code only. Avoid instance variables. request/response are thread-safe. |
| **POJO Business Logic** | Separate business logic into POJO classes for maintenance and reusability |
| **Common Error Page** | Configure via `<error-page>` in web.xml to show friendly error pages |
| **JSP Comment** | `<%-- --%>` is secure (not sent to client). `<!-- -->` is visible in view source |
| **One Servlet per JVM** | In distributed apps, each JVM has its own servlet instance |
