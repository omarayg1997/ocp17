# Declaring Variables

## 🧱 Declaring Variables

In Java, **variables** are symbolic names for memory locations that hold data. This chapter dives deep into how to **declare**, **initialize**, and **name** variables properly, in accordance with both Java language rules and best practices.

> 🧠 **Conceptual Analogy**\
> Imagine naming labeled jars in a kitchen. Each jar (variable) must have a label (identifier) and contain something of a specific type (data like sugar, salt, or rice). You can’t put beans in a jar labeled “Flour,” and you can't have two jars with the same label.

***

### 🔠 Identifying Identifiers

#### 📌 What is an Identifier?

An **identifier** is the name you assign to variables, methods, classes, interfaces, and packages. It allows you to reference stored data or behavior by name.

#### ✅ Java Identifier Rules

There are **four core rules** for creating legal identifiers:

1. ✅ Must begin with:
   * A **letter** (`a–z`, `A–Z`)
   * A **currency symbol** (`$`, `¥`, `€`, etc.)
   * An **underscore** (`_`)
2. ✅ Can contain **digits** (`0–9`), but **not start** with them.
3. ❌ A **single underscore** (`_`) is not a valid identifier (since Java 9).
4. ❌ Cannot use a **Java reserved word** (e.g., `public`, `int`, `class`) as an identifier.

> 🔍 **Note:** Java is **case sensitive**, so `Public` is different from `public`—but avoid such confusing naming on the exam or in practice.

***

#### 📛 Reserved Keywords in Java

These words are **reserved by the compiler** and cannot be used as identifiers:

```plaintext
abstract, assert, boolean, break, byte, case, catch, char, class,
const*, continue, default, do, double, else, enum, extends,
final, finally, float, for, goto*, if, implements, import,
instanceof, int, interface, long, native, new, package, private,
protected, public, return, short, static, strictfp, super,
switch, synchronized, this, throw, throws, transient, try,
void, volatile, while
```

> 🚫 `const` and `goto` are **reserved but unused**—mainly for compatibility with other languages.

Also disallowed:

* `true`, `false`, `null` → These are **literal values**, not identifiers.

***

#### ✅ Examples of Legal Identifiers

```java
long okidentifier;
float $OK2Identifier;
boolean _alsoOK1d3ntifi3r;
char __SStillOkbutKnotsonice$;
```

#### ❌ Examples of Illegal Identifiers

```java
int 3DPointClass;       // starts with digit
byte hollywood@vine;    // invalid symbol (@)
String *$coffee;        // invalid symbol (*)
double public;          // uses reserved word
short _;                // single underscore not allowed
```

***

#### ✍️ camelCase and snake\_case

While legal identifiers can be creatively named, **Java conventions** provide readability:

| Convention   | Style Example | Usage                      |
| ------------ | ------------- | -------------------------- |
| `camelCase`  | `firstName`   | ✅ Variables, methods       |
| `PascalCase` | `ArrayList`   | ✅ Classes, interfaces      |
| `SNAKE_CASE` | `MAX_SPEED`   | ✅ Constants, enums         |
| `snake_case` | `first_name`  | ❌ Rarely used in Java code |

> 💡 **Exam Tip:** The exam may show **unconventional naming** to distract you—focus on legality, not aesthetics.

***

### 📚 Declaring Multiple Variables

Java allows declaring multiple variables in a **single statement**, but with strict syntax rules and exam traps.

#### 🔧 Basic Syntax

```java
String zooName = "The Best Zoo"; // Declare and initialize
```

You can also declare **multiple variables** of the **same type** in one line:

```java
String s1, s2;                     // 2 declared
String s3 = "yes", s4 = "no";      // 2 declared, 2 initialized
```

> ✅ You can initialize **some, all, or none** of the variables in a multi-variable declaration.

***

#### ⚠️ Initialization Traps

Consider this:

```java
void paintFence() {
    int i1, i2, i3 = 0;
}
```

| Variable | Declared | Initialized |
| -------- | -------- | ----------- |
| `i1`     | ✅        | ❌           |
| `i2`     | ✅        | ❌           |
| `i3`     | ✅        | ✅           |

> 💡 **Only `i3` is initialized.**\
> Each comma-separated segment is treated independently.

***

#### ❌ Illegal Multi-Type Declarations

```java
int num, String value;   // ❌ DOES NOT COMPILE
```

> ❗You **cannot mix types** in a single declaration. This is a **compiler error**.

***

#### ✅ Legal and Illegal Declarations Summary

```java
boolean b1, b2;                  // ✅ Legal, same type, uninitialized
String s1 = "1", s2;             // ✅ Legal, partial initialization
double d1, double d2;            // ❌ Cannot repeat type in same statement
int i1; int i2;                  // ✅ Legal, separate statements
int i3; i4;                      // ❌ Missing type for i4
```

➡ Rewritten form of line 8 for clarity:

```java
int i3;
i4;           // ❌ Invalid: no type declared
```

> 💡 **Exam Tip:** Be careful of semicolons `;`—they may separate independent statements.

***

### ✅ Best Practices

* Use one variable declaration per line when possible for readability.
* Follow Java naming conventions (camelCase, PascalCase).
* Don’t reuse reserved words or use underscores alone.
* Always initialize local variables before use—uninitialized variables **cause compile-time errors** if accessed.

***

### 📝 Exam Traps and Insights

| Scenario                        | Outcome                          |
| ------------------------------- | -------------------------------- |
| Single underscore `_` as name   | ❌ Compile error                  |
| Mixed-type multi-variable line  | ❌ Compile error                  |
| Uninitialized local use         | ❌ Compile error                  |
| Multiple statements on one line | ✅ If each is valid               |
| Re-declaring type in same line  | ❌ Not allowed                    |
| Skipped initialization          | ✅ But must initialize before use |

***

### ✅ Recap Checklist

✔ Legal identifier rules\
✔ Reserved words and illegal names\
✔ Java naming conventions\
✔ Declaring and initializing in one or more lines\
✔ Multiple variable declarations of **same** type\
✔ Mixing types = compilation error\
✔ Understand declaration vs. initialization\
✔ Semicolon misuse as an exam trick\
✔ Recognize valid vs. invalid patterns by eye

```
5: String s1 = "1", s2;
6: double d1, double d2;
7: int i1; int i2;
8: int i3; i4;
```
