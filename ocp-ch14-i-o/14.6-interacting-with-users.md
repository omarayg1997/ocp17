# Interacting with Users

## 🧑‍💻 Interacting with Users

***

### 🧠 Conceptual Overview: Communicating with the Outside World

Imagine a Java program as a zoo keeper—it needs to talk to visitors (users), ask for information (input), and respond (output). Whether it’s prompting users to log in, printing welcome messages, or accepting input like passwords and usernames, Java provides several mechanisms to **interact with users through the command line**.

You’ll learn:

* How to **print to the screen**
* How to **read input** using `System.in`, `BufferedReader`, and `Console`
* Why closing system streams is **dangerous**
* How to **securely** handle user input like passwords

***

### 🖨️ Printing Data to the User

#### 🎯 Motivation

Java provides two primary **output streams** to communicate with users via the command line:

* `System.out`: Standard output stream
* `System.err`: Standard error stream

Both are instances of `PrintStream`.

#### 🔧 Example

```java
javaCopyEdittry (var in = new FileInputStream("zoo.txt")) {
    System.out.println("Found file!");
} catch (FileNotFoundException e) {
    System.err.println("File not found!");
}
```

#### ✅ Key Points

* `System.out` is used for normal messages.
* `System.err` is for errors and warnings.
* In IDEs, `System.err` often appears in **red** or a different log stream.
* On servers, `System.err` may be redirected to **separate log files**.

***

### 📥 Reading Input as an I/O Stream

#### 🎯 Motivation

To get input from users, Java provides `System.in`, which is a raw **byte stream**. To work with text, it's wrapped in a **character stream** like `BufferedReader`.

#### 🔧 Example: Reading a Line of Input

```java
javaCopyEditvar reader = new BufferedReader(new InputStreamReader(System.in));
String userInput = reader.readLine();
System.out.println("You entered: " + userInput);
```

#### ✅ Key Points

* `readLine()` waits until the user presses Enter.
* Ideal for command-line interfaces or testing user input.
* No automatic closing of `System.in`.

***

### 🔒 Closing System Streams

#### 🎯 Motivation

Most streams in Java should be closed. However, `System.out`, `System.err`, and `System.in` are **global shared resources** and **should not be closed**.

#### 🔧 Dangerous Snippet

```java
javaCopyEdittry (var out = System.out) {}
System.out.println("Hello");  // Prints nothing
```

```java
javaCopyEdittry (var err = System.err) {}
System.err.println("Hello");  // Also prints nothing
```

```java
javaCopyEditvar reader = new BufferedReader(new InputStreamReader(System.in));
try (reader) {}
reader.readLine(); // Throws IOException
```

#### ❌ Exam Warning

* Closing `System.out` or `System.err` disables **all future printing**.
* These `PrintStream` methods don’t throw checked exceptions → **fail silently**.
* Unlike `PrintStream`, most `InputStream` subclasses **do throw exceptions** if accessed after closing.

***

### 🖥️ Acquiring Input with Console

Unlike `System.in` and `System.out`, which are raw streams, the `java.io.Console` class is **designed for user interaction**. It handles character-based input/output with convenient methods for secure input.

#### 🎯 Motivation

Use `Console` when you want:

* User input without echoing passwords
* Formatted prompts and responses
* Higher-level character-based interaction

***

#### 📚 1. Obtaining Underlying I/O Streams

```java
javaCopyEditConsole console = System.console();
Reader input = console.reader();
PrintWriter output = console.writer();
```

* `reader()` returns a `Reader` (character stream for input).
* `writer()` returns a `PrintWriter` (character stream for output).
* Safer and better than using `System.in` and `System.out` directly.

***

#### 🎨 2. Formatting Console Data

**🔧 Example**

```java
javaCopyEditConsole console = System.console();
console.writer().println("Welcome to Our Zoo!");
console.format("It has %d animals and employs %d people", 391, 25);
console.printf("The zoo spans %5.1f acres", 128.91);
```

**✅ Key Facts**

* `format()` and `printf()` are **interchangeable**.
* Used to control output layout and formatting.
* `Console` doesn’t support **locale-based** formatting directly. To use a custom locale:

```java
javaCopyEditconsole.writer().format(new Locale("fr", "CA"), "Hello World");
```

***

#### 📖 3. Reading Console Data

**🔧 Available Methods**

```java
javaCopyEditpublic String readLine()
public String readLine(String fmt, Object... args)
public char[] readPassword()
public char[] readPassword(String fmt, Object... args)
```

**📌 `readLine()`:**

* Reads user input until Enter is pressed.
* Optionally formats a message before prompting.

**🔒 `readPassword()`:**

* Does **not display** the typed characters on screen (improves security).
* Returns a `char[]` instead of a `String` to avoid placing sensitive info into the String pool.

***

#### 📋 4. Reviewing Console Methods

**🔧 Comprehensive Example**

```java
javaCopyEditConsole console = System.console();
if (console == null) {
    throw new RuntimeException("Console not available");
} else {
    String name = console.readLine("Please enter your name: ");
    console.writer().format("Hi %s", name);
    console.writer().println();

    console.format("What is your address? ");
    String address = console.readLine();

    char[] password = console.readPassword(
        "Enter a password between %d and %d characters: ", 5, 10);
    char[] verify = console.readPassword("Enter the password again: ");

    console.printf("Passwords %s",
        Arrays.equals(password, verify) ? "match" : "do not match");
}
```

**🧾 Example Output**

```
mathematicaCopyEditPlease enter your name: Max
Hi Max
What is your address? Spoonerville
Enter a password between 5 and 10 characters:
Enter the password again:
Passwords match
```

***

### ✅ Exam Summary

| Feature                                                | Key Points                                                 |
| ------------------------------------------------------ | ---------------------------------------------------------- |
| `System.out` / `System.err`                            | For printing normal or error messages                      |
| `System.in`                                            | Raw byte stream; wrap with `BufferedReader` for reading    |
| `Console`                                              | High-level, user-friendly input/output                     |
| `readPassword()`                                       | Hides user input, returns `char[]`                         |
| Don't close `System.out`, `System.err`, or `System.in` | Doing so disables them permanently                         |
| `System.console()`                                     | Returns `null` if Console unavailable                      |
| `format()` / `printf()`                                | Use for output formatting                                  |
| `Console` vs Streams                                   | Console is safer and supports formatting, password masking |

***

### 📌 Final Notes for the Exam

* `System.console()` may return `null` in IDEs or when not attached to a terminal.
* Always **check for null** before using the `Console`.
* Don't assume formatting methods always support locales—only streams support them directly.
* Never place `password` in a `String`—prefer `char[]`.
