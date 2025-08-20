# Working with a PreparedStatement

### 🧠 Pre-Topic Conceptual Explanation: Why Use PreparedStatement?

In JDBC, to execute SQL commands, you use one of three interfaces extending `Statement`:

* **Statement** — executes static SQL queries (no parameters)
* **PreparedStatement** — precompiled SQL with parameters (bind variables)
* **CallableStatement** — used to execute stored procedures in the database

While `Statement` is the simplest, it is rarely recommended because it lacks safety, flexibility, and performance optimizations. PreparedStatement shines by:

* **Improving performance:** Precompiling SQL and reusing execution plans for repeated queries
* **Preventing SQL injection:** Properly escaping inputs to avoid malicious injection attacks
* **Improving code readability:** Avoids complex string concatenation when building queries
* **Future-proofing code:** Even single-use queries benefit from PreparedStatement for easier future changes

***

#### ⚠️ Important Security Analogy: _Little Bobby Tables_

Imagine someone’s name is `"Robert'); DROP TABLE students;--"` — if concatenated directly into SQL, this malicious input could drop an entire table! PreparedStatements safely bind parameters, preventing this injection.

<figure><img src="../.gitbook/assets/image (61).png" alt=""><figcaption></figcaption></figure>

***

## 1. **Obtaining a PreparedStatement**

***

To create a `PreparedStatement`, you call `prepareStatement(sql)` on a `Connection`, passing the full SQL with parameter placeholders (`?`):

```java
javaCopyEdittry (PreparedStatement ps = conn.prepareStatement("SELECT * FROM exhibits")) {
    // use ps here
}
```

* **Important:** You **must provide the SQL at creation time** — omitting it causes a compilation error.
* The object created represents the SQL statement; it does **not execute** until you call an execution method.

***

## 2. **Executing a PreparedStatement**

***

SQL statements can be broadly classified into:

* **Data modification:** `INSERT`, `UPDATE`, `DELETE`
* **Data query:** `SELECT`
* **Mixed or unknown**

Each requires a different method to execute:

***

### 2.1 **Modifying Data with `executeUpdate()`**

* Use this for SQL that **changes data** (INSERT, UPDATE, DELETE).
* Returns an `int` indicating how many rows were affected.
* Example:

```java
javaCopyEditvar insertSql = "INSERT INTO exhibits VALUES(10, 'Deer', 3)";
try (var ps = conn.prepareStatement(insertSql)) {
    int result = ps.executeUpdate();
    System.out.println(result); // prints 1 if one row inserted
}
```

* Each distinct SQL requires a new `PreparedStatement`.

***

### 2.2 **Reading Data with `executeQuery()`**

* Use this for **SELECT** statements.
* Returns a `ResultSet` holding the query results.
* Example:

```java
javaCopyEditvar sql = "SELECT * FROM exhibits";
try (var ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    while (rs.next()) {
        System.out.println(rs.getString("name"));
    }
}
```

***

### 2.3 **Processing Data with `execute()`**

* Can run **any SQL statement** (query or update).
* Returns a boolean: `true` if the result is a `ResultSet`, `false` if it’s an update count.
* Example:

```java
javaCopyEditboolean isResultSet = ps.execute();
if (isResultSet) {
    try (ResultSet rs = ps.getResultSet()) {
        System.out.println("Ran a query");
    }
} else {
    int result = ps.getUpdateCount();
    System.out.println("Rows affected: " + result);
}
```

***

### 2.4 **Using the Correct Method**

* Using the wrong execution method for your SQL causes runtime exceptions:

| Method Called                           | SQL Type             | Result                                                            |
| --------------------------------------- | -------------------- | ----------------------------------------------------------------- |
| `executeUpdate()` + SELECT              | SELECT               | Throws `SQLException`: "statement does not generate a row count"  |
| `executeQuery()` + UPDATE/INSERT/DELETE | UPDATE/INSERT/DELETE | Throws `SQLException`: "statement does not generate a result set" |

* No compile-time error since SQL is a string, but runtime `SQLException` is thrown.

***

### 2.5 **Reviewing PreparedStatement Methods**

| Method            | Runnable SQL Statements        |
| ----------------- | ------------------------------ |
| `execute()`       | DELETE, INSERT, SELECT, UPDATE |
| `executeQuery()`  | SELECT only                    |
| `executeUpdate()` | DELETE, INSERT, UPDATE         |

| Method            | Return Type                    |
| ----------------- | ------------------------------ |
| `execute()`       | boolean (true if query result) |
| `executeQuery()`  | ResultSet                      |
| `executeUpdate()` | int (rows affected)            |

***

## 3. **Working with Parameters**

***

#### Using Bind Variables (`?`)

* Replace literal values in SQL with `?` placeholders.
* Bind actual values **at runtime** using setter methods on the `PreparedStatement`.

```java
javaCopyEditString sql = "INSERT INTO names VALUES(?, ?, ?)";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setInt(1, 6);
    ps.setInt(2, 1);
    ps.setString(3, "Edith");
    ps.executeUpdate();
}
```

***

#### Important Rules for Bind Variables

* **Parameter indexing starts at 1, not 0!**\
  (This is a common exam trap.)
* You can set parameters in any order **before executing**.
* Missing parameters when executing cause `SQLException`.
* Setting **more parameters than placeholders** also causes `SQLException`.

***

#### Common Setter Methods

| Method       | Java Parameter Type | SQL Type Example |
| ------------ | ------------------- | ---------------- |
| `setBoolean` | `boolean`           | BOOLEAN          |
| `setDouble`  | `double`            | DOUBLE           |
| `setInt`     | `int`               | INTEGER          |
| `setLong`    | `long`              | BIGINT           |
| `setNull`    | `int` (SQL type)    | Any              |
| `setObject`  | `Object`            | Any              |
| `setString`  | `String`            | CHAR, VARCHAR    |

* Use `setObject()` for generic types but prefer specific setters for compile-time checking.

***

## 4. **Updating Multiple Records**

***

You can reuse a single `PreparedStatement` to insert or update multiple rows by resetting parameters:

```java
javaCopyEditvar sql = "INSERT INTO names VALUES(?, ?, ?)";
try (var ps = conn.prepareStatement(sql)) {
    ps.setInt(1, 20);
    ps.setInt(2, 1);
    ps.setString(3, "Ester");
    ps.executeUpdate();

    ps.setInt(1, 21);
    // Reuse previous value for parameter 2 (still 1)
    ps.setString(3, "Elias");
    ps.executeUpdate();
}
```

* Parameters not reset keep their previous values.

***

## 5. **Batching Statements (Bonus, Not Required for Exam)**

***

* To optimize performance, you can batch multiple operations to reduce network calls:

```java
javaCopyEdittry (var ps = conn.prepareStatement("INSERT INTO names VALUES(?, ?, ?)")) {
    ps.setInt(2, type);
    for (String name : names) {
        ps.setInt(1, nextIndex++);
        ps.setString(3, name);
        ps.addBatch();
    }
    int[] results = ps.executeBatch();
    System.out.println(Arrays.toString(results));
}
```

* Batching sends many statements in one network round trip.
* Useful for inserting large datasets efficiently.

***

## 📋 Summary Table for PreparedStatement Methods and SQL

| Method            | Allowed SQL Statements | Return Type         |
| ----------------- | ---------------------- | ------------------- |
| `execute()`       | Any                    | boolean             |
| `executeQuery()`  | SELECT only            | ResultSet           |
| `executeUpdate()` | INSERT, UPDATE, DELETE | int (rows affected) |

| Task                 | Method(s) to Use                 |
| -------------------- | -------------------------------- |
| Insert/update/delete | `executeUpdate()` or `execute()` |
| Select (read data)   | `executeQuery()` or `execute()`  |

***

## ⚠️ Exam Tips

* **Always use PreparedStatement over Statement** for safety and performance.
* Remember: **bind variables start counting at 1**.
* Use the correct execute method to avoid `SQLException`.
* PreparedStatement’s `execute()` can handle both query and update — know how to process its boolean result.
* PreparedStatement is the only interface covered in detail for executing SQL on the exam.
* Practice writing and reading code snippets using parameters and execution methods.

***

## 🧩 Final Conceptual Wrap-Up

PreparedStatements encapsulate SQL statements with parameters that are set dynamically at runtime. This enables:

* Safe input handling against SQL injection
* Reusing execution plans for better performance
* Cleaner, more maintainable code avoiding string concatenation bugs

Mastering PreparedStatements is essential for any Java developer working with databases and is a fundamental topic for the OCP Java 17 exam.

***

## Example Code Recap

```java
javaCopyEditString sql = "INSERT INTO names VALUES(?, ?, ?)";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setInt(1, 6);
    ps.setInt(2, 1);
    ps.setString(3, "Edith");
    ps.executeUpdate();
}
```

```java
javaCopyEditString sql = "SELECT * FROM exhibits";
try (PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    while (rs.next()) {
        System.out.println(rs.getString("name"));
    }
}
```
