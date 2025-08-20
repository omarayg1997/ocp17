# Writing a main() Method

## 🧭 **Writing a `main()` Method**

In Java, **no code runs unless someone calls it**. The `main()` method is that **first caller**, the **program’s entry point**. When the **Java Virtual Machine (JVM)** starts running your application, it searches for this method and executes it to begin program execution.

***

### 🧠 **Conceptual Foundations & Analogy**

> Imagine launching a rocket: the **control button** is the `main()` method.\
> Without it, the entire structure just sits there—built, but never activated.

* The `main()` method serves as the **launchpad**.
* Without it, the program is structurally complete but inert.
* The JVM looks specifically for this method to begin execution.

🧪 **OCP Tip:**\
If a class is intended to start a program, it **must contain a properly defined `main()` method**.

***

### 🛠️ **Creating a `main()` Method**

#### ✅ **Basic Structure**

```java
class Zoo {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

#### 🧩 **How to Compile and Run**

```bash
javac Zoo.java   # Compiles Zoo.java into Zoo.class
java Zoo         # Executes Zoo.class (do NOT use .class extension)
```

📌 **Rules**:

* The file name **must match** the public class name (case-sensitive).
* The JVM looks for a `main()` method **exactly** as required:
  * `public static void main(String[] args)`

***

#### 🔍 **Breaking Down the Signature**

| Element         | Meaning                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| `public`        | 🔓 Access modifier – JVM must access this method from **outside** the class |
| `static`        | 🧲 Belongs to the class, not an instance – no object creation needed        |
| `void`          | 🌀 Method returns **no value**                                              |
| `main`          | 🏁 Method name JVM recognizes as the **entry point**                        |
| `String[] args` | 📦 Accepts **command-line arguments** as a string array                     |

***

#### 🛡️ **Access Modifier: `public`**

* Required so the JVM can access the method **externally**.
* If `main()` is not public, the program compiles but **fails at runtime**.

***

#### 🧲 **Static Binding: `static`**

* `main()` runs **without creating an object**.
* JVM uses class name (e.g., `Zoo.main()`) to invoke it directly.
* You’ll explore static methods further in **Chapter 6**.

***

#### 🌀 **Return Type: `void`**

* `main()` doesn’t return anything to the JVM.
* Use `void` for methods that **perform actions but don't return values**.

***

#### 📦 **Parameters: `String[] args`**

* Command-line **arguments** passed to the application.
* **Accepted alternatives** (all valid):
  * `String[] args`
  * `String options[]`
  * `String... friends` (varargs)

🧪 **OCP Tip**:\
The **array brackets** `[]` and **varargs** `...` are both legal but **only one parameter is allowed**. `args` is a common convention but not mandatory.

***

### 🧯 **Optional Modifiers in `main()`**

```java
public final static void main(final String[] args) { }
```

* ✅ **Valid main method** despite using optional `final` modifiers.
* `final` on methods or parameters:
  * ❗ Not required
  * ✅ Fully allowed
  * You’ll explore `final` further in **Chapter 6**.

🧪 **Exam Reminder**:

> `main()` must be **public static**, return **void**, and accept a single **String array or varargs**.\
> Any deviation leads to **runtime failure**, not a compile-time error.
>
> This requirement is **not enforced at compile time**, because the compiler doesn't check whether the class will be used as an entry point by the JVM. It just compiles whatever is syntactically valid.

***

### 📨 **Passing Parameters to a Java Program**

#### 📘 **Why Pass Parameters?**

* Java lets you customize program behavior **from the command line**.
* These parameters arrive as **elements in the `args` array**.

***

#### ✅ **Example: Accessing Command-Line Arguments**

```java
public class Zoo {
    public static void main(String[] args) {
        System.out.println(args[0]);
        System.out.println(args[1]);
    }
}
```

```bash
javac Zoo.java
java Zoo Bronx Zoo
```

📤 **Output:**

```
Bronx
Zoo
```

🧠 Java uses **zero-based indexing**, so:

* `args[0] = "Bronx"`
* `args[1] = "Zoo"`

***

#### 🧵 **Arguments with Spaces**

```bash
java Zoo "San Diego" Zoo
```

📤 Output:

```
San Diego
Zoo
```

💡 Quotes group words into a **single argument**.

***

#### ⚠️ **Insufficient Arguments Example**

```bash
java Zoo Zoo
```

Output:

```
Zoo
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException:
 Index 1 out of bounds for length 1
 at Zoo.main(Zoo.java:4)
```

📌 Explanation:

* `args[0] = "Zoo"`
* `args[1]` ➡️ ❌ does not exist → **runtime exception**

🧪 **OCP Tip**:

> You are **not required to handle missing arguments** in the exam, but you **should recognize** the `ArrayIndexOutOfBoundsException` as the expected result.

***

### ⚙️ **Review: Compilation & Platform Independence**

| Concept  | Description                                                     |
| -------- | --------------------------------------------------------------- |
| `javac`  | Java **compiler** – turns `.java` source into `.class` bytecode |
| `java`   | Java **launcher** – runs the `.class` file via JVM              |
| Bytecode | Platform-independent instructions interpreted by the JVM        |
| JVM      | The engine that executes bytecode on any platform               |

🧠 Compile once, run anywhere—so long as a **compatible JVM** is available.

***

### ⚡ **Single-File Source-Code Execution**

Tired of typing both `javac` and `java`?

#### ✅ **Try:**

```bash
java Zoo.java Bronx Zoo
```

🎯 Key points:

| Method                | What to Type                                                | Notes                          |
| --------------------- | ----------------------------------------------------------- | ------------------------------ |
| Compile then run      | <p><code>javac Zoo.java</code><br><code>java Zoo</code></p> | Omit `.java` when using `java` |
| Single-file execution | `java Zoo.java Bronx Zoo`                                   | Include `.java` in command     |

🧪 **OCP Tip**:

> This feature is **available in Java 11+** and is great for testing small scripts or coding exercises.\
> Known as **“launching single-file source-code programs”**.

***

### 📚 **Summary: Key Exam Facts**

| Concept                   | Key Idea                                                            |
| ------------------------- | ------------------------------------------------------------------- |
| Required method signature | `public static void main(String[] args)`                            |
| Optional modifiers        | `final` (on method or parameters)                                   |
| Arguments                 | Passed as `String[]` or `String...`; first index is 0               |
| Class file rules          | One public class per file; file name must match public class        |
| Compile/run convention    | Use `javac` then `java`; don’t add `.class` in the run command      |
| Single-file shortcut      | Use `java MyFile.java` with `.java` when skipping compilation       |
| Array exception behavior  | Accessing missing arguments causes `ArrayIndexOutOfBoundsException` |
| JVM execution             | JVM loads and executes bytecode starting from the `main()` method   |

***

### 🧪 Practice Challenge

Write a Java class `WelcomeUser` that:

* Prints a greeting using a name passed via `args[0]`
* Warns the user if no name is provided

```java
public class WelcomeUser {
    public static void main(String[] args) {
        if (args.length > 0) {
            System.out.println("Welcome, " + args[0] + "!");
        } else {
            System.out.println("No name provided. Please try again.");
        }
    }
}
```

<mark style="color:red;">Program State means The current values, progress, and resources of a program, so The</mark> <mark style="color:red;"></mark><mark style="color:red;">**state**</mark> <mark style="color:red;"></mark><mark style="color:red;">is what the program is "doing" or "holding onto" at a specific point in time.</mark>

<mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**state**</mark> <mark style="color:red;"></mark><mark style="color:red;">of a program refers to</mark> <mark style="color:red;"></mark><mark style="color:red;">**its current condition or situation**</mark> <mark style="color:red;"></mark><mark style="color:red;">— usually based on:</mark>

* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**values stored in variables and objects**</mark>
* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**execution point**</mark> <mark style="color:red;"></mark><mark style="color:red;">(what’s currently running)</mark>
* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**resources being used**</mark> <mark style="color:red;"></mark><mark style="color:red;">(memory, files, network connections, etc.)</mark>

<mark style="color:red;">When the</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">method</mark> <mark style="color:red;"></mark><mark style="color:red;">**starts running**</mark><mark style="color:red;">, the program enters the “started” state.</mark>

<mark style="color:red;">When the</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">method</mark> <mark style="color:red;"></mark><mark style="color:red;">**finishes execution (returns)**</mark><mark style="color:red;">, the program ends — this is the “finished” state.</mark>

<mark style="color:red;">Once the</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">method finishes printing</mark> <mark style="color:red;"></mark><mark style="color:red;">`"Hello!"`</mark><mark style="color:red;">, the program is done — there's</mark> <mark style="color:red;"></mark><mark style="color:red;">**no more work to do**</mark><mark style="color:red;">, so the Java Virtual Machine (JVM) shuts down.</mark>

<mark style="color:red;">In a</mark> <mark style="color:red;"></mark><mark style="color:red;">**web application**</mark><mark style="color:red;">, the</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">method still exists, but it plays a</mark> <mark style="color:red;"></mark><mark style="color:red;">**different role**</mark><mark style="color:red;">.</mark>

* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">method is called by the JVM.</mark>
* <mark style="color:red;">Inside it,</mark> <mark style="color:red;"></mark><mark style="color:red;">`SpringApplication.run(...)`</mark> <mark style="color:red;">**starts the web server**</mark> <mark style="color:red;"></mark><mark style="color:red;">(like Tomcat).</mark>
* <mark style="color:red;">That server keeps listening for HTTP requests (e.g., from a browser).</mark>
* <mark style="color:red;">So even after</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">returns, the application</mark> <mark style="color:red;"></mark><mark style="color:red;">**keeps running**</mark> <mark style="color:red;"></mark><mark style="color:red;">because other threads (the server) are</mark> <mark style="color:red;"></mark><mark style="color:red;">**still active**</mark><mark style="color:red;">.</mark>

<mark style="color:red;">In a web application:</mark>

* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**initial state**</mark> <mark style="color:red;"></mark><mark style="color:red;">is when the app is booting up (</mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">starts).</mark>
* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**running state**</mark> <mark style="color:red;"></mark><mark style="color:red;">is when it’s listening and handling requests.</mark>
* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**finished state**</mark> <mark style="color:red;"></mark><mark style="color:red;">is when the server shuts down (e.g., due to a crash or a manual stop).</mark>

<mark style="color:red;">So the</mark> <mark style="color:red;"></mark><mark style="color:red;">**transition from started to finished**</mark> <mark style="color:red;"></mark><mark style="color:red;">doesn’t happen</mark> <mark style="color:red;"></mark>_<mark style="color:red;">immediately</mark>_ <mark style="color:red;"></mark><mark style="color:red;">after</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">returns — it happens when</mark> <mark style="color:red;"></mark><mark style="color:red;">**all active threads and services**</mark> <mark style="color:red;"></mark><mark style="color:red;">stop.</mark>



#### ✅ <mark style="color:red;">`public`</mark>

* <mark style="color:red;">The method must be</mark> <mark style="color:red;"></mark><mark style="color:red;">**accessible to the JVM**</mark><mark style="color:red;">, which is</mark> <mark style="color:red;"></mark>_<mark style="color:red;">outside your code</mark>_<mark style="color:red;">.</mark>
* <mark style="color:red;">If it weren’t</mark> <mark style="color:red;"></mark><mark style="color:red;">`public`</mark><mark style="color:red;">, the JVM couldn’t “see” it to run it.</mark>

> <mark style="color:red;">**Logic:**</mark> <mark style="color:red;"></mark><mark style="color:red;">The JVM must be able to call</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">from</mark> <mark style="color:red;"></mark>_<mark style="color:red;">outside</mark>_ <mark style="color:red;"></mark><mark style="color:red;">your class — so it must be</mark> <mark style="color:red;"></mark><mark style="color:red;">`public`</mark><mark style="color:red;">.</mark>



#### ✅ <mark style="color:red;">`static`</mark>

* <mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">is called</mark> <mark style="color:red;"></mark><mark style="color:red;">**before any object is created**</mark><mark style="color:red;">.</mark>
* <mark style="color:red;">Since there’s no object yet, Java can’t call a</mark> <mark style="color:red;"></mark><mark style="color:red;">**non-static**</mark> <mark style="color:red;"></mark><mark style="color:red;">method (which requires an instance).</mark>

> <mark style="color:red;">**Logic:**</mark> <mark style="color:red;"></mark><mark style="color:red;">No objects exist yet — so</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">must be</mark> <mark style="color:red;"></mark><mark style="color:red;">`static`</mark> <mark style="color:red;"></mark><mark style="color:red;">so the JVM can run it without creating an instance.</mark>



#### ✅ <mark style="color:red;">`void`</mark>

* <mark style="color:red;">The JVM doesn’t expect any result from your program's</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">method.</mark>
* <mark style="color:red;">It only cares that the program starts and runs — not what it returns.</mark>

> <mark style="color:red;">**Logic:**</mark> <mark style="color:red;"></mark><mark style="color:red;">There’s nothing to “do” with a return value, so</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">returns nothing — just starts the program.</mark>



#### ✅ <mark style="color:red;">`String[] args`</mark>

* <mark style="color:red;">This is how the user can pass</mark> <mark style="color:red;"></mark><mark style="color:red;">**external input**</mark> <mark style="color:red;"></mark><mark style="color:red;">to the program at the time it runs.</mark>
* <mark style="color:red;">It’s a simple, flexible way to allow customization without hardcoding values or needing user interaction.</mark>

> <mark style="color:red;">**Logic:**</mark> <mark style="color:red;"></mark><mark style="color:red;">Allowing startup arguments gives the user a way to influence behavior without changing the code.</mark>

Example:

```
java ServerApp --port 8080 --debug
```

<mark style="color:red;">This gives your app real-world flexibility: it can choose its port, mode, file paths, etc., without asking the user after startup.</mark>

<mark style="color:red;">and this example in spring, which developed in a way that you can send args in specific form (server port ..etc) and it will take it , and if you don't send any args for the server port for example it will take the default which is 8080 in sever port.</mark>

<mark style="color:red;">Also Deployment and Automation Tools Use It sometimes.</mark>

### <mark style="color:red;">🔹 Example:</mark> <mark style="color:red;"></mark><mark style="color:red;">`server.port`</mark>

| Source                         | Value Used by Spring   |
| ------------------------------ | ---------------------- |
| Command-line arg               | `--server.port=9090`   |
| OR in `application.properties` | `server.port=9090`     |
| OR in `application.yml`        | `server:\n port: 9090` |
| ❌ If not found anywhere        | ✅ Defaults to **8080** |



### <mark style="color:red;">🧠 How to Know if an Error is Compile-Time or Runtime</mark>

<mark style="color:red;">Here are the</mark> <mark style="color:red;"></mark><mark style="color:red;">**general guidelines**</mark> <mark style="color:red;"></mark><mark style="color:red;">to distinguish between</mark> <mark style="color:red;"></mark><mark style="color:red;">**compile-time**</mark> <mark style="color:red;"></mark><mark style="color:red;">and</mark> <mark style="color:red;"></mark><mark style="color:red;">**runtime**</mark> <mark style="color:red;"></mark><mark style="color:red;">errors:</mark>

***

#### <mark style="color:red;">✅ Compile-Time Errors (Compiler Catches Them)</mark>

<mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**compiler**</mark> <mark style="color:red;"></mark><mark style="color:red;">(javac) checks for:</mark>

* <mark style="color:red;">**Syntax errors**</mark>
* <mark style="color:red;">**Type errors**</mark> <mark style="color:red;"></mark><mark style="color:red;">(wrong types, incompatible types)</mark>
* <mark style="color:red;">**Missing imports or classes**</mark>
* <mark style="color:red;">**Unchecked checked exceptions**</mark> <mark style="color:red;"></mark><mark style="color:red;">(e.g., calling a method that throws</mark> <mark style="color:red;"></mark><mark style="color:red;">`IOException`</mark> <mark style="color:red;"></mark><mark style="color:red;">without</mark> <mark style="color:red;"></mark><mark style="color:red;">`try`</mark><mark style="color:red;">/</mark><mark style="color:red;">`catch`</mark><mark style="color:red;">)</mark>
* <mark style="color:red;">**Access violations**</mark> <mark style="color:red;"></mark><mark style="color:red;">(private/protected misuse)</mark>
* <mark style="color:red;">**Method not found**</mark>
* <mark style="color:red;">**Variable not declared**</mark>

📌 <mark style="color:red;">Example:</mark>

```java
int x = "hello"; // ❌ Compile-time error: incompatible types
```

***

#### <mark style="color:red;">⚠️ Runtime Errors (JVM Catches Them When You Run the Code)</mark>

<mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**JVM**</mark> <mark style="color:red;"></mark><mark style="color:red;">(java) detects:</mark>

* <mark style="color:red;">`NullPointerException`</mark>
* <mark style="color:red;">`ArrayIndexOutOfBoundsException`</mark>
* <mark style="color:red;">`ClassCastException`</mark>
* <mark style="color:red;">`ArithmeticException`</mark> <mark style="color:red;"></mark><mark style="color:red;">(e.g., division by zero)</mark>
* <mark style="color:red;">`NoSuchMethodError`</mark> <mark style="color:red;"></mark><mark style="color:red;">(like wrong</mark> <mark style="color:red;"></mark><mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">signature)</mark>
* <mark style="color:red;">`StackOverflowError`</mark><mark style="color:red;">,</mark> <mark style="color:red;"></mark><mark style="color:red;">`OutOfMemoryError`</mark>

📌 <mark style="color:red;">Example:</mark>

```java
String s = null;
System.out.println(s.length()); // ❌ Runtime error: NullPointerException
```

***

### <mark style="color:red;">🧠 So Should You Memorize?</mark>

<mark style="color:red;">Partially, yes —</mark> <mark style="color:red;"></mark><mark style="color:red;">**you need to know**</mark><mark style="color:red;">:</mark>

* <mark style="color:red;">Common</mark> <mark style="color:red;"></mark><mark style="color:red;">**compile-time**</mark> <mark style="color:red;"></mark><mark style="color:red;">vs</mark> <mark style="color:red;"></mark><mark style="color:red;">**runtime**</mark> <mark style="color:red;"></mark><mark style="color:red;">error types</mark>
* <mark style="color:red;">The</mark> <mark style="color:red;"></mark><mark style="color:red;">**`main()`**</mark><mark style="color:red;">**&#x20;**</mark><mark style="color:red;">**method signature rule**</mark> <mark style="color:red;"></mark><mark style="color:red;">is definitely exam-relevant</mark>

<mark style="color:red;">But over time, as you write and run more Java code, you’ll start</mark> <mark style="color:red;"></mark><mark style="color:red;">**intuitively recognizing**</mark> <mark style="color:red;"></mark><mark style="color:red;">the patterns:</mark>

| Situation                           | Compile-time      | Runtime                     |
| ----------------------------------- | ----------------- | --------------------------- |
| Wrong syntax                        | ✅                 | ❌                           |
| Wrong types                         | ✅                 | ❌                           |
| Missing `main()` method             | ❌                 | ✅ JVM fails to launch       |
| Divide by zero                      | ❌                 | ✅                           |
| Accessing null                      | ❌                 | ✅                           |
| Calling method on wrong object type | ✅ if obvious, ✅/❌ |                             |
| File not found at runtime           | ❌                 | ✅ (`FileNotFoundException`) |

***

### 📝 <mark style="color:red;">Summary</mark>

* <mark style="color:red;">`main()`</mark> <mark style="color:red;"></mark><mark style="color:red;">method signature is enforced by the</mark> <mark style="color:red;"></mark><mark style="color:red;">**JVM**</mark><mark style="color:red;">, not the</mark> <mark style="color:red;"></mark><mark style="color:red;">**compiler**</mark>
* <mark style="color:red;">So if the signature is wrong, the program</mark> <mark style="color:red;"></mark><mark style="color:red;">**compiles**</mark> <mark style="color:red;"></mark><mark style="color:red;">but</mark> <mark style="color:red;"></mark><mark style="color:red;">**fails at runtime**</mark>
* <mark style="color:red;">Learn</mark> <mark style="color:red;"></mark><mark style="color:red;">**typical patterns**</mark> <mark style="color:red;"></mark><mark style="color:red;">of compile-time vs runtime errors</mark>
* <mark style="color:red;">Over time, you’ll need to memorize fewer cases — it’ll become second nature</mark>
