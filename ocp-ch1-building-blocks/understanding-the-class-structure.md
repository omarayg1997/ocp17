# Understanding the Class Structure

### 🧠 **Conceptual Foundations & Analogy**

Think of a **Java class** as a **blueprint** or **recipe**:

* 🏗️ A **blueprint** defines how an object should be built (its fields and methods).
* 🍪 A **recipe** specifies ingredients (fields) and steps (methods) to make a dish (object).
* 🧍 A **class** defines the structure, but an **object** is the actual thing you use or manipulate in memory.

➡️ **Motivation:**\
Understanding how classes are structured is the foundation for writing clean, maintainable, and exam-compliant Java code.

***

### 🧩 **1. Fields and Methods**

#### 🔑 **Class Members**

* **Members** are the components inside a class:
  * **Fields (aka variables)** – represent the state.
  * **Methods (aka functions or procedures)** – represent behavior.

📌 **Rule of Thumb:**

> “Fields store the state; methods define what you can do with that state.”

***

#### 🧾 **Example: A Basic Class**

```java
public class Animal {
}
```

* `public` → access modifier; makes the class visible to other classes.
* `class` → declares a new class.
* `Animal` → the name of the class.

***

#### 📦 **Adding a Field**

```java
public class Animal {
    String name;
}
```

* `String name;` → declares a **field** called `name` of type `String`.
* `String` is a **class** in the Java API used to store text.

***

#### ⚙️ **Adding Methods**

```java
public class Animal {
    String name;

    public String getName() {
        return name;
    }

    public void setName(String newName) {
        name = newName;
    }
}
```

**📍 `getName()` Method**

* Returns the current value of the `name` field.
* **Return type**: `String`
* **Access modifier**: `public` (can be accessed from other classes)

**📍 `setName(String newName)` Method**

* Updates the value of `name`.
* **Return type**: `void` (doesn’t return anything)
* **Parameter**: `newName` of type `String`

**📌 Exam Concept: Method Signature**

> The method name and the parameter types form the **method signature**.

```java
public int numberVisitors(int month) {
    return 10;
}
```

✅ **Method Name**: `numberVisitors`\
✅ **Parameter**: `int month`\
✅ **Signature**: `numberVisitors(int)`

***

### 💬 **2. Comments**

Java supports **three types of comments** for documenting your code. Though comments aren’t evaluated during runtime, they’re essential for understanding and explaining code—especially during the exam where careful reading is crucial.

***

#### 1️⃣ **Single-Line Comments**

```java
// This is a single-line comment
```

* Begins with `//`
* Everything after `//` on that line is ignored by the compiler.

***

#### 2️⃣ **Multiline Comments**

```java
/*
 * This is a multiline comment
 */
```

* Starts with `/*` and ends with `*/`
* Often uses `*` at the beginning of lines for readability (optional)
* Can span multiple lines.

***

#### 3️⃣ **Javadoc Comments**

```java
/**
 * Javadoc comment for documentation
 * @author Omar
 */
```

* Starts with `/**` and ends with `*/`
* Used by the `javadoc` tool to generate API documentation.
* Common tags:
  * `@author`
  * `@param`
  * `@return`

🧪 **Exam Note:** You likely won’t be tested on writing Javadoc but should recognize the syntax.

***

#### 🧠 **Comment Quiz (from the book)**

Classify the following lines:

```java
/*
 * // anteater
 */
// bear
// // cat
// /* dog */
/* elephant */
/*
 * /* ferret */
 */
```

📝 **Answers:**

| Commented Text | Type                     |
| -------------- | ------------------------ |
| anteater       | Multiline comment        |
| bear           | Single-line comment      |
| cat            | Single-line comment      |
| dog            | Single-line comment      |
| elephant       | Multiline comment        |
| ferret         | ❌ Invalid (syntax error) |

📌 **Exam Tip:**

> Nested comments are not allowed. Compiler stops at the first `*/` and treats the rest as code.

***

### 📁 **3. Classes and Source Files**

Java source files must follow certain rules:

***

#### 🧱 **Top-Level Types**

* A **top-level type** is a type (class, interface, enum, record) defined directly within a `.java` file.
* A `.java` file can have **multiple top-level types**, but:
  * Only **one may be `public`**.
  * If a type is `public`, its name **must match the file name**.

***

#### 📌 **Example: Valid Top-Level Types**

```java
public class Animal {
    private String name;
}

class Animal2 { }
```

✅ Valid in `Animal.java`\
❌ `public class Animal2` would not compile in this file.

***

#### 🔐 **Default (Package-Private) Classes**

```java
class Animal {
    String name;
}
```

* A class without an explicit access modifier is **package-private**.
* Accessible only within the same package.

***

#### 🧪 **Exam Tips and Rules**

* A `.java` file with a public class **must** be named after that class.
* You **can** define multiple classes in one file, but only **one** can be `public`.
* The compiler will reject mismatches between class name and file name when `public` is used.

***

### 🧾 **Summary & Key Takeaways**

| Concept                  | Description                                                        |
| ------------------------ | ------------------------------------------------------------------ |
| **Class**                | Blueprint for creating objects. Contains fields and methods.       |
| **Field**                | Variable representing object state.                                |
| **Method**               | Function operating on object state.                                |
| **Signature**            | Combination of method name + parameter types.                      |
| **Object**               | Instance of a class.                                               |
| **Reference**            | Variable that points to an object in memory.                       |
| **Comment Types**        | Single-line (`//`), Multiline (`/* */`), Javadoc (`/** */`)        |
| **Top-Level Type Rules** | Only one `public` class per file; must match the filename.         |
| **Access Modifiers**     | `public`, `package-private` (no modifier) affect class visibility. |

***

### 📚 **Practice Exercise**

🔍 Try writing your own `Car` class with:

* A `String` field for `model`
* A method to get the model
* A method to set the model
* One single-line comment
* One Javadoc comment

✅ Review for:

* Proper method signature
* Access modifier usage
* Syntax of comments

***

### 🧠 **Final Exam Tips**

* Read code carefully: especially nested or malformed comments.
* Know the difference between class structure (fields, methods) and file structure (top-level types).
* Expect questions that trick you with public class and filename mismatches.
* Be able to recognize different comment types and where they apply.



