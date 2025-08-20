# Summary

## 📚 **Java Building Blocks: Essential Concepts**

***

### 🚀 **Program Entry Point: The `main` Method**

* 🏁 Java programs start execution at the `main` method.
*   ✅ Standard signature when running from the command line:

    ```java
    public static void main(String[] args)
    ```
*   🎯 Command line arguments are passed after the class name, e.g.,

    ```
    java NameOfClass firstArgument
    ```
* 🔢 Arguments are accessed as an indexed array starting at **0** (`args[0]`).

***

### 📂 **Organizing Code: Packages and Imports**

* 📁 Java classes are organized into **packages** (folders/directories).
* 📥 To use classes from other packages, **import** statements are used:
  *   Single class import:

      ```java
      import some.package.ClassName;
      ```
  *   Wildcard import (imports all classes in the package, **not** sub-packages):

      ```java
      import some.package.*;
      ```
* 🔄 The `java.lang` package is **automatically imported** (e.g., `String`, `System`).
* 🗂️ Order inside a Java source file:
  1. Package declaration (if any)
  2. Import statements
  3. Class declaration
* 🔄 Within a class, fields and methods can be declared in **any order**.

***

### 🔢 **Java Data Types: Primitive and Reference**

#### ⚙️ Primitive Types

* 🧱 Basic data types: `int`, `boolean`, `double`, etc.
* 🧮 Store simple values, **not objects**.
* ✏️ Numeric literals can include underscores (`_`) for readability (e.g., `1_000_000`), but **cannot**:
  * Start or end with `_`
  * Be adjacent to a decimal point (`.`)

#### 🧩 Reference Types

* 🧱 Built from primitives; represent objects (e.g., `String`, arrays).
* 🎯 Can have methods and hold `null` to indicate “no object.”
* 📦 Every primitive type has a corresponding **wrapper class** (`Integer`, `Boolean`, etc.).

#### 📜 Text Blocks

* 📝 Multi-line String literals using triple quotes (`"""`).

***

### 📝 **Declaring and Initializing Variables**

*   ✍️ Variables require a **type** and a **name**:

    ```java
    int count;
    ```
* 🛠️ **Fields** (class or instance variables) auto-initialize with defaults:
  * Numbers → `0`
  * Boolean → `false`
  * References → `null`
* ⚠️ **Local variables** must be **explicitly initialized** before use.
* 🔠 Identifiers can contain letters, digits, `$`, and `_` but **cannot start with digits**.
* 🧙 The `var` keyword enables **local variable type inference**:
  * Compiler infers type at compile time based on initializer.
  * Type is fixed, cannot be changed later.

***

### 🔍 **Understanding Variable Scope**

* 🗺️ Scope = portion of code where a variable is accessible.
* Types of variables by scope:

| Variable Type         | Description                                      | Scope Duration                |
| --------------------- | ------------------------------------------------ | ----------------------------- |
| 🏠 Instance Variables | Non-static fields tied to an object instance     | Lifetime of the object        |
| 🏢 Class Variables    | Static fields shared across all instances        | Entire program runtime        |
| 📍 Local Variables    | Declared inside constructors, methods, or blocks | From declaration to block end |

***

### ⚙️ **Object Creation: Constructors**

* 🏗️ Constructors are special methods named exactly as the class with **no return type**.
* 🛠️ Object instantiation process:
  1. Initialize fields and initializer blocks.
  2. Execute constructor code.
* 🎯 Constructors set up the initial state of an object.

***

### 🗑️ **Object Lifecycle and Garbage Collection**

* ♻️ JVM automatically removes objects no longer used by the program.
* ✅ An object becomes **eligible for garbage collection** when:
  * 🔗 No references point to it, or
  * 🕑 All references have gone out of scope.
* ⚠️ Garbage collection timing is nondeterministic and out of your control.
* 🔎 Understanding references vs objects is key:
  * References are variables pointing to objects.
  * Objects exist in the heap without names.
  * Garbage collection reclaims objects, not references.

***

## 📌 **Summary Table**

| Concept                   | Key Points                                                                                    |
| ------------------------- | --------------------------------------------------------------------------------------------- |
| 🚀 `main` Method          | Entry point with `String[] args` for command line parameters.                                 |
| 📂 Packages & Imports     | Organize code; `java.lang` auto-imported; order matters in source files.                      |
| 🔢 Primitive vs Reference | Primitives hold values; references point to objects and can be `null`.                        |
| 📝 Variable Declaration   | Fields get default initialization; locals require explicit initialization; `var` infers type. |
| 🔍 Variable Scope         | Instance, class, and local variables differ in accessibility and lifetime.                    |
| ⚙️ Constructors           | Special no-return methods that initialize new objects.                                        |
| 🗑️ Garbage Collection    | Automatic cleanup of objects with no live references or out-of-scope references.              |

