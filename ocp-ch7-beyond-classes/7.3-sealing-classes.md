# Sealing Classes

## 🦺 **Sealing Classes**

_Harnessing Compile-Time Safety and Hierarchy Control in Java 17_

***

### 🧭 **Pre-topic Foundation: Why Sealed Classes Matter**

Imagine you're designing a vehicle classification system. You want a superclass `Vehicle`, but only allow three specific types—`Car`, `Truck`, and `Motorcycle`. You want to _ensure_ at compile time that no developer accidentally or maliciously creates a `Boat` or `Spaceship` subclass.

Before Java 17, your only options were to:

* Use `abstract` and `final` strategically—**not sufficient** for tight control.
* Use package-private visibility—**not expressive or flexible enough**.
* Document your intent—**enforceable only by human diligence**.

🔒 **Sealed classes** are Java's modern solution to this: they allow you to explicitly _declare and enforce_ which classes can extend or implement a superclass or interface. This provides:

* **Stronger encapsulation** of class hierarchies.
* **Better maintainability** and compiler-enforced constraints.
* **Improved pattern matching capabilities** in `switch` statements, since the compiler _knows_ all possible subclasses.

Think of sealed classes as _enums for class hierarchies_—restrictive, clear, and safe.

***

### 🔍 **Declaring a Sealed Class**

Sealed classes were introduced in **Java 17** and use **three new modifiers**:

| Keyword      | Description                                                        |
| ------------ | ------------------------------------------------------------------ |
| `sealed`     | Declares that a class/interface restricts its subclasses.          |
| `permits`    | Explicitly lists the allowed direct subclasses.                    |
| `non-sealed` | Allows a subclass to be further extended, lifting the restriction. |

#### ✅ Basic Syntax

```java
javaCopyEditpublic sealed class Bear permits Kodiak, Panda {}

public final class Kodiak extends Bear {}
public non-sealed class Panda extends Bear {}
```

#### 🧠 Key Concepts:

* The `permits` clause defines the **only classes** allowed to extend `Bear`.
* Each permitted class **must explicitly declare** the correct modifier:
  * `final`: Cannot be subclassed.
  * `sealed`: Must declare its own permitted subclasses.
  * `non-sealed`: Opens the hierarchy further.

***

### ⚙️ **Compiling Sealed Classes**

There are **strict rules** about where and how sealed classes and their subclasses can be declared and compiled.

#### ✅ Rule: Same Package or Named Module

A sealed class **and its direct subclasses** must be declared in:

* **The same package**, _or_
* **The same named module** (if using the Java Module System)

#### ❌ Example – Does Not Compile

```java
javaCopyEdit// Penguin.java
package zoo;
public sealed class Penguin permits Emperor {}

// Emperor.java
package zoo;
public final class Emperor {}
```

✅ Fix: Emperor must `extends Penguin`.

```java
javaCopyEditpublic final class Emperor extends Penguin {}
```

#### 📌 Named Modules Caveat

With Java’s **module system**, sealed class hierarchies may span packages **only if within the same named module**.

***

### 🧱 **Specifying the Subclass Modifier**

Each **direct subclass** of a sealed class **must** declare _one_ of the following:

#### 1️⃣ A `final` Subclass

```java
javaCopyEditpublic sealed class Antelope permits Gazelle {}

public final class Gazelle extends Antelope {}

public class George extends Gazelle {} // ❌ DOES NOT COMPILE
```

* ✅ Use when no further subclassing is needed.
* ❌ Cannot be extended further.

***

#### 2️⃣ A `sealed` Subclass

```java
javaCopyEditpublic sealed class Mammal permits Equine {}

public sealed class Equine extends Mammal permits Zebra {}

public final class Zebra extends Equine {}
```

* ✅ Use when you want _continued control_ over subclassing.
* Must declare its own `permits` list.

📌 Even though `Zebra` isn’t named in `Mammal`, it is valid due to **indirect subclassing**.

***

#### 3️⃣ A `non-sealed` Subclass

```java
javaCopyEditpublic sealed class Wolf permits Timber {}

public non-sealed class Timber extends Wolf {}

public class MyWolf extends Timber {}

public class MyFurryWolf extends MyWolf {}
```

* ✅ Use to _intentionally open_ part of the sealed hierarchy.
* ❗ Any class can extend `MyWolf`, defeating the seal—by design.

***

### 📄 **Omitting the `permits` Clause**

Sometimes, the compiler can **infer** the `permits` clause. This is allowed when:

| Location of subclasses     | `permits` required? |
| -------------------------- | ------------------- |
| In a different file        | ✅ Yes               |
| In the same file           | ❌ No (optional)     |
| Nested in the sealed class | ❌ No (optional)     |

#### ✅ Example: Same File, No `permits`

```java
javaCopyEdit// Snake.java
public sealed class Snake {}
final class Cobra extends Snake {}
```

#### ✅ Example: Nested Classes

```java
javaCopyEditpublic sealed class Snake {
    final class Cobra extends Snake {}
}
```

#### ❌ Incorrect Reference to Nested Class

```java
javaCopyEditpublic sealed class Snake permits Cobra {
    final class Cobra extends Snake {}
}
// ❌ DOES NOT COMPILE — must reference Snake.Cobra
```

✅ Fix:

```java
javaCopyEditpublic sealed class Snake permits Snake.Cobra {
    final class Cobra extends Snake {}
}
```

***

### 🔗 **Sealing Interfaces**

Sealed classes are not the only participants—**interfaces** can also be sealed!

```java
javaCopyEditpublic sealed interface Swims permits Duck, Swan, Floats {}

public final class Duck implements Swims {}
public final class Swan implements Swims {}
public non-sealed interface Floats extends Swims {}
```

#### ✅ Interface Rules:

* A sealed interface can be:
  * Implemented by a `final` or `non-sealed` **class**
  * Extended by a `sealed` or `non-sealed` **interface**
* ❌ `final` modifier cannot be applied to interfaces (they're implicitly abstract)

***

### 📌 **Reviewing Sealed Class Rules**

| Rule                                                                | Applies To      |
| ------------------------------------------------------------------- | --------------- |
| Must use `sealed` + `permits` or omit `permits` if nested/same file | Class/Interface |
| Subclasses must be in same package or module                        | Class/Interface |
| Subclasses must be marked `final`, `sealed`, or `non-sealed`        | Class/Interface |
| Interfaces can’t be `final`, only `sealed` or `non-sealed`          | Interfaces      |

***

### 🧠 **Deep Dive: Why Have Sealed Classes?**

Sealed classes bridge the flexibility of classes with the **closed-world assumption** of enums. Why is this powerful?

✅ Enables **exhaustive `switch` expressions** without needing a `default`.

```java
javaCopyEditpublic sealed class Fish permits Trout, Bass {}

public final class Trout extends Fish {
    String getTroutName() { return "Trouty"; }
}

public final class Bass extends Fish {
    String getBassName() { return "Bassy"; }
}

public String getFishName(Fish fish) {
    return switch (fish) {
        case Trout t -> t.getTroutName();
        case Bass b -> b.getBassName();
        // No default needed! The compiler knows all cases.
    };
}
```

📦 This is particularly useful for **pattern matching** and is part of Java’s evolution toward **safer and more expressive** data modeling.

***

### ⚠️ **Common Pitfalls & Exam Traps**

| Mistake                                                          | Why it Fails                                 |
| ---------------------------------------------------------------- | -------------------------------------------- |
| ❌ `public class sealed Frog permits GlassFrog {}`                | Modifiers are in wrong order.                |
| ❌ `final class Emperor {}` (without `extends Penguin`)           | Must extend the sealed superclass.           |
| ❌ Sealed class and subclass in different packages                | Not allowed unless in same **named module**. |
| ❌ Missing subclass modifier (`final`, `sealed`, or `non-sealed`) | Required by the language.                    |
| ❌ Using `final` on interfaces extending sealed interfaces        | Not allowed; interfaces can't be final.      |

***

### 📝 **Exam Essentials**

#### ✅ Key Rules to Memorize

* Use `sealed`, `permits`, and one of `final`, `sealed`, `non-sealed` modifiers.
* Sealed class and permitted subclasses must be in the **same package or named module**.
* The **`permits` clause is optional** only when:
  * Subclasses are in the **same file**
  * Subclasses are **nested** within the sealed class

#### ⚠ Common Traps to Avoid

* Forgetting to extend the sealed class in subclasses
* Omitting subclass modifier (`final`, `sealed`, `non-sealed`)
* Mixing up modifier order (must be `public sealed class`, not `public class sealed`)
* Misusing `permits` with nested or same-file classes

#### 🔄 Integration with Other Topics

* **Switch Expressions**: Exhaustive case handling with pattern matching
* **Modules**: Advanced packaging rules for cross-package sealing
* **Polymorphism**: Useful when limiting subclass types while retaining dynamic binding

***

### 📚 Closing Thought

Sealed classes are **a powerful language feature** that enforces design-time decisions at compile-time. They enable **robust, maintainable hierarchies**, give **tooling more insight**, and pave the way for **future Java features** like full pattern matching and exhaustive `switch` expressions. Mastering them not only helps with the OCP exam but also elevates your architectural skills as a Java developer.
