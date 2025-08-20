# Comparing Types of Modules

## 📚 Comparing Types of Modules

Java’s module system introduced modularization to improve code organization, encapsulation, and dependency management. However, not all code fits neatly into one module type. Understanding the differences between **named**, **automatic**, and **unnamed** modules is crucial for working with modular applications and for the OCP exam.

***

### 🏷️ Named Modules

#### Concept and Definition

* A **named module** is a module that **contains a `module-info.java` file** at its root.
* This file declares the module’s name, exported packages, required modules, and services.
* Named modules **reside on the module path**.
* Named modules enforce strong encapsulation and explicit dependencies.

#### Why use named modules?

* They provide **strong modularity** by explicitly declaring dependencies and exports.
* Enable **better encapsulation**: only packages listed in `exports` are accessible outside.
* Allow **reliable configuration** for tools and runtimes.

#### Key points

* Named modules **must** have a `module-info.java` file.
* They are placed on the **module path**, not the classpath.
* If a JAR with `module-info.java` is on the classpath, it is treated as **unnamed**, not named.
* Named modules can read and require other named or automatic modules.
* Named modules can export packages to specific modules or all modules.

#### Example `module-info.java`

```java
javaCopyEditmodule zoo.animal.feeding {
    exports zoo.animal.feeding;
    requires java.sql;
}
```

#### Exam tip:

* Remember: **named modules = `module-info.java` + module path + explicit modularity.**

***

### ⚙️ Automatic Modules

<figure><img src="../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

#### Concept and Definition

* An **automatic module** is a **regular JAR file placed on the module path** but **does NOT contain a `module-info.java` file**.
* Java treats it as a module automatically, hence the name.
* The module system **automatically exports all its packages** (no encapsulation).
* The module name is derived either from the `Automatic-Module-Name` manifest attribute or generated from the JAR filename.

#### Why do automatic modules exist?

* To **support legacy libraries** that are not yet modularized.
* Provide a **transition path** toward modularization without forcing immediate changes.
* Enable modular applications to use older JARs without modification.

#### How is the automatic module name determined?

1. If the JAR manifest (`META-INF/MANIFEST.MF`) has an `Automatic-Module-Name` attribute, use that name.
2. Otherwise, derive the module name from the JAR filename by:
   * Removing the `.jar` extension.
   * Stripping version numbers at the end (e.g., `-1.0.0`).
   * Replacing all non-alphanumeric characters with dots (`.`).
   * Collapsing multiple dots into one.
   * Removing leading or trailing dots.

#### Example:

| JAR filename                    | Derived automatic module name |
| ------------------------------- | ----------------------------- |
| `holiday-calendar-1.0.0.jar`    | `holiday.calendar`            |
| `commons2-x-1.0.0-SNAPSHOT.jar` | `commons2.x`                  |

#### Why replace dashes with dots?

* Dashes (`-`) are not allowed in module names.
* Dots follow Java package/module naming conventions.

#### Key points

* Automatic modules **export all packages** automatically.
* They are **placed on the module path** but lack a `module-info.java`.
* The module name can be specified or auto-generated.
* Useful for backward compatibility.

#### Exam tip:

* Know the algorithm for automatic module name derivation.
* Understand automatic modules **lack encapsulation** (all packages exported).

***

### 📂 Unnamed Modules

#### Concept and Definition

* An **unnamed module** is **code on the classpath** (not on the module path).
* It includes:
  * Legacy JARs or class files without `module-info.java`.
  * JARs with a `module-info.java` file but placed on the classpath (ignored).
* Unnamed modules behave as pre-Java 9 code, **no modularity applied**.

#### Characteristics

* No `module-info.java` file is recognized.
* **Exports no packages** explicitly; all packages are accessible within the unnamed module itself.
* Can **read all named and automatic modules** on the module path.
* Named or automatic modules **cannot read unnamed modules**.
* Often called the "second-class citizen" of the module system.

#### Why keep unnamed modules?

* Preserve backward compatibility.
* Allow gradual migration to modules.
* Enable running older applications without modularization.

#### Key points

* Code on the **classpath = unnamed module**.
* Unnamed modules have **no strong encapsulation** or explicit dependencies.
* Named/automatic modules **cannot depend on or access unnamed modules**.
* Unnamed modules can access all modules on the module path.

***

### 📊 Reviewing Module Types

| Property                                        | Named Module                | Automatic Module                    | Unnamed Module                              |
| ----------------------------------------------- | --------------------------- | ----------------------------------- | ------------------------------------------- |
| Contains `module-info.java`?                    | Yes                         | No                                  | Ignored if present                          |
| Module path or classpath?                       | Module path                 | Module path                         | Classpath                                   |
| Are packages explicitly exported?               | Yes (in `module-info.java`) | All packages exported automatically | No packages exported (implicit access only) |
| Is it readable by other modules on module path? | Yes                         | Yes                                 | No                                          |
| Can it read other modules on the module path?   | Yes                         | Yes                                 | Yes                                         |
| Can named/automatic modules read it?            | Yes (reads unnamed)         | Yes (reads unnamed)                 | No                                          |

#### Summary

* **Named modules** are fully modular with explicit declarations and strong encapsulation.
* **Automatic modules** ease migration by treating legacy JARs as modules but export all packages.
* **Unnamed modules** represent legacy code on the classpath with no modular features.

***

### 🔑 Exam Key Points

* Be able to **define and differentiate the three module types**.
* Know where each module type **lives** (module path vs classpath).
* Understand the **impact on encapsulation and readability** between modules.
* Be familiar with **automatic module naming rules**.
* Recognize that **unnamed modules cannot be read by named modules**, but can read others.
* Named modules require **`module-info.java`**, automatic do not, unnamed ignore it.
* Migration strategies often involve moving from unnamed or automatic modules toward named modules.

***

## Example Scenario

Suppose you have a legacy JAR `holiday-calendar-1.0.0.jar` without a `module-info.java`. You place it on the module path for a modular application.

* Java treats it as an **automatic module**.
* It generates the module name `holiday.calendar`.
* All packages in this JAR are exported automatically.
* You can now `require holiday.calendar` in your named modules.

***

## Summary

Understanding the differences between named, automatic, and unnamed modules is crucial for modular Java applications and the OCP exam. Named modules provide explicit control and encapsulation, automatic modules ease legacy adoption, and unnamed modules represent legacy classpath code without modularity.
