# Summary

### 🔷 Pre-Topic Foundation: Thinking Beyond Classes

In foundational Java, everything revolves around the _class_. But as your design needs grow more sophisticated, Java offers _top-level types beyond classes_ to improve modularity, flexibility, and clarity. This chapter broadens your object-oriented design vocabulary with powerful constructs like interfaces, enums, sealed types, records, and nested types. These constructs not only increase code readability but also provide compile-time safety and support for immutability and encapsulation.

Think of classes as tools in a toolkit. While a hammer (class) is powerful, sometimes you need a wrench (interface), a screwdriver (enum), or a multipurpose tool (record). Each of these non-class types has a specific role, and mastering them means writing cleaner, more maintainable Java code—exactly what the OCP exam expects of you.

***

### 🔷 Interfaces and Multiple Inheritance

#### ✅ What Is an Interface?

An **interface** defines a contract: a set of behaviors a class promises to implement. Interfaces allow multiple inheritance of behavior without the ambiguity of multiple class inheritance.

#### ✅ Key Exam Concepts:

* Interfaces allow a class to implement **multiple behaviors**.
* You can’t instantiate an interface directly.
* All **interface members** have default modifiers (some implicit):

| Member Type      | Implicit Modifier(s)  |
| ---------------- | --------------------- |
| Fields           | `public static final` |
| Abstract methods | `public abstract`     |
| Default methods  | `public`              |
| Static methods   | `public static`       |
| Private methods  | `private`             |
| Private static   | `private static`      |

#### 🔹 Types of Interface Members:

1. **Abstract methods** – Must be implemented by the class.
2. **Default methods** – Provide a body and can be inherited.
3. **Static methods** – Belong to the interface, not instances.
4. **Private methods** – Help organize shared logic between default methods.
5. **Private static methods** – Like utility methods, used internally.

🔸 **Exam Tip**: A class implementing an interface must override **all** abstract methods unless the class is abstract.

***

### 🔷 Enums: Constant Objects with Behavior

#### ✅ What Are Enums?

An **enum** is a special Java type that represents a fixed set of constants. Unlike C-style enums, Java enums are **classes** and can have constructors, methods, and fields.

#### ✅ Simple vs. Complex Enums

*   **Simple enum**:

    ```java
    javaCopyEditenum Color { RED, GREEN, BLUE }
    ```
*   **Complex enum**:

    ```java
    javaCopyEditenum Season {
        WINTER("Cold"), SUMMER("Hot");
        private final String description;
        Season(String desc) { this.description = desc; }
        public String getDescription() { return description; }
    }
    ```

#### ✅ Rules and Exam Traps:

* Enums **cannot be instantiated** using `new`.
* Enums **can use switch expressions/statements**.
* Enum constructors are **always private or package-private**.
* Enum constants **must override abstract methods** if declared.

***

### 🔷 Sealed Classes and Interfaces

#### ✅ Motivation: Restricting the Type Hierarchy

Introduced in Java 17, **sealed classes and interfaces** allow a developer to tightly control which subclasses or implementors are permitted—like a controlled enum hierarchy.

#### ✅ Syntax:

```java
javaCopyEditpublic sealed class Shape permits Circle, Rectangle { }
final class Circle extends Shape { }
non-sealed class Rectangle extends Shape { }
```

#### ✅ Key Rules:

* Subclasses must be marked as:
  * `final`: no further subclassing
  * `sealed`: further restrictions allowed
  * `non-sealed`: opt out of sealing
* All permitted subclasses must:
  * Be **in the same module** or **same package** (if not modular).
  * Be explicitly listed in the `permits` clause (unless declared in same file).

#### ✅ Sealed Interfaces:

* Can control **implementing classes** and **subinterfaces**.

***

### 🔷 Records: Immutable Data Carriers

#### ✅ What Are Records?

**Records** are special classes designed to be concise, immutable, and encapsulated—perfect for data transfer objects (DTOs) or value carriers.

```java
javaCopyEditpublic record Person(String name, int age) { }
```

#### ✅ Compiler-Generated Features:

* `private final` fields for all components
* `public` accessor methods (not getters!)
* `equals()`, `hashCode()`, and `toString()`
* Canonical constructor matching the record declaration

#### ✅ Advanced Features:

*   **Compact constructors** for validation:

    ```java
    javaCopyEditpublic record Range(int start, int end) {
        public Range {
            if (end < start) throw new IllegalArgumentException();
        }
    }
    ```
* **Overloaded constructors**, **static fields/methods**, and **nested types** allowed

#### 🚫 Limitations:

* No instance fields beyond components
* Cannot extend another class (they implicitly extend `java.lang.Record`)
* Implicitly `final`

***

### 🔷 Nested Types: Classes Inside Classes

Java supports four types of nested classes, each with its own behavior and rules.

| Type            | Static | Requires Outer Instance | Common Use                       |
| --------------- | ------ | ----------------------- | -------------------------------- |
| Inner class     | ❌      | ✅                       | Encapsulation, tight coupling    |
| Static nested   | ✅      | ❌                       | Grouping classes logically       |
| Local class     | ❌      | ✅ (in method)           | Short-lived logic inside methods |
| Anonymous class | ❌      | ✅ (in method)           | Inline customization             |

#### ✅ Key Notes:

* **Inner classes** can access private members of the outer class.
* **Local and anonymous classes** can access only _final or effectively final_ variables from enclosing methods.
* **Anonymous classes** must **extend one class or implement one interface**, but cannot do both.

***

### 🔷 Polymorphism: Many Forms, One Object

#### ✅ Definition

**Polymorphism** allows Java objects to be accessed in multiple forms—typically via their superclass or interface types.

```java
javaCopyEditAnimal a = new Dog(); // Dog IS-A Animal
```

#### ✅ Casting and Type Safety:

*   **Implicit upcasting** is safe:

    ```java
    javaCopyEditAnimal a = new Dog();
    ```
*   **Explicit downcasting** requires caution:

    ```java
    javaCopyEditDog d = (Dog) a; // May throw ClassCastException at runtime
    ```

#### 🔸 Compile-Time vs. Runtime:

* The **compiler** checks whether a cast is legal in the hierarchy.
* The **runtime** checks the actual object type for safe casting.

🔸 **Exam Watch**: Understand the difference between _compilable code_ and _runnable code_. Just because it compiles doesn’t mean it’s safe to run.

***

### ✅ Final Review Checklist for the Exam

* 🔹 Know all **6 interface member types** and their implicit modifiers.
* 🔹 Understand **simple vs. complex enums** and enum method behaviors.
* 🔹 Master the rules around **sealed classes/interfaces**: `permits`, subclass modifiers.
* 🔹 Recall what records auto-generate and what they restrict.
* 🔹 Be able to identify and use all **4 nested class types**.
* 🔹 Understand the concept of **polymorphism**, upcasting, and safe casting.

***

### 🧠 Metaphor to Remember

Imagine Java as a large **tool chest**:

* **Classes** are your standard tools.
* **Interfaces** are blueprints for interchangeable parts.
* **Enums** are labels for fixed settings.
* **Sealed types** are specialty tools with access restrictions.
* **Records** are pre-packaged toolkits.
* **Nested types** are tools inside tools.
* **Polymorphism** is like using different tool heads on the same handle.

Mastering these tools lets you build robust, flexible, and clean Java programs—just what the OCP 17 exam is designed to test.
