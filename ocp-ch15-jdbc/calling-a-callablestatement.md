# Calling a CallableStatement

### 🧠 Pre-Topic Conceptual Explanation: Stored Procedures & CallableStatement

In database applications, sometimes SQL code is stored **inside the database** itself as **stored procedures** instead of embedded directly in Java code. These procedures:

* Are **precompiled** and stored in the database.
* Help reduce network round trips by executing complex operations close to the data.
* Allow database experts to maintain complex logic.
* Vary in syntax and capabilities depending on the database vendor.

However, stored procedures add complexity and can reduce portability of your Java application because they are database-specific.

***

#### Why Use `CallableStatement`?

* The **`CallableStatement`** interface lets Java programs call these stored procedures.
* Unlike `PreparedStatement`, it supports **IN**, **OUT**, and **INOUT** parameters.
* Knowing how to call a stored procedure and handle parameters is important for the OCP exam, but writing stored procedures is **not** required.

***

## 1. **Calling a Procedure without Parameters**

***

Stored procedures can return data without taking parameters.

#### Example: Calling a No-Parameter Stored Procedure

```java
javaCopyEditString sql = "{call read_e_names()}";

try (CallableStatement cs = conn.prepareCall(sql);
     ResultSet rs = cs.executeQuery()) {

    while (rs.next()) {
        System.out.println(rs.getString(3));
    }
}
```

***

#### Key Points

* The SQL call syntax wraps the procedure name in braces `{call procedureName()}`.
* Use `conn.prepareCall()` instead of `prepareStatement()`.
* The procedure returns a `ResultSet`, processed just like a query result.
* Example procedure `read_e_names()` returns all rows with names starting with "E" or "e".

***

## 2. **Passing an IN Parameter**

***

Stored procedures often accept **input parameters** to filter or customize results.

#### Example: Procedure with an IN Parameter

```java
javaCopyEditvar sql = "{call read_names_by_letter(?)}";

try (var cs = conn.prepareCall(sql)) {
    cs.setString("prefix", "Z"); // or cs.setString(1, "Z");

    try (var rs = cs.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getString(3));
        }
    }
}
```

***

#### Key Points

* Use `?` as a placeholder for each parameter.
* Set the parameter using **name** or **index** (`1`-based).
* `IN` parameters are inputs only — must set their value before execution.
* Calling `executeQuery()` returns a `ResultSet`.

***

## 3. **Returning an OUT Parameter**

***

Some stored procedures return **output parameters** instead of or alongside a `ResultSet`.

#### Example: Procedure with an OUT Parameter

```java
javaCopyEditvar sql = "{?= call magic_number(?)}";

try (var cs = conn.prepareCall(sql)) {
    cs.registerOutParameter(1, Types.INTEGER);
    cs.execute();
    System.out.println(cs.getInt("num"));
}
```

***

#### Key Points

* `?=` at the start of the call syntax indicates an OUT (return) parameter.
* Must **register** OUT parameters using `registerOutParameter(index, type)` before execution.
* Use `execute()` (not `executeQuery()`) when the procedure returns no `ResultSet`.
* Retrieve OUT parameter values using getter methods like `getInt()`.

***

## 4. **Working with an INOUT Parameter**

***

`INOUT` parameters serve as **both input and output** parameters.

#### Example: Procedure with an INOUT Parameter

```java
javaCopyEditvar sql = "{call double_number(?)}";

try (var cs = conn.prepareCall(sql)) {
    cs.setInt(1, 8);                      // IN part: set value
    cs.registerOutParameter(1, Types.INTEGER);  // OUT part: register parameter

    cs.execute();
    System.out.println(cs.getInt("num"));
}
```

***

#### Key Points

* `INOUT` parameter requires **both** setting a value and registering the OUT parameter.
* Use `execute()` instead of `executeQuery()`.
* Behaves like a combination of IN and OUT parameters.

***

## 5. **Comparing CallableStatement Parameter Types**

***

| Parameter Type | Used for Input? | Used for Output? | Must Set Value | Must Register OUT Parameter | Can Include `?=` in Call Syntax |
| -------------- | --------------- | ---------------- | -------------- | --------------------------- | ------------------------------- |
| **IN**         | Yes             | No               | Yes            | No                          | No                              |
| **OUT**        | No              | Yes              | No             | Yes                         | Yes                             |
| **INOUT**      | Yes             | Yes              | Yes            | Yes                         | Yes                             |

***

## 6. **Using Additional Options**

***

When preparing statements (both `PreparedStatement` and `CallableStatement`), you can specify options that control:

#### ResultSet Types (cursor behavior):

* `ResultSet.TYPE_FORWARD_ONLY`: Cursor moves **forward only** (default).
* `ResultSet.TYPE_SCROLL_INSENSITIVE`: Cursor can move **forward and backward**, but **does not see changes** made to the database after query execution.
* `ResultSet.TYPE_SCROLL_SENSITIVE`: Cursor can move **forward and backward** and **sees changes** to the underlying data.

#### ResultSet Concurrency Modes:

* `ResultSet.CONCUR_READ_ONLY`: ResultSet is **read-only** (default).
* `ResultSet.CONCUR_UPDATABLE`: ResultSet can be **updated** (allows calling `updateRow()` and similar methods).

***

#### Usage Example:

```java
javaCopyEditconn.prepareCall(sql, ResultSet.TYPE_FORWARD_ONLY, ResultSet.CONCUR_READ_ONLY);
conn.prepareStatement(sql, ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_UPDATABLE);
```

* These options are passed as **integer constants**, not enums.
* **Order matters**: Type first, concurrency second.
* Some databases might not support all types and concurrency modes.

***

## 📋 Summary and Exam Tips

* Use `CallableStatement` to call stored procedures with `{call procedureName(...)}` syntax.
* IN parameters require `setX()` calls to assign values.
* OUT parameters must be registered with `registerOutParameter()` before execution.
* INOUT parameters need **both** setting the value and registering the OUT parameter.
* Use `executeQuery()` when expecting a `ResultSet`, and `execute()` otherwise.
* Parameter indices and names are both supported (indices start at 1).
* Brace `{}` syntax and registering OUT parameters **are required** for the exam.
* Know the meaning of ResultSet types and concurrency modes and their ordering.
* Always check the question’s database and API context but answer based on full JDBC spec (as in this book).

***

## 🧩 Conceptual Wrap-Up

`CallableStatement` bridges Java and database-stored logic, allowing efficient, precompiled execution of complex queries and operations. Knowing how to set parameters, register outputs, and execute procedures safely and correctly is a vital skill for advanced JDBC usage and the OCP Java exam.

***

## Example Recap

```java
javaCopyEdit// No parameter procedure returning ResultSet
try (CallableStatement cs = conn.prepareCall("{call read_e_names()}");
     ResultSet rs = cs.executeQuery()) {
    while (rs.next()) {
        System.out.println(rs.getString(3));
    }
}

// Procedure with IN parameter
try (CallableStatement cs = conn.prepareCall("{call read_names_by_letter(?)}")) {
    cs.setString("prefix", "Z");
    try (ResultSet rs = cs.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getString(3));
        }
    }
}

// Procedure with OUT parameter
try (CallableStatement cs = conn.prepareCall("{?= call magic_number(?)}")) {
    cs.registerOutParameter(1, Types.INTEGER);
    cs.execute();
    System.out.println(cs.getInt("num"));
}

// Procedure with INOUT parameter
try (CallableStatement cs = conn.prepareCall("{call double_number(?)}")) {
    cs.setInt(1, 8);
    cs.registerOutParameter(1, Types.INTEGER);
    cs.execute();
    System.out.println(cs.getInt("num"));
}
```
