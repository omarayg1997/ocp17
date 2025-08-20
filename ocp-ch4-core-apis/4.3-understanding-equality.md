# Understanding Equality

### 🌟 Pre-Topic Conceptual Overview

#### Why Equality Matters in Java

In human terms, "equality" can mean different things. Two people can wear identical clothes, but they’re still two different individuals. Similarly, two objects in Java might contain the same data but be distinct in memory. Or they might even be _exactly the same object_.

Java gives us **two primary ways** to test for equality:

* **`==` (Reference Equality):** Are these two references pointing to the _same_ object in memory?
* **`.equals()` (Logical/Content Equality):** Are these two objects _logically_ equal in terms of their content?

Understanding the difference is critical, especially with mutable vs immutable types, string pooling, and objects that do or do not override `equals()`.

***

### 🔍 Comparing `==` and `.equals()`

#### 🔗 Reference Equality with `==`

* The `==` operator compares **whether two references point to the same object in memory**.
* It does _not_ compare content. It only checks if two variables refer to the _exact same memory address_.

**📌 Example: StringBuilder Reference Comparison**

```java
var one = new StringBuilder();
var two = new StringBuilder();
var three = one.append("a");

System.out.println(one == two);   // false → different objects
System.out.println(one == three); // true  → same object (append returns 'this')
```

* `one` and `two` are distinct objects, so `==` is `false`.
* `three` is just another name for the same object as `one`.

🔎 **Note:** This is not chaining in the traditional sense (i.e., multiple calls in a single line), but rather **shared references** through method return.

***

#### 🤝 Logical Equality with `.equals()`

* The `.equals()` method checks **if the content of two objects is equal**.
* Default implementation in `Object` is the same as `==` (reference equality).
* Many classes **override** `.equals()` to implement logical equality (e.g., `String`, `List`, `Integer`).

**📌 Example: String Equality via `.equals()`**

```java
var x = "Hello World";
var z = " Hello World".trim();

System.out.println(x.equals(z));  // true
```

* `.equals()` compares the characters in sequence.
* Even though `z` is created at runtime, as long as the characters match, `.equals()` returns `true`.

***

#### ❗ When Classes Do Not Override `.equals()`

If a class doesn't override `.equals()`, it inherits the default from `Object`, which behaves like `==`.

**📌 Example: StringBuilder Doesn’t Override `.equals()`**

```java
var sb1 = new StringBuilder("abc");
var sb2 = new StringBuilder("abc");

System.out.println(sb1.equals(sb2));               // false
System.out.println(sb1.toString().equals(sb2.toString())); // true
```

* Since `StringBuilder` doesn’t override `.equals()`, reference equality applies.
* To compare contents, convert to `String` first.

***

#### 🚫 Incompatible Type Comparison with `==`

```java
var name = "a";
var builder = new StringBuilder("a");

System.out.println(name == builder); // DOES NOT COMPILE
```

* Java prevents `==` comparison between **incompatible reference types**.
* You can only compare references of the **same or compatible** types.

***

### 🧵 The String Pool (Intern Pool)

#### 🧠 Concept: What is the String Pool?

* Java uses a special memory area in the JVM called the **String Pool**.
* It stores **unique String literals** to avoid duplication and save memory.
* When you write `"hello"` in code, it’s automatically placed in the pool.

#### 📌 Rules of the String Pool

* All **String literals** (e.g., `"hello"`) are automatically interned.
* Strings created at **runtime** (via concatenation, `trim()`, `new String()`, etc.) are _not_ automatically pooled.
* The pool is **only for immutable Strings**, allowing safe sharing.

***

### 🔍 String Equality & the Pool

#### ✅ Comparing Pooled Literals

```java
var x = "Hello World";
var y = "Hello World";

System.out.println(x == y); // true → same pooled reference
```

* Since both are string literals, they refer to the same object in the pool.
* if you change x it will refers to a **new object**, while `y` still refers to the original pooled `"Hello World"`.

***

#### ❌ Comparing Runtime Strings

```java
var x = "Hello World";
var z = " Hello World".trim();

System.out.println(x == z); // false
```

* `z` is created at runtime → new object → not pooled.
* Use `.equals()` to compare content instead.

***

#### ❌ Concatenation at Runtime

```java
var singleString = "hello world";
var concat = "hello ";
concat += "world";

System.out.println(singleString == concat); // false
```

* Even though the characters match, `concat` is computed at runtime → not pooled.

***

#### ❌ Explicit `new String(...)` Creates a New Object

```java
var x = "Hello World";
var y = new String("Hello World");

System.out.println(x == y); // false
```

* `new String(...)` creates a new object regardless of the pool.

***

### 🛠️ Using `.intern()` to Add to the Pool

#### What `.intern()` Does

* `.intern()` returns a canonical representation of the string from the pool.
* If the string is not already in the pool, it gets added.
* Use when memory optimization is essential (rare in real-world apps).

**📌 Example:**

```java
var name = "Hello World";
var name2 = new String("Hello World").intern();

System.out.println(name == name2); // true
```

* `name2` is forced into the pool → same reference as `name`.

***

### 🧮 Compile-Time vs Runtime Pooling

#### 💡 Compile-Time Constants Are Pooled

```java
var first = "rat" + 1;                   // compile-time constant
var second = "r" + "a" + "t" + "1";      // also compile-time
System.out.println(first == second);    // true
```

* Both are evaluated at compile time → pooled.

***

#### ❌ Runtime Expressions Are Not Pooled

```java
var third = "r" + "a" + "t" + new String("1"); // not pooled
System.out.println(first == third);           // false
System.out.println(first == third.intern());  // true
```

* Mixed with `new String(...)` → not pooled unless you explicitly call `.intern()`.

***

### 🧠 Best Practices and Exam Tips

#### ✅ Use `.equals()` for Comparison

* Always prefer `.equals()` to compare object content.
* Especially true for Strings, collections, and wrapper types.

#### 🚫 Don’t Use `==` for Strings Unless You Know They’re Interned

* Tricky bugs occur when assuming pooled behavior.
* Use `==` only when you _explicitly intend_ to check reference equality.

#### ⚠️ Understand Which Classes Override `.equals()`

* `String`, `Integer`, `List`, and other core types override `.equals()`.
* `StringBuilder`, `Object`, custom classes (unless overridden) do _not_.

#### 🧪 Watch Out for These Common Exam Traps:

| Code Pattern                              | Explanation                              |
| ----------------------------------------- | ---------------------------------------- |
| `"hello" == "hello"`                      | true — both are string literals (pooled) |
| `"hello" == new String("hello")`          | false — `new` creates a new object       |
| `"a" + 1 == "a1"`                         | true — compile-time concatenation        |
| `"a" + new String("1") == "a1"`           | false — runtime expression               |
| `sb1.equals(sb2)` for two `StringBuilder` | false — no override of `.equals()`       |
| `string == stringBuilder`                 | compilation error — incompatible types   |

***

### ✅ Summary

| Concept         | Use Case                      | Notes                                      |
| --------------- | ----------------------------- | ------------------------------------------ |
| `==`            | Compare references            | Only use when you care about _same object_ |
| `.equals()`     | Compare content               | Preferred method for logical equality      |
| `String`        | Overrides `.equals()`         | Use `.equals()` to compare value           |
| `StringBuilder` | Does not override `.equals()` | Convert to `String` before comparing       |
| String Pool     | Optimizes memory              | Only literals & compile-time constants     |
| `.intern()`     | Manually pool strings         | Rarely needed in modern code               |

***

### 🧭 Final Exam Guidance

* **Always** prefer `.equals()` for comparing String values.
* Know that some types (e.g., `StringBuilder`, custom classes) use reference equality unless `.equals()` is overridden.
* Be able to spot pooled vs non-pooled String examples — especially in concatenation, trimming, or use of `new`.
* Understand compiler behavior when comparing references of incompatible types.
* Know that runtime-generated Strings are not pooled unless `.intern()` is used.
