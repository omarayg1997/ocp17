# Diving into the Module Declaration

## 🧩 Diving into the Module Declaration

When you move beyond creating simple modules, understanding the **module declaration** deeply is crucial. The module declaration (found in `module-info.java`) defines how modules expose their packages and how they depend on others. This chapter covers key directives like `exports`, `requires`, and `opens`—the fundamental building blocks controlling accessibility and dependencies between modules.

***

### 📦 Exporting a Package

#### Conceptual Explanation and Motivation

* Exporting a package means making it **available to other modules** at compile time and runtime.
* By default, **packages inside a module are not accessible outside** the module.
* This enhances **encapsulation**: modules control exactly what they expose.

#### Syntax

```java
javaCopyEditmodule zoo.animal.talks {
    exports zoo.animal.talks.content;                   // exports to all modules
    exports zoo.animal.talks.content to zoo.staff;      // exports only to zoo.staff module
}
```

#### Why Export to Specific Modules?

* Use **qualified exports** (with `to ModuleName`) to restrict access.
* Useful for sensitive or internal APIs where you want to grant access only to trusted modules.
* Example: `zoo.animal.talks.content` is only accessible to `zoo.staff` module, but not others.

#### What Does Export Mean?

* Exported packages make **all public classes, interfaces, enums, and records** accessible.
* Their **public and protected methods and fields** are visible outside the module.
* Non-public members (private, default/package-private) remain hidden, preserving encapsulation.

#### Access Control Levels Summary

| Level     | Within Module Code                  | Outside Module                               |
| --------- | ----------------------------------- | -------------------------------------------- |
| private   | Accessible only within class        | No access                                    |
| Package   | Accessible only within package      | No access                                    |
| protected | Accessible in package or subclasses | Accessible to subclasses if package exported |
| public    | Accessible to all classes           | Accessible only if package exported          |

***

### 🔄 Requiring a Module Transitively

<figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

#### Conceptual Explanation and Motivation

* `requires moduleName` means: _this module depends on `moduleName`_.
* `requires transitive moduleName` means: _any module that requires this module also implicitly requires `moduleName`_.
* This saves client modules from having to declare all dependencies explicitly.

#### Example: Dependency Graph

If:

* `zoo.animal.talks` requires `zoo.animal.care`
* `zoo.animal.care` requires `zoo.animal.feeding`

Using `requires transitive` on `zoo.animal.care` for `zoo.animal.feeding` means:

* `zoo.animal.talks` automatically depends on `zoo.animal.feeding` _without explicitly declaring it_.

#### Module Declarations Example

```java
javaCopyEditmodule zoo.animal.feeding {
    exports zoo.animal.feeding;
}

module zoo.animal.care {
    exports zoo.animal.care.medical;
    requires transitive zoo.animal.feeding;    // transitively requires feeding
}

module zoo.animal.talks {
    exports zoo.animal.talks.content to zoo.staff;
    exports zoo.animal.talks.media;
    exports zoo.animal.talks.schedule;

    // no longer needed:
    // requires zoo.animal.feeding;
    // requires zoo.animal.care;
    requires transitive zoo.animal.care;       // transitively requires care (and feeding)
}

module zoo.staff {
    // no longer needed:
    // requires zoo.animal.feeding;
    // requires zoo.animal.care;
    requires zoo.animal.talks;                  // directly requires talks only
}
```

#### Effects of `requires transitive`

* If Module A **transitively requires** Module B, then any module that requires Module A also requires Module B automatically.
* Modules transitively depending on another **must have that dependency available** at compile time and runtime.
* This improves convenience and avoids repetitive declarations.

#### Important Rules

* Even if a module doesn’t directly use any types from the transitively required module, it **still needs access** to that module.
* Without `requires transitive`, every module needing those types must declare `requires` explicitly.

***

#### 🚫 Duplicate `requires` Statements

* The module system forbids **repeating the same module in `requires` clauses**.
* Code like this **does not compile**:

```java
javaCopyEditmodule bad.module {
    requires zoo.animal.talks;
    requires transitive zoo.animal.talks;  // Error: duplicate requires
}
```

* `requires transitive` includes the behavior of `requires`, so specifying both is redundant and invalid.

***

### 🔓 Opening a Package

#### Conceptual Explanation

* Reflection allows runtime inspection and dynamic invocation of code—even private elements.
* Reflection can **bypass normal access control** rules, which can be dangerous or undesirable.
* The module system **requires explicit permission** to allow reflective access.

#### The `opens` Directive

* Use `opens` to allow reflective access to a package.
* Syntax:

```java
javaCopyEditmodule zoo.animal.talks {
    opens zoo.animal.talks.schedule;                 // open to all modules
    opens zoo.animal.talks.media to zoo.staff;       // open only to zoo.staff module
}
```

* This **only affects reflection**, not compile-time access.
* Without `opens`, reflective access is denied by default.

#### Opening an Entire Module

* You can declare a module as **open** by prefixing with `open`:

```java
javaCopyEditopen module zoo.animal.talks {
}
```

* This makes **all packages in the module open for reflection**.
* You **cannot** use `opens` directives inside an open module (redundant, and won’t compile).

***

## 📝 Summary & Exam Tips

| Directive             | Purpose & Effect                         | Notes/Restrictions                                       |
| --------------------- | ---------------------------------------- | -------------------------------------------------------- |
| `exports`             | Make package accessible to other modules | Can export to all or specific modules (qualified export) |
| `requires`            | Declare module dependency                | Module must be present at compile & runtime              |
| `requires transitive` | Transitively declare dependencies        | Allows dependent modules to inherit dependency           |
| `opens`               | Allow reflective access to a package     | Needed for reflection-based frameworks                   |
| `open module`         | Make entire module open for reflection   | Cannot mix with `opens` directives                       |

* **Qualified exports and opens** allow **fine-grained control** over module visibility.
* Use **`requires transitive`** to simplify dependency management for module consumers.
* **Don’t duplicate** requires or mix `requires` and `requires transitive` for the same module.
* Reflection and `opens` are mostly for framework/library use, but **know their syntax and purpose** for the exam.

***

## 🔍 Code Examples Recap

#### Exporting to specific module

```java
javaCopyEditexports zoo.animal.talks.content to zoo.staff;
```

#### Requires transitive example

```java
javaCopyEditrequires transitive zoo.animal.feeding;
```

#### Opening a package for reflection

```java
javaCopyEditopens zoo.animal.talks.media to zoo.staff;
```

#### Declaring an open module

```java
javaCopyEditopen module zoo.animal.talks {
}
```
