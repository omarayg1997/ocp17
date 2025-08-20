# Review of Key APIs

### 🧠 Pre-Topic Conceptual Explanation

Java’s file and stream APIs can seem overwhelming at first—`File`, `Path`, `Reader`, `InputStream`, `Files`, `FileWriter`… the list goes on. These classes often have similar names but serve **different levels of abstraction and data formats**. Understanding them is like knowing the difference between highways, local roads, and walkways—all are used for navigation, but they serve different contexts.

In this final chapter summary, we consolidate your understanding of the **core I/O APIs** and **stream hierarchies**, helping you pick the right tool at the right time, both on the exam and in real-world Java applications.

***

### 🎯 Why Understanding These APIs Is Crucial

* Many classes look similar but do **fundamentally different things**.
* Knowing **which class is low-level or high-level**, **byte-based or character-based**, or **abstract or concrete**, is **essential for exam questions**.
* The exam expects you to **identify appropriate usage patterns**, **understand inheritance**, and **recognize constructors or method compatibility** between these APIs.

***

### 📚 Key API Overview

Here is a table summarizing the most important I/O and NIO.2 classes:

| Class          | Purpose                                                                  |
| -------------- | ------------------------------------------------------------------------ |
| `File`         | Legacy I/O class representing a file or directory path (no file content) |
| `Files`        | Utility class with **static helper methods** for working with `Path`     |
| `Path`         | Modern NIO.2 object representing file/directory location                 |
| `Paths`        | Factory methods for creating `Path` instances                            |
| `URI`          | Uniform Resource Identifier used for representing URLs and files         |
| `FileSystem`   | NIO.2 representation of the entire file system                           |
| `FileSystems`  | Factory class for getting `FileSystem` instances                         |
| `InputStream`  | Abstract superclass for reading **byte-based** data                      |
| `OutputStream` | Abstract superclass for writing **byte-based** data                      |
| `Reader`       | Abstract superclass for reading **character-based** data                 |
| `Writer`       | Abstract superclass for writing **character-based** data                 |

> 🔍 **Exam Tip**: Memorize this table. You’ll need to recognize whether a question is working with bytes or characters, legacy vs NIO.2 APIs, or abstract vs concrete classes.

***

### 🔄 Byte vs Character Streams

Understanding the difference between **byte streams** and **character streams** is critical:

* **Byte streams**: Use `InputStream` / `OutputStream` and their subclasses. Handle **raw binary data** (e.g., images, PDFs).
* **Character streams**: Use `Reader` / `Writer` and their subclasses. Handle **textual data** with proper encoding (e.g., UTF-8).

***

### 🗺️ Navigating I/O Stream Hierarchies

Java’s I/O stream classes follow a hierarchical structure, separated by **data type (byte or char)** and **abstraction level (low-level or high-level)**.

Here’s a simplified overview inspired by Figure 14.8:

#### 📦 Input Stream Hierarchy (for Reading Data)

**Byte-Based**

```plaintext
plaintextCopyEditInputStream (abstract)
├── FileInputStream
├── FilterInputStream (abstract)
│   └── BufferedInputStream
│   └── ObjectInputStream
```

**Character-Based**

```plaintext
plaintextCopyEditReader (abstract)
├── FileReader
├── BufferedReader
├── InputStreamReader ← wraps InputStream and converts bytes to characters
```

#### 📤 Output Stream Hierarchy (for Writing Data)

**Byte-Based**

```plaintext
plaintextCopyEditOutputStream (abstract)
├── FileOutputStream
├── FilterOutputStream (abstract)
│   └── BufferedOutputStream
│   └── ObjectOutputStream
├── PrintStream
```

**Character-Based**

```plaintext
plaintextCopyEditWriter (abstract)
├── FileWriter
├── BufferedWriter
├── OutputStreamWriter ← wraps OutputStream and converts characters to bytes
├── PrintWriter
```

> ⚠️ **Exam Alert**:
>
> * `InputStreamReader` and `OutputStreamWriter` are **hybrid bridges** between byte and character streams.
> * They are the **only stream classes** that have both `InputStream`/`OutputStream` and `Reader`/`Writer` in their name.

***

### 🧩 Understanding Abstract vs Concrete Classes

| Type           | Class Name                                                        | Usage                                                              |
| -------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Abstract**   | `InputStream`, `OutputStream`, `Reader`, `Writer`                 | Superclasses — cannot be instantiated                              |
| **Concrete**   | `FileInputStream`, `FileWriter`, `BufferedReader`                 | Instantiable classes with specific behavior                        |
| **Bridges**    | `InputStreamReader`, `OutputStreamWriter`                         | Used to convert between bytes and characters                       |
| **High-Level** | `BufferedReader`, `PrintWriter`, `ObjectOutputStream`             | Wrap low-level streams for performance or formatting               |
| **Low-Level**  | `FileInputStream`, `FileOutputStream`, `FileReader`, `FileWriter` | Direct access to file content without any buffering or enhancement |

***

### 🧠 Memory Boost with Examples

```java
javaCopyEdit// Reading text from a file (character-based)
var reader = new BufferedReader(new FileReader("data.txt"));
String line = reader.readLine();
reader.close();

// Writing text to a file (character-based)
var writer = new PrintWriter(new FileWriter("output.txt"));
writer.println("Hello, OCP!");
writer.close();

// Reading binary file (byte-based)
var in = new FileInputStream("image.jpg");
int byteData = in.read();
in.close();

// Using bridge from InputStream to Reader
var inputStreamReader = new InputStreamReader(System.in);
```

***

### ✅ Summary Checklist for the Exam

* Know which classes are **abstract vs concrete**.
* Distinguish **byte-based** from **character-based** classes.
* Understand `File` (legacy) vs `Path` (modern NIO.2).
* Recognize factory classes: `Paths`, `FileSystems`.
* Understand the role of **utility classes** like `Files`.
* Know **which classes can wrap others** (e.g., `BufferedReader` wraps `Reader`).
* Memorize the structure shown in the stream class diagram.

***

### 📝 Final Thought

The review of key I/O APIs is not just a “memorization” task—it’s a **map of how data moves** through your applications. Knowing how to connect these classes properly lets you read, write, and manipulate data efficiently—and that's what makes you both **exam-ready and job-ready**.

***

✅ **Now you’re ready to ace questions like**:

* Which class converts bytes to characters?
* What’s the difference between `File` and `Path`?
* Can `BufferedWriter` wrap a `FileWriter`?
