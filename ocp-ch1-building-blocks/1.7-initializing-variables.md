# Initializing Variables

## 📦 Initializing Variables

> **🧠 Conceptual Analogy:**\
> Think of variables as boxes. You can't use a box until you put something inside it. In Java, before accessing a variable (a named storage location), you must ensure the box has a value. Whether you must fill it yourself or Java does it for you depends on the **kind of variable**: _local_, _instance_, or _class_.

This chapter teaches when and how Java initializes variables, and what happens when it doesn't.

***

### 🧭 Creating Local Variables

#### 🔍 What Is a Local Variable?

A **local variable** is:

* Declared within a method, constructor, or initializer block.
* Exists only during that block’s execution.
* Must be explicitly **initialized** before use — unlike instance or class variables.

```java
void printAge() {
    int age = 30; // local variable
    System.out.println(age);
}
```

***

#### 1️⃣ Final Local Variables

The `final` keyword makes a **local variable immutable** — once assigned, it **cannot be reassigned**.

```java
final int y = 10;
y = 15; // ❌ DOES NOT COMPILE
```

**⚠️ Final with References**

For object references (`final Type variableName`):

* You **cannot reassign** the reference.
* But you **can modify the object** it points to (if mutable).

```
final int[] favoriteNumbers = new int[10];
favoriteNumbers[0] = 42;      // ✅ OK
favoriteNumbers[0] = 50;       // ✅ Also OK
favoriteNumbers = null;       // ❌ DOES NOT COMPILE
```

<mark style="color:$success;">You're modifying</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**the object at the memory location**</mark><mark style="color:$success;">, not the reference.</mark>

<mark style="color:$success;">✅ This is allowed because the</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**reference hasn't changed**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">— it's still pointing to the same array.</mark>



### 🔁 <mark style="color:$success;">Analogy: Final Reference = Locked Remote Control</mark>

<mark style="color:$success;">Imagine:</mark>

* <mark style="color:$success;">The variable is a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**remote control**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(reference).</mark>
* <mark style="color:$success;">The object is a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**TV**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(the real object in memory).</mark>

#### <mark style="color:$success;">With</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`final`</mark><mark style="color:$success;">:</mark>

<mark style="color:$success;">🔐 You can still use the remote to</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**change the channel**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(modify the object)...</mark>

<mark style="color:$success;">...But you can't</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**swap it out for a new remote**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">that points to a different TV (reassign the reference).</mark>

***

### <mark style="color:$success;">✅ Summary Table</mark>

| Case             | Code                            | Compiles? | Why                           |
| ---------------- | ------------------------------- | --------- | ----------------------------- |
| Assigning once   | `final String s = "hi";`        | ✅         | Initial assignment allowed    |
| Reassigning      | `s = "bye";`                    | ❌         | Can't change reference        |
| Modifying object | `s.toUpperCase();`              | ✅         | Doesn’t reassign `s`          |
| final with array | `favoriteNumbers[0] = 99;`      | ✅         | Modifies array, not reference |
| Repointing array | `favoriteNumbers = new int[5];` | ❌         | Reassigning reference         |

***

### <mark style="color:$success;">🧠 Final Concept</mark>

> <mark style="color:$success;">`final`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">with a reference variable</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**locks the address**</mark><mark style="color:$success;">, not the contents.</mark>

* <mark style="color:$success;">You can</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**change the data**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">the reference points to (if mutable).</mark>
* <mark style="color:$success;">But you</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**cannot point the variable to a new object or null**</mark><mark style="color:$success;">.</mark>

<mark style="color:$success;">This distinction becomes especially important for:</mark>

* <mark style="color:$success;">`final`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">method parameters</mark>
* <mark style="color:$success;">Immutable vs mutable types</mark>
* <mark style="color:$success;">Thread safety and functional programming</mark>

***

#### 2️⃣ Uninitialized Local Variables

Java **does not assign default values** to local variables. Using one **before initialization** leads to a **compile-time error**.

**❌ Illegal Use Example:**

```java
public int notValid() {
    int y = 10;
    int x;
    int reply = x + y; // ❌ DOES NOT COMPILE — x not initialized
    return reply;
}
```

**✅ Legal Use with Delayed Initialization:**

```java
javaCopyEditpublic int valid() {
    int y = 10;
    int x;         // declared
    x = 3;         // initialized
    int reply = x + y;
    return reply;
}
```

> 🧠 **Important:** Declaring a variable is not the same as initializing it.

***

#### 🧠 Compiler Intelligence on Branches

Java’s compiler tracks variable flow **across branches** (like `if/else`) and flags if a variable might remain uninitialized.

**✅ Valid Example:**

```java
void findAnswer(boolean check) {
    int answer;
    if (check) {
        answer = 1;
    } else {
        answer = 2;
    }
    System.out.println(answer); // ✅ safe: always initialized
}
```

**❌ Invalid Example:**

```java
void findAnswer(boolean check) {
    int onlyOneBranch;
    if (check) {
        onlyOneBranch = 1;
    }
    System.out.println(onlyOneBranch); // ❌ MAY NOT COMPILE
}
```

> It **MAY NOT COMPILE** because if the condition _check_ is false _onlyOneBranch_ will not initialize.
>
> 🧪 **Exam Trap:** Uninitialized variables in partial branches often appear in trick questions. Look for both branches!

***

### 🧬 Passing Constructor and Method Parameters

Method and constructor parameters are:

* Treated like **pre-initialized** local variables.
* No need for the method to initialize them again.
* Caller must pass an initialized value.

```java
void findAnswer(boolean check) {} // check is initialized when passed

void checkAnswer() {
    boolean value;
    findAnswer(value); // ❌ DOES NOT COMPILE — value uninitialized
}
```

> ⚠️ The **caller** must initialize the parameter; the method **assumes** it's initialized.

***

### 🧱 Defining Instance and Class Variables

Unlike local variables, **instance** and **class** variables:

* **Do get default values** automatically
* **Do not need** explicit initialization before use

#### 🧍 Instance Variables

Declared **within a class** but **outside methods**.\
Each object has its **own copy**.

```java
public class Person {
    String name; // instance variable — defaults to null
}
```

#### 🏛️ Class Variables

Declared with `static`. Shared by **all instances** of the class.

```java
public class Person {
    static int population; // class variable — defaults to 0
}
```

#### 📌 Default Values

| Type        | Default Value |
| ----------- | ------------- |
| `int`       | `0`           |
| `double`    | `0.0`         |
| `boolean`   | `false`       |
| `char`      | `'\u0000'`    |
| Object refs | `null`        |

> 🧪 **Exam Tip:** Only **local variables** are _not_ automatically initialized. Fields are safe unless explicitly uninitialized in local blocks.

***

### 🪄 Inferring the Type with `var`

#### What is `var`?

Introduced in Java 10, the `var` keyword enables **local variable type inference**:

* Lets the compiler **infer the type** from the initialization expression.
* Works only for **local variables** (not fields, method parameters, or return types).

```java
public void example() {
    var name = "Zoo"; // inferred as String
    var count = 7;     // inferred as int
}
```

***

#### 1️⃣ Type Inference of `var`

* Type must be **inferrable on the same line**
* The type is fixed at compile time and **cannot change**

```java
var number = 7;      // int
number = 5;          // ✅ same type
number = "five";     // ❌ DOES NOT COMPILE
```

> ❌ Unlike JavaScript, `var` in Java is **not dynamically typed**.

***

#### 2️⃣ Examples with `var`

**❌ Uninitialized `var`**

```java
var question;      // ❌ DOES NOT COMPILE — no type to infer
```

Even this won’t help:

```java
if (check) answer = 1; else answer = 2;
var answer;         // ❌ still illegal: initialization not on same line
```

**❌ Mixed Declarations with `var`**

```java
int a, var b = 3;   // ❌ DOES NOT COMPILE
```

All variables in one statement must share the **same type and keyword**.

**❌ `var` with `null`**

```java
var nothing = null; // ❌ DOES NOT COMPILE — null has no type
```

However:

```java
var s = (String) null; // ✅ Compiler infers String
```

**❌ `var` in Fields or Parameters**

```java
var tricky = "Hello";       // ❌ instance variable — illegal
public int sum(var a, var b) { ... } // ❌ method parameters — illegal
```

***

#### 🎭 Legal Confusing Case

```java
package var;
public class Var {
    public void var() {
        var var = "var";    // ✅ all legal
    }
}
```

> 🧠 `var` is not a reserved _word_, but a **reserved type name**. It cannot be used as a type (e.g., class name), but **can be a variable or method name**.

***

### 🧑‍💼 `var` in the Real World

> **When to use `var`:**

* When the type is **obvious** from context.
* To reduce verbosity for **long type names**.

```java
var pile = new PileOfPapersToFileInFilingCabinet();
```

> 📚 For professional style guidance, see OpenJDK’s:\
> “Local Variable Type Inference: Style Guidelines”

***

### 🧾 Summary Table: When and How Java Initializes Variables

| Variable Type     | Declared In        | Default Initialized? | Can Use `var`? |
| ----------------- | ------------------ | -------------------- | -------------- |
| Local Variable    | Method/constructor | ❌ Must be manual     | ✅ Yes          |
| Instance Variable | Class (non-static) | ✅ Yes                | ❌ No           |
| Class Variable    | Class (static)     | ✅ Yes                | ❌ No           |
| Method Parameter  | Method signature   | ✅ Must be passed in  | ❌ No           |

***

### ✅ Key Exam Reminders

* ❗ **Local variables must be initialized before use**—the compiler won’t let you forget!
* ✅ `var` requires initialization on the **same line**
* ❌ `var` cannot be used for:
  * Fields (instance/class variables)
  * Parameters (method or constructor)
  * With `null` unless cast
* 🧠 Java tracks **all branches** in control flow when checking variable initialization.
* `final` prevents reassignment, not mutation (for objects).
* You’re changing the **contents of the object** — this is called **mutation**
