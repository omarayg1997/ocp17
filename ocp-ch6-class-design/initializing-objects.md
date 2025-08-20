# Initializing Objects

### 🧭 Pre-topic Foundation: Why Initialization Matters in Java

Imagine building a house. Before you can move in, the foundation must be laid, the walls constructed, and utilities connected. In Java, **initialization** is like laying that foundation and wiring the house—it's the process of setting up objects and classes with the values they need to function correctly.

Proper initialization ensures:

* Objects behave predictably, with their instance variables properly set.
* Final variables (constants) hold valid data and never remain uninitialized.
* Class-level static variables are ready before they're accessed.
* Inheritance hierarchies initialize in a safe, logical order to avoid runtime surprises.

Understanding _when_ and _how_ Java initializes parts of a program helps avoid subtle bugs, compiler errors, and exam traps. The JVM controls this initialization sequence, but you need to master the rules to write robust code and ace the OCP exam.

***

## 🔍 Initializing Classes

***

#### What Is Class Initialization?

Class initialization happens once per class and involves setting up **static members** (static variables and static initializer blocks). The JVM guarantees this occurs before any static member is accessed or before an instance of the class is created.

We're **not talking about creating an object**. We're talking about the **JVM preparing the class itself** in memory.

#### 📦 What _is_ Class Initialization?

Class initialization is a **JVM-level process** where the class is:

1. **Loaded**: The `.class` file is found and read.
2. **Linked**:
   * _Verification_: JVM checks bytecode is safe.
   * _Preparation_: JVM allocates memory for `static` fields and gives them default values (like 0, null, false).
   * _Resolution_: Resolves symbolic references (like class names and method calls).
3. **Initialized**: This is when:
   * Static variables are assigned their actual values (from code).
   * Static initializer blocks are run.
   * This happens **exactly once**.

➡️ At this point, the **class is ready to be used**, but **no object is created yet**.

#### How Class Initialization Works

The JVM initializes classes in a hierarchical order from the **topmost superclass down to the subclass**:

1. If class `X` extends class `Y`, initialize `Y` first.
2. Initialize static variables in the order they appear in the source.
3. Run static initializer blocks in order.

#### Why It Matters

* Static variables and static blocks prepare class-wide data that’s shared across all instances.
* Ensures no class-level data is accessed before it’s ready.
* Supports inheritance by initializing superclasses first, so subclasses have fully prepared ancestors.

#### Example: Class Initialization Order

```java
public class Animal {
    static { System.out.print("A"); }
}

public class Hippo extends Animal {
    static { System.out.print("B"); }
    
    public static void main(String[] grass) {
        System.out.print("C");
        new Hippo();
        new Hippo();
        new Hippo();
    }
}
```

**Output:** `ABC`

* First, `Animal` class initializes (prints "A").
* Then `Hippo` class initializes (prints "B").
* Then `main()` executes, printing "C".
* Even though three instances are created, class initialization runs **once**.

#### 🧠 Step-by-Step Execution

1. `main()` is called → triggers class initialization.
2. Since `Hippo` is being initialized, **its superclass (`Animal`) is initialized first**.
3. `Animal`'s static block runs → prints `"A"`.
4. `Hippo`'s static block runs → prints `"B"`.
5. Now `main()` runs → prints `"C"`.
6. Three `new Hippo()` instances are created:
   * But there are **no instance initializers or constructors with print statements**, so **nothing is printed** for them.

> No matter how many `new Hippo()` calls happen, **static blocks only run once per class**, when it is initialized.

#### Exam Traps and Tips ⚠

* Class initialization happens at most once per class.
* Class initialization can be triggered by accessing static members or creating an instance.
* The class with the `main()` method is loaded and initialized before `main()` runs.
* JVM controls exact timing of class loading; for the exam, remember the class must be initialized before usage.

***

## 🔍 Initializing final Fields

***

#### What Are final Fields?

`final` fields are constants once assigned—they cannot be changed. Final fields can be:

* Static (`final static`) — class constants
* Instance-level (`final`) — immutable instance variables

#### How Final Fields Are Initialized

* Must be assigned exactly once.
* Allowed assignment points:
  * Directly at declaration.
  * Inside an instance initializer block (for instance fields).
  * In every constructor (for instance fields).
  * Inside static initializer blocks (for static final fields).

#### Why Use final?

* Guarantees immutability of a field.
* Helps with thread safety.
* Enforces a programming contract to assign a value only once.

#### Example: final Field Initialization

```java
public class MouseHouse {
    private final int volume;
    private final String name = "The Mouse House"; // assigned inline

    {
        volume = 10; // instance initializer
    }
}
```

This is valid because each final field is assigned once.

#### Final Fields in Constructors

Final instance fields can be assigned in constructors:

```java
public class MouseHouse {
    private final int volume;
    private final String name;

    public MouseHouse() {
        this.name = "Empty House"; // constructor assignment
    }

    {
        volume = 10; // instance initializer
    }
}
```

***

#### Exam Pitfalls and Rules ⚠

* Every constructor must assign all final instance fields if not already assigned inline or in instance initializers.
* The compiler checks **each constructor independently** for final field assignment.
* Attempting to assign a final field more than once leads to a compile error.
* Local final variables differ: they only need assignment if used, unlike instance final fields which must be assigned by constructor completion.

#### Incorrect Example

```java
public class MouseHouse {
    private final int volume;
    private final String type;

    {
        this.volume = 10;
    }

    public MouseHouse(String type) {
        this.type = type; // OK
    }

    public MouseHouse() {
        this.volume = 2; // Error: volume already assigned in initializer
        // Error: type not assigned here
    }
}
```

***

#### Constructor Chaining and Final Fields

When constructors chain via `this()`, the called constructor must ensure all final fields are assigned:

```java
public MouseHouse() {
    this(null); // delegating constructor assigns final fields properly
}
```

***

## 🔍 Initializing Instances

***

#### What Is Instance Initialization?

Instance initialization is the process of setting up a newly created object’s fields and executing instance initializers and constructors.

#### Order of Initialization for Objects

When you create an object via `new`, the JVM performs initialization in the following order:

1. **Initialize class** (if not already done).
2. **Initialize superclass instance** recursively.
3. Initialize instance variables in textual order.
4. Execute instance initializer blocks in textual order.
5. Execute the constructor body (including any `this()` constructor chaining).



#### Why This Order?

* Ensures all ancestors are fully initialized before the subclass.
* Guarantees instance variables have predictable values before constructor logic runs.
* Instance initializers provide a way to share common setup code among constructors.



#### "Initialize superclass instance recursively" Really Means

When you create a new object via `new`, like this:

```java
new Child();
```

The JVM goes through a defined **object initialization process** that includes the **superclass chain**, but this does **not mean creating separate objects**.

It means that:

> ☑️ The **current object** being created **contains** its superclass parts internally — it is a single object that includes fields and behaviors inherited from the superclass.

So:

* The **superclass constructor**, **instance variables**, and **instance blocks** are executed as part of the same object.
* The JVM walks **up the inheritance tree** to initialize all superclass parts **recursively** before returning back down to initialize the subclass.

***

#### 🔍 So to your question:

> "We meant that it will initialize only the constructor and the variables of the superclass not a new object?"

✅ **Exactly.** The superclass’s:

* **Instance variables**
* **Instance initializer blocks**
* **Constructor**

are all executed for the **same object**, not a separate one.

***

#### 🧠 Analogy

Think of it like **building a Lego tower**:

* The **bottom bricks** (superclass fields) are laid **before** the top bricks (subclass fields).
* It's still **one tower** — you don’t build a separate tower for each level.

***

#### 📌 Quick Code Example

```java
class Animal {
    String a = print("Animal field");
    {
        print("Animal init block");
    }
    Animal() {
        print("Animal constructor");
    }
}

class Dog extends Animal {
    String b = print("Dog field");
    {
        print("Dog init block");
    }
    Dog() {
        print("Dog constructor");
    }
    
    static String print(String s) {
        System.out.println(s);
        return s;
    }
}

public class Main {
    public static void main(String[] args) {
        new Dog();
    }
}
```

***

#### 🧾 Output:

```
Animal field
Animal init block
Animal constructor
Dog field
Dog init block
Dog constructor
```

✅ **Explanation**:

* No separate `Animal` object is created.
* But the `Animal` parts of the `Dog` object are fully initialized before the `Dog` parts.
* All this happens for the **same object in memory**.

***

#### Simple Example: No Inheritance

```java
public class ZooTickets {
    private String name = "BestZoo";       // instance variable initialization
    { System.out.print(name + "-"); }      // instance initializer block

    private static int COUNT = 0;          // static variable
    static { System.out.print(COUNT + "-"); }
    static { COUNT += 10; System.out.print(COUNT + "-"); }

    public ZooTickets() {
        System.out.print("z-");            // constructor body
    }

    public static void main(String... patrons) {
        new ZooTickets();
    }
}
```

**Output:** `0-10-BestZoo-z-`

* Static variables & static blocks run first: print `0-10-`
* Instance variable initialization + instance initializer run: print `BestZoo-`
* Constructor body runs: print `z-`

***

#### Inheritance Example

```java
class Primate {
    public Primate() { System.out.print("Primate-"); }
}

class Ape extends Primate {
    public Ape(int fur) { System.out.print("Ape1-"); }
    public Ape() { System.out.print("Ape2-"); }
}

public class Chimpanzee extends Ape {
    public Chimpanzee() {
        super(2);
        System.out.print("Chimpanzee-");
    }

    public static void main(String[] args) {
        new Chimpanzee();
    }
}
```

**Output:** `Primate-Ape1-Chimpanzee-`

* `new Chimpanzee()` calls `Chimpanzee()` constructor.
* First line calls `super(2)` → `Ape(int)` constructor.
* Before `Ape` constructor runs, `Primate()` constructor runs.
* Constructors execute from the top (superclass) down to subclass.

***

#### Complex Example With Overloaded Constructors and Initializers

```java
class GiraffeFamily {
    static { System.out.print("A"); }
    { System.out.print("B"); }

    public GiraffeFamily(String name) {
        this(1);
        System.out.print("C");
    }

    public GiraffeFamily() {
        System.out.print("D");
    }

    public GiraffeFamily(int stripes) {
        System.out.print("E");
    }
}

public class Okapi extends GiraffeFamily {
    static { System.out.print("F"); }

    public Okapi(int stripes) {
        super("sugar");
        System.out.print("G");
    }

    { System.out.print("H"); }

    public static void main(String[] grass) {
        new Okapi(1);
        System.out.println();
        new Okapi(2);
    }
}
```

**Output:**

```
AFBECHG
BECHG
```

#### Walkthrough

* Class initialization: `GiraffeFamily` → prints `A`
* Class initialization: `Okapi` → prints `F`
* First `new Okapi(1)`:
  * Superclass instance initializer: `B`
  * `GiraffeFamily(String)` constructor calls `GiraffeFamily(int)`: prints `E` then `C`
  * Subclass instance initializer: `H`
  * Subclass constructor: `G`
* Second `new Okapi(2)`:
  * Skips class init (already done)
  * Prints `B`, `E`, `C`, `H`, `G` again

***

### ✅ Key Rules and Behaviors to Memorize

| Rule                                                       | Explanation                                                                                   | Exam Focus                                        |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Class initialized once                                     | JVM initializes static members once before use                                                | Prevent repeated static init confusion            |
| Static final fields must be assigned once                  | At declaration or static initializer block                                                    | Avoid uninitialized static final errors           |
| Final instance fields must be assigned once                | At declaration, instance initializer, or every constructor                                    | Each constructor checked separately               |
| Default values assigned only to non-final fields           | int=0, boolean=false, Object=null by default                                                  | Know default initialization vs final requirements |
| Order of initialization                                    | Class static → superclass instance → instance vars → instance initializers → constructor body | Predict output of initialization code             |
| `this()` and `super()` calls must be first in constructors | Ensures correct constructor chaining                                                          | Common compiler errors                            |

***

### ⚠ Common Exam Pitfalls and Traps

* Forgetting to assign all final instance variables in every constructor → **compile error**
* Confusing the order of static and instance initialization → misreading output order
* Assuming static initializers run multiple times → they run once per class
* Using `this()` or `super()` calls **not as the first statement** in a constructor → **compile error**
* Not explicitly calling a superclass constructor when superclass lacks a no-arg constructor → **compile error**
* Confusing class initialization timing — the JVM loads classes lazily but guarantees before use

***

### 🧠 JVM Internal Insights

* Class initialization involves **loading bytecode, verifying, preparing static fields, and initializing** in JVM memory.
* Instance initialization includes **allocating heap memory, zeroing instance variables**, running initializers, and constructor logic.
* Final fields have special treatment in JVM bytecode to enforce single assignment and support optimizations.

***

### 🔗 Integration With Related OCP Topics

* **Constructors & Overloading:** Understanding initialization requires knowledge of constructor chaining.
* **Inheritance:** Superclass initialization order and constructor calls are intertwined.
* **Final keyword:** How `final` impacts initialization.
* **Static vs Instance:** Different initialization phases for class vs instance members.
* **Exception Handling:** Constructors can throw exceptions, impacting initialization flow.

***

## 🎯 Exam Essentials: Initializing Objects

* **Class Initialization:**
  * Happens once, top-down superclass → subclass.
  * Static variables & static blocks execute in textual order.
* **Final Fields:**
  * Must be assigned exactly once.
  * Allowed in declaration, initializer, or constructor.
  * All constructors must assign all final instance fields.
* **Instance Initialization Order:**
  1. Class initialization (if needed).
  2. Superclass instance initialization.
  3. Instance variable initializers.
  4. Instance initializer blocks.
  5. Constructor body.
* **Constructor Rules:**
  * `this()` or `super()` call must be first in constructor.
  * Compiler inserts `super()` call if none exists.
* **Common Errors:**
  * Missing final assignments.
  * Calling `super()` or `this()` after other statements.
  * Not calling appropriate superclass constructor.

Master these points to confidently answer OCP questions on object initialization!
