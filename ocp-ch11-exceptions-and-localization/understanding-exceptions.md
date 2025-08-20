# Understanding Exceptions

## 🧯 Understanding Exceptions

Programs can fail for many reasons — from programming mistakes to external disruptions. Java uses **exceptions** to detect and manage these abnormal situations, allowing your program to either **recover** or **fail gracefully**.

***

### 🧠 The Role of Exceptions

#### 🎡 **Analogy: Java at the Zoo**

Imagine Java as a child visiting the zoo:

* **Happy Path**: Everything goes smoothly — no exceptions thrown.
* **Handled Disruption**: Child trips, gets up alone, keeps going (like a `try-catch` block).
* **Unhandled Disruption**: Child cries, parent steps in — the method doesn’t handle the exception and delegates it (using `throws`).

#### 💡 **Why Exceptions?**

* Exceptions separate **normal logic** from **error-handling logic**, making code clearer and more maintainable.
* Unlike return codes (e.g., `-1`), exceptions **cannot be ignored** accidentally — the compiler enforces their handling.

***

### 🧬 Understanding Exception Types

<figure><img src="../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

All exception types in Java inherit from `java.lang.Throwable`. They fall into three main categories:

```
phpCopyEditjava.lang.Throwable
├── java.lang.Exception
│   └── java.lang.RuntimeException
└── java.lang.Error
```

***

#### ✅ 1. Checked Exceptions

**📘 Definition**

* Subclasses of `Exception`, **excluding** `RuntimeException`.
* These are **anticipated problems** (e.g., file not found, invalid input).
* Must be **handled** or **declared** — enforced by the compiler.

**📌 Handle or Declare Rule**

If your code might throw a checked exception:

* You must wrap it in a `try-catch` block **or**
* Declare it using `throws` in the method signature.

**🔤 Example**

```java
javaCopyEditvoid fall(int distance) throws IOException {
  if (distance > 10) {
    throw new IOException();
  }
}
```

Or handle it:

```java
javaCopyEditvoid fall(int distance) {
  try {
    if (distance > 10) {
      throw new IOException();
    }
  } catch (Exception e) {
    e.printStackTrace();
  }
}
```

***

#### ⚠️ 2. Unchecked Exceptions

**📘 Definition**

* Subclasses of `RuntimeException`.
* Represent **unexpected programming errors** (e.g., `NullPointerException`, `ArrayIndexOutOfBoundsException`).
* **No need to handle or declare** them — but you can.

**📌 Characteristics**

* Java allows, but doesn’t require, handling them.
* Common in code — but **should be avoided** for flow control.

**🔤 Example**

```java
javaCopyEditvoid fall(String input) {
  System.out.println(input.toLowerCase()); // Might throw NullPointerException
}
```

***

#### 💣 3. Error and Throwable

**📘 Definition**

* Subclasses of `Error` represent **serious system failures** (e.g., `OutOfMemoryError`, `StackOverflowError`).
* Not meant to be caught or recovered from.
* `Throwable` is the parent of all exceptions and errors — usually not handled directly.

***

#### 📝 4. Reviewing Exception Types

| Type         | Is subclass of                       | Can be caught? | Must be handled/declared? |
| ------------ | ------------------------------------ | -------------- | ------------------------- |
| ✅ Checked    | `Exception` (not `RuntimeException`) | ✔️ Yes         | ✔️ Yes                    |
| ⚠️ Unchecked | `RuntimeException`                   | ✔️ Yes         | ❌ No                      |
| 💣 Error     | `Error`                              | 🚫 No          | ❌ No                      |

***

### 🎯 Throwing an Exception

Any code can throw an exception — either due to a **runtime condition** or **explicitly with `throw`**.

#### 🔤 Example 1: Implicit (runtime) exception

```java
javaCopyEditString[] animals = new String[0];
System.out.println(animals[0]); // Throws ArrayIndexOutOfBoundsException
```

#### 🔤 Example 2: Explicit throw

```java
javaCopyEditthrow new RuntimeException("Ow! I fell.");
```

***

### 🔄 `throw` vs. `throws`

| Keyword  | Used In               | Purpose                                   |
| -------- | --------------------- | ----------------------------------------- |
| `throw`  | Inside method body    | To **throw** an actual exception instance |
| `throws` | In method declaration | To **declare** possible exceptions thrown |

**🔤 Example**

```java
javaCopyEdit// DECLARING
void read() throws IOException { ... }

// THROWING
throw new IOException("File not found");
```

**🧠 Exam Trap:**

```java
javaCopyEditthrow RuntimeException(); // ❌ DOES NOT COMPILE (missing 'new')
```

***

### 📞 Calling Methods That Throw Exceptions

When calling a method that declares a **checked exception**, the caller must:

* Catch the exception in a `try-catch`, or
* Declare it with `throws`.

**🔤 Example**

```java
javaCopyEditclass NoMoreCarrotsException extends Exception {}

public static void main(String[] args) throws NoMoreCarrotsException {
    eatCarrot();
}

private static void eatCarrot() throws NoMoreCarrotsException {}
```

**❌ Common Compile Error**

```java
javaCopyEditprivate void eatCarrot() {}

public void bad() {
  try {
    eatCarrot(); // Method does not throw exception
  } catch (NoMoreCarrotsException e) {} // ❌ Unreachable
}
```

***

### 🧬 Overriding Methods with Exceptions

#### 📘 Rule

A subclass **cannot declare broader** or **new checked exceptions** than the superclass.

**❌ Not Allowed**

```java
javaCopyEditclass Hopper {
  public void hop() {}
}

class Bunny extends Hopper {
  public void hop() throws IOException {} // ❌ DOES NOT COMPILE
}
```

**✔️ Allowed Variations**

* Declaring **fewer** checked exceptions
* Declaring **subclasses** of the parent exception
* Removing `throws` entirely

```java
javaCopyEditclass Hopper {
  public void hop() throws IOException {}
}

class Bunny extends Hopper {
  public void hop() {} // ✔️ Legal
}
```

***

### 🖨️ Printing an Exception

Three ways to print exceptions:

| Method                  | Output                                        |
| ----------------------- | --------------------------------------------- |
| `System.out.println(e)` | Class + message                               |
| `e.getMessage()`        | Message only                                  |
| `e.printStackTrace()`   | Full stack trace (most helpful for debugging) |

**🔤 Example**

```java
javaCopyEdittry {
  throw new RuntimeException("cannot hop");
} catch (Exception e) {
  System.out.println(e);             // java.lang.RuntimeException: cannot hop
  System.out.println(e.getMessage()); // cannot hop
  e.printStackTrace();                // Stack trace
}
```

***

### 🧪 Exam Tips and Gotchas

* ✅ Use `throws` only in method signatures; use `throw` to actually throw.
* ✅ Unreachable code **does not compile**, including a second `throw` after the first.
* ❌ Do not declare a `catch` for a checked exception if the `try` block can’t throw it.
* ❌ Never catch `Throwable` or `Error` in real-world code (but legal).
* ✅ Unchecked exceptions **don’t require** handling or declaring.

***

### ✅ Summary Checklist

| Concept                    | Key Points                                                     |
| -------------------------- | -------------------------------------------------------------- |
| Exception Types            | Checked (must handle), Unchecked (optional), Error (fatal)     |
| Handle or Declare Rule     | Applies to **checked exceptions** only                         |
| `throw` vs. `throws`       | `throw` throws; `throws` declares                              |
| Calling Exception Methods  | Must match thrown exceptions in `try`/`catch` or declare       |
| Overriding with Exceptions | Subclass methods can't throw new or broader checked exceptions |
| Printing Exceptions        | Use `printStackTrace()` for full debug info                    |
