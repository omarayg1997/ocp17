# Implementing Interfaces

### 🌱 Pre-topic Foundation: Why Interfaces Exist

Imagine designing a smart zoo where animals can walk, swim, fly, or burrow. Some creatures walk and swim (like seals), while others burrow and climb (like moles). Trying to capture all these behaviors with only class inheritance (via `extends`) quickly leads to dead ends. Java's class hierarchy only supports **single inheritance**, meaning a class can only extend _one_ class. So what if we need to reuse behaviors across _multiple types_?

That’s where **interfaces** shine. An interface is like a _contract_—it defines **what** a class _must do_, without saying **how** to do it. Any class that signs the contract (i.e., implements the interface) promises to implement the defined behaviors.

Interfaces support **multiple inheritance of behavior** without the baggage of shared implementation or state. Java interfaces have evolved significantly over the years. While they began as abstract method collections, modern interfaces now support `default`, `static`, and even `private` methods.

***

## 🧩 Declaring and Using an Interface

### 🧭 Concept

An **interface** is an abstract data type that defines a set of method contracts without providing implementation (at least originally). Think of it as a **blueprint for behavior**.

#### ✅ Syntax:

```java
javaCopyEditpublic interface WalksOnTwoLegs {
    void walk();
}
```

#### ✅ Rules:

* Declared using the `interface` keyword.
* All methods without a body are implicitly `public abstract`.
* All variables are implicitly `public static final`.

#### 💡 Use Case:

Use interfaces to **define capability or role**, e.g., `Runnable`, `Serializable`, `Comparable`.

#### ❌ Pitfall:

You **cannot instantiate** an interface:

```java
javaCopyEditWalksOnTwoLegs w = new WalksOnTwoLegs(); // ❌ DOES NOT COMPILE
```

#### ❌ Invalid Modifiers:

```java
javaCopyEditpublic final interface Crawl {} // ❌ DOES NOT COMPILE
```

* `final` contradicts the purpose of interfaces (which must be implemented).

#### ✅ Example:

```java
javaCopyEditpublic interface Climb {
    Number getSpeed(int age);
}

public class FieldMouse implements Climb {
    public Float getSpeed(int age) { // Covariant return type
        return 11f;
    }
}
```

#### 🔁 Design Motivation:

Interfaces decouple **what behavior is needed** from **how it is implemented**, enabling flexible architecture and multiple inheritance.

***

## 🔗 Extending an Interface

### 🧭 Concept

Just like classes can extend classes, **interfaces can extend other interfaces**, inheriting their contracts.

#### ✅ Syntax:

```java
javaCopyEditpublic interface Nocturnal {}
public interface HasBigEyes extends Nocturnal {}
```

#### ✅ Multi-inheritance:

An interface can extend **multiple interfaces**:

```java
javaCopyEditpublic interface CanFly {
    void flap();
}

public interface HasBigEyes extends Nocturnal, CanFly {}
```

#### ✅ Implementation:

```java
javaCopyEditpublic class Owl implements HasBigEyes {
    public void flap() { System.out.println("Flap!"); }
    public int hunt() { return 5; }
}
```

#### ❗ Rule:

Unlike classes, interfaces do **not participate in constructor chains**. They **don’t define state** and have **no constructors**.

***

## 👨‍👩‍👧 Inheriting an Interface

### 1️⃣ Mixing Class and Interface Keywords

#### ⚠️ Common Mistakes:

```java
javaCopyEditpublic interface CanRun {}
public class Cheetah extends CanRun {} // ❌ DOES NOT COMPILE

public class Hyena {}
public interface HasFur extends Hyena {} // ❌ DOES NOT COMPILE
```

#### ✅ Rules:

* A **class implements an interface**.
* An **interface extends an interface**.
* A **class cannot extend an interface**.
* An **interface cannot extend a class**.

***

### 2️⃣ Inheriting Duplicate Abstract Methods

#### ✅ Compatible Methods (OK):

```java
javaCopyEditpublic interface Herbivore { void eatPlants(); }
public interface Omnivore { void eatPlants(); }

public class Bear implements Herbivore, Omnivore {
    public void eatPlants() {
        System.out.println("Eating plants");
    }
}
```

#### ❌ Incompatible Methods (Compilation Error):

```java
javaCopyEditpublic interface Herbivore { void eatPlants(); }
public interface Omnivore { int eatPlants(); }

public class Tiger implements Herbivore, Omnivore {} // ❌ DOES NOT COMPILE
```

***

## ✍️ Inserting Implicit Modifiers

### 🔍 What Are Implicit Modifiers?

Interface members receive default access levels and behavior from the compiler **even if you don’t specify them**.

#### ✅ Implicit Modifier Rules:

| Interface Member   | Implicit Modifiers    |
| ------------------ | --------------------- |
| Interface itself   | `abstract`            |
| Methods (abstract) | `public abstract`     |
| Variables          | `public static final` |
| `default` methods  | `public`              |
| `static` methods   | `public`              |

#### ✅ Valid:

```java
javaCopyEditpublic interface Soar {
    int MAX_HEIGHT = 10; // treated as public static final
    void fly();          // treated as public abstract
}
```

#### ❌ Conflicting Modifiers:

```java
javaCopyEditpublic interface Dance {
    private int count = 4;        // ❌ DOES NOT COMPILE
    protected void step();        // ❌ DOES NOT COMPILE
}
```

***

### 2️⃣ Differences Between Interfaces and Abstract Classes

| Feature                | Interface                            | Abstract Class              |
| ---------------------- | ------------------------------------ | --------------------------- |
| Inheritance            | Multiple                             | Single                      |
| Implicit Modifiers     | `abstract`, `public`, etc.           | None                        |
| Constructors           | Not allowed                          | Allowed                     |
| Fields                 | `public static final` only           | Any access, instance/static |
| Method Bodies Allowed? | Yes (`default`, `static`, `private`) | Yes                         |

***

## 🏗 Declaring Concrete Interface Methods

### 1️⃣ Writing a `default` Interface Method

#### ✅ Purpose:

Adds **behavior** to interfaces without breaking backward compatibility.

#### ✅ Example:

```java
javaCopyEditpublic interface IsColdBlooded {
    boolean hasScales();
    default double getTemperature() {
        return 10.0;
    }
}
```

#### ✅ Override in Class:

```java
javaCopyEditpublic class Snake implements IsColdBlooded {
    public boolean hasScales() { return true; }
    public double getTemperature() { return 12.0; }
}
```

#### ❗ Rules:

* Must be declared with `default`.
* Must have a method body.
* Must be `public`.
* Cannot be `abstract`, `final`, or `static`.

#### ⚠️ Conflicts:

```java
javaCopyEditpublic interface Walk { default int getSpeed() { return 5; } }
public interface Run  { default int getSpeed() { return 10; } }

public class Cat implements Walk, Run {} // ❌ DOES NOT COMPILE
```

#### ✅ Fix Conflict:

```java
javaCopyEditpublic class Cat implements Walk, Run {
    public int getSpeed() { return 1; }
}
```

### 👀 Calling Hidden Default Methods

```java
javaCopyEditpublic int getWalkSpeed() {
    return Walk.super.getSpeed();
}
```

***

### 2️⃣ Declaring `static` Interface Methods

#### ✅ Example:

```java
javaCopyEditpublic interface Hop {
    static int getJumpHeight() {
        return 8;
    }
}
```

#### ✅ Access:

```java
javaCopyEditint height = Hop.getJumpHeight(); // ✅ Must use interface name
```

#### ❌ Invalid Usage:

```java
javaCopyEditpublic class Bunny implements Hop {
    void print() {
        getJumpHeight(); // ❌ DOES NOT COMPILE
    }
}
```

#### ❗ Rule:

Static interface methods **are not inherited**.

***

### 3️⃣ Reusing Code with `private` Interface Methods

#### ✅ Purpose:

Encapsulate shared logic among default and static methods in the interface.

#### ✅ Example:

```java
javaCopyEditpublic interface Schedule {
    default void wakeUp() { checkTime(7); }

    private void checkTime(int hour) {
        System.out.println("Wake up at " + hour);
    }
}
```

#### ✅ Static + Private:

```java
javaCopyEditprivate static void checkTime(int hour) { ... }
```

#### ❗ Rules:

* Private instance methods: accessible only by other instance methods.
* Private static methods: accessible by all methods inside the interface.
* Not inherited or visible to implementing classes.

***

### 4️⃣ Calling Abstract Methods from Default Methods

#### ✅ Example:

```java
javaCopyEditpublic interface ZooRenovation {
    String projectName();
    String status();

    default void printStatus() {
        System.out.println("The " + projectName() + " project " + status());
    }
}
```

* Abstract methods can be called from default or private instance methods.

***

### 5️⃣ Reviewing Interface Members

#### 🧮 Member Summary Table

| Member Type           | Implicit Modifiers    | Inherited by Class? | Accessible in Class? | Requires `interface name`? |
| --------------------- | --------------------- | ------------------- | -------------------- | -------------------------- |
| Constant Variable     | `public static final` | ✅                   | ✅                    | ❌                          |
| Abstract Method       | `public abstract`     | ✅                   | ✅                    | ❌                          |
| Default Method        | `public`              | ✅                   | ✅                    | ❌                          |
| Static Method         | `public static`       | ❌                   | ✅                    | ✅                          |
| Private Method        | `private`             | ❌                   | ❌                    | ❌                          |
| Private Static Method | `private static`      | ❌                   | ❌                    | ❌                          |

***

## 📝 **Exam Essentials**

### 🎯 Key Rules to Memorize

* All interface variables are `public static final` by default.
* Interface methods without a body are `public abstract` by default.
* You **cannot instantiate interfaces**.
* Interfaces **cannot be marked final**.
* A class **implements interfaces**, not extends them.
* An interface **extends other interfaces**, not implements them.
* `default` methods must be public and cannot be abstract, final, or static.
* Static interface methods are **not inherited** by implementing classes.
* Use `InterfaceName.super.method()` to resolve conflicting `default` methods.

### 🧠 Common Traps to Avoid

* Forgetting to make overriding methods in implementing classes `public`.
* Attempting to reduce method visibility when overriding (`void play()` ➝ default/package access).
* Accessing static methods of an interface without using the interface name.
* Assuming default/static methods are inherited like abstract methods (they’re not!).
* Failing to resolve method signature conflicts when inheriting multiple interfaces.

### 🔄 Integration with Other Topics

* `default` and `static` methods play a key role in functional interfaces and streams.
* Interface-based design is central to polymorphism, lambda expressions, and design patterns.
* Understanding interface rules is essential for module encapsulation and Java platform APIs.
