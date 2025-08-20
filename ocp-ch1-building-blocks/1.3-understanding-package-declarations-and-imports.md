# Understanding Package Declarations  and Imports

### 🔍 Pre-Topic Conceptual Explanation and Motivation

Imagine organizing documents in a large office. You wouldn’t throw everything into one drawer. Instead, you'd group related papers into folders and subfolders, labeling each carefully. Java does the same with classes: it organizes them into **packages**—logical folders that help avoid naming collisions, manage access, and structure large codebases. Understanding packages and imports is vital for both compilation and runtime behavior in Java.

***

### 📁 Packages

#### 🎯 Purpose and Analogy

* Packages are **logical groupings of classes**, similar to folders in a file system.
* Just like you wouldn’t search for a document without knowing the folder, Java requires **import statements** to know where to find classes.

#### 🧱 Real-Life Analogy

* Sending a letter to "123 Main Street, Apt 9":
  * **Street Address** → Package name (`java.util`)
  * **Apartment Number** → Class name (`Random`)

#### ✅ Naming Rules and Conventions

* Packages are **hierarchical**, using periods `.` to separate levels:
  * `com.wiley.javabook` → Child of `com.wiley`
* Often mirror domain names in reverse (`com.example.project`)
* Valid identifiers:
  * Mostly letters, digits, underscores
  * Cannot use keywords or invalid symbols

#### 📦 Built-In vs. Custom Packages

* `java.*` packages → Come with the JDK
* `javax.*` → Older standard APIs
* `com.*`, `org.*` → 3rd-party or user-defined
* Package naming doesn't require ownership, but misnaming (e.g., using `com.oracle` if you’re not Oracle) is discouraged.

***

### ✨ Wildcards

#### ⭐ Use of `*` in Imports

*   Imports **all classes** directly inside a package:

    ```java
    import java.util.*;
    ```
* This imports `Random`, `List`, `Map`, etc. — but **not child packages**:
  * `import java.util.*;` ❌ does **not** include `java.util.concurrent`

#### ✅ When and Why

* ✅ Reduces typing when many classes from a package are used
* ❌ Can reduce readability for new developers

#### ⚠️ Wildcard Rules

* ❌ Cannot import methods or fields
* ❌ Cannot import child packages
*   ❌ Cannot use multiple wildcards:

    ```java
    import java.nio.*.*; // ❌ illegal
    ```

***

### 🔁 Redundant Imports

#### 🤔 Why Does `System.out.println` Work Without Import?

* `java.lang.*` is **automatically imported** in every Java program.

#### 🔁 Examples of Redundancy

```java
import java.lang.System; // ✅ legal but redundant
import java.lang.*;      // ✅ legal but redundant
import java.util.*;      // Redundant if java.util.Random is explicitly imported
```

#### 💡 Rule of Thumb

* Import statements are only **necessary** if the class is:
  * Not in the same package
  * Not in `java.lang`
  * Not already explicitly imported

***

### ⚔️ Naming Conflicts

#### 🎯 Motivation

* Java allows classes with the **same name** in different packages:
  * `java.util.Date` vs. `java.sql.Date`

#### ⚠️ Problems Arise When:

```java
import java.util.*;
import java.sql.*; // ❌ Compiler error: Date is ambiguous
Date d; // Which Date?
```

#### ✅ Solutions

*   Use explicit import:

    ```java
    import java.util.Date;
    import java.sql.*;
    ```
*   Use **fully qualified class name**:

    ```java
    java.util.Date d1;
    java.sql.Date d2;
    ```

***

### 🏗 Creating a New Package

#### 🧱 Directory Structure Mirrors Package

```java
// File: packagea/ClassA.java
package packagea;
public class ClassA {}

// File: packageb/ClassB.java
package packageb;
import packagea.ClassA;
public class ClassB {
  public static void main(String[] args) {
    ClassA a = new ClassA();
    System.out.println("Got it");
  }
}
```

*   Folder structure:

    ```
    C:\temp\packagea\ClassA.java
    C:\temp\packageb\ClassB.java
    ```
*   Run from:

    ```
    C:\temp> javac packagea/ClassA.java packageb/ClassB.java
    C:\temp> java packageb.ClassB
    ```

***

### 🧪 Compiling and Running Code with Packages

<figure><img src="../.gitbook/assets/image (83).png" alt=""><figcaption></figcaption></figure>

#### 🛠 Compilation with Wildcards

```bash
javac packagea/*.java packageb/*.java
```

* ✅ Compiles all `.java` files in each folder
* ❌ Does **not** include subdirectories

#### 🏃 Running Code

```bash
java packageb.ClassB
```

* Omit `.class` extension when running
* Must specify full package path

***

### 📁 Compiling to Another Directory

<figure><img src="../.gitbook/assets/image (84).png" alt=""><figcaption></figcaption></figure>

#### 🧳 Using `-d` Flag

```bash
javac -d classes packagea/ClassA.java packageb/ClassB.java
```

*   Creates `.class` files in:

    ```
    classes/packagea/ClassA.class
    classes/packageb/ClassB.class
    ```

#### 🏃 Running with Classpath

```bash
java -cp classes packageb.ClassB
```

#### 📌 All Classpath Options

```bash
-cp <path>          # short
-classpath <path>   # long
--class-path <path> # module style
```

***

### 📦 Compiling with JAR Files

#### 📦 What is a JAR?

* Java Archive: A compressed `.jar` file of `.class` files and metadata.

#### 🔍 Classpath with JARs

```bash
# Windows
java -cp ".;C:\temp\myJar.jar" myPackage.MyClass

# macOS/Linux
java -cp ".:/tmp/myJar.jar" myPackage.MyClass
```

<mark style="color:$success;">when you have a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`.jar`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">that contains many classes, you can run</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**a specific class**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">using:</mark>

```bash
java -cp ".;C:\temp\myJar.jar" myPackage.MyClass
```

* <mark style="color:$success;">This works</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**only**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">if the class has a valid</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`main()`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">method.</mark>
* <mark style="color:$success;">You need to tell the JVM</mark> <mark style="color:$success;"></mark>_<mark style="color:$success;">which</mark>_ <mark style="color:$success;"></mark><mark style="color:$success;">class to run, even if it's inside the</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`.jar`</mark><mark style="color:$success;">.</mark>

<mark style="color:$success;">✅ JVM does</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**not scan the JAR**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">for</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`main()`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">methods. You must tell it.</mark>

#### 🧪 Wildcards with JARs

```bash
java -cp "C:\temp\libs\*" myPackage.MyClass
```

* ✅ Includes **all JARs** in the folder
* ❌ Does **not** include subdirectories

<mark style="color:$success;">This tells the JVM:</mark>

> <mark style="color:$success;">**Run**</mark><mark style="color:$success;">**&#x20;**</mark><mark style="color:$success;">**`myPackage.MyClass`**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">using all the</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`.jar`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">files located in</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`C:\temp\libs\`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">as the classpath.</mark>

#### <mark style="color:$success;">🔹</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`-cp "C:\temp\libs\*"`</mark><mark style="color:$success;">:</mark>

* <mark style="color:$success;">`-cp`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(or</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`-classpath`</mark><mark style="color:$success;">): Set the classpath.</mark>
* <mark style="color:$success;">`"C:\temp\libs\*"`</mark><mark style="color:$success;">:</mark>
  * <mark style="color:$success;">The</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`*`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**wildcard**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">that includes</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**all JAR files**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">in that directory.</mark>
  * <mark style="color:$success;">So it will include:</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`C:\temp\libs\a.jar`</mark><mark style="color:$success;">,</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`b.jar`</mark><mark style="color:$success;">,</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`c.jar`</mark><mark style="color:$success;">, etc.</mark>

<mark style="color:$success;">✅ This avoids having to list each JAR manually:</mark>

```bash
bashCopyEditjava -cp "a.jar;b.jar;c.jar" ...
```

***

### 🛠 Creating a JAR File

#### 🔧 Using `jar` Command

```bash
# Short form
jar -cvf myLib.jar .

# Long form
jar --create --verbose --file myLib.jar .

# From directory
jar -cvf myLib.jar -C dir .
```

#### 📄 Important `jar` Options

| Option      | Long Form       | Description                   |
| ----------- | --------------- | ----------------------------- |
| `-c`        | `--create`      | Create a new JAR              |
| `-v`        | `--verbose`     | Verbose output                |
| `-f <file>` | `--file <file>` | Specify JAR filename          |
| `-C <dir>`  | N/A             | Use contents of specified dir |

***

### 🧩 Ordering Elements in a Class

#### 📏 Correct Order in File

| Element               | Required? | Position                      |
| --------------------- | --------- | ----------------------------- |
| `package` declaration | No        | First non-comment line        |
| `import` statements   | No        | After `package`, before class |
| Class declaration     | Yes       | After imports                 |
| Fields/Methods        | No        | Inside the class              |

#### <mark style="color:$success;">Note: Package declaration not required if the class in src/main/java , but in another directory or package it is required.</mark>

#### ✅ Valid Example

```java
package structure;
import java.util.*;

public class Meerkat {
  double weight;
  public double getWeight() { return weight; }
  double height;
}
```

#### ❌ Invalid Example

```java
import java.util.*;
package structure;  // ❌ Package must be first

String name;         // ❌ Fields must be inside a class

public class Meerkat {}
```

#### 🧠 Memory Aid: **PIC**

* P → Package
* I → Import
* C → Class

***

### 📘 Summary and Exam Tips

* ✅ Use `import` to access classes in other packages
* ✅ Wildcards (`*`) import all classes in a package but not subpackages
* ✅ `java.lang.*` is always imported
* ✅ Fully qualified class names resolve conflicts
* ✅ Packages reflect directory structure
* ✅ Classpath tells Java where to find classes and JARs
* ✅ Always use `PIC` (Package → Import → Class) in class files

