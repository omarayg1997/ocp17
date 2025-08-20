# Referencing Files and Directories

### 🧠 Pre-topic Conceptual Overview

#### Referencing Files and Directories

***

In Java, referencing files and directories is fundamental for interacting with the file system — whether you want to read data, write logs, or manage resources. The challenge lies in how file paths are represented and manipulated across different operating systems, which use varying file separators and path conventions.

* The traditional `java.io.File` class offers a way to represent file and directory paths but has limitations in flexibility, functionality, and error handling.
* To overcome these limitations, Java introduced the **NIO.2 API (`java.nio.file.Path` and related classes)**, which provides an immutable, flexible, and more expressive way to represent file system paths.
* Paths can be **absolute** or **relative**, and contain components (directories and files) that you can query and manipulate without directly dealing with raw strings.
* Understanding path components, symbols like `"."` and `".."`, and how to build or navigate paths is key before performing any file or directory operations.

This topic lays the groundwork for how Java models file system locations in a platform-independent manner, enabling safer and more robust file handling.

## 📁 Referencing Files and Directories

Understanding how to reference files and directories in Java is the first step to mastering input/output (I/O). This chapter bridges the gap between legacy I/O (`java.io.File`) and modern NIO.2 (`java.nio.file.Path`) by introducing the file system abstraction, path representations, and how to construct file references.

***

### 🧭 Conceptualizing the File System

<figure><img src="../.gitbook/assets/image (51).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (52).png" alt=""><figcaption></figcaption></figure>

Before diving into Java code, let’s ground ourselves in what a file system is and how it's organized.

#### 🗂️ What Is a File System?

* A **file** is a container for data.
* A **directory** (also called a folder) can hold files and other directories.
* File systems organize data in a **hierarchical structure**.
* Each system has a **root directory**:
  * Windows: `C:\`
  * Linux/Unix/macOS: `/`

#### 📍 What Is a Path?

* A **path** is a string that identifies the location of a file or directory.
* Components in a path are separated by a **separator character**:
  * `/` on Unix-based systems.
  * `\` on Windows (Java accepts both).

#### 🧱 Absolute vs. Relative Paths

| Type     | Description                                        | Example                           |
| -------- | -------------------------------------------------- | --------------------------------- |
| Absolute | Complete path from the root to the file/directory. | `C:\app\animals\Bear.java`        |
| Relative | Path from the **current working directory**.       | `animals\Bear.java` (if `C:\app`) |

#### 📌 Path Symbols for Navigation

| Symbol | Meaning           | Example       |
| ------ | ----------------- | ------------- |
| `.`    | Current directory | `./play.png`  |
| `..`   | Parent directory  | `../swim.txt` |

These symbols can be combined:\
`../../clownfish` → Two directories up, then into `clownfish`.

#### 🔗 Symbolic Links

* A **symbolic link** is a file pointing to another file or directory.
* They are transparent to the user.
* Supported in **NIO.2**, not legacy I/O.

Example:

* `/zoo/user/favorite` → points to `/fish/shark`
* Both `/fish/shark/swim.txt` and `/zoo/user/favorite/swim.txt` access the same file.

***

### 📂 Creating a File or Path

Once you understand paths, the next step is to create Java objects to reference them.

***

#### 1️⃣ Creating a File (`java.io.File`)

Legacy API, still used for compatibility.

```java
javaCopyEditFile zooFile1 = new File("/home/tiger/data/stripes.txt");
File zooFile2 = new File("/home/tiger", "data/stripes.txt");

File parent = new File("/home/tiger");
File zooFile3 = new File(parent, "data/stripes.txt");

System.out.println(zooFile1.exists());
```

* All constructors create a `File` object pointing to the same location.
* `exists()` checks if the file or directory actually exists on disk.

***

#### 2️⃣ Creating a Path (`java.nio.file.Path`)

Modern, more powerful API introduced with NIO.2.

```java
javaCopyEditPath zooPath1 = Path.of("/home/tiger/data/stripes.txt");
Path zooPath2 = Path.of("/home", "tiger", "data", "stripes.txt");

Path zooPath3 = Paths.get("/home/tiger/data/stripes.txt");
Path zooPath4 = Paths.get("/home", "tiger", "data", "stripes.txt");

System.out.println(Files.exists(zooPath1));
```

* `Path.of()` was added in Java 11 as a static method on the interface.
* `Paths.get()` is an older, equivalent factory method.
* Both support varargs for directory elements.
* Paths can also be created from URIs like `file://...`, `http://...`.

✅ **Exam Tip**: Remember `Path.of()` is newer but equally valid as `Paths.get()`.

***

#### 3️⃣ Switching Between File and Path

Legacy and modern APIs interoperate:

```java
javaCopyEditFile file = new File("rabbit");
Path path = file.toPath();
File fileAgain = path.toFile();
```

* Converts between `File` and `Path` easily.
* Useful when working with older APIs that require `File`.

***

#### 4️⃣ Obtaining a Path from the FileSystems Class

A lower-level NIO.2 factory-based approach.

```java
javaCopyEditPath zooPath1 = FileSystems.getDefault().getPath("/home/tiger/data/stripes.txt");
Path zooPath2 = FileSystems.getDefault().getPath("/home", "tiger", "data", "stripes.txt");
```

* `FileSystems.getDefault()` returns the system file system.
* Can be used for more advanced configurations.

***

### 🔄 Reviewing I/O and NIO.2 Relationships

<figure><img src="../.gitbook/assets/image (53).png" alt=""><figcaption></figcaption></figure>

Java’s APIs for file system interaction can be summarized as follows:

#### 📊 Key Class Relationships

```plaintext
plaintextCopyEdit File ↔ Path
  |       |
 File.toPath()   Path.toFile()
```

| API         | Purpose                | Creation Methods                                         |
| ----------- | ---------------------- | -------------------------------------------------------- |
| File        | Legacy file reference  | `new File(...)`                                          |
| Path        | Modern file reference  | `Path.of(...)`, `Paths.get(...)`, `FileSystem.getPath()` |
| Paths       | Factory class for Path | `get(...)`, from `URI`                                   |
| FileSystems | Factory for FileSystem | `getDefault()`                                           |
| Files       | Utility class for Path | `exists(path)`, `copy(path1, path2)`, etc.               |

#### 📌 Summary Table

| Creates    | Declared in | Constructor/Method         |
| ---------- | ----------- | -------------------------- |
| File       | File        | `new File(...)`            |
| File       | Path        | `Path.toFile()`            |
| Path       | File        | `File.toPath()`            |
| Path       | Path        | `Path.of(...)`             |
| Path       | Paths       | `Paths.get(...)`           |
| Path       | FileSystem  | `FileSystem.getPath(...)`  |
| FileSystem | FileSystems | `FileSystems.getDefault()` |

✅ **Exam Tip**: Static factory methods belong to plural-named classes (`Paths`, `FileSystems`). Watch the names closely!

***

### 🎯 Summary

* The file system organizes data using a tree-like hierarchy.
* Java provides two main APIs to reference files and directories:
  * **Legacy I/O**: `java.io.File`
  * **Modern NIO.2**: `java.nio.file.Path`
* Paths can be **absolute** or **relative**, and use system-dependent **separators**.
* Java supports file and directory creation via constructors and factory methods.
* Switching between `File` and `Path` is easy and useful.
* NIO.2 offers greater flexibility through factory methods and utility classes like `Files`.

***

✅ **Exam Essentials**

* Know how to distinguish between absolute and relative paths.
* Understand how to use `Path.of()` vs `Paths.get()`.
* Be able to switch between `File` and `Path`.
* Recognize factory methods and helper classes by name (`Files`, `Paths`, `FileSystems`).
* Understand and use path symbols (`.`, `..`) properly.
