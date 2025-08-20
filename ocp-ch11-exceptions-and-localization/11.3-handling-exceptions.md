# Handling Exceptions

<figure><img src="../.gitbook/assets/ChatGPT Image Jul 29, 2025, 01_39_10 PM.png" alt=""><figcaption></figcaption></figure>



### 🧠 Conceptual Analogy: Falling and Getting Back Up

Imagine a child walking in a zoo. If she trips and falls (an exception), she might get up by herself (handled internally), or her parent might help her (exception handling). Java gives us tools to **anticipate, catch, and recover** from unexpected problems—these are **exceptions**.

Java’s structured exception handling allows us to isolate risky code, react to problems gracefully, and always perform critical cleanup. The exception-handling mechanism ensures our applications can fail **safely and predictably**.

***

### 📦 Checked Exceptions vs. Errors

#### **✔️ Checked Exceptions (must be handled or declared):**

| Exception                  | Description                                                                 |
| -------------------------- | --------------------------------------------------------------------------- |
| `FileNotFoundException`    | Subclass of `IOException`. File does not exist.                             |
| `IOException`              | General I/O issue during read/write.                                        |
| `NotSerializableException` | Subclass of `IOException`. Serialization issue with non-serializable class. |
| `ParseException`           | Problem parsing input (e.g., dates).                                        |
| `SQLException`             | Problem interacting with a database.                                        |

#### **❌ Errors (not meant to be caught, typically fatal):**

| Error                         | Description                                                 |
| ----------------------------- | ----------------------------------------------------------- |
| `ExceptionInInitializerError` | Static initializer block fails and is uncaught.             |
| `StackOverflowError`          | Infinite recursion or excessive method calls.               |
| `NoClassDefFoundError`        | Class was available at compile time but missing at runtime. |

***

### 🛠️ Using try and catch Statements

<figure><img src="../.gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure>

#### **🔧 Motivation**

Separate **normal logic** from **error-handling logic** using `try` and `catch`.

```java
javaCopyEdittry {
    fall();
    System.out.println("never get here");
} catch (RuntimeException e) {
    getUp();
}
seeAnimals();
```

* `fall()` throws `RuntimeException`.
* The exception causes the try block to stop.
* Control jumps to the matching `catch`.

#### **🧠 Exam Insight**

* Curly braces `{}` are **mandatory** for both `try` and `catch`.
* Unlike `if` or `for`, **one-liners without braces are NOT allowed**.

#### **❌ Invalid Example (missing braces)**

```java
javaCopyEdittry // DOES NOT COMPILE
    fall();
catch (Exception e)
    System.out.println("get up");
```

#### **❌ Invalid Example (lonely try block)**

```java
javaCopyEdittry { fall(); } // DOES NOT COMPILE — missing catch/finally
```

***

### 🔗 Chaining catch Blocks

#### **🔧 Motivation**

Handle **different types** of exceptions with separate responses.

```java
javaCopyEditclass AnimalsOutForAWalk extends RuntimeException {}
class ExhibitClosed extends RuntimeException {}
class ExhibitClosedForLunch extends ExhibitClosed {}
```

```java
javaCopyEdittry {
    seeAnimal();
} catch (AnimalsOutForAWalk e) {
    System.out.print("try back later");
} catch (ExhibitClosed e) {
    System.out.print("not today");
}
```

#### ✅ Key Rules:

* **Only one catch block runs**, even if multiple could match.
* Java checks catch blocks **in order**.
* You **must not** list a **subclass after a superclass**, or you'll get **unreachable code**.

#### ❌ Invalid Order (subclass unreachable):

```java
javaCopyEditcatch (ExhibitClosed e) { ... }
catch (ExhibitClosedForLunch e) { ... } // DOES NOT COMPILE
```

#### ✅ Valid Order (specific → general):

```java
javaCopyEditcatch (ExhibitClosedForLunch e) { ... }
catch (ExhibitClosed e) { ... }
```

#### ⚠️ Catch block variable scope:

```java
javaCopyEditcatch (NumberFormatException e1) { System.out.println(e1); }
catch (IllegalArgumentException e2) { System.out.println(e1); } // ❌ e1 out of scope
```

***

### 🎭 Applying a Multi-catch Block

<figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

#### **🔧 Motivation**

Avoid repeating the same error-handling logic for multiple exception types.

```java
javaCopyEdittry {
    System.out.println(Integer.parseInt(args[1]));
} catch (ArrayIndexOutOfBoundsException | NumberFormatException e) {
    System.out.println("Missing or invalid input");
}
```

* Catch multiple unrelated exceptions **in a single block**.
* Use the **pipe `|`** between exception types.

#### ✅ Correct Syntax:

```java
javaCopyEditcatch (Exception1 | Exception2 | Exception3 e)
```

#### ❌ Incorrect Syntax:

```java
javaCopyEditcatch (Exception1 e1 | Exception2 e2)       // ❌ variable name must appear once
catch (FileNotFoundException | IOException e) // ❌ related exceptions — redundant
```

> 💡 You **cannot use subclasses of each other** in a multi-catch block.

***

### 🧹 Adding a finally Block

<figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

#### **🔧 Motivation**

Run cleanup logic (closing files, releasing resources) **no matter what happens**.

```java
javaCopyEdittry {
    seeAnimals();
    fall();
} catch (Exception e) {
    getHugFromDaddy();
} finally {
    seeMoreAnimals();
}
goHome();
```

#### ✅ Execution Order:

1. Try block runs.
2. If exception: catch runs → then finally.
3. If no exception: finally runs → then continues normally.

#### 🔥 Exception Masking with return

```java
javaCopyEditint goHome() {
    try {
        System.out.print("1");
        return -1;
    } catch (Exception e) {
        System.out.print("2");
        return -2;
    } finally {
        System.out.print("3");
        return -3; // THIS WINS
    }
}
```

🟰 Output: `13` or `23`, but return value is always `-3`\
→ **`finally` overrides return values** from both try and catch.

***

### 🚨 Exam Traps with finally

#### ❌ Invalid Order of Blocks:

```java
javaCopyEdittry { ... } finally { ... } catch (Exception e) { ... } // ❌
```

#### ❌ try Block Alone (no catch/finally):

```java
javaCopyEdittry { fall(); } // ❌ must have catch or finally
```

#### ✅ try-finally Without catch:

```java
javaCopyEdittry { fall(); } finally { System.out.println("all better"); }
```

#### 🧪 Example:

```java
javaCopyEditStringBuilder sb = new StringBuilder();
try {
    sb.append("t");
} catch (Exception e) {
    sb.append("c");
} finally {
    sb.append("f");
}
sb.append("a");
System.out.print(sb); // Outputs: tfa
```

***

### ❌ When finally May NOT Complete

```java
javaCopyEditfinally {
    info.printDetails();  // info might be null!
    System.out.print("Exiting");
    return "zoo";
}
```

* If `info` is `null`, `NullPointerException` is thrown.
* `System.out.print("Exiting")` and `return` are **never reached**.

***

### ⛔ System.exit() and finally

```java
javaCopyEdittry {
    System.exit(0);
} finally {
    System.out.print("Never going to get here"); // ❌ Not printed
}
```

* **Only exception to finally always running** is `System.exit()`.

***

### 📘 Summary

| Statement           | Purpose                                       |
| ------------------- | --------------------------------------------- |
| `try {}`            | Block with code that may throw exceptions     |
| `catch (Type e) {}` | Handles specific exceptions                   |
| \`catch (A          | B e) {}\`                                     |
| `finally {}`        | Always runs after try/catch—even with returns |

***

### 📝 Exam Tips

* Know which exceptions are **checked** and which are **unchecked**.
* **Always** use braces with `try`, `catch`, and `finally`.
* Never put a **superclass** catch before a **subclass**.
* Use `multi-catch` for unrelated exceptions with the **same logic**.
* **finally** always runs—**unless** `System.exit()` is called.
* `finally` can **override return values** or even throw its own exception.

***

### ✅ Practice Checklist

* [ ] Can you list key checked exceptions and their use cases?
* [ ] Can you explain when catch blocks will or won’t compile?
* [ ] Can you rewrite multi-catch examples with correct syntax?
* [ ] Can you predict output and return values in try-catch-finally sequences?
* [ ] Can you identify unreachable or masked code in exception chains?
