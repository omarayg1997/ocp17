# Closing Database Resources

### 🧠 Pre-Topic Conceptual Explanation: Why Closing Resources Matters

Imagine leaving the lights on in every room of your house when you leave—it wastes electricity and costs money. Similarly, database resources like connections, statements, and result sets consume valuable system resources. If these are not properly closed, your application can suffer from **resource leaks** that degrade performance or even crash.

Just like turning off lights when leaving, **closing JDBC resources** when finished is essential to keep your application efficient and stable.

***

## 1. **The Importance of Closing JDBC Resources**

***

* JDBC resources (e.g., **Connection**, **PreparedStatement**, **CallableStatement**, **ResultSet**) are **expensive** to create and maintain.
* Not closing them properly causes **resource leaks**, which eventually slow down or crash your program.
* The **try-with-resources** syntax (introduced in Chapter 11) is the recommended way to automatically close these resources.

***

#### Correct Order of Closing

When closing resources manually or via try-with-resources, the order matters:

1. **ResultSet** — closed first, because it depends on the statement.
2. **PreparedStatement** or **CallableStatement** — closed second.
3. **Connection** — closed last.

***

#### Why This Order?

* Closing a **Connection** will **automatically close** all its Statements and ResultSets.
* Closing a **Statement** will **automatically close** its ResultSets.
* Closing in the wrong order can lead to **exceptions** or **resource leaks**.

***

## 2. **Automatic Closing Behavior**

***

* When you **close a Connection**, all related Statements and ResultSets are also closed.
* When you **close a Statement**, all related ResultSets are also closed.
* This cascading close behavior means **closing the Connection is usually enough** to release all resources, but explicitly closing each resource in the correct order is considered a good practice.

***

## 3. **Common Pitfall: Writing a Resource Leak**

***

#### Example of a Problematic Pattern

```java
javaCopyEditpublic void bad() throws SQLException {
    var url = "jdbc:hsqldb:zoo";
    var sql = "SELECT not_a_column FROM names";
    var conn = DriverManager.getConnection(url);
    var ps = conn.prepareStatement(sql);
    var rs = ps.executeQuery();

    try (conn; ps; rs) {   // try-with-resources block starts *after* resource creation
        while (rs.next())
            System.out.println(rs.getString(1));
    }
}
```

***

#### What’s Wrong?

* If an exception is thrown **before** the `try-with-resources` block is entered (for example, at `ps.executeQuery()`), the resources `conn`, `ps`, and `rs` are **never closed**.
* This results in a **resource leak**.
* **Don’t** declare resources before `try` like this. Instead, declare and initialize them **inside** the try-with-resources parentheses.

***

## 4. **Best Practice: Using Try-With-Resources**

***

```java
javaCopyEditvar sql = "SELECT not_a_column FROM names";
var url = "jdbc:hsqldb:zoo";

try (var conn = DriverManager.getConnection(url);
     var ps = conn.prepareStatement(sql);
     var rs = ps.executeQuery()) {

    while (rs.next())
        System.out.println(rs.getString(1));

} catch (SQLException e) {
    System.out.println(e.getMessage());     // Human-readable error message
    System.out.println(e.getSQLState());    // Standardized SQL error code
    System.out.println(e.getErrorCode());   // Database-specific error code
}
```

***

#### Why This Pattern?

* All resources are declared and initialized **inside** the try-with-resources statement.
* If an exception is thrown during resource creation, any previously opened resources are still closed.
* This guarantees **no resource leaks** even if exceptions occur.

***

## 5. **Dealing with Exceptions**

***

* JDBC methods can throw **checked `SQLException`**.
* You should **handle or declare** these exceptions properly.
* The `SQLException` class provides useful methods for diagnosis:

| Method           | Description                                   |
| ---------------- | --------------------------------------------- |
| `getMessage()`   | Human-readable description of the error       |
| `getSQLState()`  | Standardized error code (five-character code) |
| `getErrorCode()` | Vendor-specific error code                    |

***

#### Example Output for an Invalid Column Name

```
sqlCopyEditColumn 'NOT_A_COLUMN' is either not in any table ...
42X04
30000
```

* You can look up the SQL state code and error code for more details depending on your database vendor.

***

## 6. **Additional Notes**

***

* When executing **multiple statements** from the same Statement object, JDBC **automatically closes the previous ResultSet**.
* Even so, it's safer and clearer to **close ResultSets explicitly**.
* Always **close your JDBC resources** to avoid performance issues and bugs related to resource exhaustion.

***

## 📋 Summary and Exam Tips

* **Always close JDBC resources**: ResultSet → Statement → Connection.
* Use **try-with-resources** to guarantee automatic closing even on exceptions.
* **Do not declare resources outside the try-with-resources parentheses** to avoid leaks if exceptions occur early.
* Closing a Connection also closes its Statements and ResultSets.
* When catching `SQLException`, use `getMessage()`, `getSQLState()`, and `getErrorCode()` for diagnostics.
* Understand the proper **order** of closing resources for exam questions.

***

## 🧩 Conceptual Wrap-Up

Closing JDBC resources properly is essential for avoiding resource leaks and ensuring robust, performant database applications. The try-with-resources construct is the best tool to automate this process safely, even when exceptions occur.

***

## Example Recap of Best Practice

```java
javaCopyEdittry (Connection conn = DriverManager.getConnection(url);
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {

    while (rs.next()) {
        System.out.println(rs.getString(1));
    }

} catch (SQLException e) {
    System.out.println(e.getMessage());
    System.out.println(e.getSQLState());
    System.out.println(e.getErrorCode());
}
```
