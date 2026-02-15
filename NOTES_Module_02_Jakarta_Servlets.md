# MODULE 02: Jakarta Servlets — Web Application Fundamentals

---

## 1. Software Requirements for Jakarta EE

| Software | Version | Purpose |
|----------|---------|---------|
| **Java JDK** | 17 | Core Java platform |
| **Eclipse IDE** | 2023-03 (4.27.0) — Enterprise Java and Web Developers edition | IDE for development |
| **Apache Tomcat** | 10.1 | Web/Application Server |
| **Maven** | 3.9.2 | Build tool and dependency management |
| **Spring Tool Suite (STS)** | 4.18.1 | Spring-specific IDE |

### 1.1 Environment Variables

| Variable | Value |
|----------|-------|
| `path` | `C:\Program Files\Java\jdk-17\bin;D:\apache-tomcat-10.1.8\bin;` |
| `java_home` | `C:\Program Files\Java\jdk-17` |
| `catalina_home` | `D:\apache-tomcat-10.1.8` |
| `classpath` | `D:\apache-tomcat-10.1.8\lib\servlet-api.jar;` |

### 1.2 Verification

After setting the path, open a command prompt and give the `javac` command. Make sure it doesn't give an "unrecognized command" error.

---

## 2. Static Content vs Dynamic Content

### 2.1 Request-Response Model (Static Content)

The browser sends a request and the Web Server sends the response — it returns some **static page** to the client. All clients see the **same page** (static content).

### 2.2 Request-Process-Response Model (Dynamic Content)

When the client sends a request, it is **processed by a software component** (server-side technology) inside the Web Server, and accordingly, the client gets the response. Here, the response is **based on the type of request**. Hence, every client sees a **different type of response**.

---

## 3. What is a Servlet?

### 3.1 Definition

Servlets (and JSP) are **server-side Java technologies** for generating dynamic web content. Since these technologies can be written only in Java, they get all the advantages of the Java language.

### 3.2 Servlet/JSP vs CGI

| Feature | CGI | Servlet/JSP |
|---------|-----|-------------|
| Per request | A **separate process** is created | A **lightweight thread** is created |
| Performance | Slower (heavy processes) | Faster (lightweight threads) |

### 3.3 Servlet API Packages

The Servlet API uses these packages:
- `javax.servlet` (Java EE) / `jakarta.servlet` (Jakarta EE)
- `javax.servlet.http` (Java EE) / `jakarta.servlet.http` (Jakarta EE)

### 3.4 Servlet Hierarchy

```
Servlet (Interface)
    └── GenericServlet (Abstract Class) — to handle any request
            └── HttpServlet (Abstract Class) — to handle only HTTP requests
```

- **GenericServlet** — can handle any type of request.
- **HttpServlet** — handles only HTTP requests. **Nowadays mostly HttpServlet is used.**
- To create a servlet, you need to **derive a class from HttpServlet**.

---

## 4. Servlet Lifecycle

Since a servlet runs inside a **web container** (e.g., Tomcat), it has a lifecycle:

### 4.1 `init()` Method

```java
public void init()
```

- Called **only once** (when the servlet is first loaded).
- Can be used to:
  - Create database connection
  - Lookup remote object or any EJB component

### 4.2 `service()` Method

```java
public void service(HttpServletRequest, HttpServletResponse)
```

- Called **whenever a new request** comes to the servlet.
- It checks whether the request is GET or POST and invokes the appropriate method:
  - GET → calls `doGet()`
  - POST → calls `doPost()`

### 4.3 `doGet()` and `doPost()` Methods

```java
public void doGet(HttpServletRequest, HttpServletResponse)
public void doPost(HttpServletRequest, HttpServletResponse)
```

### 4.4 `destroy()` Method

```java
public void destroy()
```

- Called **only when**:
  - You **shutdown the server**, OR
  - You **undeploy the application**

---

## 5. How Does a Servlet Work?

### 5.1 First Time Execution (11 Steps)

When you access `http://localhost:8080/dac/FirstServ` for the **first time**:

1. Web container opens the **DD (Deployment Descriptor — web.xml)**.
2. It searches the `url-pattern` by the name `/FirstServ`.
3. From `url-pattern`, it finds out the `servlet-name`.
4. From `servlet-name`, it finds out the `servlet-class`.
5. Once it gets the name of the servlet-class, it tries to find the `.class` file in the `classes` folder.
6. It **loads** `FirstServ.class`.
7. It **instantiates** `FirstServ` by invoking its **public no-arg constructor** (using Reflection API).
8. It invokes the **`init()`** method.
9. A **thread** is created or retrieved from the thread pool.
10. **`HttpServletRequest`** and **`HttpServletResponse`** implementations are created.
11. **`service()`** method is called. It checks if request is GET or POST. Since running the servlet directly is a GET request, `service()` calls `doGet()`.

### 5.2 Subsequent Requests (Steps 9, 10, 11 Only)

For subsequent requests (without making changes in source code), **only steps 9, 10, and 11** are performed. The servlet is NOT reloaded or re-instantiated.

### 5.3 Making Changes

Whenever you make changes in servlet source code:
1. Compile the servlet class
2. Save web.xml
3. Refresh the browser

---

## 6. First Servlet — FirstServ.java

### 6.1 Full Original Code

```java
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;

/**
 * Servlet implementation class FirstServ
 */
public class FirstServ extends HttpServlet {
    private static final long serialVersionUID = 1L;

    /**
     * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
     */
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        PrintWriter pw=response.getWriter();
        pw.println("Welcome to first jakarta servlet");
    }

}
```

### 6.2 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| `import jakarta.servlet.*` | Imports Jakarta Servlet API classes (Jakarta EE uses `jakarta.*` instead of `javax.*`). |
| `extends HttpServlet` | The servlet class extends `HttpServlet` to handle HTTP requests. |
| `serialVersionUID = 1L` | Version control for serialization (HttpServlet implements Serializable). |
| `doGet(...)` | Overrides the `doGet()` method to handle HTTP GET requests. |
| `response.getWriter()` | Gets a `PrintWriter` object to write the response back to the client. |
| `pw.println(...)` | Sends the text response to the client's browser. |

---

## 7. GET vs POST Methods of HTML

### 7.1 How HTML-to-Servlet Interaction Works

Request from HTML goes to the servlet; the servlet processes it and sends the response. The request method can be mainly **GET** or **POST**. By default, it is **GET**.

| Feature | GET | POST |
|---------|-----|------|
| Data limit | **Limited** amount of data can be sent | **No limit** on data |
| Visibility | Request parameters **can be seen** on the address bar | Request parameters are **NOT seen** on the address bar |
| Purpose | Mainly used to **get** information from the server | Mainly used to **add** data on the server |

---

## 8. HTML to Servlet Communication

### 8.1 Link.html — GET Request via Hyperlink

```html
<html>
<body>
Inside Link html Page
<br><br>
<a href="http://LAPTOP-DM7E4AA9:8080/myapp2/LinkServ">Go to Link Serv</a>
</body>
</html>
```

**Explanation:** Clicking the link sends a GET request to `LinkServ`.

### 8.2 LinkServ.java — Handling GET Request

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class LinkServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            pw.println("Welcome to Link Servlet");
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

**Key Point:** `response.setContentType("text/html")` — tells the browser that the response is HTML content.

### 8.3 person.html — POST Request via Form

```html
<html>
<body>
<form action="http://LAPTOP-DM7E4AA9:8080/myapp2/PersonServ" method="post">
Enter name: <input type=text name="name"/>
    <br>
Enter age: <input type=text name="age"/>
    <br><br>
<input type=submit>
</form>
</body>
</html>
```

**Explanation:** The form sends data via POST method to `PersonServ`. The `name` attributes of input fields (`name`, `age`) are used as keys to retrieve values in the servlet.

### 8.4 PersonServ.java — Handling POST with Parameters

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class PersonServ extends HttpServlet
{
    public void doPost(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            String name=request.getParameter("name");
            int age=Integer.parseInt(request.getParameter("age").trim());
            pw.println(name+"          "+age);
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

**Key Points:**
- `request.getParameter("name")` — retrieves the value of the form field named `"name"`.
- `request.getParameter("age")` — returns a `String`; must be parsed to `int` using `Integer.parseInt()`.
- `.trim()` — removes any leading/trailing whitespace.

---

## 9. HTML to Servlet to Database Communication

### 9.1 Person1Serv.java — Complete Flow (HTML → Servlet → Database)

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.sql.*;
public class Person1Serv extends HttpServlet
{
    private Connection con;
    public void init()
    {
        try
        {
            Class.forName("com.mysql.cj.jdbc.Driver");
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

### 9.2 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| `private Connection con;` | Connection is an instance variable so it persists across requests. |
| `public void init()` | `init()` is called once; creates the DB connection in `init()` so it's reused for all requests. |
| `Class.forName("com.mysql.cj.jdbc.Driver")` | Loads the MySQL JDBC driver. |
| `con=DriverManager.getConnection(...)` | Establishes a single database connection. |
| `request.getParameter("name")` | Gets the "name" parameter from the HTML form POST request. |
| `Integer.parseInt(request.getParameter("age").trim())` | Gets "age" as String, trims whitespace, converts to int. |
| `con.prepareStatement("insert into person values(?,?)")` | Creates a PreparedStatement with 2 placeholders. |
| `pst.setString(1,name)` / `pst.setInt(2,age)` | Sets the values for the placeholders. |
| `pst.executeUpdate()` | Executes the INSERT statement. |

### 9.3 Execution Flow

1. **Start:** Tomcat loads and instantiates `Person1Serv`.
2. **Initialization:** `init()` runs → DB connection established.
3. **Processing:** User submits form → `doPost()` receives data → inserts into `person` table.
4. **Output:** Success/failure message sent to browser.
5. **Termination:** Connection stays alive for subsequent requests; destroyed when server shuts down.

---

## 10. Accessing JAR Files

### 10.1 Standalone Applications

When you need to access classes from a particular JAR file, you have to **set the classpath**.

### 10.2 Server-Side Applications

When you need to access classes from a particular JAR file, **classpath won't work**. You have to **copy that JAR file inside the `lib` folder** of your application and restart the server.

---

## 11. JDBC Using Properties File in Servlets

### 11.1 myproperty.properties

```properties
driver=com.mysql.cj.jdbc.Driver
url=jdbc:mysql://localhost:3306/mydb
user=root
password=root
```

### 11.2 SingletonCon.java — Connection Provider Using ResourceBundle

```java
package mypack;
import java.sql.Connection;
import java.sql.DriverManager;
import java.util.ResourceBundle;

public class SingletonCon
{
    static Connection con;
    static ResourceBundle rb;
    static
    {
        try {
            rb=ResourceBundle.getBundle("mypack.myproperty");
            Class.forName(rb.getString("driver"));
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
    public static Connection getCon()
    {
        try
        {
            String url,user,password;
            url=rb.getString("url");
            user=rb.getString("user");
            password=rb.getString("password");
         con=DriverManager.getConnection(url,user,password);
        }
        catch(Exception ee)
        {
            System.out.println(ee);
        }
        return con;
    }
}
```

**Key Points:**
- The `static` block loads the driver **once** when the class is first loaded.
- `ResourceBundle.getBundle("mypack.myproperty")` loads the properties file from the `mypack` package.
- `getCon()` creates and returns a new connection each time.
- `SingletonCon.java` and `myproperty.properties` must be inside the `mypack` package.

### 11.3 FourthServ.java — Servlet Using SingletonCon

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.sql.*;
import mypack.*;

public class FourthServ extends HttpServlet
{
    private Connection con;
    public void init()
    {
        try
        {
            con=SingletonCon.getCon();
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }

    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
            pw.println("Using properties");
            pw.println("<br>");
            Statement st=con.createStatement();
            ResultSet rs=st.executeQuery("select * from dept");
            while(rs.next())
            {
                pw.println(rs.getInt(1));
                pw.println(rs.getString(2));
                pw.println(rs.getString(3));
            }
        }
        catch(Exception ee)
        {
            System.out.println(ee);
        }
    }
}
```

---

## 12. Database Connection Pool

### 12.1 Without Connection Pool

```
DriverManager.getConnection  → creates connection from scratch
con.close                    → closes that connection permanently
```

### 12.2 With Connection Pool

```
DataSource ds...             → interface from javax.sql package
ds.getConnection             → retrieves connection from the pool
con.close                    → sends the connection BACK to the pool (does NOT close it)
```

**Key Difference:** With a connection pool, connections are **reused**, not created/destroyed each time. This is much more efficient.

---

## 13. Java EE vs Jakarta EE — DataSource Lookup

### 13.1 Java EE (Old Way)

```java
Context ctx = new InitialContext();
DataSource ds = ctx.lookup("java:/comp/env/mypool");
ds.getConnection();
ds.close();
```

Uses `Context` and `InitialContext` from `javax.naming` package.

### 13.2 Jakarta EE (New Way)

```java
import jakarta.annotation.Resource;

@Resource(lookup="java:/comp/env/mypool")
private DataSource ds;

ds.getConnection();
ds.close();
```

Uses the `@Resource` annotation from `jakarta.annotation` package.

**Maven Dependency:**
```xml
<dependency>
    <groupId>jakarta.annotation</groupId>
    <artifactId>jakarta.annotation-api</artifactId>
    <version>2.1.1</version>
</dependency>
```

---

## 14. DataSource Example — ConPoolServ.java

### 14.1 context.xml Configuration

```xml
<Resource name="mypool" auth="Container"
          type="javax.sql.DataSource" 
driverClassName="com.mysql.cj.jdbc.Driver"
          url="jdbc:mysql://127.0.0.1:3306/servlet_db"
          username="root" password="Kartik@03"/>
```

**Parameters:**
- `name="mypool"` — The JNDI name used to look up this resource.
- `auth="Container"` — The container manages authentication.
- `type="javax.sql.DataSource"` — Specifies the resource type.
- `driverClassName` — The JDBC driver class.
- `url` — The JDBC URL.
- `username` / `password` — Database credentials.

### 14.2 ConPoolServ.java — Full Code

```java
import jakarta.annotation.Resource;
import jakarta.servlet.ServletConfig;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import javax.sql.DataSource;

public class ConPoolServ extends HttpServlet {
    
    private Connection con;
    
    @Resource(lookup="java:/comp/env/mypool")
    private DataSource ds;
    
    private static final long serialVersionUID = 1L;

    public void init(ServletConfig config) throws ServletException {
    }

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        try
        {
            PrintWriter out=response.getWriter();
    out.println("With Connection Pool");
    con=ds.getConnection();
    PreparedStatement pst=con.prepareStatement("select * from dept");
    ResultSet rs=pst.executeQuery();
    while(rs.next())
    {
        out.println(rs.getInt(1)+"\t");
        out.println(rs.getString(2)+"\t");		
        out.println(rs.getString(3));
    }
        con.close();
        }
        catch(Exception ex)
        {
            System.out.println("In Service\t"+ex);
        }
    }
}
```

### 14.3 Key Points

| Concept | Explanation |
|---------|-------------|
| `@Resource(lookup="java:/comp/env/mypool")` | Injects a `DataSource` looked up from JNDI by the container. |
| `ds.getConnection()` | Gets a connection **from the pool** (not created from scratch). |
| `con.close()` | Returns the connection **back to the pool** (does NOT destroy it). |

### 14.4 Setup Instructions

- On making changes in `context.xml`, delete server from Tomcat and add it again.
- `mysql-connector.jar` should be copied in the `lib` folder.

---

## 15. web.xml — Deployment Descriptor

### 15.1 Generated web.xml Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xmlns="https://jakarta.ee/xml/ns/jakartaee" 
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee 
         https://jakarta.ee/xml/ns/jakartaee/web-app_5_0.xsd" 
         id="WebApp_ID" version="5.0">
  <display-name>web_1</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.jsp</welcome-file>
    <welcome-file>default.htm</welcome-file>
  </welcome-file-list>
  <servlet>
    <display-name>ConPoolServ</display-name>
    <servlet-name>ConPoolServ</servlet-name>
    <servlet-class>ConPoolServ</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>ConPoolServ</servlet-name>
    <url-pattern>/ConPoolServ</url-pattern>
  </servlet-mapping>
</web-app>
```

### 15.2 Key Elements

| Element | Purpose |
|---------|---------|
| `<display-name>` | Human-readable name of the web app |
| `<welcome-file-list>` | List of files to serve by default (when no specific resource is requested) |
| `<servlet>` | Maps a servlet name to its class |
| `<servlet-mapping>` | Maps a URL pattern to a servlet name |

---

## 16. Creating a Dynamic Web Project in Eclipse

### 16.1 Steps

1. File → New → Dynamic Web Project → Give a name
2. Set **Dynamic web module version** to **5.0**
3. Right-click on the project → Properties:
   - Project Facet → Java **17**
   - Server → **Apache Tomcat 10.1**

### 16.2 Troubleshooting: "Project cannot be run on any server"

If you get this error:
1. Go to **Project Facet** → check Java version (should be **17**)
2. Web module version should be **5.0**
3. Server → **Apache Tomcat 10.1** should be selected

---

## 17. ResourceBundle and Properties — ConnectionMaker Pattern

### 17.1 ConnectionMaker.java (Alternative to SingletonCon)

```java
package mypack;
import java.sql.Connection;
import java.sql.DriverManager;
import java.util.ResourceBundle;

public class ConnectionMaker 
{
    private static Connection con;
    
    static
    {
        ResourceBundle rb=ResourceBundle.getBundle("mypack.myproperty");
        try 
        {
            Class.forName(rb.getString("driver"));
            con=DriverManager.getConnection(rb.getString("url"),rb.getString("user"),rb.getString("password"));
        } 
        catch (Exception e)
        {
            e.printStackTrace();
        }
    }
    public static Connection getCon()
    {
        return con;
    }
}
```

### 17.2 DeptServ.java — Servlet Using ConnectionMaker with @WebServlet

```java
import java.io.IOException;
import java.io.PrintWriter;
import java.sql.Connection;
import java.sql.PreparedStatement;
import javax.servlet.ServletConfig;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import mypack.ConnectionMaker;

@WebServlet("/DeptServ")
public class DeptServ extends HttpServlet {
    private static final long serialVersionUID = 1L;
    private Connection con;

    public void init(ServletConfig config) throws ServletException {
        con=ConnectionMaker.getCon();
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        int id=Integer.parseInt(request.getParameter("deptno"));
        String name=request.getParameter("dname");
        String loc=request.getParameter("loc");
        try
        {
            PreparedStatement pst=con.prepareStatement("insert into dept values(?,?,?)");
            pst.setInt(1, id);
            pst.setString(2,name);
            pst.setString(3, loc);
            int k=pst.executeUpdate();
            
            PrintWriter pw=response.getWriter();
            if(k>0)
            {
                pw.println("Record inserted");
            }
            else
            {
                pw.println("Unable to insert the record");
            }
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

**Key Point:** `@WebServlet("/DeptServ")` — This annotation replaces the need for `web.xml` servlet mapping. The servlet is automatically mapped to the URL `/DeptServ`.

---

## 18. Assignments

### Assignment 1

Create a table `student` with columns: `rollno`, `name`, `age`, `qualification`. Create `student.html` to accept these from the user. After submit, control should go to `StudentServ1` which will save the information inside the `student` table.

### Assignment 2

Create a table `book` with columns: `id`, `bookname`, `authorname`, `price`. Add 4 records. Write a Servlet `BookServ` which will retrieve all records from the `book` table and display them.

---

*End of Module 02: Jakarta Servlets*
