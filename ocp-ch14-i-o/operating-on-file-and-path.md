# Operating on File and Path

### 🧠 Pre-topic Conceptual Overview

#### Operating on File and Path

***

Once you can represent files and directories with `Path` objects, the next step is performing actual operations on them — like creating directories, copying or moving files, deleting resources, and querying their attributes.

* The **NIO.2 API** offers a rich set of methods to manipulate files and directories, many of which throw checked exceptions (`IOException`) to force careful error handling.
* You will work extensively with the `Files` utility class for operations such as creating, copying, moving, and deleting paths.
* The concept of **immutable paths** means that any path transformation returns a new Path instance without altering the original.
* Path operations include **resolving** (concatenating paths), **relativizing** (finding relative paths between locations), **normalizing** (removing redundant components), and **retrieving the real path** (resolving symbolic links).
* Understanding nuances such as shallow vs. deep copies, atomic moves, and how to handle symbolic links is crucial.
* Proper resource management is also important, especially when using stream-based APIs to list directory contents or work with file contents, to avoid resource leaks.

This topic teaches how to safely and effectively manipulate files and directories through the modern NIO.2 API, emphasizing robust, platform-independent code that respects underlying file system rules and exceptions.

## 📁 Operating on File and Path

Understanding how to manipulate files and directories is essential for Java programming and the OCP Java 17 exam. Java offers two main APIs for this:

* Legacy I/O (`java.io.File`) — older, less flexible
* Modern NIO.2 (`java.nio.file.Path` & `Files`) — newer, more powerful and flexible

This chapter explores both but emphasizes NIO.2, which is more likely to appear on the exam.

***

### 🔄 Using Shared Functionality

Both APIs offer common operations like:

| Operation                      | Legacy I/O (`File`) | NIO.2 (`Path` & `Files`)                   |
| ------------------------------ | ------------------- | ------------------------------------------ |
| Get file/directory name        | `getName()`         | `getFileName()`                            |
| Get parent directory           | `getParent()`       | `getParent()`                              |
| Check if path is absolute      | `isAbsolute()`      | `isAbsolute()`                             |
| Check if file/directory exists | `exists()`          | `Files.exists(path)`                       |
| Check if directory             | `isDirectory()`     | `Files.isDirectory(path)`                  |
| List directory contents        | `listFiles()`       | `Files.list(path)` (returns Stream\<Path>) |

> ⚠️ **Tip:** NIO.2 methods often throw `IOException`; legacy I/O methods do not.

#### Example (Legacy I/O):

```java
javaCopyEditFile file = new File("C:\\data\\zoo.txt");
if (file.exists()) {
    System.out.println("Absolute Path: " + file.getAbsolutePath());
    System.out.println("Is Directory: " + file.isDirectory());
    System.out.println("Parent Path: " + file.getParent());
    if (file.isFile()) {
        System.out.println("Size: " + file.length());
        System.out.println("Last Modified: " + file.lastModified());
    } else {
        for (File subfile : file.listFiles()) {
            System.out.println(" " + subfile.getName());
        }
    }
}
```

#### Equivalent (NIO.2):

```java
javaCopyEditPath path = Path.of("C:\\data\\zoo.txt");
if (Files.exists(path)) {
    System.out.println("Absolute Path: " + path.toAbsolutePath());
    System.out.println("Is Directory: " + Files.isDirectory(path));
    System.out.println("Parent Path: " + path.getParent());
    if (Files.isRegularFile(path)) {
        System.out.println("Size: " + Files.size(path));
        System.out.println("Last Modified: " + Files.getLastModifiedTime(path));
    } else {
        try (Stream<Path> stream = Files.list(path)) {
            stream.forEach(p -> System.out.println(" " + p.getFileName()));
        }
    }
}
```

> 📝 **Note:** Use **try-with-resources** to close streams from `Files.list()` to avoid resource leaks.

***

### ⚠️ Handling Methods That Declare IOException

* Many NIO.2 methods throw `IOException` because they interact directly with the file system, which can fail for reasons such as:
  * File system communication loss
  * Access denied to files/directories
  * Target file missing or locked
* Exception handling is mandatory for these methods (`Files.size()`, `Files.getLastModifiedTime()`, `Files.list()`, etc.).

> 💡 **Exam Tip:** `Files.exists()` does _not_ throw IOException; it returns false if the file does not exist.

***

### ⚙️ Providing NIO.2 Optional Parameters

NIO.2 methods accept **varargs** of enums to control behavior:

| Enum Type            | Common Values               | Meaning                                          |
| -------------------- | --------------------------- | ------------------------------------------------ |
| `LinkOption`         | `NOFOLLOW_LINKS`            | Don’t follow symbolic links                      |
| `StandardCopyOption` | `REPLACE_EXISTING`          | Overwrite if target exists                       |
|                      | `ATOMIC_MOVE`               | Perform atomic move operation                    |
| `StandardOpenOption` | `CREATE`, `WRITE`, `APPEND` | Open file options (create if missing, append)    |
| `FileVisitOption`    | `FOLLOW_LINKS`              | Follow symbolic links during file tree traversal |

> Example:

```java
javaCopyEditboolean exists = Files.exists(path, LinkOption.NOFOLLOW_LINKS);
```

Checks if the symbolic link itself exists, not its target.

***

### 🛠️ Interacting with NIO.2 Paths

#### 1. Viewing the Path

* `toString()` — Returns path as a string
* `getNameCount()` — Number of elements in the path (excluding root)
* `getName(int index)` — Returns path element at index (0-based)
* Root is _not_ counted as a name and may be `null` for relative paths.

Example:

```java
javaCopyEditPath path = Paths.get("/land/hippo/harry.happy");
System.out.println("Path: " + path);
for (int i = 0; i < path.getNameCount(); i++) {
    System.out.println(" Element " + i + ": " + path.getName(i));
}
```

***

#### 2. Creating Part of the Path

* `subpath(beginIndex, endIndex)` extracts a portion of the path (begin inclusive, end exclusive).
* Throws `IllegalArgumentException` if indexes invalid or result empty path.

***

#### 3. Accessing Path Elements

* `getFileName()` — Last element (file or directory name)
* `getParent()` — Immediate parent path or `null` if none
* `getRoot()` — Root of path (e.g., `/` or drive letter) or `null` for relative paths

***

#### 4. Resolving Paths

* `resolve(Path or String)` appends a path to current path _like concatenation_
* If the argument is absolute, `resolve()` returns the argument unchanged.

Example:

```java
javaCopyEditPath p1 = Path.of("/cats/../panther");
Path p2 = Path.of("food");
System.out.println(p1.resolve(p2));  // Output: /cats/../panther/food

Path p3 = Path.of("/turkey/food");
System.out.println(p3.resolve("/tiger/cage")); // Output: /tiger/cage
```

***

#### 5. Relativizing a Path

* `relativize(Path)` computes relative path from one path to another
* Both paths must be either absolute or relative (mixing throws `IllegalArgumentException`)
* On Windows, absolute paths must share the same root/drive

Example:

```java
javaCopyEditPath path1 = Path.of("fish.txt");
Path path2 = Path.of("friendly/birds.txt");

System.out.println(path1.relativize(path2)); // ../friendly/birds.txt
System.out.println(path2.relativize(path1)); // ../../fish.txt
```

***

#### 6. Normalizing a Path

* `normalize()` removes redundant path symbols like `.` (current) and `..` (parent) where possible

Example:

```java
javaCopyEditPath p = Path.of("/cats/../panther/food");
System.out.println(p.normalize()); // /panther/food
```

* `normalize()` does **not** remove all symbols (e.g., leading `..` remain)

***

#### 7. Retrieving the Real File System Path

* `toRealPath()` returns the canonical path by:
  * Resolving symbolic links
  * Removing redundancies
  * Converting relative to absolute
* Throws `IOException` if the path does not exist

Example:

```java
javaCopyEditSystem.out.println(Paths.get("/zebra/food.txt").toRealPath());
```

***

#### 8. Reviewing NIO.2 Path APIs (Summary Table)

| Operation                       | Method                    |
| ------------------------------- | ------------------------- |
| File path as String             | `toString()`              |
| Single segment (by index)       | `getName(int)`            |
| Number of segments              | `getNameCount()`          |
| Subpath (range)                 | `subpath(int, int)`       |
| Final segment (file/directory)  | `getFileName()`           |
| Immediate parent                | `getParent()`             |
| Root of path                    | `getRoot()`               |
| Concatenate paths               | `resolve(Path or String)` |
| Relative path from one to other | `relativize(Path)`        |
| Remove redundant parts          | `normalize()`             |
| Get canonical real path         | `toRealPath()`            |

***

### 📂 Creating, Moving, and Deleting Files and Directories

#### 1. Making Directories

* `Files.createDirectory(Path)` — Creates single directory, throws exception if parent does not exist or directory exists
* `Files.createDirectories(Path)` — Creates directory and all nonexistent parents; no exception if already exists

Example:

```java
javaCopyEditFiles.createDirectory(Path.of("/bison/field")); // /bison must exist
Files.createDirectories(Path.of("/bison/field/pasture/green")); // creates any missing parents
```

***

#### 2. Copying Files

* `Files.copy(Path source, Path target, CopyOption...)` copies file or directory
* Directory copy is shallow — subdirectories/files are **not** copied unless recursively implemented
* By default, throws exception if target exists unless `StandardCopyOption.REPLACE_EXISTING` used

Recursive copy example:

```java
javaCopyEditvoid copyPath(Path source, Path target) throws IOException {
    Files.copy(source, target);
    if (Files.isDirectory(source)) {
        try (Stream<Path> stream = Files.list(source)) {
            for (Path p : stream.toList()) {
                copyPath(p, target.resolve(p.getFileName()));
            }
        }
    }
}
```

> ⚠️ Copying a file to an existing directory path throws an exception — you must specify full target file path.

***

#### 3. Moving or Renaming Paths with `move()`

* `Files.move(Path source, Path target, CopyOption...)` moves or renames files/directories
* Requires `REPLACE_EXISTING` option to overwrite existing target, otherwise throws exception
* `ATOMIC_MOVE` option attempts atomic move; if unsupported throws `AtomicMoveNotSupportedException`

Example:

```java
javaCopyEditFiles.move(Path.of("C:\\zoo"), Path.of("C:\\zoo-new"));
Files.move(Path.of("C:\\user\\addresses.txt"), Path.of("C:\\zoo-new\\addresses2.txt"));
```

***

#### 4. Deleting a File with `delete()` and `deleteIfExists()`

* `Files.delete(Path)` deletes file or **empty** directory; throws exception if path does not exist
* `Files.deleteIfExists(Path)` deletes if exists; returns `true` if deleted, `false` if no file found
* Symbolic links delete only the link, not the target

Examples:

```java
javaCopyEditFiles.delete(Path.of("/vulture/feathers.txt"));
Files.deleteIfExists(Path.of("/pigeon"));
```

***

### 🔍 Comparing Files with `isSameFile()` and `mismatch()`

<figure><img src="../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

* `Files.isSameFile(Path, Path)` tests if two paths point to the _same_ file or directory
  * Resolves symbolic links and path symbols
  * Throws exception if files do not exist (except if paths are equal via `.equals()`)

Example:

```java
javaCopyEditFiles.isSameFile(Path.of("/animals/cobra"), Path.of("/animals/snake")); // true if snake is symbolic link to cobra
```

* `Files.mismatch(Path, Path)` compares file content:
  * Returns `-1` if files are identical
  * Otherwise returns index of first differing byte (0-based)
  * Symmetric method — order does not matter

Example:

```java
javaCopyEditFiles.mismatch(Path.of("/animals/monkey.txt"), Path.of("/animals/wolf.txt")); // e.g., returns 1 if differs at second byte
```

***

## Summary

* Use NIO.2 APIs (`Path`, `Files`) for modern file and directory manipulation.
* Handle `IOException` for most file system operations.
* Use path methods (`resolve`, `relativize`, `normalize`) to manipulate paths cleanly and avoid errors.
* Manage resources carefully with streams (`Files.list()`) using try-with-resources.
* Understand the behavior of file copying, moving, and deleting, including optional parameters and exceptions.
* Use `isSameFile` and `mismatch` to compare files logically and content-wise.
