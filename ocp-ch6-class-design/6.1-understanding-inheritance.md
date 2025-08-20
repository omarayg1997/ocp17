# Understanding Inheritance

### 🧭 Pre-topic Foundation: The Power and Purpose of Inheritance in Java

Imagine you are an architect designing a family of houses. Many houses share common features—doors, windows, roofs—but some houses have special characteristics—like balconies or garages. Instead of designing each house from scratch, you create a **blueprint** for a standard house and then create specialized blueprints that extend it by adding or modifying features.

**Inheritance** in Java works similarly. It enables a new class (subclass) to inherit attributes and behaviors from an existing class (superclass), allowing reuse of code and extension of functionality without duplication.

* **Why inheritance?**
  * It models **"is-a" relationships** in real life (a Jaguar _is a_ BigCat).
  * Promotes **code reuse** and **modular design**, reducing errors and maintenance cost.
  * Facilitates **polymorphism**, enabling flexible and interchangeable object usage.
  * Establishes a hierarchical class structure, simplifying complex systems.
* **How inheritance fits Java’s design:**\
  Java enforces **single inheritance for classes** to avoid ambiguity and complexity present in multiple inheritance, while allowing multiple interfaces to maintain flexibility.

Mastering inheritance unlocks the true power of Java's object-oriented nature and is vital for both practical programming and OCP exam success.

***

## 🔍 Declaring a Subclass

<figure><img src="../.gitbook/assets/image (80).png" alt=""><figcaption></figcaption></figure>

#### ✅ What it is

* A **subclass** is a class that inherits from another class (its **superclass**).
*   Declared using the `extends` keyword:

    ```java
    public class SubclassName extends SuperclassName { ... }
    ```
* The subclass inherits all **non-private** members (fields and methods) from the superclass.

#### ✅ How it works

* Subclasses gain direct access to `public` and `protected` members of the superclass.
* If the subclass is in the **same package** as the superclass, it also inherits package-private members.
* `private` members of the superclass are **not accessible** directly by the subclass, but can be accessed via superclass’s public/protected methods.

#### 💡 Motivation & use cases

* Create specialized classes that reuse and extend the behavior of more general classes.
* Implement a hierarchical model (e.g., `Mammal` → `Rhinoceros`).
* Override or add methods for polymorphic behavior.

#### ✅ Example: BigCat and Jaguar

```java
public class BigCat {
    protected double size;  // accessible in subclasses
}

public class Jaguar extends BigCat {
    public Jaguar() {
        size = 10.2;      // inherited protected field is accessible
    }

    public void printDetails() {
        System.out.print(size);  // prints 10.2
    }
}
```

#### ⚠ Pitfall

```java
public class Spider {
    public void printDetails() {
        System.out.println(size);  // ❌ DOES NOT COMPILE — 'size' not inherited
    }
}
```

* Since `Spider` is unrelated to `BigCat`, it has no access to `size`.

***

## 🏷 Class Modifiers

#### ✅ What they are

Class declarations can include modifiers that affect their inheritance capabilities and usage:

| Modifier     | Meaning                                                       | Exam Coverage |
| ------------ | ------------------------------------------------------------- | ------------- |
| `final`      | Prevents the class from being subclassed                      | Chapter 6     |
| `abstract`   | Marks a class that cannot be instantiated directly            | Chapter 6     |
| `sealed`     | Restricts which classes may extend it (introduced in Java 17) | Chapter 7     |
| `non-sealed` | Allows a subclass of a sealed class to be extended further    | Chapter 7     |
| `static`     | Used for nested classes; marks class as static nested         | Chapter 7     |

#### ✅ Why and when to use

* Use `final` when you want to **lock down** a class to prevent modification via inheritance.
* Use `abstract` for classes that **define common behaviors but should not be instantiated directly**.
* Sealed and non-sealed provide **fine-grained control** over subclassing.
* `static` nested classes avoid implicit references to enclosing instance.

#### ✅ Example: `final` class

```java
public final class Rhinoceros extends Mammal { }

// The following will NOT compile:
public class Clara extends Rhinoceros { }  // ❌ compile error
```

#### ⚠ Exam Trap

* Trying to extend a `final` class causes a compile-time error.
* Top-level classes **cannot** be declared `private` or `protected`.

***

## 🔄 Single vs. Multiple Inheritance

<figure><img src="../.gitbook/assets/image (81).png" alt=""><figcaption></figcaption></figure>

#### ✅ Single inheritance

* Java supports **single inheritance for classes**: each class has exactly **one direct parent**.
* Single inheritance is **transitive**: if `X` extends `Y`, and `Y` extends `Z`, then `X` is also a subclass of `Z`.

#### ✅ Multiple inheritance of classes?

* Java **does not allow multiple inheritance** of classes to avoid the "diamond problem," where conflicting inherited members cause ambiguity.
* Instead, Java allows a class to implement **multiple interfaces**, which provide a way to achieve multiple inheritance of types without implementation conflicts.

#### 💡 Motivation

* Single inheritance keeps the class hierarchy simple and avoids ambiguity.
* Multiple interfaces allow **flexible polymorphism** without the complexity of multiple inheritance.

#### 🔍 Illustration

| Model                | Characteristics                                               |
| -------------------- | ------------------------------------------------------------- |
| Single Inheritance   | Class has one parent, but parent can have multiple children.  |
| Multiple Inheritance | Class has multiple parents (Java disallows this for classes). |

***

## 🧠 Inheriting `Object`

#### ✅ What is `java.lang.Object`?

* `Object` is the **root superclass** of all classes in Java.
* Every class **implicitly** extends `Object` if it does not explicitly extend another class.
* `Object` defines fundamental methods such as:
  * `toString()`
  * `equals(Object)`
  * `hashCode()`
  * `clone()`
  * `wait()`, `notify()`, `notifyAll()` (for threading)

#### ✅ How it works

* Example:

```java
public class Zoo { }  // implicitly extends Object

public class Zoo extends java.lang.Object { }  // exactly equivalent
```

* This means all Java classes inherit from `Object` and have access to its methods unless overridden.

#### 💡 Why is this important?

* Provides **common behavior** and contract for all objects.
* Enables **polymorphic handling** of any object (e.g., collections of `Object`).
* Methods like `toString()` and `equals()` are commonly **overridden** for meaningful behavior.

#### ⚠ Note on primitives

* Primitive types (`int`, `boolean`, etc.) **do not** inherit from `Object`.



<pre><code>    public class WrapperExample {
<strong>      public static void main(String[] args) {
</strong><strong>          int primitive = 5;
</strong>          Integer wrapper = primitive;           // Autoboxing from int to Integer
          Object obj = wrapper;                  // Integer is a subclass of Object
          System.out.println(obj.toString());    // Works fine
        }
}
</code></pre>

* Java supports **autoboxing** to wrap primitives in their corresponding wrapper classes (e.g., `Integer`, `Boolean`), which inherit from `Object`.
* primitive is a primitive int.
* Java **autoboxes** primitive into an Integer.
* Integer is an object and inherits from Object, so we can call `toString()`.
* You can't call methods like `toString()` on a primitive because **primitives do not inherit from Object**.

<figure><img src="../.gitbook/assets/image (82).png" alt=""><figcaption></figcaption></figure>

***

## ⚠ Common Pitfalls & Exam Traps

| Issue                                     | Explanation                                          | Result             |
| ----------------------------------------- | ---------------------------------------------------- | ------------------ |
| Extending a `final` class                 | Not allowed                                          | Compile-time error |
| Accessing private superclass members      | Private members are never inherited                  | Compile-time error |
| Multiple inheritance of classes           | Not supported by Java                                | Compile-time error |
| Confusing interfaces with classes         | Interfaces can be multiple inherited, classes cannot | Conceptual trap    |
| Forgetting implicit extension of `Object` | Causes confusion about method availability           | Conceptual trap    |
| Assuming unrelated classes share members  | Only subclasses inherit members                      | Compile-time error |

***

## 🏆 Exam Essentials: Understanding Inheritance

#### Key Rules to Memorize

* Use `extends` keyword to declare a subclass.
* Single inheritance only: one direct superclass per class.
* All classes implicitly extend `java.lang.Object` if no superclass is specified.
* `final` classes cannot be extended.
* `private` members are not inherited.
* Package-private members inherited only if subclass is in the same package.
* `protected` members inherited and accessible in subclasses.
* Java allows multiple interface inheritance, but not multiple class inheritance.

#### Common Traps

* Attempting to extend a `final` class.
* Accessing superclass’s private fields directly.
* Expecting multiple inheritance of classes to work.
* Ignoring implicit extension of `Object` and missing available methods.

#### Integration with OCP Topics

* **Class design & modifiers** (final, abstract, sealed, non-sealed).
* **Method overriding** (overriding methods inherited from `Object` and others).
* **Access control** (understanding which members are accessible in subclasses).
* **Polymorphism and casting** (using inheritance for polymorphic behavior).
* **Interfaces and multiple inheritance** (contrast with class inheritance).

***

## ✅ Fully Runnable Example: Demonstrating Inheritance and Access

```java
// Superclass
public class BigCat {
    protected double size = 5.5;
    private String secret = "hidden";

    public String getSecret() {
        return secret;  // accessing private field via public method
    }
}

// Subclass
public class Jaguar extends BigCat {
    public Jaguar() {
        size = 10.2;  // direct access to protected field
    }

    public void printDetails() {
        System.out.println("Size: " + size);
        // System.out.println("Secret: " + secret); // ❌ DOES NOT COMPILE, secret is private
        System.out.println("Secret: " + getSecret()); // ✅ Correct way to access private field
    }

    public static void main(String[] args) {
        Jaguar j = new Jaguar();
        j.printDetails();
    }
}
```

_Output:_

```
Size: 10.2
Secret: hidden
```
