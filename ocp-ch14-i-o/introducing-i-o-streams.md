# Introducing I/O Streams

## ✨ Introducing I/O Streams

### 🔍 Understanding I/O Stream Fundamentals

<figure><img src="../.gitbook/assets/image (55).png" alt=""><figcaption></figcaption></figure>

#### 💡 Conceptual Analogy

Imagine an I/O stream as a never-ending **river of data**, where your Java program is a tiny boat navigating it. You can read water (data) as it flows by (input) or pour new water into it (output). The stream moves continuously, and you work with only a small part of it at a time.

#### 🔎 Motivation

I/O streams in Java are used for **sequential data access**, allowing applications to **read** or **write** data from/to sources like files, websites, in-memory buffers, or even the console.

* Input stream: Reads data **into** the program.
* Output stream: Writes data **from** the program to an external source.

#### 🔸 Key Points

* Streams are used to **process large or unknown-sized data sources**, like files or network connections.
* Streams provide **efficient memory usage** since only small chunks are processed at a time.
* Java’s I/O stream classes exist in the `java.io` package and are **separate from functional streams** in the `java.util.stream` package.

```
InputStream in = new FileInputStream("data.txt");
OutputStream out = new FileOutputStream("output.txt");
```

### 📚 Learning I/O Stream Nomenclature

#### 1. 📊 Storing Data as Bytes

* All data in Java is ultimately stored as **bits (0 or 1)**.
* **Byte = 8 bits**. I/O streams often process one byte at a time or in groups.

```
byte[] data = {65, 66, 67}; // Represents "ABC"
```

#### 2. 🔄 Byte Streams vs. Character Streams

| Stream Type       | Class Names                | Use Case                   |
| ----------------- | -------------------------- | -------------------------- |
| Byte Streams      | InputStream / OutputStream | Binary data (images, etc.) |
| Character Streams | Reader / Writer            | Text data (strings)        |

* Even though `Reader`/`Writer` don’t include "Stream" in their name, they are still considered I/O streams.

```
InputStream in = new FileInputStream("image.jpg"); // byte stream
Reader reader = new FileReader("text.txt");          // character stream
```

#### 3. ↔️ Input vs. Output Streams

* For **every input class**, there is usually a **complementary output class**.
* Example:

```
FileReader reader = new FileReader("input.txt");
FileWriter writer = new FileWriter("output.txt");
```

* **Exceptions:**
  * `PrintWriter` has **no** `PrintReader`
  * `PrintStream` is an output stream with no input counterpart

#### 4. 🌐 Low-Level vs. High-Level Streams

| Type       | Description                                                | Example                               |
| ---------- | ---------------------------------------------------------- | ------------------------------------- |
| Low-Level  | Connects directly to the data source                       | `FileInputStream`, `FileReader`       |
| High-Level | Wraps another stream for added functionality or efficiency | `BufferedReader`, `ObjectInputStream` |

**Example:**

```
BufferedReader br = new BufferedReader(new FileReader("data.txt"));
System.out.println(br.readLine());
```

* Here, `BufferedReader` improves efficiency of `FileReader`.
* High-level streams can be **wrapped multiple times**:

```
ObjectInputStream ois = new ObjectInputStream(
    new BufferedInputStream(
        new FileInputStream("zoo-data.txt")
));
```

#### 5. 💾 Stream Base Classes

| Abstract Class | Description                         |
| -------------- | ----------------------------------- |
| InputStream    | Abstract class for byte input       |
| OutputStream   | Abstract class for byte output      |
| Reader         | Abstract class for character input  |
| Writer         | Abstract class for character output |

* High-level classes accept **references to these base types** in constructors.

```
BufferedWriter bw = new BufferedWriter(new FileWriter("log.txt"));
```

#### 6. 🔒 Decoding I/O Class Names

Let the **name** of a class guide you:

* `FileReader`: Reads character data from a file
* `ObjectOutputStream`: Writes Java objects as binary

**Common Pitfall Examples (Do Not Compile):**

```
new BufferedInputStream(new FileReader("x.txt"));  // Mixing byte and char
new BufferedWriter(new FileOutputStream("x.txt")); // Mixing char and byte
new ObjectInputStream(new FileOutputStream("x.txt")); // Input wrapping Output
new BufferedInputStream(new InputStream());        // Can't instantiate abstract class
```

***

### 🔗 Summary of Stream Types (Exam-Friendly Table)

| Class Name           | Level | Input/Output | Byte/Char | Description                    |
| -------------------- | ----- | ------------ | --------- | ------------------------------ |
| FileInputStream      | Low   | Input        | Byte      | Reads file as bytes            |
| FileOutputStream     | Low   | Output       | Byte      | Writes file as bytes           |
| FileReader           | Low   | Input        | Char      | Reads file as characters       |
| FileWriter           | Low   | Output       | Char      | Writes file as characters      |
| BufferedInputStream  | High  | Input        | Byte      | Buffers input for efficiency   |
| BufferedOutputStream | High  | Output       | Byte      | Buffers output for efficiency  |
| BufferedReader       | High  | Input        | Char      | Buffers character input        |
| BufferedWriter       | High  | Output       | Char      | Buffers character output       |
| ObjectInputStream    | High  | Input        | Byte      | Reads serialized objects       |
| ObjectOutputStream   | High  | Output       | Byte      | Writes serialized objects      |
| PrintStream          | High  | Output       | Byte      | Writes formatted data (binary) |
| PrintWriter          | High  | Output       | Char      | Writes formatted data (text)   |

***

### 🎓 Exam Tips

* ❌ Don’t mix byte streams (`InputStream/OutputStream`) with character streams (`Reader/Writer`).
* ❌ Can’t instantiate abstract base classes directly.
* ℹ️ Use naming patterns to infer class functionality.
* ✔️ Remember: `BufferedReader` adds methods like `readLine()` that `FileReader` does not have.
* ❓ Know the low-level classes required for the exam: `FileInputStream`, `FileOutputStream`, `FileReader`, `FileWriter`.

***

### 📆 Use Case Recap

| Goal                 | Use This                                  |
| -------------------- | ----------------------------------------- |
| Read text file       | `FileReader`, optionally `BufferedReader` |
| Write binary data    | `FileOutputStream`                        |
| Serialize objects    | `ObjectOutputStream`                      |
| Print formatted data | `PrintStream` or `PrintWriter`            |

This section forms the foundation for reading and writing data streams in Java. Mastering these concepts prepares you for advanced file handling and efficient resource usage.
