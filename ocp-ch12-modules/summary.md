# Summary

## 📚 Summary: Java Platform Module System (JPMS)

The **Java Platform Module System (JPMS)** organizes code at a higher level than packages by grouping related packages into **modules**.

***

### Core Concepts

* **Modules** contain:
  * One or more **packages**.
  * A special descriptor file named `module-info.java`.
* The **`java.base` module** is fundamental and automatically required by all modules.

***

### Module Compilation and Execution

* The **module path** (`--module-path` or `-p`) specifies where to find modules during compilation and runtime.
*   The **main module** to run is specified with the `--module` (`-m`) option, using the format:

    ```
    bashCopyEditmoduleName/className
    ```

***

### Key Module Declarations (in `module-info.java`)

* **`exports`**: Makes a package accessible outside the module. Can optionally restrict access to specific modules.
* **`requires`**: Declares dependency on another module.
* **`requires transitive`**: Ensures that any module depending on this module also implicitly requires the transitive dependency.
* **`provides` and `uses`**: Enable service provider and consumer mechanisms.
* **`opens`**: Allows reflective access to packages (important for frameworks like serialization or dependency injection).

***

### Tools for Modules

* **`java`** command:
  * Runs modules.
  * Lists available modules.
  * Shows module resolution.
* **`jar`** command:
  * Describes module contents.
* **`jdeps`**:
  * Shows detailed package and module dependencies.
* **`jmod`**:
  * Manages modular files that don’t meet JAR requirements.
* **`jlink`**:
  * Creates custom Java runtime images containing only required modules.

***

### Types of Modules

| Module Type          | Has `module-info.java` | Location    | Reads from Module Path? | Reads from Classpath? |
| -------------------- | ---------------------- | ----------- | ----------------------- | --------------------- |
| **Named Module**     | Yes                    | Module path | Yes                     | No                    |
| **Automatic Module** | No                     | Module path | Yes                     | Yes                   |
| **Unnamed Module**   | Ignored if present     | Classpath   | No                      | Yes                   |

***

### Migration Strategies

Migrating existing applications to modules usually involves one of two main strategies:

#### Top-Down Migration

* Start migrating the **module with the most dependencies** (usually the top-level application).
* Place all other modules on the module path as **automatic modules**.
* Converts the high-level module first; lower-level dependencies follow.

#### Bottom-Up Migration

* Start migrating the **module with no dependencies**.
* Move one module at a time onto the module path.
* Converts foundational modules first; higher-level modules later.

***

### Important Constraint

* **No cyclic dependencies allowed between modules.**\
  The JPMS **will not compile modules that depend on each other directly or indirectly**, forcing you to refactor the code to remove cycles before compilation.

***

This overview covers the essential aspects of JPMS, module types, tools, and migration strategies necessary for understanding and using Java modules effectively.
