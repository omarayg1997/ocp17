# Discovering Modules

## 📦 Discovering Modules

Modules organize code into self-contained units, improving maintainability and performance. Beyond writing modules, you need to understand how to discover and analyze them using Java tools and commands. This chapter teaches you how to identify built-in modules, describe module contents, list available modules, and analyze dependencies.

***

### 🔍 Identifying Built-in Modules

* **`java.base`**: The core module available automatically to all Java applications.
  * Contains essential packages like `java.lang`, `java.util`, `java.io`, concurrency, math, and NIO.
  * **Note:** You do **not** need to declare `requires java.base`; it is implicit.
* Other notable JDK modules:
  * `java.desktop` — GUI components (AWT, Swing)
  * `java.logging` — Logging API
  * `java.sql` — JDBC API
  * `java.xml` — XML processing
* Module names starting with `java.` are general APIs; those starting with `jdk.` are JDK-specific tools or features.

| **Module Name Prefix** | **Type**                |
| ---------------------- | ----------------------- |
| `java.`                | Public Java APIs        |
| `jdk.`                 | JDK internal tools/APIs |

***

### ⚙️ Getting Details with `java`

Java commands have powerful module-related options to explore module info.

#### 1️⃣ Describing a Module

* Use `--describe-module` or its shorthand `-d` to inspect module info, e.g.:

```bash
bashCopyEditjava -p mods --describe-module zoo.animal.feeding
```

* Output includes:
  * Module name and path
  * Exported packages
  * Required modules (e.g., `requires java.base mandated` meaning implicit requirement)
* **Key point:** `java.base` is always present even if not declared.

***

#### 2️⃣ Listing Available Modules

* List all observable modules (built-in and custom):

```bash
bashCopyEditjava --list-modules
java -p mods --list-modules
```

* Output lists module names, versions, and for custom modules their location paths.
* **Exam tip:** Know the command syntax, not output details.

***

#### 3️⃣ Showing Module Resolution

* Debug module resolution and dependencies on program startup:

```bash
bashCopyEditjava --show-module-resolution -p mods -m zoo.animal.feeding/zoo.animal.feeding.Task
```

* Displays binding of modules and dependencies.
* You do **not** need to memorize output, just understand its purpose.

***

### 📦 Describing with `jar`

* The `jar` command can also describe modules inside JAR files:

```bash
bashCopyEditjar --file mods/zoo.animal.feeding.jar --describe-module
```

* Shows module contents similar to `java --describe-module`.
* Useful when inspecting JAR files without running code.

***

### 🕵️ Learning about Dependencies with `jdeps`

* Analyze dependencies inside a JAR or class files, even if not modularized.
* Example command:

```bash
bashCopyEditjdeps zoo.dino.jar
```

* Output lists modules that the JAR depends on (e.g., `java.base`, `jdk.unsupported`).
* Use `-s` or `--summary` for a concise list of modules.
* Use `--module-path` to specify locations of modules outside the JDK.

***

### ⚠️ Using the `--jdk-internals` Flag

* Reveals use of internal JDK APIs (discouraged and unstable).
* Example:

```bash
bashCopyEditjdeps --jdk-internals zoo.dino.jar
```

* Warns if your code or dependencies use unsafe internal APIs (e.g., `sun.misc.Unsafe`).
* Useful for planning upgrades or replacements.

***

### 🧩 Using Module Files with `jmod`

* JMOD files are a packaging format that can include native code or files unsuitable for JARs.
* Mostly used for JDK and advanced use cases.
* Common `jmod` commands:

| Command    | Description                    |
| ---------- | ------------------------------ |
| `create`   | Create a JMOD file             |
| `extract`  | Extract files from a JMOD      |
| `describe` | Show details about a JMOD file |
| `list`     | List contents of a JMOD        |
| `hash`     | Print or record hashes         |

* **Exam note:** You only need to recognize what `jmod` is for, not memorize commands.

***

### 🛠 Creating Java Runtimes with `jlink`

* Build custom runtime images including only required modules for smaller size.
* Example:

```bash
bashCopyEditjlink --module-path mods --add-modules zoo.animal.talks --output zooApp
```

* Benefits:
  * Reduced size (e.g., 15 MB vs. full JDK >150 MB)
  * Includes only needed modules and dependencies
* Useful for deploying lightweight Java applications on resource-limited devices.

***

### 📋 Reviewing Command-Line Options

#### Important commands and options to know for the exam:

| Command | Option                     | Purpose                           |
| ------- | -------------------------- | --------------------------------- |
| `javac` | `-p` / `--module-path`     | Path for modular compilation      |
|         | `-d`                       | Output directory for class files  |
| `java`  | `-p` / `--module-path`     | Path for modular runtime          |
|         | `-m` / `--module`          | Run a module/class                |
|         | `-d` / `--describe-module` | Describe a module                 |
|         | `--list-modules`           | List available modules            |
|         | `--show-module-resolution` | Show module resolution debug info |
| `jar`   | `-f` / `--file`            | Specify JAR file                  |
|         | `-d` / `--describe-module` | Describe module inside JAR        |
| `jdeps` | `--module-path`            | Specify module path               |
|         | `-s` / `--summary`         | Show summary of dependencies      |
|         | `--jdk-internals`          | Show internal JDK API usage       |
| `jlink` | `-p` / `--module-path`     | Module path for runtime creation  |
|         | `--add-modules`            | Modules to include in runtime     |
|         | `--output`                 | Output directory for runtime      |

***

#### ⚠️ Exam Tips:

* Understand **command syntax and purpose** — no need to memorize outputs.
* Know the **difference between named, automatic, and unnamed modules** (covered separately).
* Be comfortable with **basic module exploration commands**: `java --describe-module`, `java --list-modules`, `jdeps`, and `jlink`.
