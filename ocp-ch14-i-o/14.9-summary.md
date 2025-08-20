# Summary

## 📘 Summary: Chapter 14 – I/O and NIO.2 APIs

***

This chapter provided a **comprehensive journey through file handling in Java**, covering both traditional I/O and modern NIO.2 APIs. It’s one of the most **practical and testable chapters** in the OCP Java 17 exam. Let’s walk through the core takeaways, with key terminology and examples to help you lock in your knowledge.

***

### 📂 File and Path: Working with File System Locations

* Java has **two main models** for representing files and directories:
  * `File` from the **original java.io API** (legacy)
  * `Path` from the **java.nio.file package** (modern NIO.2)
* ✅ You should understand:
  * How to create a `File` or `Path` object
  * How to resolve, normalize, and combine `Path` objects
  * That `Paths.get()` is the factory method for creating `Path`
  * How `FileSystems` and `FileSystem` relate to custom file systems

***

### 📋 Using NIO.2 Utility Methods with `Files`

* The `Files` class contains **static utility methods** for working with `Path` objects.
* Capabilities include:
  * Creating, copying, moving, and deleting files or directories
  * Reading or writing all lines or bytes in a file
  * Checking file properties: `isReadable()`, `isDirectory()`, `isSymbolicLink()`
  * Listing, walking, and searching directory trees using the Stream API

> 🧠 _Exam Tip_: Many methods in `Files` throw `IOException`, so be prepared for questions around exception handling.

***

### 🌲 Traversing and Searching Directories

* NIO.2 introduces powerful **Stream-based directory operations**:
  * `Files.list(Path)`: Lists files in a single directory
  * `Files.walk(Path, int maxDepth)`: Recursively traverses directories (depth-first)
  * `Files.find(Path, int maxDepth, BiPredicate)`: Filters while walking
* Motivations:
  * Depth-first traversal is memory efficient due to lazy evaluation.
  * Depth limits can prevent performance issues and endless loops.
  * `FOLLOW_LINKS` can enable symbolic link resolution—but use with caution!

> ⚠️ _Watch out_: If symbolic links cause cycles, Java throws `FileSystemLoopException`.

***

### 📚 I/O Streams: Reading and Writing Data

#### Types of Streams

| Dimension         | Options            | Example Classes                        |
| ----------------- | ------------------ | -------------------------------------- |
| Data Format       | Byte vs. Character | `InputStream` vs. `Reader`             |
| Direction         | Input vs. Output   | `FileInputStream`, `FileWriter`        |
| Abstraction Level | Low vs. High       | `BufferedReader`, `ObjectOutputStream` |

* **Low-level streams** work directly with data (e.g., `FileInputStream`)
* **Buffered streams** improve performance by reducing disk reads/writes
* **High-level streams** add functionality like printing or object serialization

#### Wrapping Example

```java
javaCopyEdit// Read text from a file efficiently
BufferedReader reader = new BufferedReader(new FileReader("data.txt"));
String line = reader.readLine();
reader.close();
```

> 🧠 Use **`BufferedReader`** or **`BufferedWriter`** to improve performance when reading/writing large text files.

***

### 🧩 Serialization and Object Streams

* Java allows storing and restoring **entire objects** using:
  * `ObjectOutputStream` → writes objects to a stream
  * `ObjectInputStream` → reads objects from a stream

```java
javaCopyEditObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("animal.ser"));
out.writeObject(new Dog("Buddy"));
out.close();
```

> ✅ Serializable classes must implement `java.io.Serializable`.

***

### 👤 Reading from the User

* Two options:
  1. **System.in/out/err**: Raw console streams
  2. **Console class**:
     * Supports password masking (`readPassword()`)
     * Better formatting support (`printf()`)
     * May return null in environments without a console

```java
javaCopyEditConsole console = System.console();
if (console != null) {
    char[] password = console.readPassword("Enter password: ");
}
```

***

### 🔍 Accessing File Metadata with NIO.2

* Use `Files.readAttributes()` to read **multiple file attributes in one call**
* Supports various attribute views:
  * `BasicFileAttributes`
  * `DosFileAttributes`
  * `PosixFileAttributes` (Unix-like systems)

#### Example

```java
javaCopyEditBasicFileAttributes attrs = Files.readAttributes(path, BasicFileAttributes.class);
System.out.println(attrs.size());
```

* To modify attributes (e.g., file times), use a view like `BasicFileAttributeView`

```java
javaCopyEditBasicFileAttributeView view = Files.getFileAttributeView(path, BasicFileAttributeView.class);
view.setTimes(newTime, null, null);
```

> ⚠️ _Only some attributes can be modified; you can't turn a file into a directory or change its size this way._

***

### 🛠️ Key API Review

Know the **difference** between:

| Type     | Legacy I/O               | NIO.2                                          |
| -------- | ------------------------ | ---------------------------------------------- |
| Location | `File`                   | `Path`, `Paths`, `FileSystem`                  |
| File ops | Manual (`File`)          | `Files` utility class                          |
| Reading  | `InputStream`, `Reader`  | Use with `BufferedReader`, `ObjectInputStream` |
| Writing  | `OutputStream`, `Writer` | Use with `PrintWriter`, `ObjectOutputStream`   |

***

### ✅ Final Checklist

* [ ] Can you create and manipulate `File` and `Path`?
* [ ] Do you know how to use `Files` static methods?
* [ ] Can you distinguish between byte and character streams?
* [ ] Do you understand the role of buffering and high-level I/O streams?
* [ ] Can you serialize and deserialize objects?
* [ ] Do you know how to read user input via `Console`?
* [ ] Are you comfortable accessing file metadata using NIO.2?

***

#### 🏁 Conclusion

This chapter ties together **how Java interacts with the filesystem**, how to **efficiently process large volumes of data**, and how to **navigate, manipulate, and serialize data** using both legacy and modern APIs. It’s rich in exam content, and a firm understanding will pay off in both the certification and your Java development career.
