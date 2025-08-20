# Working with Advanced APIs

### 🔍 Pre-Topic Conceptual Overview

As you’ve learned throughout this chapter, working with files and streams in Java involves handling byte and character data, reading from or writing to files, and navigating the file system. This section expands on those foundations by introducing **advanced operations**:

* Manipulating the flow of data in input streams
* Efficiently accessing and modifying file attributes
* Navigating complex directory structures
* Handling symbolic links and cycles
* Using stream-based APIs for directory traversal and filtering

These features are **practically useful** and also **exam-relevant**, especially the NIO.2 enhancements introduced in Java 7+.

***

### 🔄 Manipulating Input Streams

Before Java Streams (introduced in Java 8), I/O streams were the only way to process file content. Java’s `InputStream` and `Reader` classes provide **low-level control** of how data is read.

#### 📍 1. Marking Data

The `mark()` and `reset()` methods allow you to bookmark a position in the stream and return to it later.

**🔧 Key Methods**

```java
javaCopyEditpublic boolean markSupported()
public void mark(int readLimit)
public void reset() throws IOException
```

* **`markSupported()`**: Check if the stream supports mark/reset.
* **`mark(readLimit)`**: Saves the current position.
* **`reset()`**: Resets the stream to the previously marked position.

💡 **readLimit**: Maximum number of bytes to read before the mark becomes invalid.

**✅ Example**

```java
javaCopyEditpublic void readData(InputStream is) throws IOException {
    System.out.print((char) is.read()); // L
    if (is.markSupported()) {
        is.mark(100);
        System.out.print((char) is.read()); // I
        System.out.print((char) is.read()); // O
        is.reset(); // Back to after L
    }
    System.out.print((char) is.read()); // I
    System.out.print((char) is.read()); // O
    System.out.print((char) is.read()); // N
}
```

**Output**: LIOION (if `markSupported()` is true) or LION.

🧠 **Exam Tip**: Always call `markSupported()` before using `mark()` or `reset()`.

***

#### ⏭️ 2. Skipping Data

The `skip()` method lets you discard bytes without reading or storing them.

**🔧 Method**

```java
javaCopyEditpublic long skip(long n) throws IOException
```

* Skips `n` bytes.
* Returns actual number of bytes skipped.

**✅ Example**

```java
javaCopyEditSystem.out.print((char)is.read()); // T
is.skip(2); // Skips I and G
is.read(); // Reads E but doesn’t print
System.out.print((char)is.read()); // R
System.out.print((char)is.read()); // S
```

**Output**: TRS

***

#### 🧾 3. Reviewing Manipulation APIs

| Method            | Description                       |
| ----------------- | --------------------------------- |
| `markSupported()` | Checks if mark/reset is supported |
| `mark(int)`       | Saves current stream position     |
| `reset()`         | Returns to marked position        |
| `skip(long)`      | Skips and discards n bytes        |

***

### 📂 Discovering File Attributes

Java’s NIO.2 `Files` API offers fine-grained access to file attributes across platforms.

***

#### 🧭 1. Checking for Symbolic Links

```java
javaCopyEditFiles.isSymbolicLink(Path)
Files.isDirectory(Path)
Files.isRegularFile(Path)
```

* `isSymbolicLink()` returns true if the path is a symbolic link.
* Regular file/directory checks may return true if the link resolves to such a file.

***

#### 🔐 2. Checking File Accessibility

```java
javaCopyEditFiles.isHidden(Path)
Files.isReadable(Path)
Files.isWritable(Path)
Files.isExecutable(Path)
```

* **Hidden**: Not visible in directory listing
* **Readable/Writable/Executable**: Depends on OS permissions

**✅ Example**

```java
javaCopyEditSystem.out.print(Files.isHidden(Paths.get("/walrus.txt")));
System.out.print(Files.isReadable(Paths.get("/seal/baby.png")));
System.out.print(Files.isWritable(Paths.get("dolphin.txt")));
System.out.print(Files.isExecutable(Paths.get("whale.png")));
```

🔔 `isHidden()` may throw an exception; the others return `false` if file doesn’t exist.

***

#### 🚀 3. Improving Attribute Access

Accessing multiple attributes separately can be inefficient. NIO.2 allows you to fetch **all attributes in one call** or use **attribute views** for reading and modifying.

***

#### 📚 4. Understanding Attribute and View Types

| Attribute Type        | View Interface           | Description             |
| --------------------- | ------------------------ | ----------------------- |
| `BasicFileAttributes` | `BasicFileAttributeView` | Default for all OS      |
| `DosFileAttributes`   | `DosFileAttributeView`   | DOS/Windows-specific    |
| `PosixFileAttributes` | `PosixFileAttributeView` | UNIX/Linux/Mac-specific |

🧠 **Exam Tip**: Only `BasicFileAttributes` are covered in the OCP exam.

***

#### 📖 5. Retrieving Attributes

```java
javaCopyEditBasicFileAttributes data = Files.readAttributes(
    path, BasicFileAttributes.class);
```

**✅ Example**

```java
javaCopyEditSystem.out.println("Is dir? " + data.isDirectory());
System.out.println("Is file? " + data.isRegularFile());
System.out.println("Size: " + data.size());
```

Efficiently retrieves attributes **in one call**.

***

#### ✍️ 6. Modifying Attributes

```java
javaCopyEditBasicFileAttributeView view = Files.getFileAttributeView(
    path, BasicFileAttributeView.class);
```

```java
javaCopyEditFileTime modifiedTime = FileTime.fromMillis(
    attributes.lastModifiedTime().toMillis() + 10_000);
view.setTimes(modifiedTime, null, null);
```

Use `setTimes()` to change timestamps. You can pass `null` to leave some values unchanged.

🧠 **Note**: Not all attributes (like file size or type) are modifiable.

***

### 🌲 Traversing a Directory Tree

#### 🌐 1. Selecting a Search Strategy

* **Depth-first (DFS)**: Goes deep before going wide (default in Java)
* **Breadth-first (BFS)**: Processes each level before going deeper
* Java uses **DFS with a max depth** (customizable).

***

#### 🚶 2. Walking a Directory

```java
javaCopyEditFiles.walk(Path start) // DFS, unlimited depth
Files.walk(Path start, int maxDepth)
```

🧠 Uses **lazy evaluation**. Efficient for large directory trees.

**✅ Example: Directory Size**

```java
javaCopyEditpublic long getPathSize(Path source) throws IOException {
    try (var s = Files.walk(source)) {
        return s.parallel()
                .filter(p -> !Files.isDirectory(p))
                .mapToLong(this::getSize)
                .sum();
    }
}
```

***

#### 📏 3. Applying a Depth Limit

```java
javaCopyEditFiles.walk(source, 5) // Walks 5 levels deep
```

* Depth `0`: Includes only the start path
* Depth `1`: Includes direct children

***

#### ♻️ 4. Avoiding Circular Paths

<figure><img src="../.gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

Symbolic links can cause **infinite cycles** in directory trees.

* Use `FileVisitOption.FOLLOW_LINKS` to follow symlinks.
* Java throws `FileSystemLoopException` if it detects a cycle.

**✅ Example**

```java
javaCopyEditFiles.walk(path, FileVisitOption.FOLLOW_LINKS)
```

Be careful—symlinks might point back to ancestors, causing cycles.

***

### 🔎 Searching a Directory

#### 🧪 `Files.find()`

```java
javaCopyEditpublic static Stream<Path> find(Path start, int maxDepth,
 BiPredicate<Path, BasicFileAttributes> matcher,
 FileVisitOption... options)
```

* Automatically supplies both the `Path` and its attributes.
* **Better than `walk()` + manual filtering.**

**✅ Example: Find Large `.java` Files**

```java
javaCopyEdittry (var s = Files.find(path, 10,
    (p, a) -> a.isRegularFile() && p.toString().endsWith(".java") && a.size() > 1000)) {
    s.forEach(System.out::println);
}
```

Efficient, compact, and no need for custom try/catch in lambdas.

***

### ✅ Final Review Points

* `mark()` and `reset()` don’t restore the stream but **buffer** the data.
* Always use `markSupported()` before using mark/reset.
* Use **`Files.readAttributes()`** for efficient metadata retrieval.
* Use **views** like `BasicFileAttributeView` for modifying attributes.
* Prefer **stream-based traversal** (`walk`, `find`) over `FileVisitor`.
* `Files.walk()` is depth-first by default; **does not follow links** unless specified.
* Use `FileVisitOption.FOLLOW_LINKS` carefully to avoid infinite loops.
