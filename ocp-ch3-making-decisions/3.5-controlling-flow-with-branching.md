# Controlling Flow with Branching

#### 🧭 Controlling Flow with Branching

### 🔍 Introduction: Conceptual Overview and Motivation

In programming, controlling flow means guiding the execution path of code. Branching statements extend basic loops by allowing programs to:

* Exit loops early,
* Skip certain iterations,
* Jump between different parts of nested loops.

This provides **flexibility** and **efficiency** when simple loop conditions aren’t enough. Mastering these concepts is essential for writing clear, maintainable, and performant Java code — and is vital for the OCP exam.

***

### 🔄 Nested Loops

#### 🧩 What Are Nested Loops?

* A **nested loop** is a loop inside another loop.
* Useful for working with **multi-dimensional data**, such as 2D arrays.
* The **outer loop** controls rows; the **inner loop** controls columns or elements inside each row.

#### 🔍 Why Use Nested Loops?

* To process complex structures like tables or grids.
* Each iteration of the outer loop triggers a full inner loop iteration.
* Enables exhaustive operations on every element in multi-dimensional collections.

#### 📚 Example: Mixing for-each and for loops with a 2D array

```java
int[][] myComplexArray = {
    {5, 2, 1, 3},
    {3, 9, 8, 9},
    {5, 7, 12, 7}
};

for (int[] mySimpleArray : myComplexArray) {           // Outer for-each loop
    for (int i = 0; i < mySimpleArray.length; i++) {   // Inner for loop
        System.out.print(mySimpleArray[i] + "\t");
    }
    System.out.println();
}
```

**Output:**

```
5    2    1    3
3    9    8    9
5    7    12   7
```

***

### 🏷️ Adding Optional Labels

#### 💡 What Are Labels?

* Labels are optional **identifiers** followed by a colon (`:`).
* They **name a loop or block**, allowing `break` or `continue` statements to refer to that label.
* Useful in nested loops to specify exactly which loop to break out of or continue.

#### 📋 Label Syntax

```java
LABEL_NAME: for (...) {
    // loop body
}
```

#### ⚠️ Important Notes

* Labels do **not** change loop behavior on their own.
* Typically uppercase and snake\_case for readability, e.g., `OUTER_LOOP`.
* Not required for single loops but very helpful in nested loops.

#### 📚 Example with labels on nested loops

```java
OUTER_LOOP: for (int[] row : myComplexArray) {
    INNER_LOOP: for (int i = 0; i < row.length; i++) {
        System.out.print(row[i] + "\t");
    }
    System.out.println();
}
```

***

### ⏹️ The `break` Statement

#### 🛑 Purpose

* Immediately **terminates the nearest enclosing loop or switch** statement.
* Control transfers to the first statement **after** the loop.

#### 🔖 Using `break` with labels

* You can specify which loop to break out of in nested loops.
* Without a label, `break` only exits the innermost loop.

#### 📚 Example: Breaking out of nested loops with a label

```java
PARENT_LOOP: for (int i = 0; i < list.length; i++) {
    for (int j = 0; j < list[i].length; j++) {
        if (list[i][j] == searchValue) {
            positionX = i;
            positionY = j;
            break PARENT_LOOP;  // Exit outer loop immediately
        }
    }
}
```

* This stops searching as soon as the first match is found.
* Without the label, only the inner loop would break.

***

### 🔄 The `continue` Statement

#### 🏃 Purpose

* Ends the **current iteration** of the nearest enclosing loop.
* Control jumps to the **loop’s condition check** to determine if it should continue.
* Skips any remaining code in the loop body for the current iteration.

#### 🔖 Using `continue` with labels

* Similar to `break`, labels specify which loop to continue in nested structures.
* Without a label, it applies to the innermost loop.

#### 📚 Example: Skipping specific iterations with `continue` and label

```java
CLEANING: for (char stable = 'a'; stable <= 'd'; stable++) {
    for (int leopard = 1; leopard < 4; leopard++) {
        if (stable == 'b' || leopard == 2) {
            continue CLEANING;  // Skip to next stable, skipping the rest of current iterations
        }
        System.out.println("Cleaning: " + stable + "," + leopard);
    }
}
```

**Output:**

```
Cleaning: a,1
Cleaning: c,1
Cleaning: d,1
```

* Removing the label makes `continue` apply only to the inner loop.

***

### 🔙 The `return` Statement

#### 🎯 Purpose

* Immediately exits the current **method**, returning control to the caller.
* Can be used to **exit loops early** inside methods.
* Often leads to cleaner code by avoiding deeply nested `break` or `continue` statements.

#### 📚 Example: Using `return` to exit nested loops by returning from method

```java
private static int[] searchForValue(int[][] list, int v) {
    for (int i = 0; i < list.length; i++) {
        for (int j = 0; j < list[i].length; j++) {
            if (list[i][j] == v) {
                return new int[] {i, j};  // Exit method immediately
            }
        }
    }
    return null;  // Not found
}
```

* This is often easier to read and debug than using `break` with labels.
* You **must know both** forms for the exam.

***

### 🚫 Unreachable Code

#### ⚠️ What Is Unreachable Code?

* Code immediately **following** a `break`, `continue`, or `return` in the same block is unreachable.
* The Java compiler flags this as an error because such code will never execute.

#### 📚 Example of unreachable code after `break`

```java
while (checkDate < 10) {
    checkDate++;
    if (checkDate > 100) {
        break;
        checkDate++; // DOES NOT COMPILE: unreachable
    }
}
```

* The compiler rejects code after `break`, `continue`, or `return` even if logically it might never run.
* This rule applies regardless of loop iteration count.

***

### 📋 Reviewing Branching: Quick Reference Table

| Control Statement | Supports Labels | Supports `break` | Supports `continue` | Supports `yield` (Java 14+) |
| ----------------- | --------------- | ---------------- | ------------------- | --------------------------- |
| `while`           | ✅ Yes           | ✅ Yes            | ✅ Yes               | ❌ No                        |
| `do/while`        | ✅ Yes           | ✅ Yes            | ✅ Yes               | ❌ No                        |
| `for`             | ✅ Yes           | ✅ Yes            | ✅ Yes               | ❌ No                        |
| `switch`          | ✅ Yes           | ✅ Yes            | ❌ No                | ✅ Yes                       |

***

### 🧠 Exam Tips

* Be comfortable **reading and tracing nested loops** with and without labels.
* Understand the **scope and behavior** of `break` and `continue` with and without labels.
* Remember that **`return` exits the method immediately** and can replace complex loop control.
* Watch out for **unreachable code errors** after `break`, `continue`, or `return`.
* Labels are **rarely used outside nested loops**, but the exam may test them.
* When facing complex branching questions, use scrap paper or a whiteboard to trace execution flow.

***

This comprehensive understanding of branching with loops is vital for writing effective Java code and passing the OCP Java 17 exam with confidence.t can make code harder to read if overused.

* Always consider **exam strategy**: manage your time wisely, skip complex questions at first, and come back if time permits.
