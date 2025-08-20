# Encapsulating Data with Records

### 🧭 Pre‑topic Foundation: The “Why” Behind Records

Imagine you’re modeling something simple, like a bird species: `Crane`. You’d typically write:

```java
javaCopyEditpublic class Crane {
    private final int numberEggs;
    private final String name;
    public Crane(int numberEggs, String name) { /* … */ }
    public int getNumberEggs() { /* … */ }
    public String getName() { /* … */ }
    // equals, hashCode, toString...
}
```

That’s **15+ lines** just for accessors and sanity checks. Everywhere fields change, you update constructors, `equals()`, `hashCode()`, and `toString()`—pretty tedious.

Java’s **records** were designed to solve this: immutable data carriers that **automatically generate** boilerplate code. They embody **encapsulation**, **immutability**, and **conciseness**, important principles in modern API design and exam scenarios.

***

### 🔒 Understanding Encapsulation

#### 🧭 Concept

Encapsulation hides internal state and exposes only controlled access via methods. It prevents invalid or inconsistent state from sneaking in.

#### ✅ Example: Traditional Encapsulation

```java
javaCopyEditpublic final class Crane {
    private final int numberEggs;
    private final String name;

    public Crane(int numberEggs, String name) {
        if (numberEggs < 0) throw new IllegalArgumentException();
        this.numberEggs = numberEggs;
        this.name = name;
    }

    public int getNumberEggs() { return numberEggs; }
    public String getName() { return name; }
}
```

* **Private fields**: hidden from outside code.
* **Final class and fields**: immutable design.
* **Accessor methods (getters)**: controlled read access.

#### ⚠ Pitfall to Avoid

Omitting encapsulation (fields package-private/public) lets unauthorized code set invalid state, e.g., negative eggs. JavaBeans or POJOs without encapsulation risk misuse.

***

### ✨ Applying Records

#### 🔍 What Is a Record?

```java
javaCopyEditpublic record Crane(int numberEggs, String name) { }
```

* Declared with `record` keyword.
* Immutable and implicitly `final`.
* Compiler auto-generates:
  * All-args constructor.
  * Accessor methods `numberEggs()` and `name()`.
  * `equals()`, `hashCode()`, `toString()`.

#### ✅ Why Use It

* Eliminates boilerplate—a single line replacing \~15 lines.
* Enforces immutability and thread-safety.
* Ideal for DTOs, value objects, simple carriers.

#### ⚠ Exam Traps

*   Constructor parameters order is fixed—any mismatch fails to compile.

    ```java
    javaCopyEditvar c = new Crane("Anna", 3); // ❌ DOES NOT COMPILE
    ```
*   Methods are named _without_ `get` prefix.

    ```java
    javaCopyEditc.name(); // correct
    ```

***

### 🧠 Understanding Record Immutability

*   Records are **implicitly final**—you cannot extend them.

    ```java
    javaCopyEditpublic record ExtendedCrane(...) extends Crane { } // ❌ DOES NOT COMPILE
    ```
* Fields declared in record header are `private final`.
* No setters—any “modification” requires creating a new instance.

```java
javaCopyEditvar e1 = new Crane(3, "Jenny");
var e2 = new Crane(e1.numberEggs(), "Janeice");
```

#### 🧠 JVM Behavior

* Records optimize storage: all fields final, stored inline.
* Thread-safe by nature due to immutability.

***

### 🛠 Declaring Constructors

#### 1️⃣ The Long (Canonical) Constructor

Rewrite default constructor to add validation:

```java
javaCopyEditpublic record Crane(int numberEggs, String name) {
    public Crane(int numberEggs, String name) {
        if (numberEggs < 0) throw new IllegalArgumentException();
        this.numberEggs = numberEggs;
        this.name = name;
    }
}
```

✅ Must assign all fields; compiler won’t generate its own.

**❌ Pitfall**

```java
javaCopyEditpublic Crane(int numberEggs, String name) { } // missing assignments → ERROR
```

***

#### 2️⃣ Compact Constructors

Cleaner syntax—no parameter list—used for validation and transformation:

```java
javaCopyEditpublic record Crane(int numberEggs, String name) {
    public Crane {
        if (numberEggs < 0) throw new IllegalArgumentException();
        name = name.strip();
    }
}
```

✅ Validation/transformation applies to constructor parameters automatically before assignment.

**⚠ Rules**

* No explicit parameter list allowed.
* You **cannot** write `this.numberEggs = …`
* Modifying parameter variables applies to subsequent implicit assignment.

***

#### 3️⃣ Transforming Parameters

A compact constructor lets you normalize or sanitize values:

```java
javaCopyEditpublic Crane {
    if (name == null || name.isBlank()) throw new IllegalArgumentException();
    name = name.substring(0,1).toUpperCase() + name.substring(1).toLowerCase();
}
```

✔ Transforms the input before final assignment.

❌ Trying to set fields directly:

```java
javaCopyEditpublic Crane {
    this.numberEggs = 10; // ❌ DOES NOT COMPILE
}
```

***

#### 4️⃣ Overloaded Constructors

Define alternate constructors:

```java
javaCopyEditpublic record Crane(int numberEggs, String name) {
    public Crane(String name) {
        this(0, name);
    }
}
```

✅ Must call another constructor via `this(...)` in the first line.

❌ Circular calls not allowed:

```java
javaCopyEditpublic Crane(String name) { this(1); }
public Crane(int eggs) { this(""); } // ❌ Compilation error: cannot call in cycle
```

***

### 🎨 Customizing Records

Records can contain:

* Instance methods.
* `static` fields/methods.
* Nested types (classes, interfaces, enums, records).

#### ✅ ✅ Examples

```java
javaCopyEditpublic record Crane(int numberEggs, String name) {
    @Override
    public String toString() { return name; }

    public static final String SPECIES = "Crane";
}
```

#### ⚠ Restrictions

*   No additional instance fields are allowed—immutable header defined fields only.

    ```java
    javaCopyEditprivate boolean friendly; // ❌ DOES NOT COMPILE
    ```
* No instance initializers; only constructors handle initialization.

***

### 📋 Exam Essentials

#### ✅ Key Rules to Memorize

* Record header defines _all_ fields.
* Records are implicitly `final`.
* Auto-generated: constructor, accessors, `equals`, `hashCode`, `toString`.
* Accessors: `fieldName()`, not `getFieldName()`.
* Constructors:
  * Canonical constructor: exact header signature.
  * Compact constructor: validation/transformation, no parameter list.
  * Overloaded: must call another constructor with `this(...)`.
* No instance fields beyond header; no setters; no extension allowed.

#### ⚠ Common Traps

* Misnaming accessor or constructor parameters → compile errors.
* Thinking you can extend a record.
* Trying to mutate a record instance.
* Forgetting `this(...)` in overloaded constructor.
* Using both canonical and compact constructor incorrectly.

#### 🔄 Integration with OCP Topics

* **Encapsulation & OOP**: records are canonical immutable encapsulated data holders.
* **Objects & Classes**: records are special classes—understand their auto-generated behavior.
* **Equality & Hashing**: consistent `equals()` and `hashCode()`.
* **Constructors**: rules around compact and overloaded constructors align with broader constructor principles.

***

### 📚 Final Thoughts

Records represent Java’s streamlined approach to modelling immutable, encapsulated data with minimal code. In exam terms, they combine **conciseness**, **safety**, and **consistency**—you’ll often see questions focused on constructors, immutability, and method generation. Mastering records gives you mastery over modern, clean, boilerplate-free design.
