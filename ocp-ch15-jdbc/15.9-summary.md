# Summary

## 📘 Chapter 15 — **Key Concepts Summary of JDBC and SQL for OCP Java 17**

***

### 1. **Core SQL Statements and CRUD Operations**

* **CRUD** represents the four fundamental operations you perform on data in a database:
  * **Create** — Add new data: **INSERT**
  * **Read** — Retrieve data: **SELECT**
  * **Update** — Modify existing data: **UPDATE**
  * **Delete** — Remove data: **DELETE**

***

### 2. **Essential JDBC Interfaces**

You should be familiar with these five key interfaces from the Java API:

| Interface             | Purpose                                                     |
| --------------------- | ----------------------------------------------------------- |
| **Driver**            | Connects Java applications to a specific database vendor    |
| **Connection**        | Represents a connection to a specific database              |
| **PreparedStatement** | Used for executing parameterized SQL statements within Java |
| **CallableStatement** | Used to call stored procedures in the database              |
| **ResultSet**         | Represents the result set of a query (e.g., data returned)  |

* **Implementations** of these interfaces are provided by vendor-specific JDBC driver JAR files.

***

### 3. **Connecting to a Database: The JDBC URL**

*   JDBC URLs consist of **three parts**, separated by colons (`:`):

    ```
    rubyCopyEditjdbc:<vendor>:<database-location-and-name>
    ```

    * **First part:** Always `jdbc`
    * **Second part:** The database **vendor/product name** (e.g., `mysql`, `postgresql`)
    * **Third part:** Specifies the database **location** (IP or localhost), optional port, and database **name**

***

### 4. **Creating Connections and Statements**

* Use `DriverManager.getConnection()` to obtain a **Connection** object.
* **Statements:**
  * `Connection.prepareStatement()` — For SQL statements written in your Java code, allows setting **bind variables** (parameters).
  * `Connection.prepareCall()` — For calling **stored procedures** in the database, supports **IN**, **OUT**, and **INOUT** parameters.

***

### 5. **Executing SQL Statements**

| Method            | When to Use                                                                        | Return Type                           |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------- |
| `executeQuery()`  | When running a **SELECT** statement                                                | Returns a **ResultSet**               |
| `executeUpdate()` | When running **INSERT**, **UPDATE**, or **DELETE**                                 | Returns number of rows affected (int) |
| `execute()`       | For any SQL statement; returns **boolean** indicating if the result is a ResultSet |                                       |

***

### 6. **Working with ResultSet**

* To **iterate** through query results, call `rs.next()` inside a loop or if statement. This moves the cursor forward one row.
* Column access methods include:
  * By **column index** (starting at **1**, not 0), e.g., `getString(1)`
  * By **column name**, e.g., `getString("columnName")`
* Methods exist for getting different types:
  * `getString()`, `getInt()`, `getBoolean()`, etc.
  * `getObject()` returns the value as a general **Object** (wrapper classes for primitives).

***

### 7. **Transaction Management**

* By default, JDBC commits changes **automatically** after each statement.
* You can **disable autocommit** to manage transactions manually:
  * Use `conn.setAutoCommit(false)` to start manual control.
  * Call `conn.commit()` to save changes.
  * Call `conn.rollback()` to discard changes.
* You can set **savepoints** with `conn.setSavepoint()` to mark intermediate rollback points.

***

### 8. **Closing JDBC Resources**

* **Always close** JDBC resources when done to avoid resource leaks.
* Closing hierarchy and rules:
  * Closing a **Connection** automatically closes all **Statements** and **ResultSets** created from it.
  * Closing a **Statement** automatically closes its **ResultSet**.
  * Executing a new SQL statement on a **Statement** automatically closes the previous **ResultSet** from that Statement.
* Use **try-with-resources** for automatic and safe resource management.

***

## 📋 **Summary**

* Know the four CRUD SQL statements: **INSERT, SELECT, UPDATE, DELETE**.
* Understand the five main JDBC interfaces and their roles.
* Compose JDBC URLs correctly.
* Use `DriverManager` and `Connection` to connect.
* Use `PreparedStatement` for parameterized SQL, `CallableStatement` for stored procedures.
* Use appropriate execution methods (`executeQuery()`, `executeUpdate()`, `execute()`).
* Iterate ResultSets carefully and retrieve data by column name or index.
* Manage transactions explicitly when autocommit is off.
* Always close JDBC resources properly to prevent leaks and ensure application stability.

***

This overview equips you with the foundational knowledge and exam-relevant details for JDBC operations, transactions, and resource management in Java 17.
