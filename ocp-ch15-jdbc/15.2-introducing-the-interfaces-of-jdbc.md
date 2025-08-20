# Introducing the Interfaces of JDBC

### 🧠 Pre-Topic Conceptual Explanation: Understanding JDBC Interfaces

Just like you have worked with familiar Java interfaces (e.g., `List` and `ArrayList` in Collections), **JDBC** exposes a set of key interfaces that let Java programs interact with relational databases in a standard way.

* **Concrete implementations** of these interfaces come from a database-specific **JDBC driver** (a JAR file provided by the database vendor).
* For example, PostgreSQL and MySQL each provide their own driver JARs that implement these interfaces.
* The **application code only uses the interfaces**, never the implementation classes directly.
* This abstraction allows your Java code to be **database-agnostic**.



<figure><img src="../.gitbook/assets/image (59).png" alt=""><figcaption></figcaption></figure>

***

### 🎯 Why Use JDBC Interfaces?

* **Standardization:** Write code against interfaces, allowing switching of database vendors without rewriting JDBC code.
* **Loose coupling:** Your application doesn't depend on vendor-specific classes, only on the standardized Java interfaces.
* **Flexibility:** Drivers provide optimized implementations behind the scenes.
* **Exam relevance:** The OCP exam requires understanding **five key JDBC interfaces** and how they fit into the database communication flow.

***

### 🔑 The Five Key JDBC Interfaces You Must Know

| Interface             | Purpose                                                                           |
| --------------------- | --------------------------------------------------------------------------------- |
| **Driver**            | Establishes a connection to a specific database, based on the URL and credentials |
| **Connection**        | Represents an active connection to the database; used to send SQL commands        |
| **PreparedStatement** | Represents a precompiled SQL statement with parameters; used to execute queries   |
| **CallableStatement** | Represents a call to a stored procedure or function in the database               |
| **ResultSet**         | Represents the result of a SQL query; provides methods to read data row-by-row    |

***

#### High-Level Roles of the Interfaces

| Interface             | Role in Database Communication                                    |
| --------------------- | ----------------------------------------------------------------- |
| **Driver**            | Handles initial connection and authentication                     |
| **Connection**        | Manages communication channel and transaction control             |
| **PreparedStatement** | Sends SQL commands efficiently and safely (with parameterization) |
| **CallableStatement** | Invokes stored procedures on the database                         |
| **ResultSet**         | Retrieves and navigates through query results                     |

***

### 🧩 JDBC Interface Relationships & Implementations

* All JDBC interfaces reside in the **`java.sql`** package.
* Each database vendor’s **driver JAR** provides concrete implementations, e.g., `FooDriver`, `FooConnection`.
* You **only program to the interfaces** — implementations are hidden and often package-private.
* Example: Calling `DriverManager.getConnection()` returns a `Connection` interface instance backed by vendor code.

***

### 📖 Example JDBC Code Using Three Interfaces

```java
javaCopyEditimport java.sql.*;

public class MyFirstDatabaseConnection {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:hsqldb:file:zoo";
        try (
            Connection conn = DriverManager.getConnection(url);
            PreparedStatement ps = conn.prepareStatement("SELECT name FROM exhibits");
            ResultSet rs = ps.executeQuery()
        ) {
            while (rs.next()) {
                System.out.println(rs.getString(1));
            }
        }
    }
}
```

* `DriverManager.getConnection()` returns a **Connection**.
* `conn.prepareStatement()` returns a **PreparedStatement**.
* `ps.executeQuery()` returns a **ResultSet**.
* Each interface provides specialized methods for its role.

***

### ⚠️ Exam-Relevant Notes & Rules

* **Do not need to know the concrete class names** inside drivers.
* You **use only interfaces**; the implementations come from the JDBC driver.
* The `DriverManager` class is used to obtain connections (not `DataSource` for the exam).
* All JDBC interfaces are in the `java.sql` package; for modular applications, you must `require java.sql` in `module-info.java`.
* `java.sql` is **not part of `java.base`**, so modules must explicitly declare it.
* When coding, **always close resources** like `Connection`, `PreparedStatement`, and `ResultSet` — usually done with try-with-resources.

***

### 🏗️ Module Info for JDBC Usage

If using **Java modules** (introduced in Java 9+), add this line to your `module-info.java`:

```java
javaCopyEditrequires java.sql;
```

This ensures your module can access all the JDBC interfaces.

***

### 🔍 Summary of Each Interface with Key Methods

| Interface             | Key Methods (Common Examples)                                                  | Description                                               |
| --------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------- |
| **Driver**            | `connect(String url, Properties info)`                                         | Creates a `Connection` object for a given URL             |
| **Connection**        | `prepareStatement(String sql)`, `close()`, `commit()`, `rollback()`            | Manages session with the database and transaction control |
| **PreparedStatement** | `setString(int paramIndex, String value)`, `executeQuery()`, `executeUpdate()` | Sends SQL with parameters to avoid SQL injection          |
| **CallableStatement** | `registerOutParameter(int paramIndex, int sqlType)`, `execute()`               | Calls stored procedures with IN and OUT parameters        |
| **ResultSet**         | `next()`, `getString(int columnIndex)`, `getInt(String columnLabel)`           | Reads query results row-by-row                            |

***

### 🔗 JDBC Interface Usage Flow (Typical)

1. **Driver**: Loads the driver and establishes connection.
2. **Connection**: Open a connection to the database.
3. **PreparedStatement**: Prepare SQL query or update statement.
4. **CallableStatement** (optional): Call stored procedures.
5. **ResultSet**: Process returned data from queries.

***

### ⚡ Practical Tips for the Exam

* Know the **purpose** of each of the five interfaces.
* Understand the **flow of JDBC operations** and how these interfaces interact.
* Remember **`DriverManager`** is the class used to get a `Connection`.
* Focus on **interface usage**, not implementation details.
* Be aware that **SQL exceptions** (`SQLException`) must be handled or declared.
* Recognize common method signatures on these interfaces.
* Know that **try-with-resources** is the recommended way to close JDBC resources automatically.

***

### ✅ Quick Reference Code Snippet

```java
javaCopyEdit// Open a connection
Connection conn = DriverManager.getConnection("jdbc:yourdb:url");

// Prepare SQL with parameters
PreparedStatement ps = conn.prepareStatement("SELECT * FROM table WHERE id = ?");
ps.setInt(1, 10);

// Execute query and get results
ResultSet rs = ps.executeQuery();
while (rs.next()) {
    System.out.println(rs.getString("column_name"));
}

// Close resources (or use try-with-resources)
rs.close();
ps.close();
conn.close();
```

***

## 📚 Recap

* **JDBC uses interfaces** to abstract database interaction.
* Five key interfaces: **Driver, Connection, PreparedStatement, CallableStatement, ResultSet**.
* Concrete implementations come from the **vendor-specific driver** JAR.
* Always use **try-with-resources** to manage connections and statements.
* Import and module requirement: `java.sql.*` and `requires java.sql`.
