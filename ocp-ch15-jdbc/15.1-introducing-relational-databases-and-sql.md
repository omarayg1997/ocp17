# Introducing Relational  Databases and SQL

### 🧠 Pre-Topic Conceptual Introduction: What Is a Database?

Before diving into JDBC and SQL, it helps to understand **what a database is** through real-world analogies:

* A **file cabinet** is like a physical database. Each **folder** is like a **table**, and each **sheet of paper** is a **row**.
* On a computer, a **folder** represents a database, and the **files** inside are your data.

In Java, we interact with structured, organized databases—most commonly, **relational databases**, which store data in **tables** (rows and columns), much like a spreadsheet.

***

### 📊 What Is a Relational Database?

A **relational database**:

* Stores data in **tables** composed of rows and columns.
* Tables can be related to one another through **foreign keys**, enabling powerful modeling of real-world relationships.

There are two main ways to access relational data in Java:

| Access Method         | Description                                                                  |
| --------------------- | ---------------------------------------------------------------------------- |
| **JDBC**              | Java Database Connectivity — sends **SQL commands** directly to the database |
| **JPA** (not on exam) | Java Persistence API — accesses data as Java objects using **ORM**           |

> ✅ **Only JDBC is covered on the exam**, not JPA or NoSQL.

***

### 🧮 What Is SQL?

**SQL (Structured Query Language)** is the language used to:

* Retrieve, insert, update, and delete data in relational databases.
* SQL commands are **case-insensitive** (`select`, `SELECT`, `SeLeCt` all work).

You **don’t need to write full SQL statements on the exam**, but you **do need to recognize basic statements** and understand what they do.

***

### 🧷 Relational vs. NoSQL Databases

| Type               | Description                                  |
| ------------------ | -------------------------------------------- |
| Relational         | Uses tables (rows/columns), accessed via SQL |
| NoSQL (not tested) | Uses key/value pairs, documents, or graphs   |

***

### 📁 Running the Examples (Optional)

Examples in this chapter use **HyperSQL**, a lightweight, in-memory database requiring only one JAR file.

* Real-world alternatives: **MySQL**, **PostgreSQL**
* You don’t need to install or configure a database for the exam.
* Code examples are hosted on: [www.selikoff.net/ocp17](https://www.selikoff.net/ocp17)

***

### 🧱 Identifying the Structure of a Relational Database

<figure><img src="../.gitbook/assets/image (58).png" alt=""><figcaption></figcaption></figure>

Relational databases consist of **tables**. Each table has:

* **Columns** (fields) – represent properties (e.g., name, ID)
* **Rows** – each row represents one record (e.g., one animal)

Tables may relate to one another using **foreign keys**.

#### 📐 Example Schema: Zoo Database

**Two Tables**:

1. **exhibits** – Information about species in the zoo
2. **names** – Individual animals and which species they belong to

```
pgsqlCopyEditTable: exhibits
+----+------------------+-----------+
| id | name             | num_acres |
+----+------------------+-----------+
| 1  | African Elephant | 7.5       |
| 2  | Zebra            | 1.2       |

Table: names
+----+------------+--------+
| id | species_id | name   |
+----+------------+--------+
| 1  | 1          | Elsa   |
| 2  | 2          | Zoe    |
| 3  | 1          | Eddie  |
| 4  | 1          | Ester  |
| 5  | 2          | Zelda  |
```

#### 💡 Key Vocabulary

* **Primary Key**: Uniquely identifies a row (e.g., `id` in each table)
* **Foreign Key**: Points to a primary key in another table (`species_id` in `names`)
* **Row**: A record (e.g., one animal)
* **Column**: A field or attribute (e.g., `name`, `num_acres`)

> 🧠 You **do NOT need to know key constraints** (like primary or foreign keys) for the exam—but understanding the basic structure is helpful.

***

### ✍️ Writing Basic SQL Statements

SQL commands fall into four key categories, known as **CRUD** operations:

| CRUD Operation | SQL Keyword | Purpose                      |
| -------------- | ----------- | ---------------------------- |
| **Create**     | `INSERT`    | Add new data to the table    |
| **Read**       | `SELECT`    | Retrieve data from the table |
| **Update**     | `UPDATE`    | Modify existing rows         |
| **Delete**     | `DELETE`    | Remove rows from the table   |

> 🧠 These keywords **are testable**, even though you're **not expected to write** SQL.

***

#### 🔡 SQL Syntax Basics

* SQL is **case-insensitive**
* Data types in SQL:
  * `INTEGER`: whole number
  * `DECIMAL`: floating-point number (like `double`)
  * `VARCHAR(n)`: string with up to `n` characters

***

#### 💬 SQL Examples You Should Understand

| SQL Statement                                                                    | Explanation                                                        |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `INSERT INTO exhibits VALUES (3, 'Asian Elephant', 7.5);`                        | Adds a new row to the `exhibits` table. Values match column order. |
| `SELECT * FROM exhibits WHERE id = 3;`                                           | Retrieves all columns for rows with `id = 3`.                      |
| `UPDATE exhibits SET num_acres = num_acres + 0.5 WHERE name = 'Asian Elephant';` | Increases acreage for Asian Elephant rows by 0.5.                  |
| `DELETE FROM exhibits WHERE name = 'Asian Elephant';`                            | Removes any rows with that name.                                   |

***

### 🧩 Introducing the Interfaces of JDBC

JDBC is a **standard API** provided by Java to access relational databases. You’ll need to recognize **five key interfaces** for the exam.

> 🧠 Think of JDBC as similar to working with interfaces like `List` and implementations like `ArrayList`.

***

#### 📋 The 5 JDBC Interfaces You Must Know

| Interface           | Purpose                                                     |
| ------------------- | ----------------------------------------------------------- |
| `Driver`            | Registers and manages the database connection               |
| `Connection`        | Represents an active connection; sends commands to database |
| `PreparedStatement` | Executes parameterized SQL commands                         |
| `CallableStatement` | Executes stored procedures in the database                  |
| `ResultSet`         | Reads data returned from a query                            |

> 📌 These interfaces are implemented by **JDBC driver classes**, such as MySQL or PostgreSQL drivers.

***

#### 🧱 Key JDBC Concepts

* JDBC drivers are distributed as **JAR files**, e.g., `mysql-connector-java-5.1.36.jar`
* You don’t interact with the implementing classes—**only the interfaces**.
* The driver implementations are **vendor-specific** (MySQL, PostgreSQL, etc.)
* For exam purposes, the implementation details are **not required**.

***

#### 🖼️ Summary Diagram (Conceptual)

```
pgsqlCopyEdit[Driver JAR] --> Implements:
 ┌────────────┐
 │  Driver    │  --> Establishes DB connection
 │ Connection │  --> Sends commands
 │ PreparedStatement │ --> Executes SQL
 │ CallableStatement │ --> Calls stored procs
 │ ResultSet  │  --> Retrieves query results
 └────────────┘
```

***

### ✅ Summary Review Checklist

* [ ] Can you explain what a relational database is?
* [ ] Do you know the CRUD operations and their SQL equivalents?
* [ ] Can you identify basic SQL statements and understand their purpose?
* [ ] Do you recognize the five JDBC interfaces?
* [ ] Do you understand that implementation classes come from external drivers?

***

### 🏁 Final Thoughts

This chapter introduces how Java applications interact with relational databases using **SQL and JDBC**. You don’t need to be a SQL expert, but **you must understand CRUD operations**, **relational structure**, and **how JDBC works** using its five core interfaces. With these tools, Java can efficiently interact with real-world data systems—making this one of the most powerful features of the language, and a key OCP exam topic.
