# MODULE 03: Advanced Servlet Concepts — Init, Parameters, Redirect/Forward, Include & Session Management

---

## 1. Servlet init() Method — Deep Dive

### 1.1 Two Forms of init()

There are **two init() methods** in HttpServlet:

```java
public void init()                          // No-arg version
public void init(ServletConfig config)      // Parameterized version
```

### 1.2 How the Container Calls init()

1. Web Container, **before invoking init**, creates `ServletConfig` and stores any init parameters set inside it.
2. Container invokes `init(ServletConfig config)` of HttpServlet by passing `ServletConfig` implementation.
3. HttpServlet's `init(ServletConfig config)` internally invokes the no-arg `init()` method.

### 1.3 Critical Rule: super.init(config)

Inside Eclipse, if init is generated as:

```java
public void init(ServletConfig config) throws ServletException {
    super.init(config);  // THIS IS MUST
}
```

If you don't want to invoke `super.init(config)`, then define init as:

```java
public void init() {}
```

### 1.4 Five InitTest Examples

#### web.xml Configuration (All 5 Servlets)

```xml
<context-param>
    <param-name>database</param-name>
    <param-value>MySql5</param-value>
</context-param>

<servlet>
    <servlet-name>InitTest1</servlet-name>
    <servlet-class>InitTest1</servlet-class>
    <init-param>
        <param-name>user</param-name>
        <param-value>root</param-value>
    </init-param>
</servlet>
<servlet-mapping>
    <servlet-name>InitTest1</servlet-name>
    <url-pattern>/IT1</url-pattern>
</servlet-mapping>
<!-- Similar entries for InitTest2 through InitTest5 with /IT2 through /IT5 -->
```

---

#### InitTest1.java — Without Overriding init()

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
public class InitTest1 extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)throws ServletException,IOException
    {
        PrintWriter pw=response.getWriter();
        pw.println("Without overriding init");
        pw.println("Config parameter value  "+getServletConfig().getInitParameter("user"));
        pw.println("<br>");
        pw.println("Context parameter value   "+getServletContext().getInitParameter("database"));
    }
}
```

**Result:** Works perfectly. Both config and context parameters are accessible because HttpServlet's default `init(ServletConfig config)` stores the config object properly.

---

#### InitTest2.java — Overriding init() (No-arg)

```java
public class InitTest2 extends HttpServlet
{
    public void init()
    {
        System.out.println("inside init() method");
    }
    
    public void doGet(HttpServletRequest request,HttpServletResponse response)throws ServletException,IOException
    {
        PrintWriter pw=response.getWriter();
        pw.println("Overriding init()");
        pw.println("Config parameter value  "+getServletConfig().getInitParameter("user"));
        pw.println("Context parameter value   "+getServletContext().getInitParameter("database"));
    }
}
```

**Result:** Works perfectly. The no-arg `init()` is called by HttpServlet's `init(ServletConfig)`. Since we didn't override `init(ServletConfig)`, the parent stores the config object normally.

---

#### InitTest3.java — Overriding init(ServletConfig) WITHOUT super.init(conf) ⚠️

```java
public class InitTest3 extends HttpServlet
{
    public void init(ServletConfig conf)
    {
        System.out.println("inside init(ServletConfig conf) method");
    }
    
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
        PrintWriter pw=response.getWriter();
        pw.println("Overriding init(ServletConfig conf)");
        /* NullPointerException for following 2 statements*/
        pw.println("Config parameter value  "+getServletConfig().getInitParameter("user"));
        pw.println("Context parameter value   "+getServletContext().getInitParameter("database"));
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

**Result:** ⚠️ **NullPointerException!** Since we overrode `init(ServletConfig conf)` without calling `super.init(conf)`, the parent class never stores the `ServletConfig`. So `getServletConfig()` returns **null**.

---

#### InitTest4.java — Overriding init(ServletConfig) WITH super.init(conf) ✅

```java
public class InitTest4 extends HttpServlet
{
    public void init(ServletConfig conf)throws ServletException
    {
        super.init(conf);
        System.out.println("inside init(ServletConfig conf) method");
    }
    
    public void doGet(HttpServletRequest request,HttpServletResponse response)throws ServletException,IOException
    {
        PrintWriter pw=response.getWriter();
        pw.println("Overriding init(ServletConfig conf) and invoking parent init(ServletConfig conf)");
        /* No Problem for following 2 statements*/
        pw.println("Config parameter value  "+getServletConfig().getInitParameter("user"));
        pw.println("Context parameter value   "+getServletContext().getInitParameter("database"));
    }
}
```

**Result:** ✅ Works perfectly. `super.init(conf)` stores the config in the parent class.

---

#### InitTest5.java — Overriding init(ServletConfig) + Saving conf Manually

```java
public class InitTest5 extends HttpServlet
{
    private ServletConfig conf;
    public void init(ServletConfig conf)throws ServletException
    {
        this.conf=conf;
        System.out.println("inside init(ServletConfig conf) method");
    }
    
    public void doGet(HttpServletRequest request,HttpServletResponse response)throws ServletException,IOException
    {
        PrintWriter pw=response.getWriter();
        pw.println("<html><body>");
        pw.println("Overriding init(ServletConfig conf) <br> not invoking parent init(ServletConfig conf) <br> but saving conf for init and context parameter<br>");
        pw.println("Config parameter value  "+conf.getInitParameter("user")+"<br>");
        pw.println("Context parameter value   "+conf.getServletContext().getInitParameter("database"));
        pw.println("</body></html>");		
    }
}
```

**Result:** ✅ Works. Instead of calling `super.init(conf)`, we manually save the `conf` reference and use it directly via `conf.getInitParameter()` and `conf.getServletContext()`.

### 1.5 Constructor vs init() — Which is Better?

When writing a servlet, for defining one-time activity you have 2 options: **constructor** and **init(ServletConfig)**.

**Answer: init() is better**, because inside the constructor, `ServletConfig` is **not available**. The container creates `ServletConfig` AFTER the constructor is called.

---

## 2. Servlet Parameters — Types and Usage

### 2.1 Three Types of Parameters

Parameters are used to send information to the servlet.

| Type | Scope | Set In | Read Using |
|------|-------|--------|------------|
| **Request** | Limited to a particular request | Automatically set in request | `request.getParameter()` |
| **Init / Config** | Shared by all requests to a **particular servlet** | DD (web.xml) using `<init-param>` | `getServletConfig().getInitParameter()` |
| **Context** | Shared by **all servlets** in a particular context | DD (web.xml) using `<context-param>` | `getServletContext().getInitParameter()` |

### 2.2 ServletConfig vs ServletContext

| Feature | ServletConfig | ServletContext |
|---------|---------------|----------------|
| Scope | **One per servlet** | **One per web app** |
| Purpose | Read init/config parameter values | Read context parameter values |
| Access | `getServletConfig()` | `getServletContext()` |

### 2.3 ReadParamServ1.java — Reading Config and Context Parameters

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class ReadParamServ1 extends HttpServlet
{
    @Override
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.setContentType("text/html");
            PrintWriter pw=response.getWriter();
String value=getServletConfig().getInitParameter("file");
            pw.println(value);
String value1=getServletContext().getInitParameter("driver");
            pw.println("<br>"+value1);
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

---

## 3. Redirect and Forward

### 3.1 When Is It Needed?

Normally, when a request goes to a web component (servlet/JSP), it processes the request. But **what if one web component is not sufficient?** — if it is not able to process the request or can only process it partially. In this scenario, we need another web component to complete the job. This can be achieved by **redirect** or **forward**.

### 3.2 Redirect

The client request goes to `RedirectingServ`. That servlet recommends the client to go for another servlet (`RedirectedServ`). Based on this recommendation, the **client issues a fresh request** to `RedirectedServ`.

#### RedirectingServ.java

```java
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.*;
public class RedirectingServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            response.sendRedirect("RedirectedServ");
        }
        catch(Exception ee)
        {
            System.out.println("in forwarding"+ee);
        }
    }
}
```

#### RedirectedServ.java

```java
public class RedirectedServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            PrintWriter pw=response.getWriter();
            pw.println("In RedirectedServlet");
        }
        catch(Exception ee)
        {
            System.out.println("in forwarding"+ee);
        }
    }
}
```

### 3.3 Forward

The client request goes to `ForwardingServ`. That servlet forwards the **same request** to `ForwardedServ`.

#### ForwardingServ.java

```java
public class ForwardingServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            RequestDispatcher rd=request.getRequestDispatcher("ForwardedServ");
            rd.forward(request,response);
        }
        catch(Exception ee)
        {
            System.out.println("in forwarding"+ee);
        }
    }
}
```

#### ForwardedServ.java

```java
public class ForwardedServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            PrintWriter pw=response.getWriter();
            pw.println("In ForwardedServlet");
        }
        catch(Exception ee)
        {
            System.out.println("in forwarding"+ee);
        }
    }
}
```

### 3.4 Comparative Study: Redirect vs Forward

| Feature | Redirect | Forward |
|---------|----------|---------|
| Scope | **Can go beyond** the web container (e.g., www.gmail.com) | **Within** the web container only |
| Speed | **Slower** (new request cycle) | **Faster** than redirect |
| Client awareness | Client **clearly knows** who gives the final response | Client thinks **first servlet** sent the response |
| Request | **Different** requests | **Same** request |

### 3.5 Cross-Context Forwarding (ForwardingServ1.java)

To forward to a servlet in a **different context** (different web application):

**Step 1:** Open `context.xml` and set:
```xml
<Context crossContext="true">
```
Restart Tomcat.

**Step 2:** Code:

```java
public class ForwardingServ1 extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            ServletContext context=getServletContext();  
            ServletContext context1=context.getContext("/myapp1");
            RequestDispatcher rd=context1.getRequestDispatcher("/FirstServ"); 
            rd.forward(request,response);
        }
        catch(Exception ee)
        {
            System.out.println("in forwarding"+ee);
        }
    }
}
```

### 3.6 request.getRequestDispatcher() vs context.getRequestDispatcher()

| Method | Scope |
|--------|-------|
| `request.getRequestDispatcher()` | **Cannot go beyond context** (same web app only) |
| `context.getRequestDispatcher()` | **Can go beyond context** (different web app). Path must start with `/` |

---

## 4. Include Response

The `include()` method allows a servlet to **include** the output of another servlet within its own response. Unlike forward, control **comes back** to the original servlet after the included servlet finishes.

### 4.1 IncluderServ.java

```java
public class IncluderServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            PrintWriter pw=response.getWriter();
            pw.println("<b>this is a main servlet</b><br>");
            RequestDispatcher rd=request.getRequestDispatcher("IncludedServ");
            rd.include(request,response);
            pw.println("<b>coming back to main servlet</b>");
        }
        catch(Exception ee)
        {
            System.out.println(ee);
        }
    }
}
```

### 4.2 IncludedServ.java

```java
public class IncludedServ extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            PrintWriter pw=response.getWriter();
            pw.println("<i><u>inside included  servlet</i></u><br>");
        }
        catch(Exception ee)
        {
            System.out.println(ee);
        }
    }
}
```

**Output Flow:**
1. `"this is a main servlet"` (from IncluderServ)
2. `"inside included servlet"` (from IncludedServ — included)
3. `"coming back to main servlet"` (back to IncluderServ)

---

## 5. Making HTTP Stateful — Session Management

### 5.1 The Problem

HTTP is a **stateless protocol**. When a client requests a web resource, and then requests again (or requests another web resource), for the container it is a **different client altogether**. The container does not remember the client after the response is given.

In practical scenarios (e.g., shopping cart), the container **should remember** the client. This is called **making HTTP stateful**.

### 5.2 Four Techniques

| # | Technique | Summary |
|---|-----------|---------|
| a | **Hidden Fields** | Data stored as hidden form fields |
| b | **Custom Cookies** | Data stored as cookies in client browser |
| c | **HttpSession** | Data stored in server-side session object |
| d | **URL Rewriting** | Session ID appended to URLs |

---

## 6. Hidden Fields

### 6.1 How It Works

`log.html` accepts name and age from user. Control is passed to `HiddenServ1` which collects those values, stores them in **hidden fields**, and passes them to `HiddenServ2` servlet.

### 6.2 log.html

```html
<html>
<body>
<form action="HiddenServ1" method="post">
Enter name:<input type=text name="name">
<br><br>
Enter age:<input type=text name="age">
<br><br>
<input type=submit>
</form>
</body>
</html>
```

### 6.3 HiddenServ1.java

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
public class HiddenServ1 extends HttpServlet
{
    public void doPost(HttpServletRequest request,HttpServletResponse response)throws ServletException,IOException
    {
        PrintWriter pw=response.getWriter();
        String str1=request.getParameter("name");
        String str2=request.getParameter("age");
        pw.println("<html><body><form action=HiddenServ2 method=post>");
        pw.println("<input type=hidden name=a1 value="+str1+">");
        pw.println("<input type=hidden name=a2 value="+str2+">");
        pw.println("<input type=submit value=done>");
        pw.println("</form></body></html>");
    }
}
```

### 6.4 HiddenServ2.java

```java
public class HiddenServ2 extends HttpServlet
{
    public void doPost(HttpServletRequest request,HttpServletResponse response)throws ServletException,IOException
    {
        PrintWriter pw=response.getWriter();
        pw.println(request.getParameter("a1"));
        pw.println(request.getParameter("a2"));
    }
}
```

---

## 7. Custom Cookies

### 7.1 Cookie Concept

- Cookies are used to **store information**.
- They can store **only textual information** (no Java objects).
- Cookies can be **rejected** by the client browser (risk).
- Cookies are always **added inside response** and **retrieved from request**.

### 7.2 Drawbacks of Custom Cookies

- Can store **only textual data**, not Java objects.
- Can be **disabled on client side**.

### 7.3 CustomCookieServ.java

```java
import jakarta.servlet.ServletException;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;

public class CustomCookieServ extends HttpServlet {
    private static final long serialVersionUID = 1L;

    public void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        
        PrintWriter out=response.getWriter();
        Cookie[] cookielist=request.getCookies();
        String user=null;
        String responsestring=null;
        if(cookielist !=null)
        {
            for(int x=0;x<cookielist.length;x++)
            {
                String name=cookielist[x].getName();
                String age=cookielist[x].getValue();
                out.println(name+"     "+age);
            }
        }
        else
        {
        Cookie c=new Cookie("Scott","420");
    //  c.setMaxAge(120);
            response.addCookie(c);
            responsestring=new String("Welcome to our site,  "+"we have created a session for you ");
        out.println("<html>");
        out.println("<head><title>CookieServlet</title></head>");
        out.println("<body>");
        out.println(responsestring);
        }
        out.close();
    }
}
```

**Execution Flow:**
1. **First visit:** No cookies exist → `cookielist` is null → creates a new cookie `("Scott","420")`, adds it to response.
2. **Subsequent visits:** Cookie comes with request → iterates through cookies and prints their name-value pairs.

**Key API:**
- `new Cookie(name, value)` — creates a cookie
- `response.addCookie(c)` — sends cookie to client
- `request.getCookies()` — retrieves cookies from request
- `c.setMaxAge(120)` — sets cookie expiry in **seconds** (commented out in example)

---

## 8. HttpSession

### 8.1 What is HttpSession?

`HttpSession` is an **interface** from the `http` package. It is the most commonly used mechanism for maintaining session state.

### 8.2 How to Use HttpSession

| Operation | Code | Behavior |
|-----------|------|----------|
| **Create or retrieve** | `HttpSession session = request.getSession()` or `request.getSession(true)` | Creates new session if not exists; retrieves existing if exists |
| **Retrieve only** | `HttpSession session = request.getSession(false)` | Retrieves existing session only; returns **null** if no session |
| **Check if new** | `session.isNew()` | Returns `true` if new, `false` otherwise |
| **Store data** | `session.setAttribute(String name, Object value)` | Stores an object in the session |
| **Retrieve data** | `session.getAttribute(String name)` | Retrieves an object from the session |
| **Invalidate** | `session.invalidate()` | Destroys the session |

### 8.3 Internal Mechanism — Session Creation

When session is NOT there and you call `request.getSession()`:

1. Container **creates** session object
2. **Stores** attribute(s)
3. **Generates** unique session ID
4. **Creates** cookie (named `JSESSIONID`)
5. **Stores** session ID inside cookie
6. **Adds** cookie inside response

### 8.4 Internal Mechanism — Session Retrieval

When you call `request.getSession(false)`:

1. Container **retrieves** cookie from request
2. **Retrieves** session ID from cookie
3. **Tries to match** session ID with session object on server
   - If it matches → **returns** session object
   - If not → **returns null**

### 8.5 SessionServ1.java — Creating a Session

```java
public class SessionServ1 extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
        HttpSession session=request.getSession();
        session.setAttribute("book","Complete_Reference");
        PrintWriter pw=response.getWriter();
        pw.println("session created");
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

### 8.6 SessionServ2.java — Retrieving from Session

```java
public class SessionServ2 extends HttpServlet
{
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
        PrintWriter pw=response.getWriter();
        HttpSession session=request.getSession(false);
        if(session!=null)
        {
            pw.println(session.getAttribute("book"));
        }
        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }
    }
}
```

### 8.7 Session Invalidation — SessionDemo.java

```java
public class SessionDemo extends HttpServlet
{
    int cnt=0;
    public void doGet(HttpServletRequest request,HttpServletResponse response)
    {
        try
        {
            cnt++;
            PrintWriter pw=response.getWriter();
            HttpSession session=request.getSession();
            if(session.isNew())
            {
                pw.println("it is new");
            }
            else
            {
                pw.println("it is not new");
            }
            if(cnt>4)
            {
                session.invalidate();
                cnt=0;
            }
        }
        catch(Exception ee)
        {
            System.out.println(ee);
        }
    }
}
```

**Behavior:** After 4 requests, the session is invalidated. The next request creates a new session.

### 8.8 Controlling Session Timeout

**Through code (seconds):**
```java
setMaxInactiveInterval(300);   // 300 seconds = 5 minutes
```

**Through web.xml (minutes):**
```xml
<session-config>
    <session-timeout>8</session-timeout>   <!-- 8 minutes -->
</session-config>
```

### 8.9 Shopping Cart Session Demo

**Problem Statement:** `Prod.html` displays product names using checkboxes with a submit button "Add_to_Cart". On submit, control goes to `CartServ` which retrieves all selected products, stores them in an `ArrayList`, and stores the `ArrayList` inside the session. User then calls `ViewServ` to retrieve and display all purchased items.

**How to use checkbox in servlet:**

HTML side (dynamically generated):
```java
while(rs.next())
{
    pw.println("<input type=checkbox name=ch value="+rs.getString(1)+">"+rs.getString(1)+"<br/>");
}
```

Servlet side (retrieving selected checkboxes):
```java
arr = req.getParameterValues("ch");
```

---

## 9. URL Rewriting

### 9.1 What is URL Rewriting?

URL Rewriting is a technique where the **session ID** is added at the end of the URL.

### 9.2 Why is it Required?

It's required when the **client does not accept cookies**. Because in that case, the session ID cannot come through cookies — it will come through the URL instead.

### 9.3 How Does It Work?

When we use:
```java
out.println("<a href=\"" + res.encodeURL("Second") + "\">click Go to second servlet</a>");
```

The container will **not only** add session ID to the cookie but **also append it** at the end of the URL.

Example URL:
```
http://localhost:8080/myapp2/Second;jsessionid=4721261C3AF63C8625475DD090A7CC5A
```

When the user clicks that "enhanced" link, the request goes to the container with that extra bit. The container strips off the extra part (`jsessionid=...`) and uses it to find the matching session.

**URL Rewriting ensures session mechanism always works** regardless of whether the client browser accepts or rejects cookies.

### 9.4 First.java — URL Rewriting Example

```java
import java.io.*;
import javax.servlet.http.*;
import javax.servlet.*;
public class First extends HttpServlet
{
    public void doGet(HttpServletRequest req,HttpServletResponse res)throws ServletException,IOException
    {
        HttpSession s=req.getSession();
        PrintWriter out=res.getWriter();
        
        s.setAttribute("gender","male");
        out.println("<html><body>");
        out.println("<a href=\"" +res.encodeURL("Second")+ "\">click me for second</a>");
        out.println("</body></html>");
    }
}
```

### 9.5 Second.java — Receiving URL-Rewritten Session

```java
public class Second extends HttpServlet
{
    public void doGet(HttpServletRequest req,HttpServletResponse res)throws ServletException,IOException
    {
        PrintWriter pw=res.getWriter();
        pw.println("i am second");
                
        HttpSession session=req.getSession(false);
        if(session!=null)
        {
            pw.println(session.getAttribute("gender"));
        }
        else
        {
            pw.println("session does not exists");
        }
    }
}
```

### 9.6 Pros and Cons of URL Rewriting

| Advantages | Disadvantages |
|------------|---------------|
| **Browser independent** — works even if cookies are disabled | **Less secure** than cookies |
| **Easy to debug** — parameters visible in URL | **Generates more network traffic** |
| | **Works only with links** |

---

## 10. Assignments

### Assignment 1: Login / Registration System

**Welcome page — Home.html** will have 2 links:
- New User → `Register.html` (accepts: name, address, email, login, password) → submit → `RegisterServ` (init + doPost) → saves to `register` table
- Login → `Login.html` (accepts: login name, password) → submit → `LoginServ` (init + doGet) → searches in `register` table → if found: forward to `success.html`; if not found: forward to `fail.html` (with Retry link → Home.html)
- **Admin.html** → "View All Users" link → `ViewServ` (init + doGet) → displays all registered users

### Assignment 2: Student Management (using Connection Pool)

Create table `student` (rollno, name, age, qualification). Create `student.html` to accept data. `StudentServ1` saves it.

### Assignment 3: Book Display (using Connection Pool)

Create table `book` (id, bookname, authorname, price). Add 4 records. `BookServ` retrieves and displays all records.

### Assignment 4: Init Parameter Reading

Write a Servlet to read init parameter `[coder = Sachin]` and context parameter `[group = evengers]`.

### Assignment 5: Context Parameter Reading

Write a servlet to read context parameter `[group = evengers]`.

---

*End of Module 03: Advanced Servlet Concepts*
