# Summary

## Chapter Summary: Inheritance, Abstract Classes, and Immutable Objects

***

### 🧬 Inheritance Basics

* **Single Inheritance:** Every Java class (except `Object`) inherits from exactly one parent class, ultimately inheriting from `java.lang.Object`.
* **Member Access via Inheritance:**
  * Inherited **public** and **protected** members are accessible.
  * Package-private members accessible only if in the same package.
* **Special Reference Variables:**
  * `this` refers to the current class instance.
  * `super` refers to the immediate parent class and is used to access inherited members or constructors.

***

### ⚙️ Constructors and Initialization

* **Constructor Characteristics:**
  * Same name as the class, no return type.
  * If none declared, compiler inserts a default no-arg constructor.
  * First line must call another constructor (`this()`) or a parent constructor (`super()`), else compiler inserts `super()` automatically.
* **No-Arg Constructor Requirement:**
  * If the parent class has no no-arg constructor, explicit `super(args)` must be called; otherwise, compile errors occur.
* **Initialization Order:**
  1. Superclass initialization.
  2. Static variables and static initializer blocks (in declaration order).
  3. Instance variables and instance initializer blocks (in declaration order).
  4. Constructor body execution.
* **Final Fields:**
  * All `final` instance variables must be assigned exactly once during construction.

***

### 🔄 Method Types in Inheritance

* **Overloaded Methods:** Same name, different parameter list in the same class.
* **Overridden Methods:** Same signature as an inherited method, with compatible access, return type (covariant allowed), and exception handling.
* **Hidden Methods:** Static methods with the same signature as inherited static methods; these are hidden, not overridden.
* **Redeclared Methods:** Methods with the same name/signature as an uninherited method (less common, nuanced).

***

### 🦸 Abstract Classes and Methods

* **Abstract Classes:** Cannot be instantiated directly; used to define a common superclass with partial or incomplete implementation.
* **Abstract Methods:** Declared without a body (`abstract` keyword); must reside inside abstract classes or interfaces.
* **Subclasses:**
  * Concrete (non-abstract) subclasses **must implement all inherited abstract methods**.
  * Abstract classes can extend concrete classes and vice versa.
* **Method Overriding Rules Apply:** Overriding abstract methods follows standard overriding rules (access modifiers, exceptions, return types).

***

### 🧱 Creating Immutable Objects

* **Definition:** Objects whose state cannot change after creation.
* **Why Important:** Simplifies reasoning, secures data, and enables safe sharing in concurrent environments.
* **Common Immutable Class Design Pattern:**
  1. Declare the class `final` or restrict subclassing with private constructors.
  2. Declare all instance fields `private final`.
  3. No setter methods to modify fields.
  4. Avoid exposing references to mutable objects (use delegation or defensive copying).
  5. Initialize all fields via constructor, making defensive copies of mutable inputs.
* **Defensive Copying:** Critical to prevent external modification of mutable objects passed into or returned from the class.

***

## Exam Tips

* Watch for **missing no-arg constructors** in inheritance hierarchies causing compile errors.
* Remember **abstract methods only appear in abstract classes/interfaces** and must be implemented by the first concrete subclass.
* Understand the difference between **method overriding, overloading, hiding**, and how they behave.
* Know how to **design immutable classes** correctly to avoid common pitfalls like leaking mutable references.
* Be aware that **final instance fields must be assigned exactly once**, usually during construction.
