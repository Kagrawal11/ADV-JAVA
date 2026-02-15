# MODULE 01: JDBC — Java Database Connectivity

---

## 1. Introduction to Database Connectivity in Java

### 1.1 What is Database Connectivity?

**Definition:** Database connectivity means establishing a communication link between a Java application and a database (such as MySQL, Oracle, SQL Server, etc.) so that the application can perform operations like retrieving records, updating records, adding records, and deleting records.

**Two Approaches in Java:**

| Approach | Description |
|----------|-------------|
| **JDBC** (Java Database Connectivity) | Used to retrieve, update, add, and delete individual records using SQL queries. |
| **ORM** (Object to Relational Mapping), e.g., Hibernate | Used to persist and retrieve entire Java objects into/from the database. |

---

## 2. What is JDBC?

**Definition:** JDBC stands for **Java Database Connectivity**. It is a Java API that allows Java applications to connect to any database such as MySQL, Oracle, SQL Server, etc.

**Purpose:** JDBC provides a standard, database-independent way for Java programs to communicate with relational databases.

**Problem it Solves:** Without JDBC, developers would need to write low-level socket code specific to each database. JDBC abstracts this complexity away.

### 2.1 What JDBC Provides

JDBC provides two things:

1. **JDBC API** — A set of classes and interfaces (from `java.sql` package) that remains the **same** no matter which database you use.
2. **JDBC Drivers** — A driver is a software component that connects Java applications to a specific database.

---

## 3. JDBC Driver Types

There are **4 types** of drivers in JDBC:

| Driver Type | Name | Description |
|-------------|------|-------------|
| **Type 1** | JDBC-ODBC Bridge Driver | Requires ODBC to be installed on the machine. It has almost become **obsolete**. |
| **Type 2** | Native API Driver | Requires the database client library to be installed on the client machine. **Cannot be used for internet purpose.** |
| **Type 3** | Network Protocol Driver | Requires middleware (Application Server) to get connected to the database. |
| **Type 4** | Thin Driver / Direct-to-Database | The **fastest** driver as it directly connects to the database. No middleware or native libraries needed. |

### 3.1 Type 4 Driver for MySQL

The fully qualified class name of the Type 4 driver for MySQL is:

```
com.mysql.cj.jdbc.Driver
```

> **Note:** In older versions, the driver name was `com.mysql.jdbc.Driver`. The new version uses `com.mysql.cj.jdbc.Driver`.

---

## 4. Steps Required for a JDBC Application

Every JDBC application follows these three fundamental steps:

1. **Load and register the driver** with DriverManager.
2. **Get a connection** with the database.
3. **Communicate with the database** with the help of JDBC API.

---

## 5. Core JDBC API (Classes and Interfaces)

| API Element | Type | Purpose |
|-------------|------|---------|
| `DriverManager` | **Class** | Used to get the connection to the database. |
| `Connection` | **Interface** | Represents the connection with the database. |
| `Statement` | **Interface** | Used to communicate with the database (query or update statements). |
| `ResultSet` | **Interface** | Used to store records retrieved from the database. |

---

## 6. Database URL (JDBC URL)

The JDBC URL tells the driver where and how to connect to the database.

**Example:**
```
jdbc:mysql://localhost:3306/mydb
```

**Breakdown:**

| Part | Meaning |
|------|---------|
| `jdbc` | Main protocol |
| `mysql` | Sub protocol — depends on the database being used |
| `//localhost` | Machine on which the MySQL database is running |
| `3306` | Port number for MySQL |
| `mydb` | The specific database to use |

---

## 7. MySQL Setup

### 7.1 Creating a Database and Table

```sql
create database mydb;

use mydb;

create table dept(deptno int(3), dname varchar(30), loc varchar(30));

insert into dept values(1,'acc','mumbai');
insert into dept values(2,'mktg','delhi');
insert into dept values(3,'trg','banglore');

select * from dept;
```

### 7.2 Database Creation (Batch-Specific Example)

```sql
mysql> create database Bit;
Query OK, 1 row affected (0.79 sec)

mysql> use Bit;
Database changed

mysql> create table dept(deptno int(2) primary key auto_increment, dname varchar(20), loc varchar(30));
Query OK, 0 rows affected, 1 warning (1.55 sec)

mysql> insert into dept(dname,loc) values('Acc','Mumbai');
mysql> insert into dept(dname,loc) values('Trg','Banglore');
mysql> insert into dept(dname,loc) values('Admin','Pune');
```

### 7.3 Setting Up the MySQL JDBC Driver

1. Copy the `mysql-connector-java-8.0.17.jar` file to a folder, e.g., `c:\mysqldriver\mysql.jar`
2. Add this JAR to your classpath.

---

## 8. How `getConnection()` Works Internally

When you call:
```java
String ss = "jdbc:mysql://localhost:3306/mydb";
Connection con = DriverManager.getConnection(ss, "root", "root");
```

**Internal Process (step by step):**

1. `DriverManager.getConnection(url, user, password)` is called.
2. `DriverManager` searches for a suitable driver.
3. The appropriate driver (e.g., `com.mysql.cj.jdbc.Driver`) handles the connection creation (provided the classpath for the driver is set).
4. The driver parses the URL and establishes a **TCP/IP connection** to the MySQL database server.
5. Authentication is handled by sending the username and password to the MySQL server.
6. A `Connection` object is created and returned to the application for further use.

> This process makes it easier to establish and manage connections to different databases without needing to write low-level socket code, making JDBC a powerful abstraction for database communication in Java.

---

## 9. Program 1: App1.java — Basic SELECT Query Using Statement

### 9.1 Full Original Code

```java
import java.sql.*;
public class App1 
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
System.out.println("Implementation class is\t"+con.getClass()); 
Statement st=con.createStatement();
ResultSet rs=st.executeQuery("select * from dept");
while(rs.next())
{
    int no=rs.getInt("deptno");
    String name=rs.getString("dname");
    String add=rs.getString("loc");
    System.out.println(no+"\t"+name+"\t"+add);
}
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 9.2 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| 1 | `import java.sql.*;` | Imports all classes and interfaces from the `java.sql` package (Connection, DriverManager, Statement, ResultSet, etc.). |
| 2 | `public class App1` | Declares a public class named `App1`. |
| 4 | `public static void main(String args[])` | The main method — entry point of the program. |
| 6 | `String ss="jdbc:mysql://localhost:3306/mydb";` | Stores the JDBC URL as a String. |
| 7 | `try(Connection con=DriverManager.getConnection(ss,"root","root"))` | **Try-with-resources (ARM):** Gets a connection to the database. The connection will be automatically closed when the try block ends. |
| 9 | `System.out.println("Implementation class is\t"+con.getClass());` | Prints the actual implementation class of the Connection interface. |
| 10 | `Statement st=con.createStatement();` | Creates a `Statement` object to communicate with the database. |
| 11 | `ResultSet rs=st.executeQuery("select * from dept");` | Executes the SELECT query and stores the result in a `ResultSet`. |
| 12 | `while(rs.next())` | Moves the cursor to the next row. Returns `true` if a row exists. Inside ResultSet, the record pointer is always **before the first record** — you must call `next()` to move it to the first record. |
| 14 | `int no=rs.getInt("deptno");` | Retrieves the integer value from the "deptno" column. |
| 15 | `String name=rs.getString("dname");` | Retrieves the string value from the "dname" column. |
| 16 | `String add=rs.getString("loc");` | Retrieves the string value from the "loc" column. |
| 17 | `System.out.println(no+"\t"+name+"\t"+add);` | Prints all column values separated by tabs. |
| 20-23 | `catch(Exception ee)` | Catches any exception that occurs during database operations. |

### 9.3 Execution Flow

1. **Start:** Program begins at `main()`.
2. **Initialization:** JDBC URL is stored; connection is established using `DriverManager.getConnection()`.
3. **Processing:** A `Statement` is created; a SELECT query is executed; `ResultSet` is iterated using `while(rs.next())`.
4. **Output:** Each row's data is printed to the console.
5. **Termination:** The `Connection` is automatically closed by try-with-resources.

---

## 10. ResultSetMetaData

### 10.1 The Problem

When writing code like:
```java
int no = rs.getInt("deptno");
String name = rs.getString("dname");
String add = rs.getString("loc");
```

The programmer knows three things:
- How many columns are there
- What are their names
- What are their types

**What if the programmer does NOT know any of these?** Can they still display records?

**Answer:** Yes, with the help of the `ResultSetMetaData` interface, which gives complete information about the ResultSet such as number of columns, their names, types, etc.

### 10.2 `rs.getObject()` Method

You can use `getObject()` instead of type-specific methods:

```java
rs.getObject("deptno");   // by column name
rs.getObject("dname");
rs.getObject("loc");

// OR

rs.getObject(1);          // by column index
rs.getObject(2);
rs.getObject(3);
```

---

## 11. Program 2: App2.java — Using ResultSetMetaData

### 11.1 Full Original Code

```java
import java.sql.*;
public class App2
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
System.out.println("Implementation class is\t"+con.getClass()); 
Statement st=con.createStatement();
ResultSet rs=st.executeQuery("select * from dept");
ResultSetMetaData rms=rs.getMetaData();
int col=rms.getColumnCount();
System.out.println("Details of Dept by explicitly registering");
    for(int i=1;i<=col;i++)
    {
        System.out.print(rms.getColumnName(i)+"\t");
    }
while(rs.next())
{
System.out.print("\n");
    for(int i=1;i<=col;i++)
    {
        System.out.print(rs.getObject(rms.getColumnName(i))+"\t");
    System.out.print(rs.getObject(i)+"\t");

    }

}
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 11.2 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| 12 | `ResultSetMetaData rms=rs.getMetaData();` | Gets the metadata of the ResultSet — information about columns. |
| 13 | `int col=rms.getColumnCount();` | Gets the total number of columns in the result. |
| 15-18 | `for(int i=1;i<=col;i++)` | Loops through all columns and prints their names using `getColumnName(i)`. Column index starts from **1** (not 0). |
| 19-27 | `while(rs.next())` | For each row, prints data using both `getObject(columnName)` and `getObject(columnIndex)`. |

### 11.3 Execution Flow

1. **Start:** Connection established.
2. **Initialization:** Statement created, query executed.
3. **Processing:** MetaData obtained; column count and names printed dynamically; records printed using `getObject()`.
4. **Output:** Column headers followed by all data rows.
5. **Termination:** Connection auto-closed.

---

## 12. Program 3: App3.java — UPDATE Using Statement

### 12.1 Full Original Code

```java
import java.sql.*;
public class App3
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
System.out.println("Implementation class is\t"+con.getClass());
Statement st=con.createStatement();
int val=st.executeUpdate("update dept set loc='bombay'");
if(val>0)
{
    System.out.println("Records updated");
}
else
{
    System.out.println("can not update records");
}	
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 12.2 Key Points

- `executeUpdate()` is used for INSERT, UPDATE, DELETE statements (DML operations).
- It returns an `int` — the number of rows affected.
- If `val > 0`, the update was successful.

---

## 13. Statement vs PreparedStatement vs CallableStatement

JDBC provides **three interfaces** for communicating with the database:

| Interface | Purpose | Creation Method |
|-----------|---------|-----------------|
| `Statement` | For simple SQL queries without parameters. | `con.createStatement()` |
| `PreparedStatement` | For precompiled SQL queries with placeholders (`?`). | `con.prepareStatement(sql)` |
| `CallableStatement` | For calling stored procedures in the database. | `con.prepareCall(sql)` |

---

## 14. PreparedStatement — Deep Dive

### 14.1 Two Advantages of PreparedStatement

1. **Placeholders:** You can use `?` as placeholders so that values can be passed dynamically.
2. **Precompiled SQL:** PreparedStatement contains precompiled SQL statements which enable **faster execution**.

### 14.2 How Statement Works (Repeated Queries)

```java
Statement st = con.createStatement();
st.executeQuery("select * from dept");
    // a) query goes to database
    // b) it gets parsed, compiled
    // c) execution plan is made
    // d) query gets executed

st.executeQuery("select * from dept");
    // a) query goes to database AGAIN
    // b) it gets parsed, compiled AGAIN
    // c) execution plan is made AGAIN
    // d) query gets executed AGAIN
```

**Every time** the same query is issued, the database must parse, optimize, and compile it again.

### 14.3 How PreparedStatement Works (Repeated Queries)

```java
PreparedStatement pst = con.prepareStatement("select * from dept");
    // a) query goes to database
    // b) it gets parsed, compiled
    // c) execution plan is made

pst.executeQuery();   // query gets executed (plan reused)
pst.executeQuery();   // query gets executed (plan reused)
pst.executeQuery();   // query gets executed (plan reused)
```

The query is parsed, compiled, and optimized **only once**. Subsequent executions reuse the cached execution plan.

### 14.4 Syntax Difference

```java
// Statement
Statement st = con.createStatement();
ResultSet rs = st.executeQuery("select * from dept");

// vs

// PreparedStatement
PreparedStatement pst = con.prepareStatement("select * from dept");
ResultSet rs = pst.executeQuery();
```

**Key difference:** With `Statement`, SQL is passed at execution time. With `PreparedStatement`, SQL is passed at creation time.

### 14.5 Advantages of PreparedStatement (Summary)

1. **Security:** Protects against SQL injection attacks by ensuring user inputs are treated as data, not as part of SQL code.
2. **Performance:** Query is precompiled; execution plan is cached by the DBMS for reuse.
3. **Reusability:** Same query can be executed multiple times with different parameters without recompiling.
4. **Better Connection Pooling:** Prepared statements can be efficiently reused in connection pooling scenarios.

---

## 15. Program 4: App4.java — SELECT Using PreparedStatement

### 15.1 Full Original Code

```java
import java.sql.*;
public class App4 
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
System.out.println("Implementation class is\t"+con.getClass());
PreparedStatement pst=con.prepareStatement("select * from dept");
ResultSet rs=pst.executeQuery();
while(rs.next())
{
    int  no=rs.getInt("deptno");
    String name=rs.getString("dname");
    String loc=rs.getString("loc");
    System.out.println(no+"\t"+name+"\t"+loc);
}

}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 15.2 Key Points

- `con.prepareStatement("select * from dept")` — SQL is passed at creation time.
- `pst.executeQuery()` — No SQL argument needed at execution time.
- Rest of the logic (ResultSet iteration) is same as Statement.

---

## 16. Program 5: App5.java — UPDATE Using PreparedStatement with Placeholder

### 16.1 Full Original Code

```java
import java.sql.*;
public class App5 
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
System.out.println("Implementation class is\t"+con.getClass());
PreparedStatement pst=con.prepareStatement("update dept set loc=?");
pst.setString(1,"delhi");
    //replace 1'st question mark with "delhi"
int mod=pst.executeUpdate();

if(mod>0)
{
    System.out.println("Records are successfully added");
}
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 16.2 Key Points

- `?` is a **placeholder** (parameter marker).
- `pst.setString(1, "delhi")` — Replaces the 1st `?` with the value `"delhi"`.
- The index for placeholders starts from **1** (not 0).

---

## 17. PreparedStatement with Two Placeholders

### 17.1 Full Original Code

```java
import java.sql.*;
public class jdb5 
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
System.out.println("Implementation class is\t"+con.getClass());
PreparedStatement pst=con.prepareStatement("update dept set loc=? where deptno=?");
pst.setString(1,"banglore");
pst.setInt(2,3);
int mod=pst.executeUpdate();
System.out.println(mod);
if(mod>0)
{
    System.out.println("Records are successfully added");
}
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 17.2 Explanation

- Two `?` placeholders in the SQL: `loc=?` and `deptno=?`
- `pst.setString(1, "banglore")` — Sets the 1st `?` to `"banglore"`
- `pst.setInt(2, 3)` — Sets the 2nd `?` to `3`

---

## 18. CallableStatement — Calling Stored Procedures

### 18.1 What is CallableStatement?

`CallableStatement` is used to call **stored procedures** in the database from a Java application.

### 18.2 Writing a Stored Procedure in MySQL

```sql
delimiter //
create procedure mypro1(in no int, out name varchar(20))
begin
select dname into name from dept where deptno=no;
end//
```

- `delimiter //` — Tells MySQL that the procedure will be terminated with `//` instead of `;`.
- `in no int` — Input parameter of type `int`.
- `out name varchar(20)` — Output parameter of type `varchar`.
- The procedure selects `dname` from `dept` where `deptno` matches the input.

### 18.3 Program 6: App6.java — Calling a Stored Procedure

```java
import java.sql.*;
public class App6 
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
CallableStatement cst=con.prepareCall("{ call mypro1(?,?)}");
cst.setInt(1,3);
cst.execute();
String name=cst.getString(2);
System.out.println("dept.name retrieved is  "+name);
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 18.4 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| `con.prepareCall("{ call mypro1(?,?)}")` | Creates a `CallableStatement`. The syntax `{ call procedure_name(?,?) }` is the JDBC escape syntax for calling stored procedures. |
| `cst.setInt(1,3)` | Since the 1st argument of `mypro1` is `IN` and is of type `int`, we pass `3` as a value. `(1,3)` means replace 1st `?` with `3`. |
| `cst.execute()` | Executes the stored procedure. |
| `cst.getString(2)` | Once the procedure executes, the output is available in the 2nd argument (which is `OUT` and of `VARCHAR` type). So we use `getString(2)`. |

### 18.5 Oracle Example — Calling a Procedure with IN Parameters Only

**Oracle Stored Procedure:**
```sql
create or replace procedure mypro  
(no IN NUMBER,  
name IN VARCHAR2, place IN VARCHAR2)  
is  
begin  
insert into dept values(no, name, place);  
end;  
/
```

**Java Code:**
```java
import java.sql.*;  
public class MyApp {  
public static void main(String[] args)
{  
    try
    {  
        Class.forName("oracle.jdbc.driver.OracleDriver");  
        Connection con=DriverManager.getConnection(  
        "jdbc:oracle:thin:@localhost:1521:xe","system","oracle");  
  
        CallableStatement stmt=con.prepareCall("{call mypro(?,?,?)}");  
        stmt.setInt(1,44);  
        stmt.setString(2,"Account");  
        stmt.setString(3,"Pune"); 
        stmt.execute();  
        System.out.println("success");  
    }  
    catch(Exception ee)
    {
        ee.printStackTrace();
    }
}  
```

---

## 19. Scrollable and Updatable ResultSet

### 19.1 Default Behavior

By default, `ResultSet` is:
- **Read-only** — While traversing, you **cannot modify** records.
- **Forward-only** — You have only one method for traversing: `next()`.

### 19.2 Making ResultSet Scrollable and Updatable

You can make ResultSet:
- **Updatable** — While traversing, you can modify records.
- **Scrollable** — Not only `next()`, you can invoke `previous()` or `absolute()` methods.

### 19.3 Program 7: App7.java — Scrollable and Updatable ResultSet

```java
import java.sql.*;
public class App7 
{
    public static void main(String args[])
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
Statement st=con.createStatement(ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_UPDATABLE);

ResultSet rs=st.executeQuery("select deptno,dname,loc from dept");

rs.absolute(5);
rs.updateString("loc","USA");
rs.updateRow();
rs.previous();
rs.updateString("dname","edp");
rs.updateRow();
rs.absolute(4);
rs.updateString("loc","england");
rs.updateRow();

}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

### 19.4 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| `con.createStatement(ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_UPDATABLE)` | Creates a Statement that produces a scrollable (can go forward/backward) and updatable ResultSet. `TYPE_SCROLL_INSENSITIVE` means the ResultSet is not sensitive to changes made by others. |
| `rs.absolute(5)` | Moves cursor to the 5th row. |
| `rs.updateString("loc","USA")` | Updates the "loc" column of the current row to "USA" (in memory). |
| `rs.updateRow()` | Commits the update to the database. |
| `rs.previous()` | Moves cursor to the previous row (4th row). |
| `rs.absolute(4)` | Moves cursor directly to the 4th row. |

---

## 20. Transaction Management

### 20.1 Program 8: App8.java — Manual Commit and Rollback

```java
import java.sql.*;
public class App8
{
    public static void main(String args[])throws Exception
    {
        String ss="jdbc:mysql://localhost:3306/mydb";
        try(Connection con=DriverManager.getConnection(ss,"root","root"))
        {
            try
            {
con.setAutoCommit(false);
Statement st=con.createStatement();
int a=st.executeUpdate("update dept set loc='bombay'");
int b=st.executeUpdate("insert into dept values(10,'abc','aaa')");
con.commit();
}
catch(Exception ee)
{
    con.rollback();		
    System.out.println(ee);
}
            con.setAutoCommit(true);
        }
        catch(Exception e)
        {
            System.out.println(e);
        }
}
}
```

### 20.2 Key Points

| Concept | Explanation |
|---------|-------------|
| `con.setAutoCommit(false)` | Disables auto-commit mode. By default, every SQL statement is auto-committed. Setting it to `false` means changes won't be saved until `commit()` is called. |
| `con.commit()` | Permanently saves all changes made since the last commit. |
| `con.rollback()` | Undoes all changes made since the last commit. Used in the catch block when an error occurs. |
| `con.setAutoCommit(true)` | Re-enables auto-commit mode after the transaction block. |

### 20.3 Execution Flow

1. Auto-commit is turned OFF.
2. Two UPDATE/INSERT operations are performed.
3. If **both succeed** → `commit()` is called — changes are permanently saved.
4. If **any fails** → `rollback()` is called — all changes are undone.
5. Auto-commit is restored to `true`.

---

## 21. The `execute()` Method

### 21.1 Definition

`boolean execute(String sql)` — Executes the given SQL statement, which may return multiple results.

**Returns:**
- `true` — if the first result is a `ResultSet` object (i.e., it was a SELECT query).
- `false` — if it is an update count or there are no results (i.e., it was INSERT/UPDATE/DELETE).

### 21.2 When to Use

Normally you can use `executeQuery()` for SELECT and `executeUpdate()` for DML. But `execute()` is useful when:
1. Executing a stored procedure that may return multiple results.
2. Dynamically executing an unknown SQL string.

After calling `execute()`:
- Use `getResultSet()` to retrieve the ResultSet.
- Use `getUpdateCount()` to retrieve the update count.

### 21.3 Example 1: execute() with SELECT (First.txt)

```java
import java.sql.*;
public class jdb1 
{
    public static void main(String args[])
    {
        try
        {
Class.forName("com.mysql.jdbc.Driver");
String ss="jdbc:mysql://localhost:3306/mydb";
Connection con=DriverManager.getConnection(ss,"root","root");
Statement st=con.createStatement();
boolean b=st.execute("select * from dept");
if(b)
{
    ResultSet rs=st.getResultSet();
while(rs.next())
{
    int no=rs.getInt("deptno");
    String name=rs.getString("dname");
    String add=rs.getString("loc");
    System.out.println(no+"\t"+name+"\t"+add);
}
}
con.close();
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

**Explanation:** `execute()` returns `true` (it's a SELECT), so `getResultSet()` is used to get the data.

### 21.4 Example 2: execute() with UPDATE (Second.txt)

```java
import java.sql.*;
public class jdb5 
{
    public static void main(String args[])
    {
        try
        {
Class.forName("com.mysql.jdbc.Driver");
String ss="jdbc:mysql://localhost:3306/mydb";
Connection con=DriverManager.getConnection(ss,"root","root");
PreparedStatement pst=con.prepareStatement("update dept set loc=?");
pst.setString(1,"Borivali");
boolean c=pst.execute();

if(!c)
{
    int mod=pst.getUpdateCount();
System.out.println("mod is\t"+mod);
if(mod>0)
{
    System.out.println("Records are successfully added");
}
}
}
catch(Exception ee)
{
    System.out.println(ee);
}
}
}
```

**Explanation:** `execute()` returns `false` (it's an UPDATE), so `getUpdateCount()` is used to get the number of affected rows.

---

## 22. SQL Injection

### 22.1 What is SQL Injection?

**Definition:** SQL Injection (SQLI) means passing special symbols (e.g., `--`) to an SQL query along with the input values of the application, thereby changing the behavior of the SQL query and the underlying application.

### 22.2 Setup — Table Creation

```sql
create table myaccount(uname varchar(20), password varchar(20));
insert into myaccount values('admin1','tiger');
```

### 22.3 Vulnerable Code — App1 (Using Statement)

```java
Statement st=con.createStatement();
System.out.println("enter username and password");
Scanner sc=new Scanner(System.in);
String uname=sc.next();
String password=sc.next();
ResultSet rs=st.executeQuery("select count(*) from myaccount where uname='"+uname+"' and password='"+password+"'");
rs.next();
int count=rs.getInt(1);
```

**Problem:** User input is directly concatenated into the SQL string. This makes it vulnerable to SQL injection.

### 22.4 SQL Injection Attack — App2 (Using `--` Comment Marker)

In SQL, `--` is a **comment marker**. Anything following `--` is treated as a comment and ignored.

```java
ResultSet rs=st.executeQuery("select count(*) from myaccount where uname='"+uname+"'-- and password='"+password+"'");
```

**Attack:** Enter `admin1` as username and **anything** as password. The password check is commented out by `--`, so the query always succeeds.

### 22.5 Worse Attack — App3 (Using `OR` with `--`)

```java
ResultSet rs=st.executeQuery("select count(*) from myaccount where uname='"+uname+"' or 10=10 -- and password='"+password+"'");
```

**Attack:** Even with a **wrong username**, the condition `or 10=10` is always `true`, and `--` comments out the password check. So the query always returns records.

### 22.6 Solution — App4 (Using PreparedStatement)

```java
PreparedStatement pst=con.prepareStatement("select count(*) from myaccount where uname=? and password=?");
System.out.println("enter username and password");
Scanner sc=new Scanner(System.in);
String uname=sc.next();
String password=sc.next();
pst.setString(1,uname);
pst.setString(2, password);
ResultSet rs=pst.executeQuery();
```

**PreparedStatement saves you from SQL Injection** because user inputs are treated as **data values**, not as part of the SQL code.

### 22.7 Why PreparedStatement is Safe — App5

```java
PreparedStatement pst=con.prepareStatement("select count(*) from myaccount where uname=? -- and password=?");
pst.setString(1,uname);
pst.setString(2, password);
ResultSet rs=pst.executeQuery();
```

Even if we try to manipulate the SQL query using `--`, it will **throw a SQLException** because:
- We have invoked **two `setXxx()` methods** (for two `?` parameters).
- With `--` commenting out the second `?`, only one value (uname) reaches the query.
- The mismatch causes an error, thus **preventing the injection**.

---

## 23. CachedRowSet — Disconnected Data Access

### 23.1 What is a Disconnected Environment?

A disconnected environment is one where the user is **not necessarily connected** to a database permanently. Connection is required only at the time of retrieval; after that, the connection is closed. If data needs to be updated, the connection will be re-established.

### 23.2 Advantages

1. **No permanent connection needed** — Advantageous especially when there are thousands of records to traverse.
2. **Serializable** — Unlike `ResultSet` (which is **not** serializable), `CachedRowSet` **is** serializable. Hence it can be passed over the network.

### 23.3 CachedRowSetDemo.java

```java
package core;

import javax.sql.rowset.CachedRowSet;
import javax.sql.rowset.RowSetProvider;
public class App1 
{
    public static void main(String args[])
    {
        try(CachedRowSet crs = RowSetProvider.newFactory().createCachedRowSet();)
        {
            crs.setUsername("root");
            crs.setPassword("root");
            crs.setUrl("jdbc:mysql://localhost:3306/mydb");
            crs.setCommand("select * from dept");
            crs.execute();
            System.out.println("Even after connection closed with ARM");
            while(crs.next())
            {
                int a=crs.getInt(1);
                String b=crs.getString(2);
                String c=crs.getString(3);
                System.out.println(a+"\t"+b+"\t"+c);
            }

        }
        catch(Exception ee)
        {
            ee.printStackTrace();
        }

    }
}
```

### 23.4 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| `CachedRowSet crs = RowSetProvider.newFactory().createCachedRowSet()` | Creates a `CachedRowSet` using the factory pattern. This is inside try-with-resources, so it will be auto-closed. |
| `crs.setUsername("root")` | Sets the database username. |
| `crs.setPassword("root")` | Sets the database password. |
| `crs.setUrl(...)` | Sets the JDBC URL. |
| `crs.setCommand("select * from dept")` | Sets the SQL query to execute. |
| `crs.execute()` | Executes the query, fetches data into memory, and **disconnects** from the database. |
| `while(crs.next())` | Even after the connection is closed, data is still available in memory (cached). |

---

## 24. Using Properties File for JDBC Connection

### 24.1 Why Use Properties Files?

Hardcoding database URL, username, and password in Java code is a bad practice. Using a properties file allows you to change these values **without recompiling** the Java code.

### 24.2 myproperty.properties

```properties
url=jdbc:mysql://localhost:3306/mydb
user=root
password=root
```

**Purpose:** Stores database connection parameters as key-value pairs.

### 24.3 ConnectionProvider.java

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.util.ResourceBundle;

public class ConnectionProvider
{
    static Connection con;
    public static Connection getCon()
    {
        try
        {
            String url,user,password;
            ResourceBundle rb=ResourceBundle.getBundle("myproperty");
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

### 24.4 Line-by-Line Explanation

| Line | Code | Explanation |
|------|------|-------------|
| `static Connection con;` | Declares a static `Connection` variable. |
| `ResourceBundle rb=ResourceBundle.getBundle("myproperty");` | Loads the `myproperty.properties` file. The file name is passed **without** the `.properties` extension. |
| `rb.getString("url")` | Reads the value associated with the key `url`. |
| `rb.getString("user")` | Reads the value associated with the key `user`. |
| `rb.getString("password")` | Reads the value associated with the key `password`. |
| `DriverManager.getConnection(url,user,password)` | Establishes the connection using the values read from the properties file. |

### 24.5 MyClass.java — Using ConnectionProvider

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.Statement;
public class MyClass {

    public static void main(String[] args) 
    {
        try(Connection con=ConnectionProvider.getCon())
        {
            Statement st=con.createStatement();
            ResultSet rs=st.executeQuery("select * from dept");
            while(rs.next())
            {
                System.out.println(rs.getInt(1));
                System.out.println(rs.getString(2));
                System.out.println(rs.getString(3));
    
            }
        }
        catch(Exception ee)
        {
            System.out.println(ee);
        }

    }

}
```

### 24.6 Setup Note

All three files (`MyClass.java`, `ConnectionProvider.java`, and `myproperty.properties`) should be placed inside the **default package** folder.

---

## 25. Assignments

### Assignment 1

Create a table `Student` with columns: `rollno`, `name`, `age`. Write a Java program to accept rollno, name, age from the user and insert a row. After inserting, view the data using a query.

### Assignment 2

Create a table `Employee` with columns: `empid`, `empname`, `desig`. Add 5 records manually. Write a Java program to accept a "designation" from the user and retrieve employees with that designation.

### Assignment 3 — Object Persistence

Create a table `Product` with: `pid` (number), `qty` (number), `cost` (decimal), `pname` (varchar). Do not add any record.

Define a class `Product` with: `private int pid, qty; private double cost; private String pname;` — with setters, getters, parameterized constructor, and `toString()`.

**Steps:**
1. Create 1 instance of the class, display it, then insert a row into the Product table using the instance's data.
2. Assign `null` to the instance (so the heap object will be garbage collected), but the state is saved in the database.
3. Fire a query to read that record, initialize a new `Product` object with it, and display it.

**Discussion of Assignment 3:**
```java
S.o.p(p1);

PreparedStatement pst=con.prepareStatement("insert into product values ?,?,?,?");
pst.setInt(1, p1.getPid());
pst.setString(2, p1.getPname());
// .......
pst.executeUpdate();

p1=null;

pst=con.prepareStatement("select * from product");
ResultSet rs=pst.executeQuery();
rs.next();
Product p2=new Product(rs.getInt(1), rs.getString(2), .....);
S.o.p("Retrieved object is\t"+p2);
```

---

*End of Module 01: JDBC*
