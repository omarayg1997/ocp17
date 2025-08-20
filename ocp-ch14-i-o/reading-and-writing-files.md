# Reading and Writing Files

## 📂 Reading and Writing Files

***

### 🧠 Pre-topic Conceptual Overview

Before diving into reading and writing files, let’s step back and think conceptually about what file I/O is and why it matters.

Imagine a librarian copying books. Sometimes they copy letter by letter (slow but exact), and sometimes they copy an entire sentence or page at a time (faster and more efficient). In Java, this librarian is your I/O stream. Streams allow a Java program to interact with files, not all at once (like loading a book into memory), but gradually—line by line or byte by byte.

The I/O system in Java is designed to handle both small and massive files efficiently:

* A **byte stream** handles raw binary data (e.g., images).
* A **character stream** handles text data (e.g., logs or documents).
* **High-level streams** like `BufferedReader` or `PrintWriter` make it easier to process large data efficiently.
* Java NIO.2's `Files` class adds convenience methods that make many tasks one-liners.

Understanding these abstractions and how they layer on each other helps you pick the right tools for the job, especially on the exam.

***

### 📘 Using I/O Streams

#### 🔑 Key Concepts

* Streams work with **read()** and **write()** methods.
* Streams may work on **byte** or **character** data.
* Input stream methods often return `int` (not `byte`) to support the special end-of-stream marker `-1`.

#### 🔁 Reading and Writing One Byte/Char at a Time

```java
javaCopyEditvoid copyStream(InputStream in, OutputStream out) throws IOException {
    int b;
    while ((b = in.read()) != -1) {
        out.write(b);
    }
}
```

* `read()` returns an `int`, but represents a byte.
* `-1` indicates **end of stream**.
* Same logic applies for `Reader`/`Writer`.

```java
javaCopyEditvoid copyStream(Reader in, Writer out) throws IOException {
    int b;
    while ((b = in.read()) != -1) {
        out.write(b);
    }
}
```

📝 **Exam Tip:** `int` is used instead of `byte` to allow for `-1`.

***

#### ⚡ Reading and Writing in Batches

More efficient way using a **buffer**:

```java
javaCopyEditvoid copyStream(InputStream in, OutputStream out) throws IOException {
    int batchSize = 1024;
    byte[] buffer = new byte[batchSize];
    int lengthRead;
    while ((lengthRead = in.read(buffer, 0, batchSize)) > 0) {
        out.write(buffer, 0, lengthRead);
        out.flush(); // optional
    }
}
```

* `flush()` forces writing accumulated data to disk.
* Don’t flush every time unless absolutely necessary — it slows down performance.

***

#### 🧱 Using High-Level Buffered Streams

```java
javaCopyEditvoid copyTextFile(File src, File dest) throws IOException {
    try (var reader = new BufferedReader(new FileReader(src));
         var writer = new BufferedWriter(new FileWriter(dest))) {
        String line;
        while ((line = reader.readLine()) != null) {
            writer.write(line);
            writer.newLine();
        }
    }
}
```

✅ Benefits:

* Read/write full lines.
* Buffering improves performance.
* Automatically handles newline characters.
* Easy chaining of constructors.

***

#### 🖨️ Using PrintWriter for Simpler Output

```java
javaCopyEditvoid copyTextFile(File src, File dest) throws IOException {
    try (var reader = new BufferedReader(new FileReader(src));
         var writer = new PrintWriter(new FileWriter(dest))) {
        String line;
        while ((line = reader.readLine()) != null) {
            writer.println(line);
        }
    }
}
```

* `PrintWriter` adds `print()`, `println()`, `printf()`, `format()` methods.
* No checked exceptions!
* Commonly used with `System.out`, which is a `PrintStream`.

💡 **Exam Insight:** `PrintStream` and `PrintWriter` have no corresponding input stream!

***

### 📘 Enhancing with Files (NIO.2)

#### 📋 Concise File Copying with `Files`

```java
javaCopyEdit// Read whole file into memory as String
String content = Files.readString(input);
Files.writeString(output, content);
```

```java
javaCopyEdit// Read/write as bytes
byte[] data = Files.readAllBytes(input);
Files.write(output, data);
```

```java
javaCopyEdit// Read/write as lines
List<String> lines = Files.readAllLines(input);
Files.write(output, lines);
```

⚠️ Loads entire file into memory — not suitable for large files!

***

#### 🧠 Lazy Reading with Streams

```java
javaCopyEdittry (Stream<String> lines = Files.lines(path)) {
    lines.forEach(System.out::println);
}
```

Or filter while reading:

```java
javaCopyEditFiles.lines(path)
    .filter(line -> line.startsWith("WARN:"))
    .map(line -> line.substring(5))
    .forEach(System.out::println);
```

💡 **Exam Tip:** `lines()` returns a `Stream`; `readAllLines()` returns a `List`.

***

### 🔄 Combining with `newBufferedReader()` and `newBufferedWriter()`

Use NIO.2 convenience methods for I/O streams:

```java
javaCopyEditvoid copyPath(Path input, Path output) throws IOException {
    try (var reader = Files.newBufferedReader(input);
         var writer = Files.newBufferedWriter(output)) {
        String line;
        while ((line = reader.readLine()) != null) {
            writer.write(line);
            writer.newLine();
        }
    }
}
```

✅ Cleaner and preferred for many exam use cases.

***

### 🧾 Reviewing Common Read and Write Methods

#### 📚 Common I/O Stream Methods

| Class                 | Method                          | Description                       |
| --------------------- | ------------------------------- | --------------------------------- |
| InputStream / Reader  | `read()`                        | Reads 1 byte/char or returns `-1` |
| InputStream / Reader  | `read(byte[] / char[])`         | Reads into array                  |
| InputStream / Reader  | `read(buffer, offset, length)`  | Reads portion of array            |
| OutputStream / Writer | `write(int)`                    | Writes single byte/char           |
| OutputStream / Writer | `write(buffer)`                 | Writes entire buffer              |
| OutputStream / Writer | `write(buffer, offset, length)` | Writes portion of buffer          |
| All Streams           | `close()`                       | Releases resources                |
| Output Streams        | `flush()`                       | Forces write                      |

***

#### 📚 Common `Files` Methods

| Method                      | Description                          |
| --------------------------- | ------------------------------------ |
| `readAllBytes()`            | Loads file into `byte[]`             |
| `readString()`              | Loads file into `String`             |
| `readAllLines()`            | Loads file into `List<String>`       |
| `lines()`                   | Returns lazily-read `Stream<String>` |
| `write(Path, byte[])`       | Writes byte array to file            |
| `writeString(Path, String)` | Writes text string to file           |
| `write(Path, List<String>)` | Writes lines to file                 |

***

### 📌 Summary Points for the Exam

* `read()` returns `int` to support `-1` for EOF.
* Use `BufferedReader.readLine()` for reading lines.
* `flush()` improves data reliability but slows performance.
* `Files.lines()` is lazy; `Files.readAllLines()` loads everything.
* `PrintWriter` and `PrintStream` do not throw checked exceptions.
* Mixing incompatible stream types (e.g., `BufferedReader` with `OutputStream`) leads to compile-time errors.
* Prefer high-level buffered classes for performance and simplicity.
