# Getting Data from a ResultSet

### 🧠 Pre-Topic Conceptual Explanation: Why Getting Data from a ResultSet Matters

A database without a way to retrieve data is like a library without books. The `ResultSet` object in JDBC represents the data returned by a SQL query and acts like a cursor that traverses rows of data, allowing Java programs to process query results one row at a time.

* Think of `ResultSet` as a **cursor moving through rows of data**.
* The cursor starts **before the first row**, and you must advance it explicitly.
* You retrieve data from each row by **column name** or **column index**.

Understanding how to safely and efficiently get data from a `ResultSet` is crucial for working with databases in Java and is a frequent exam topic.

***

## 1. **Reading a ResultSet**

***

<figure><img src="../.gitbook/assets/image (62).png" alt=""><figcaption></figcaption></figure>

#### How to Loop Through Rows

A typical pattern to process all rows from a query uses a **while loop** with `rs.next()`:

```java
javaCopyEditString sql = "SELECT id, name FROM exhibits";
var idToNameMap = new HashMap<Integer, String>();

try (var ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {

    while (rs.next()) {
        int id = rs.getInt("id");
        String name = rs.getString("name");
        idToNameMap.put(id, name);
    }
}
System.out.println(idToNameMap); // {1=African Elephant, 2=Zebra}
```

***

#### Key Concepts About the Cursor

* **Initial position:** Before the first row (no data accessible).
* **`rs.next()` moves the cursor:** Returns `true` if there is a row, `false` if no more rows.
* Each loop iteration advances the cursor to the next row.

***

#### Accessing Columns: By Name or By Index

* **By column name:** `rs.getInt("id")` — more readable, safe if column order changes.
* **By column index:** `rs.getInt(1)` — counts start at **1** (not 0), just like with `PreparedStatement` parameters.

***

#### Reading a Single Row

If the query returns **only one row**, use an **if statement** instead of a while loop:

```java
javaCopyEditvar sql = "SELECT count(*) FROM exhibits";
try (var ps = conn.prepareStatement(sql);
     var rs = ps.executeQuery()) {
    if (rs.next()) {
        int count = rs.getInt(1);
        System.out.println(count);
    }
}
```

***

#### Always Check `rs.next()` Before Getting Data

Calling getters without checking `rs.next()` can cause exceptions:

```java
javaCopyEditvar sql = "SELECT * FROM exhibits WHERE name='Not in table'";
try (var ps = conn.prepareStatement(sql);
     var rs = ps.executeQuery()) {
    rs.next();              // returns false — no rows found
    rs.getInt(1);           // throws SQLException — invalid cursor position
}
```

Similarly, forgetting to call `rs.next()` at all will cause:

```java
javaCopyEditvar sql = "SELECT count(*) FROM exhibits";
try (var ps = conn.prepareStatement(sql);
     var rs = ps.executeQuery()) {
    rs.getInt(1);           // SQLException — cursor before first row
}
```

***

#### Common Errors to Recognize

| Mistake                             | Result                              |
| ----------------------------------- | ----------------------------------- |
| Calling getter before `rs.next()`   | `SQLException` (invalid cursor)     |
| Accessing non-existent column name  | `SQLException` ("Column not found") |
| Accessing column index out of range | `SQLException`                      |

***

## 2. **Getting Data for a Column**

***

#### Common `ResultSet` Getter Methods to Know

| Method         | Returns   | Typical SQL Type |
| -------------- | --------- | ---------------- |
| `getBoolean()` | `boolean` | BOOLEAN          |
| `getDouble()`  | `double`  | DOUBLE           |
| `getInt()`     | `int`     | INTEGER          |
| `getLong()`    | `long`    | BIGINT           |
| `getString()`  | `String`  | CHAR, VARCHAR    |
| `getObject()`  | `Object`  | Any              |

* **Note:** No `getChar()` method exists.
* `getObject()` returns the column value as an `Object`. For primitives, it returns the wrapper type.
* The exam will not try to trick you with non-existent getters.

***

#### Example: Using `getObject()` with Pattern Matching (Java 17)

```java
javaCopyEditvar sql = "SELECT id, name FROM exhibits";
try (var ps = conn.prepareStatement(sql);
     var rs = ps.executeQuery()) {

    while (rs.next()) {
        Object idField = rs.getObject("id");
        Object nameField = rs.getObject("name");
        if (idField instanceof Integer id)
            System.out.println(id);
        if (nameField instanceof String name)
            System.out.println(name);
    }
}
```

***

## 3. **Using Bind Variables**

***

When your query has parameters (`?`), you must:

1. Create the `PreparedStatement`.
2. Set the bind variables.
3. Execute the query to get a `ResultSet`.

***

#### Nested try-with-resources Example

```java
javaCopyEditvar sql = "SELECT id FROM exhibits WHERE name = ?";

try (var ps = conn.prepareStatement(sql)) {
    ps.setString(1, "Zebra");

    try (var rs = ps.executeQuery()) {
        while (rs.next()) {
            int id = rs.getInt("id");
            System.out.println(id);
        }
    }
}
```

***

#### Important Flow Notes:

* Setting bind variables must happen **before** executing the query.
* You need a nested try-with-resources for the `ResultSet` because it depends on execution **after** parameters are set.

***

## 📋 Summary and Exam Tips

* **Always use `rs.next()` to advance the cursor before getting data.**
* **Column indexes start at 1, not 0.**
* Prefer column names over indexes for clarity and flexibility.
* Know the main getter methods (`getInt`, `getString`, `getObject`, etc.).
* Understand how `SQLException` is thrown if:
  * Accessing data without calling `next()`
  * Requesting a non-existent column
  * Cursor is not positioned on a valid row
* When using parameters in queries, set bind variables **before** executing.
* Use nested try-with-resources when working with `PreparedStatement` and `ResultSet`.

***

## 🧩 Conceptual Wrap-Up

`ResultSet` is the main way to extract query results in JDBC. It is a cursor-based API where you must move to each row and retrieve data column by column. Mastering the `next()` method and getter methods is crucial for safe, effective database programming in Java and essential for the OCP Java 17 exam.

***

## Example Recap

```java
javaCopyEdit// Loop through all rows
while (rs.next()) {
    int id = rs.getInt("id");
    String name = rs.getString("name");
    // process data
}

// Single row retrieval
if (rs.next()) {
    int count = rs.getInt(1);
}

// Using bind variables and nested try
try (var ps = conn.prepareStatement("SELECT id FROM exhibits WHERE name = ?")) {
    ps.setString(1, "Zebra");
    try (var rs = ps.executeQuery()) {
        while (rs.next()) {
            int id = rs.getInt("id");
            System.out.println(id);
        }
    }
}
```
