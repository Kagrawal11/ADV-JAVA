# MODULE 05: JSP Attributes, Expression Language (EL), Standard Actions & JSTL

---

## 1. JSP Page Directive — Additional Attributes

### 1.1 errorPage and isErrorPage

These are two attributes of the JSP `page` directive used for error handling.

| Attribute | Purpose | Default |
|-----------|---------|---------|
| `errorPage` | Used to **inform the web container** about the error page to use for this JSP | None |
| `isErrorPage` | Used to **mark a JSP as an error page** | `false` |

**Key Rule:** `isErrorPage` is `false` by default — meaning a JSP page is **not** an error page by default. To make a JSP an error page, you must set `isErrorPage="true"`.

**Important:** The `exception` implicit object can be accessed **only inside an error JSP** (where `isErrorPage="true"`).

**Example usage:**

```jsp
<%-- In normal JSP page --%>
<%@page errorPage="ErrorHandler.jsp"%>

<%-- In ErrorHandler.jsp --%>
<%@page isErrorPage="true"%>
The error is: <%= exception.getMessage() %>
```

### 1.2 isThreadSafe

One of the attributes of the `page` directive is `isThreadSafe`.

| Value | Meaning |
|-------|---------|
| `true` (default) | The generated servlet is thread-safe. Multiple threads can access it simultaneously. |
| `false` | The generated servlet is **NOT** thread-safe. The web container will make the generated servlet implement `SingleThreadModel`. |

```jsp
<%@page isThreadSafe="false"%>
```

**What is SingleThreadModel?** Initially, when a programmer didn't want a servlet accessible from multiple threads, he would make his servlet implement `SingleThreadModel` (a marker interface). **But now this interface has become obsolete/deprecated.**

---

## 2. JSP Attributes (Scopes)

### 2.1 Four Scopes in JSP

There are **4 scopes (or attributes)** in JSP:

| Scope/Attribute | Implicit Object | Lifetime | Description |
|----------------|-----------------|----------|-------------|
| **page** | `pageContext` | Current JSP page only | Available only within the current page. Dies when the page finishes processing. |
| **request** | `request` | Till the request is complete | Available throughout the current request (survives `forward`, dies on `redirect`). |
| **session** | `session` | Till the session is alive | Available across multiple requests from the same browser session. Dies when session expires or browser closes. |
| **application** | `application` | Till the server is running | Available to ALL JSPs/servlets of the web application. Dies when the server stops. |

### 2.2 Attribute Behavior Trials

#### Trial 1 & 2: Page Scope

```jsp
<%-- trial1.jsp --%>
<% pageContext.setAttribute("module","java"); %>
<%= pageContext.getAttribute("module") %>
```

```jsp
<%-- trial2.jsp --%>
<%= pageContext.getAttribute("module") %>
```

**Steps:** Run `trial1.jsp` → output: `java`. Then run `trial2.jsp` → output: `null`.

**Why?** Page scope is limited to the **current page only**. When you go to another page, the attribute is gone.

#### Trial 3 & 4: Request Scope — Separate Requests

```jsp
<%-- trial3.jsp --%>
<% request.setAttribute("uname","abc"); %>
<%= request.getAttribute("uname") %>
```

```jsp
<%-- trial4.jsp --%>
<%= request.getAttribute("uname") %>
```

**Steps:** Run `trial3.jsp` → output: `abc`. Then run `trial4.jsp` → output: `null`.

**Why?** Request scope is limited to the **current request**. When you open `trial4.jsp` separately, it's a new request.

#### Trial 5 & 6: Request Scope — Forward (Same Request)

```jsp
<%-- trial5.jsp --%>
<% request.setAttribute("user","admin"); %>
<jsp:forward page="trial6.jsp"/>
```

```jsp
<%-- trial6.jsp --%>
<%= request.getAttribute("user") %>
```

**Steps:** Run `trial5.jsp` → output: `admin` ✅

**Why?** Forward keeps the **same request**, so the attribute set in `trial5.jsp` is available in `trial6.jsp`.

#### Trial 7 & 8: Session Scope

```jsp
<%-- trial7.jsp --%>
<% session.setAttribute("course","dac"); %>
<%= session.getAttribute("course") %>
```

```jsp
<%-- trial8.jsp --%>
<%= session.getAttribute("course") %>
```

**Steps:**
- Run `trial7.jsp` → output: `dac`. Run `trial8.jsp` → output: `dac` ✅
- **Close the browser** and open a new window → Run `trial8.jsp` → output: `null`

**Why?** Session attributes persist across requests **within the same browser session**. Closing the browser ends the session.

#### Trial 9 & 10: Application Scope

```jsp
<%-- trial9.jsp --%>
<% application.setAttribute("server","apache"); %>
<%= application.getAttribute("server") %>
```

```jsp
<%-- trial10.jsp --%>
<%= application.getAttribute("server") %>
```

**Steps:**
- Run `trial9.jsp`, then `trial10.jsp` → output: `apache` ✅
- Close the browser, run `trial10.jsp` directly → **still** output: `apache` ✅
- **Stop the server**, run `trial10.jsp` → output: `null`

**Why?** Application attributes persist across ALL sessions and ALL browsers. They only die when the **server stops**.

---

## 3. Expression Language (EL)

### 3.1 What is EL?

**Expression Language (EL)** is required to get values from various attributes as well as parameters. It is **null-friendly** — if it encounters `null`, it will **NOT throw NullPointerException**. Instead, it simply displays nothing (empty string).

### 3.2 Syntax

```
${expression}
```

### 3.3 EL Implicit Objects

EL provides various implicit objects. **All EL implicit objects are implicitly Maps.**

| Implicit Object | Purpose |
|-----------------|---------|
| `pageScope` | Read **page** attributes |
| `requestScope` | Read **request** attributes |
| `sessionScope` | Read **session** attributes |
| `applicationScope` | Read **context/application** attributes |
| `param` | Read **request parameters** (single value) |
| `paramValues` | Read request parameters returning **more than one value** |
| `cookie` | Read **cookies** |
| `initParam` | Read **context parameters** (from web.xml) |

### 3.4 Important Note

If EL doesn't give you the expected output, add the following line inside each JSP page:

```jsp
<%@page isELIgnored="false"%>
```

### 3.5 el_1.jsp — Accessing All 4 Scopes via EL

```jsp
<%pageContext.setAttribute("one","PAGE");%>
<%request.setAttribute("two","REQUEST");%>
<%session.setAttribute("three","SESSION");%>
<%application.setAttribute("four","APPLICATION");%>

<%=pageContext.getAttribute("one")%>
<br>
${pageScope.one}
<br>
${one}
<br>

<%=request.getAttribute("two")%>
<br>
${requestScope.two}
<br>
${two}
<br>

<%=session.getAttribute("three")%>
<br>
${sessionScope.three}
<br>
${three}
<br>

<%=application.getAttribute("four")%>
<br>
${applicationScope.four}
<br>
${four}
<br>
```

#### Explanation

This JSP demonstrates **three ways** to access each scope's attribute:

1. **Scriptlet expression tag:** `<%= request.getAttribute("two") %>` — old Java way
2. **EL with scope prefix:** `${requestScope.two}` — explicit scope
3. **EL without scope prefix:** `${two}` — EL searches **all scopes** in order: page → request → session → application

**Output:** Each line prints the same value. For example, all three ways of accessing `"two"` will print `REQUEST`.

### 3.6 el_2.jsp — Reading Request Parameters with EL

```jsp
the parameter value is
<br>
<%=request.getParameter("sub")%>
<br>
${param.sub}
<br>
```

**Usage:** Call this JSP with `el_2.jsp?sub=Mathematics`

**Output:**
```
the parameter value is
Mathematics
Mathematics
```

`${param.sub}` is equivalent to `request.getParameter("sub")`.

### 3.7 el_3.jsp — Reading Cookies with EL

```jsp
this is with cookie
<%
Cookie c=new Cookie("player","rahul");
response.addCookie(c);
%>

<br>
the value of cookie implicit object ie. map is
${cookie.player}

<br>
the value  of cookie is
${cookie.player.value}

<br>
the name of cookie is
${cookie.player.name}
```

#### Explanation

| Expression | Returns |
|-----------|---------|
| `${cookie.player}` | Returns the **Cookie object** itself (shows something like `javax.servlet.http.Cookie@...`) |
| `${cookie.player.value}` | Returns the cookie's **value**: `rahul` |
| `${cookie.player.name}` | Returns the cookie's **name**: `player` |

### 3.8 el_4.jsp + callEL4.html — Reading Multiple Parameter Values

**callEL4.html:**

```html
<form action="el_4.jsp">
<select name="animals" size="3" multiple>
<option value="TIGER">Tiger</option>
<option value="ELEPHANT"> Elephant</option>
<option value="LION">Lion</option>
</select>
<input type="submit" value="Search">
</form>
```

**el_4.jsp:**

```jsp
the value are
${paramValues.animals[0]}
${paramValues.animals[1]}
```

#### Explanation

- `paramValues` returns a **Map** where each key maps to an **array** of values.
- `${paramValues.animals[0]}` — first selected value
- `${paramValues.animals[1]}` — second selected value

---

## 4. Standard Actions in JSP

### 4.1 What are Standard Actions?

Standard Actions are **XML-based tags** provided by JSP that perform common tasks without writing Java code. They use the `jsp:` prefix.

### 4.2 jsp:forward — Forwarding from JSP

#### Basic Forward (Forwarding.jsp → Forwarded.jsp)

```jsp
<%-- Forwarding.jsp --%>
<jsp:forward page="Forwarded.jsp"/>
```

```jsp
<%-- Forwarded.jsp --%>
Welcome to Forwarded page
```

**Can also forward to a Servlet:**

```jsp
<jsp:forward page="ForwardedServ"/>
```

#### Forward with Parameters (Forwarding_1.jsp → Forwarded_1.jsp)

```jsp
<%-- Forwarding_1.jsp --%>
<jsp:forward page="Forwarded_1.jsp">
    <jsp:param name="user" value="admin"/>
</jsp:forward>
```

```jsp
<%-- Forwarded_1.jsp --%>
Inside Forwarded_1 page
<br>
<%=request.getParameter("user")%>
```

**Output:** `Inside Forwarded_1 page` followed by `admin`.

`<jsp:param>` sends a parameter along with the forward. It can be retrieved using `request.getParameter()` in the forwarded page.

### 4.3 jsp:include — Including Response of Another JSP

```jsp
<%-- Includer.jsp --%>
Inside main jsp page <br>
<jsp:include page="Included.jsp"/>
Back to main jsp page
```

```jsp
<%-- Included.jsp --%>
<b><i><u> Inside Included jsp page </b></i></u>
<br>
```

**Output:**
```
Inside main jsp page
Inside Included jsp page
Back to main jsp page
```

### 4.4 Include Directive vs Include Standard Action

| Feature | Include Directive (`<%@include%>`) | Include Standard Action (`<jsp:include>`) |
|---------|-----------------------------------|------------------------------------------|
| **When** | At **translation time** (when JSP is converted to Java) | At **request time** |
| **What** | Includes the **content** (source code) of the other page | Includes the **response** (output) of the other JSP |
| **Type** | Static include | Dynamic include |

### 4.5 jsp:useBean — Accessing POJO from JSP

#### What is useBean?

`useBean` standard action is used to invoke or access a **POJO class** (or JavaBean) from a JSP **without writing Java code**.

**Why useBean?** Even though you can access POJO using Java code inside JSP, it is **not recommended** to use Java code inside JSP. JSP should contain **only tags**, not Java code. `useBean` provides a tag-based mechanism to instantiate POJO and invoke its methods.

#### Syntax

```jsp
<jsp:useBean id="referenceVariable" scope="page|request|session|application" class="packageName.ClassName"/>
```

| Attribute | Meaning |
|-----------|---------|
| `id` | Reference name for the created object |
| `class` | Fully qualified class name (must be in a package) |
| `scope` | Scope of the object (optional, default is `page`) |

#### How Does useBean Work?

When the container encounters `<jsp:useBean id="ob1" class="beanpack.MyClass"/>`:

1. It searches for `MyClass.class` inside `beanpack`
2. If found, it **loads** the class
3. **Instantiates** the class using the no-arg constructor
4. The instance is referred by the `ob1` reference

#### Scope in useBean

```jsp
<jsp:useBean id="ob1" class="beanpack.MyClass"/>
```
is the same as:
```jsp
<% pageContext.setAttribute("ob1", new beanpack.MyClass()); %>
```

```jsp
<jsp:useBean id="ob1" scope="session" class="beanpack.MyClass"/>
```
is the same as:
```jsp
<% session.setAttribute("ob1", new beanpack.MyClass()); %>
```

---

#### UseBean Example 1: Basic Usage

**MyClass.java:**

```java
package beanpack;
public class MyClass
{
    public String disp()
    {
        return "welcome to MyClass disp";
    }
}
```

**CallMyClass.jsp:**

```jsp
<jsp:useBean id="ob1" class="beanpack.MyClass"/>

The message from bean is <br>
<%=ob1.disp()%>
<br><br>

how can you access disp from attributes way
<br><br>

<%
beanpack.MyClass ref=(beanpack.MyClass) pageContext.getAttribute("ob1");
out.println(ref.disp());
%>
```

The second method retrieves the object from `pageContext` (because default scope is `page`) and casts it.

---

#### UseBean Example 2: setProperty and getProperty

**MyClass1.java:**

```java
package beanpack;
public class MyClass1
{
    private int num;
    public void setNum(int num)
    {
        this.num=num;
    }
    public int getNum()
    {
        return num;
    }
}
```

**CallMyClass1.jsp:**

```jsp
<jsp:useBean id="ob1" class="beanpack.MyClass1"/>

<jsp:setProperty name="ob1" property="num" value="200"/>

The number is <br>

<jsp:getProperty name="ob1" property="num"/>
```

#### Explanation

| Tag | Equivalent Java Code | How it Works |
|-----|---------------------|--------------|
| `<jsp:setProperty name="ob1" property="num" value="200"/>` | `ob1.setNum(200);` | The container searches for `setNum()` method in `MyClass1`. If found, invokes it with value `200`. |
| `<jsp:getProperty name="ob1" property="num"/>` | `out.println(ob1.getNum());` | The container searches for `getNum()` method in `MyClass1`. If found, invokes it and prints the return value. |

**Rule:** The `name` attribute's value must match the `id` attribute's value from `useBean`.

---

#### UseBean Example 3: setProperty with param

**MyClass2.java:**

```java
package beanpack;
public class MyClass2
{
    private String name;
    private int age;
    public void setName(String name) { this.name=name; }
    public String getName() { return name; }
    public void setAge(int age) { this.age=age; }
    public int getAge() { return age; }
}
```

**CallMyClass2Jsp.html:**

```html
<html>
<body>
<form action="CallMyClass2.jsp">
Enter name:<input type=text name=nm>
<br>
Enter age:<input type=text name=ag>
<br><br>
<input type=submit>
</form>
</body>
</html>
```

**CallMyClass2.jsp:**

```jsp
<jsp:useBean id="ob1" class="beanpack.MyClass2"/>

<jsp:setProperty name="ob1" property="name" param="nm"/>
<jsp:setProperty name="ob1" property="age" param="ag"/>

The values are <br><br>
<jsp:getProperty name="ob1" property="name"/>
<jsp:getProperty name="ob1" property="age"/>
```

**Explanation:** The `param` attribute maps the **HTML form field name** to the **bean property**. Here, the form field `nm` is mapped to the `name` property, and `ag` to `age`.

---

#### UseBean Example 4: setProperty with Wildcard (`property="*"`)

**CallMyClass3Jsp.html:**

```html
<html>
<body>
<form action="CallMyClass3.jsp">
Enter name:<input type=text name=name>
<br>
Enter age:<input type=text name=age>
<br><br>
<input type=submit>
</form>
</body>
</html>
```

**CallMyClass3.jsp:**

```jsp
<jsp:useBean id="ob1" class="beanpack.MyClass3"/>

<jsp:setProperty name="ob1" property="*"/>

The values are <br><br>
<jsp:getProperty name="ob1" property="name"/>
<jsp:getProperty name="ob1" property="age"/>
```

**Explanation:** `property="*"` means **auto-populate ALL properties**. The container automatically maps **form field names to bean property names**. For this to work, the HTML form field names **must match** the bean property names exactly (e.g., `name=name`, `name=age`).

---

#### UseBean Example 5: setProperty with Java Objects

**MyClass4.java:**

```java
package beanpack;
import java.util.*;
public class MyClass4
{
    private List list;
    public void setList(List list) { this.list=list; }
    public List getList() { return list; }
}
```

**CallMyClass4.jsp:**

```jsp
<%@page import="java.util.*"%>

<jsp:useBean id="ob1" class="beanpack.MyClass4"/>

<% List a=new ArrayList();
   a.add(100);
   a.add("hello");
%>

<jsp:setProperty name="ob1" property="list" value="<%=a%>"/>
<jsp:getProperty name="ob1" property="list"/>

with different syntax

<br><br>
<jsp:setProperty name="ob1" property="list" value="<%=new ArrayList()%>"/>

the value is <br>
<jsp:getProperty name="ob1" property="list"/>
```

**Output:** First `getProperty` prints `[100, hello]`. Second one prints `[]` (empty ArrayList).

---

## 5. JSTL (JSP Standard Tag Library)

### 5.1 What is JSTL?

JSTL is a collection of **ready-made custom tags** that provide common functionality like loops, conditionals, and URL management — all without writing Java code in JSP.

### 5.2 Taglib Directive

The `taglib` directive is used to access tags (in-built or user-defined).

```jsp
<%@taglib uri="..." prefix="..."%>
```

| Attribute | Purpose |
|-----------|---------|
| `uri` | The location/address where entire information about that tag is present |
| `prefix` | Like a **namespace** — used to access the tag |

### 5.3 Maven Dependency Required

```xml
<dependency>
    <groupId>org.glassfish.web</groupId>
    <artifactId>jakarta.servlet.jsp.jstl</artifactId>
    <version>2.0.0</version>
</dependency>
```

### 5.4 What is a Maven Archetype?

Maven uses **archetype** plugins to create projects. An archetype is a project template.

### 5.5 JSTL Core Tags

#### c:forEach — Looping

**jstl.jsp — Counting 1 to 15:**

```jsp
<%@taglib uri="http://java.sun.com/jstl/core" prefix="d"%>
<html>
  <head>
    <title>Count to 10 Example (using JSTL) using d</title>
  </head>
  <body>
    <d:forEach var="i" begin="1" end="15" step="1">
      ${i}
      <br/>
    </d:forEach>
  </body>
</html>
```

| Attribute | Meaning |
|-----------|---------|
| `var` | Loop variable name |
| `begin` | Start value |
| `end` | End value (inclusive) |
| `step` | Increment value |

**Note:** The prefix here is `d` instead of `c` — the prefix can be **any name**, it's just a namespace.

---

**jstl1.jsp — Iterating over paramValues (Checkboxes/Multi-select):**

```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
all the values are

<c:forEach var="str" items="${paramValues.animals}">
    ${str}
</c:forEach>
```

Called from an HTML form with multi-select dropdown. `items="${paramValues.animals}"` iterates over all selected values.

---

**jstl2.jsp — Iterating over a Collection (Vector):**

```jsp
<%@page import="java.util.*"%>
<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<%
Vector v=new Vector();
v.addElement("first");
v.addElement(new Integer(420));
v.addElement(new Boolean(true));
request.setAttribute("myvect",v);
%>
<c:forEach var="xy" items="${myvect}">
    ${xy}
</c:forEach>
```

**Output:** `first 420 true`

The `items` attribute accepts any Collection or array. Each element is stored in the `var` variable.

---

#### c:choose / c:when / c:otherwise — Conditional Logic

**jstl3.jsp:**

```jsp
<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<c:choose>
    <c:when test="${paramValues.animals[0] =='TIGER'}">
        its a tiger
    </c:when>
    <c:when test="${paramValues.animals[0] =='LION'}">
        it is a lion
    </c:when>
    <c:when test="${paramValues.animals[0] eq 'ELEPHANT'}">
        it is Elephant
    </c:when>
    <c:otherwise>
        invalid choice
    </c:otherwise>
</c:choose>
```

| Tag | Purpose | Equivalent Java |
|-----|---------|-----------------|
| `<c:choose>` | Container for when/otherwise | `switch` or `if-else-if` |
| `<c:when test="...">` | Conditional check | `case` or `else if` |
| `<c:otherwise>` | Default case | `default` or `else` |

**Note:** `eq` is the EL operator for equality comparison (same as `==`).

---

#### c:set — Setting Attribute Values

**jstl4.jsp:**

```jsp
<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>

<c:set var="level" scope="request" value="first class"/>
the value for level is
${requestScope.level}
```

`<c:set>` creates an attribute in the specified scope with the given name and value.

---

#### c:remove — Removing Attribute Values

**jstl6.jsp:**

```jsp
<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<c:set var="status" scope="request" value="brilliant"/>
    ${status}

<c:remove var="status" scope="request"/>

    <br>
    ${status}
```

**Output:** First `${status}` prints `brilliant`. After `<c:remove>`, second `${status}` prints nothing (empty).

---

#### c:import — Including Content from Any URL

**jstl7.jsp — Importing external content:**

```jsp
<%-- unlike the other two includes the <c:import> url can be from outside the web container.
it adds the content from the value of the URL attribute to the current page, at the request time.
it works a lot like <jsp:include>, but it's more powerful and flexible. --%>

<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>

this is the rediffmail
<br>
<c:import url="https://www.rediff.com/"/>
```

**Key difference from other includes:** `<c:import>` URL **can be from outside the web container** (any external URL).

**jstl8.jsp — Import with parameters:**

```jsp
<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
this is main page
<br>
<c:import url="jstlheader.jsp">
    <c:param name="role" value="WatchDog"/>
</c:import>
<br>
back to main page
```

**jstlheader.jsp:**

```jsp
<b><i><u>
i am header.jsp
my role is
<br>
${param.role}
<br>
Thank you
</b></i></u>
```

---

#### c:url — URL Rewriting

**jstl9.jsp:**

```jsp
<%-- <c:url> adds the jsessionid to the end of the "value" relative URL (if cookies are disabled)
it is same like "response.encodeURL("/somepage");" of servlet --%>

<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
this is a hyperlink with URL rewriting enabled
<a href="<c:url value='/jstlheader.jsp'/>"> <i>Go To jstlheader page</i></a>
```

**UrlTag.jsp — URL rewriting with session:**

```jsp
<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>

<% session.setAttribute("role","admin"); %>

this is a hyperlink with URL rewriting enabled
<br>

<a href="<c:url value='/SomeOther.jsp'/>"> <i>Go To SomeOther page</i></a>
```

**SomeOther.jsp:**

```jsp
<%@page isELIgnored="false"%>
The role is
${sessionScope.role}
```

`<c:url>` adds the `jsessionid` to the end of the URL (if cookies are disabled). It is the JSTL equivalent of `response.encodeURL()` in servlets.

---

## 6. Assignments

### Assignment 1: Servlet-to-JSP Session Sharing

Create a servlet `MyServlet`:
- Inside `doGet()`, create `ArrayList<String>`
- Store group member names in this list
- Add the list inside `session`
- Display message "session has been created"

Write a JSP `MyJsp.jsp`:
- Retrieve the `ArrayList` from session and display it

**Instruction:** First run `MyServlet`, then `MyJsp.jsp`.

### Assignment 2: Person List with EL and JSTL

In a Servlet's `doGet`:
- Create `Person` objects with name and age
- Store them in `List<Person>`
- Set as request attribute
- Forward to `Result.jsp`

In `Result.jsp`:
- Use `<c:forEach>` with EL to iterate and display the list

---

## 7. Summary — Quick Reference

| Feature | Syntax | Purpose |
|---------|--------|---------|
| **Page scope** | `pageContext.setAttribute()` | Current page only |
| **Request scope** | `request.setAttribute()` | Same request (forward works, redirect doesn't) |
| **Session scope** | `session.setAttribute()` | Same browser session |
| **Application scope** | `application.setAttribute()` | All sessions, all browsers |
| **EL syntax** | `${expression}` | Null-friendly attribute/parameter access |
| **EL param** | `${param.name}` | Read single request parameter |
| **EL paramValues** | `${paramValues.name[0]}` | Read multi-value parameter |
| **EL cookie** | `${cookie.name.value}` | Read cookie value |
| **jsp:forward** | `<jsp:forward page="X"/>` | Forward to another resource |
| **jsp:include** | `<jsp:include page="X"/>` | Include response of another JSP |
| **jsp:useBean** | `<jsp:useBean id="x" class="pkg.Class"/>` | Instantiate POJO without Java code |
| **jsp:setProperty** | `<jsp:setProperty name="x" property="y" value="z"/>` | Call setter method |
| **jsp:getProperty** | `<jsp:getProperty name="x" property="y"/>` | Call getter method |
| **property="*"** | `<jsp:setProperty property="*"/>` | Auto-populate all bean properties from form |
| **c:forEach** | `<c:forEach var="x" items="${list}">` | Loop over collections |
| **c:choose/when/otherwise** | `<c:choose><c:when test="">` | Conditional branching |
| **c:set** | `<c:set var="x" scope="request" value="y"/>` | Set attribute |
| **c:remove** | `<c:remove var="x" scope="request"/>` | Remove attribute |
| **c:import** | `<c:import url="..."/>` | Include from any URL (even external) |
| **c:url** | `<c:url value="/page"/>` | URL rewriting for sessions |
| **isELIgnored** | `<%@page isELIgnored="false"%>` | Enable EL evaluation |
