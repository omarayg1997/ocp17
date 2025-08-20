# Understanding Data Types

## 🧱 Understanding Data Types

Java supports two fundamental types of data: **primitive types** and **reference types**. Understanding how they differ is essential for writing correct and efficient code. This chapter lays the foundation for working with variables, memory, and object behavior.

> 🧠 **Conceptual Insight**\
> Primitive types are like raw ingredients (flour, sugar, salt): small, fixed-size units you can use immediately. Reference types are like labeled boxes: they don’t contain the value itself, but point to where the value (an object) lives.

***

### 🔢 Using Primitive Types

Primitives are the most basic data elements in Java. They are **not objects** and are stored directly in memory. Java has **eight** primitive types, covering booleans, numbers, and characters.

#### 📦 1. The Primitive Types

| 🔑 Keyword | 📚 Type                  | 🔽 Min Value   | 🔼 Max Value      | 🔧 Default | 💡 Example |
| ---------- | ------------------------ | -------------- | ----------------- | ---------- | ---------- |
| `boolean`  | true or false            | N/A            | N/A               | `false`    | `true`     |
| `byte`     | 8-bit integral           | –128           | 127               | `0`        | `123`      |
| `short`    | 16-bit integral          | –32,768        | 32,767            | `0`        | `123`      |
| `int`      | 32-bit integral          | –2,147,483,648 | 2,147,483,647     | `0`        | `123`      |
| `long`     | 64-bit integral          | –2⁶³           | 2⁶³–1             | `0L`       | `123L`     |
| `float`    | 32-bit floating-point    | \~±1.4×10⁻⁴⁵   | \~±3.4×10³⁸       | `0.0f`     | `123.45f`  |
| `double`   | 64-bit floating-point    | \~±4.9×10⁻³²⁴  | \~±1.8×10³⁰⁸      | `0.0`      | `123.456`  |
| `char`     | 16-bit Unicode character | `\u0000` (0)   | `\uffff` (65,535) | `\u0000`   | `'a'`      |

> ⚠️ **Exam Tip**\
> You are expected to know the relative **size hierarchy**, **default values**, and general **range**. Exact byte ranges are provided in the question if needed.

> 🧩 **Clarification**\
> 🔹 `String` is **not** a primitive type. It is a class but often mistaken for one due to built-in syntax support (e.g., `"hello"`).

***

#### ✍️ 2. Writing Literals

A **literal** is a fixed value written directly in code.

```java
long max = 3123456789;      // ❌ DOES NOT COMPILE (too big for int)
long max = 3123456789L;     // ✅ With L suffix, it’s a long
float pi = 3.14f;           // ✅ Requires f
```

> 🧠 **Why Suffixes Matter**

* Without `f`, decimals default to `double`.
* Without `L`, integers default to `int`.

> ⚠️ **Best Practice**\
> Always use uppercase `L` for `long` to avoid confusion with the digit `1`.

***

#### ➖ 3. Literals and the Underscore Character

Underscores (`_`) help make large numbers more readable.

```java
int million1 = 1000000;
int million2 = 1_000_000;   // ✅ Easier to read
```

🚫 **Invalid uses of `_`:**

```java
double a = _1000.00;     // ❌ Cannot start with _
double b = 1000_.00;     // ❌ Cannot be before or after .
```

✅ **Valid but ugly:**

```java
double ok = 1_0__00.0_0;  // ✅ Compiles, but not recommended
```

***

### 📦 Using Reference Types

A **reference type** is any object. It doesn’t store the value itself, but stores a **pointer** to the memory address of the object.

```java
String greeting;
greeting = new String("Hello");
```

* `greeting` is a **reference** that points to a `String` object.
* The `new` keyword creates a new object in memory.

> 🧠 **Conceptual Insight**\
> Primitive = value in memory.\
> Reference = address in memory (can be `null`).
>
>
>
> * <mark style="color:$success;">**Primitive variables**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">and</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**references themselves**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">are stored on the</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**stack**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(in method frames).</mark>
> * <mark style="color:$success;">The</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**actual objects**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(for references) live on the</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**heap**</mark><mark style="color:$success;">.</mark>
> * <mark style="color:$success;">The</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**reference**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is just a small pointer (like a remote control).</mark>
>
>

| Operation                                                                                                                        | Primitives                                           | References                                                             |
| -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------- |
| <mark style="color:$success;">Assignment</mark>                                                                                  | <mark style="color:$success;">Copies value</mark>    | <mark style="color:$success;">Copies address</mark>                    |
| <mark style="color:$success;">Comparison (</mark><mark style="color:$success;">`==`</mark><mark style="color:$success;">)</mark> | <mark style="color:$success;">Compares values</mark> | <mark style="color:$success;">Compares addresses</mark>                |
| <mark style="color:$success;">Can be null</mark>                                                                                 | ❌ <mark style="color:$success;">No</mark>            | ✅ <mark style="color:$success;">Yes</mark>                             |
| <mark style="color:$success;">Stored where</mark>                                                                                | <mark style="color:$success;">Stack</mark>           | <mark style="color:$success;">Stack (reference) + Heap (object)</mark> |

***

### 🔍 Distinguishing Between Primitives and Reference Types

| Feature            | Primitive Type          | Reference Type             |
| ------------------ | ----------------------- | -------------------------- |
| 🔡 Case Convention | lowercase (e.g., `int`) | Uppercase (e.g., `String`) |
| 🧠 Stores          | Value directly          | Memory address             |
| ❌ Can be null?     | ❌ No                    | ✅ Yes                      |
| 📞 Method support  | ❌ No methods            | ✅ Can call methods         |

```java
String word = "hello";
int len = word.length();     // ✅ Works
int bad = len.length();      // ❌ DOES NOT COMPILE
```

```java
int x = null;                // ❌ Cannot assign null
String s = null;             // ✅ Valid
```

***

### 🪙 Creating Wrapper Classes

Every primitive has a **corresponding wrapper class** that is an object.

#### 🔁 Why use wrapper classes?

* To store primitives in collections (`List<Integer>`)
* To use `null` values
* To call utility methods
* For conversions (e.g., from `String` to `int`)

| Primitive | Wrapper Class | Inherits `Number`? | Example                    |
| --------- | ------------- | ------------------ | -------------------------- |
| `boolean` | `Boolean`     | ❌ No               | `Boolean.valueOf(true)`    |
| `byte`    | `Byte`        | ✅ Yes              | `Byte.valueOf((byte) 1)`   |
| `short`   | `Short`       | ✅ Yes              | `Short.valueOf((short) 1)` |
| `int`     | `Integer`     | ✅ Yes              | `Integer.valueOf(123)`     |
| `long`    | `Long`        | ✅ Yes              | `Long.valueOf(123L)`       |
| `float`   | `Float`       | ✅ Yes              | `Float.valueOf(1.0f)`      |
| `double`  | `Double`      | ✅ Yes              | `Double.valueOf(1.0)`      |
| `char`    | `Character`   | ❌ No               | `Character.valueOf('c')`   |

```java
Integer i = Integer.valueOf("123");
int x = Integer.parseInt("123");
```

#### 🧰 Useful Methods

All numeric wrappers provide:

* `byteValue()`, `intValue()`, `doubleValue()` (conversions)
* `Integer.max(a, b)`, `min()`, `sum()` (static utilities)

```java
Double d = Double.valueOf("200.99");
System.out.println(d.byteValue());    // -56 (wrapped)
System.out.println(d.intValue());     // 200 (truncated)
```

> ⚠️ **Precision Loss Alert**\
> Be cautious: converting from `double` to `int` or `byte` may truncate or overflow.

***

### 📝 Defining Text Blocks (Multiline Strings)

<figure><img src="../.gitbook/assets/image (85).png" alt=""><figcaption></figcaption></figure>

Java supports **text blocks** for cleaner multiline Strings. These are enclosed in triple double-quotes (`"""`).

#### ✅ Why Use Text Blocks?

* No need for `\n` or escaping quotes
* Preserves essential formatting
* Easier to read

```java
String block = """
"Java Study Guide"
 by Scott & Jeanne""";
```

> 🧠 **Whitespace Rules**

* **Essential**: Inside the vertical alignment (kept in output)
* **Incidental**: Leading spaces outside alignment (ignored)

***

#### 📏 Text Block Examples

```java
String block = """
 doe \
 deer""";
```

🧾 **Output**: `doe deer` (1 line – `\` suppresses newline)

```java
String block = """
 doe \n
 deer
""";
```

🧾 **Output**: 4 lines (includes newline and closing line)

```java
String weird = """
 "doe\"\"\"
 \"deer\""""
""";
System.out.print("*" + weird + "*");
```

🧾 **Output**:

```
* "doe"""
 "deer"""
*
```

***

#### 🧮 Text Block Formatting Table

| 🧩 Formatting            | 📦 Regular String | 📦 Text Block             |
| ------------------------ | ----------------- | ------------------------- |
| `\"`                     | Quote             | Quote                     |
| `\"\"\"`                 | Invalid           | Triple quote (escaped)    |
| `\s`                     | Space             | Space (preserved)         |
| `_` or space at line end | Preserved         | Ignored (unless `\` used) |
| `\` at end of line       | Invalid           | Joins with next line      |

***

## ✅ Recap Checklist for the Exam

✔ Know the 8 primitive types and their sizes\
✔ Understand literals and use of suffixes (`L`, `f`)\
✔ Underscore rules in numbers\
✔ Difference between primitives vs reference types\
✔ Nullability: primitives ❌, references ✅\
✔ Wrapper classes, `valueOf()`, and parsing\
✔ Precision loss in type conversions\
✔ Text block syntax, formatting, and escape characters
