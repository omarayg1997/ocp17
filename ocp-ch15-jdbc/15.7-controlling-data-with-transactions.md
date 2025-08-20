# Controlling Data with Transactions

### 🧠 Pre-Topic Conceptual Explanation: Transactions and Data Integrity

Imagine you’re editing a document in a word processor. You make multiple changes, but instead of saving after every single edit, you want to save them all at once when you’re done. If something goes wrong, you want to discard all the edits and revert to the last saved version. This is exactly what **database transactions** do.

* **Transaction**: A group of one or more SQL statements executed as a single unit of work.
* Changes made in a transaction are either **all committed** (saved permanently) or **all rolled back** (discarded).
* This ensures **data integrity**—either everything succeeds, or nothing changes at all.

In JDBC, controlling transactions means managing when changes are permanently applied or discarded, rather than relying on default automatic commits.

***

## 1. **Committing and Rolling Back**

***

By default, most databases run in **autocommit mode**: each SQL statement is immediately committed upon completion.

#### Why Control Transactions?

* To group related changes (e.g., increasing elephant space and decreasing zebra space) into one atomic unit.
* If one part fails, rollback the entire transaction to avoid inconsistent state.
* Essential for operations that must maintain logical consistency.

***

#### Example: Transaction Controlling Elephant and Zebra Exhibit Sizes

```java
javaCopyEdittry (Connection conn = DriverManager.getConnection("jdbc:hsqldb:file:zoo")) {
    conn.setAutoCommit(false); // Turn off autocommit
    
    boolean elephantUpdated = updateRow(conn, 5, "African Elephant");
    boolean zebraUpdated = updateRow(conn, -5, "Zebra");

    if (!elephantUpdated || !zebraUpdated)
        conn.rollback(); // Undo all changes if either update failed
    else {
        // Check for invalid data before committing
        String sql = "SELECT COUNT(*) FROM exhibits WHERE num_acres <= 0";
        try (PreparedStatement ps = conn.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {

            rs.next();
            int count = rs.getInt(1);
            if (count == 0)
                conn.commit(); // Commit only if data is valid
            else
                conn.rollback(); // Rollback if invalid data found
        }
    }
}
```

***

#### Breakdown

* **`conn.setAutoCommit(false)`** disables automatic commit, so changes are grouped.
* Updates to elephant and zebra rows happen via a helper method `updateRow()`.
* If either update fails, `conn.rollback()` undoes all changes.
* Validation query ensures no negative or zero exhibit sizes before commit.
* If validation fails, rollback again.
* Always call **`commit()`** or **`rollback()`** explicitly to end a transaction.

***

#### Helper Method Example

```java
javaCopyEditprivate static boolean updateRow(Connection conn, int numToAdd, String name) throws SQLException {
    String sql = "UPDATE exhibits SET num_acres = num_acres + ? WHERE name = ?";
    try (PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setInt(1, numToAdd);
        ps.setString(2, name);
        return ps.executeUpdate() > 0;
    }
}
```

***

#### Exam-Relevant Rules & Exceptions

* Calling **`setAutoCommit(true)`** triggers an **automatic commit** if currently in manual commit mode.
* Closing a connection without committing or rolling back when `autoCommit=false` results in **undefined behavior** (driver-dependent commit or rollback).
* Always **explicitly commit or rollback** to avoid uncertain database states.
* `SQLException` is thrown if operations fail or if commit/rollback is called incorrectly.

***

## 2. **Bookmarking with Savepoints**

***

Transactions can be complex, and sometimes you want to rollback **partially** rather than undo everything since the transaction started.

#### What are Savepoints?

* Named **markers** within a transaction.
* Allow rollback to that specific point without rolling back the entire transaction.
* Give fine-grained control over partial rollbacks.

***

#### Example: Using Savepoints to Control Rollback

```java
javaCopyEditconn.setAutoCommit(false);

Savepoint sp1 = conn.setSavepoint();           // unnamed savepoint
// ... some database operations

Savepoint sp2 = conn.setSavepoint("second");   // named savepoint
// ... more operations

conn.rollback(sp2);  // Undo changes since sp2
// ... more operations

conn.rollback(sp1);  // Undo changes since sp1, including everything after sp2
```

***

#### Important Notes

* Savepoints can only be used if **autocommit is off**.
* Rolling back to a savepoint **removes all changes made after that savepoint**.
* Order matters: rolling back to an earlier savepoint after a later one is invalid and causes exceptions.
* Calling a plain `conn.rollback()` clears **all** savepoints.

***

## 3. **Reviewing Transaction APIs**

***

| Method                      | Description                                |
| --------------------------- | ------------------------------------------ |
| `setAutoCommit(boolean)`    | Enable/disable autocommit mode             |
| `commit()`                  | Commit current transaction                 |
| `rollback()`                | Rollback entire current transaction        |
| `rollback(Savepoint sp)`    | Rollback to a specific savepoint           |
| `setSavepoint()`            | Create a savepoint with autogenerated name |
| `setSavepoint(String name)` | Create a savepoint with a custom name      |

***

#### Usage Notes

* **Always turn off autocommit** (`setAutoCommit(false)`) to begin manual transaction control.
* **Set savepoints** after important steps to allow partial rollback.
* **Commit or rollback** at the end of your transaction to close it properly.
* Proper use prevents data corruption and ensures **atomicity**.

***

## 📋 Summary and Exam Tips

* The default JDBC mode is **autocommit = true** — each statement is committed immediately.
* Disable autocommit to **group multiple statements into a transaction**.
* Always **commit()** or **rollback()** explicitly when autocommit is false.
* **Rollback discards all changes** made since the last commit or rollback.
* **Savepoints** let you rollback to intermediate points in a transaction.
* If you close a connection without committing or rolling back, the outcome is **undefined**; always handle transactions explicitly.
* Know the exact JDBC methods for transaction control as they appear on the exam.
* Remember that **autocommit(true) triggers a commit** if it was previously false.

***

## 🧩 Conceptual Wrap-Up

Transactions are like saving work in stages. They ensure all-or-nothing execution of groups of statements, preserving database integrity. Savepoints give you finer control, enabling partial undo of a transaction.

Controlling commits and rollbacks is essential for real-world database apps and for the OCP exam.

***

## Example Recap

```java
javaCopyEdit// Turn off autocommit
conn.setAutoCommit(false);

// Perform multiple updates
boolean update1 = updateRow(conn, 5, "Elephant");
boolean update2 = updateRow(conn, -5, "Zebra");

if (!update1 || !update2) {
    conn.rollback(); // Undo all if something failed
} else {
    // Check for invalid data
    String sql = "SELECT COUNT(*) FROM exhibits WHERE num_acres <= 0";
    try (PreparedStatement ps = conn.prepareStatement(sql);
         ResultSet rs = ps.executeQuery()) {
        rs.next();
        if (rs.getInt(1) == 0) {
            conn.commit(); // Save changes only if valid
        } else {
            conn.rollback();
        }
    }
}

// Using savepoints
conn.setAutoCommit(false);
Savepoint sp1 = conn.setSavepoint();
// ... some work
Savepoint sp2 = conn.setSavepoint("midpoint");
// ... some more work
conn.rollback(sp2); // Undo changes since sp2
conn.rollback(sp1); // Undo changes since sp1
```
