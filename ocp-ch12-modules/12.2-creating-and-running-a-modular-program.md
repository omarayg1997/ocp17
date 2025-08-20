# Creating and Running  a Modular Program

## 🏗️ Creating and Running a Modular Program

<figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

Building a modular program involves **creating source files**, **compiling** them with module-specific options, **running** the modular application, and finally **packaging** it into a module JAR for distribution.

This section demonstrates these steps using the example of the `zoo.animal.feeding` module, a foundational module on which others depend.

***

### 📝 Creating the Files

<figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

#### 1. Create a Simple Java Class

* A minimal class with a `main` method that prints a message.
* The class is part of the package `zoo.animal.feeding`.

```java
javaCopyEditpackage zoo.animal.feeding;

public class Task {
    public static void main(String... args) {
        System.out.println("All fed!");
    }
}
```

#### 2. Create the Module Descriptor

* The `module-info.java` file declares the module.
* Must be placed in the **root directory of the module** (not in a package).
* Uses the `module` keyword (not `class`, `interface`, or `enum`).

```java
javaCopyEditmodule zoo.animal.feeding {
}
```

#### Important Notes on `module-info.java`

* Must be named exactly `module-info.java`.
* The module name follows the same naming conventions as packages (e.g., lowercase, dots allowed, no dashes).
* This file differentiates modules from regular classes and packages.

***

### 🛠️ Compiling Our First Module

To compile modular code, use the `javac` command with the **`--module-path` (or `-p`)** option instead of the classpath.

```bash
bashCopyEditjavac --module-path mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java
```

#### Explanation

* `--module-path` or `-p` specifies where dependent modules are found. Here, `mods` is the folder for modules (empty initially).
* `-d feeding` tells the compiler to place compiled class files into the `feeding` directory.
* The last part lists source files to compile.
* You can use wildcards for multiple `.java` files.

#### Variants of Compilation Command

All following are valid and equivalent:

```bash
bashCopyEditjavac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java
javac -p mods -d feeding feeding/zoo/animal/feeding/Task.java feeding/module-info.java
```

#### Exam Tip

*   Know all valid forms of `javac` options:

    | Use for                   | Abbreviation | Long form              |
    | ------------------------- | ------------ | ---------------------- |
    | Directory for class files | `-d <dir>`   | (no long form)         |
    | Module path               | `-p <path>`  | `--module-path <path>` |

***

### ▶️ Running Our First Module

<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

Run a modular program with the `java` command using:

* `--module-path` (`-p`) to specify module locations
* `--module` (`-m`) to specify the module and the main class to run

#### Syntax:

```bash
bashCopyEditjava --module-path feeding --module zoo.animal.feeding/zoo.animal.feeding.Task
```

Or using short options:

```bash
bashCopyEditjava -p feeding -m zoo.animal.feeding/zoo.animal.feeding.Task
```

#### Notes

* The module name and package often overlap but are distinct concepts.
* The `/` separator separates the module name and the fully qualified class name.

#### Exam Tip

* Remember:
  * `-p` is shorthand for `--module-path`
  * `-m` is shorthand for `--module`

***

### 📦 Packaging Our First Module

Create a JAR file for the module so it can be distributed and reused.

```bash
bashCopyEditjar -cvf mods/zoo.animal.feeding.jar -C feeding/ .
```

#### Explanation

* `mods` directory stores compiled module JARs.
* `-C feeding/ .` tells the `jar` tool to package everything inside the `feeding` directory.
* This JAR represents the module and can be used as a module dependency.

#### Running Packaged Module

Run the module JAR from the `mods` directory:

```bash
bashCopyEditjava -p mods -m zoo.animal.feeding/zoo.animal.feeding.Task
```

* The command is the same as running loose class files, but the module path now points to the `mods` directory holding the JAR.

***

## 📋 Summary Table: Commands & Options

| Action           | Command Example                                                                       | Notes                               |
| ---------------- | ------------------------------------------------------------------------------------- | ----------------------------------- |
| Compile module   | `javac -p mods -d feeding feeding/module-info.java feeding/zoo/animal/feeding/*.java` | `-p` = module path, `-d` output dir |
| Run module       | `java -p feeding -m zoo.animal.feeding/zoo.animal.feeding.Task`                       | `-m` = module/class to run          |
| Package module   | `jar -cvf mods/zoo.animal.feeding.jar -C feeding/ .`                                  | Create a module JAR                 |
| Run packaged jar | `java -p mods -m zoo.animal.feeding/zoo.animal.feeding.Task`                          | Run module from JAR                 |

***

## 📝 Exam Tips & Key Points

* The **`module-info.java` file must be in the root of the module directory**, not inside any package.
* **Use `--module-path` (`-p`) instead of `-classpath`** for modular programs.
* The **module name** is declared in `module-info.java` and must follow package naming rules.
* To run a modular program, specify `-m <module>/<fully-qualified-class-with-main>`.
* Packaging modules into JARs is done with `jar` command like non-modular JARs, but the structure must include `module-info.class`.
* Understand and recognize the correct compile and run commands using module-specific options, as these are commonly tested.
