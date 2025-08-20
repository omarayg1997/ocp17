# Creating Classes

### 🧭 Pre-topic Foundation: Why Creating Classes Matter in Java

Classes form the backbone of Java’s object-oriented design. Think of a class as a **blueprint or mold** that defines the shape, properties, and behaviors of an object. This blueprint is a **conceptual template** — the actual objects (instances) are like physical items built from this mold.

* **Why does this matter?**\
  Designing good classes promotes **code reuse**, **modularity**, and **clarity**. It allows you to model real-world concepts as software objects that hold state (fields) and behavior (methods).
* **Inheritance and relationships:**\
  Extending classes allows new classes to inherit characteristics from existing ones, capturing "is-a" relationships like _a Lion is an Animal_.
* **Visibility and encapsulation:**\
  Proper use of access modifiers controls how classes and their members are visible and modifiable, enforcing encapsulation — one of the pillars of OOP.
* **`this` and `super`:**\
  These keywords manage references to the current and parent class, helping resolve naming conflicts and method overriding, which are common in inheritance hierarchies.

Mastering these basics is critical for designing robust Java applications and succeeding on the OCP exam, where you will be tested on nuances of class design, inheritance, and access control.

***

## 🔍 Extending a Class

#### ✅ What is it?

* **Extending a class** means creating a new class (subclass) that inherits accessible fields and methods from an existing class (superclass).
* Enables **code reuse** and **specialization**.
* Forms an **"is-a"** relationship (e.g., `Lion` is an `Animal`).

#### ✅ How does it work?

* The subclass inherits all **non-private** members (fields and methods) of the superclass.
* Private fields/methods are **not inherited** but can be accessed through public/protected methods.
* The subclass can **add** new members or **override** inherited methods to customize behavior.

#### 💡 Motivations & Use Cases

* Avoid duplicating code shared by multiple classes.
* Represent hierarchical relationships in data (taxonomy, shapes, vehicles, etc.).
* Customize or extend behaviors without modifying existing code.

#### ✅ Example: Animal and Lion

```java
// Animal.java
public class Animal {
    private int age;          // Not accessible directly by subclass
    protected String name;    // Accessible by subclass

    public int getAge() { return age; }
    public void setAge(int newAge) { age = newAge; }
}

// Lion.java
public class Lion extends Animal {
    protected void setProperties(int age, String n) {
        setAge(age);   // Use setter to access private field 'age'
        name = n;      // Access protected 'name' directly
    }
    
    public void roar() {
        System.out.print(name + ", age " + getAge() + ", says: Roar!");
    }
    
    public static void main(String[] args) {
        Lion lion = new Lion();
        lion.setProperties(3, "kion");
        lion.roar();   // Prints: kion, age 3, says: Roar!
    }
}
```

#### ⚠ Pitfall: Direct access to private fields

```java
public void roar() {
    System.out.print("Lion's age: " + age);  // ❌ DOES NOT COMPILE
}
```

* `age` is private in `Animal` and **not accessible** directly in `Lion`.
* Always access via **getter/setter methods** or protected/public members.

***

## 🔐 Applying Class Access Modifiers

#### ✅ What are class access modifiers?

* `public` — accessible from any other class.
* _Package-private_ (no modifier) — accessible only within the same package.
* `protected` and `private` — **not allowed** on top-level classes (cause compilation errors).

#### ✅ Rules and behavior

* A `.java` file can contain **only one public top-level class**, and the filename must match it.
* You may have multiple package-private classes in the same file.
* Attempting to declare a top-level class as `protected` or `private` results in compile errors.

#### ✅ Examples

```java
// Bear.java - all package-private classes
class Bird {}
class Bear {}
class Fish {}

// ClownFish.java
protected class ClownFish {}  // ❌ Compile error: top-level class cannot be protected

// BlueTang.java
private class BlueTang {}     // ❌ Compile error: top-level class cannot be private
```

#### 💡 Nested classes exception

* Classes **nested** inside another class **can** use all access modifiers, including `private` and `protected`, enabling fine-grained encapsulation.

#### &#x20;  \*   Legal Modifiers for Nested Classes

Nested classes **can use** all four access modifiers:

| Modifier    | Allowed in Nested Class? | Description                                                  |
| ----------- | ------------------------ | ------------------------------------------------------------ |
| `private`   | ✅ Yes                    | Accessible only within the outer class                       |
| `protected` | ✅ Yes                    | Accessible in same package and subclasses of the outer class |
| `public`    | ✅ Yes                    | Accessible from anywhere if the outer class is accessible    |
| _default_   | ✅ Yes                    | Accessible only within the same package                      |

***

* &#x20;Example: Nested (Non-Top-Level) Classes

```java
// Outer.java
public class Outer {

    // Private nested class
    private class PrivateNested {
        void print() {
            System.out.println("Private Nested");
        }
    }

    // Protected nested class
    protected class ProtectedNested {
        void print() {
            System.out.println("Protected Nested");
        }
    }

    // Default/package-private nested class
    class DefaultNested {
        void print() {
            System.out.println("Default Nested");
        }
    }

    // Public nested class
    public class PublicNested {
        void print() {
            System.out.println("Public Nested");
        }
    }

    void test() {
        // All nested classes accessible here
        new PrivateNested().print();
        new ProtectedNested().print();
        new DefaultNested().print();
        new PublicNested().print();
    }
}
```

***

### 🧪 Using the Nested Classes from Another Class

```java
// Test.java (same package)
public class Test {
    public static void main(String[] args) {
        Outer outer = new Outer();

        // ❌ Not accessible: private
        // Outer.PrivateNested p1 = outer.new PrivateNested(); // Compile error

        // ✅ Protected, default, and public nested classes are accessible in same package
        Outer.ProtectedNested p2 = outer.new ProtectedNested();
        p2.print();

        Outer.DefaultNested p3 = outer.new DefaultNested();
        p3.print();

        Outer.PublicNested p4 = outer.new PublicNested();
        p4.print();
    }
}
```

***

## 🧑‍💻 Accessing the `this` Reference

#### 🧭 What is `this`?

* `this` is a reference to the **current instance** of a class.
* Used to disambiguate between **instance variables** and **local variables or parameters** with the same name.

#### ✅ When to use `this`?

* When a method or constructor parameter shadows an instance variable.
* To explicitly refer to instance members.
* Can only be used in **instance context** (not in static methods).

#### ✅ Motivation

* Without `this`, assignment like `color = color` assigns the parameter to itself, leaving the instance variable unchanged.
* `this` makes it explicit that the assignment targets the instance variable.

#### ✅ Example — common mistake:

```java
public class Flamingo {
    private String color = null;

    public void setColor(String color) {
        color = color;  // Parameter assigned to itself, instance variable remains null
    }

    public static void main(String... unused) {
        Flamingo f = new Flamingo();
        f.setColor("PINK");
        System.out.print(f.color);  // Prints null, not "PINK"
    }
}
```

#### ✅ Correct usage with `this`:

```java
public void setColor(String color) {
    this.color = color;  // Correctly sets the instance variable
}
```

#### ⚠ Exam Trap: Backwards Assignment

```java
public void setData(int length, int theHeight) {
    length = this.length;  // ❌ Wrong: assigns instance variable to parameter, no change to instance variable
    height = theHeight;    // ✅ Fine — different names, no ambiguity
    this.color = "white";  // ✅ Fine — this optional when no ambiguity
}
```

Output of above:

```
0 2 white
```

* `length` remains 0 (default value), because the assignment is reversed.

***

## 🦸 Calling the `super` Reference

#### 🧭 What is `super`?

* `super` refers to the **parent class’s** members (fields or methods).
* Used to access **hidden** or **overridden** members in a superclass.
* Also used to invoke **parent constructors**.

#### ✅ Why use `super`?

* To resolve **name conflicts** where subclass has a member with the same name as the superclass.
* To explicitly invoke superclass behavior from subclass.
* To call the superclass constructor when subclass constructor is invoked.

#### ✅ Example — variable hiding

```java
public class Reptile {
    protected int speed = 10;
}

public class Crocodile extends Reptile {
    protected int speed = 20;  // hides Reptile's speed

    public int getSpeed() {
        return speed;       // Returns Crocodile's speed: 20
        // return super.speed;  // To get Reptile's speed: 10
    }

    public static void main(String[] args) {
        Crocodile croc = new Crocodile();
        System.out.println(croc.getSpeed());  // Prints: 20
    }
}
```

#### ✅ Accessing parent class member explicitly:

```java
public int getSpeed() {
    return super.speed;  // Prints: 10
}
```

#### ⚠ Compilation Rules & Pitfalls

```java
class Insect {
    protected int numberOfLegs = 4;
    String label = "buggy";
}

public class Beetle extends Insect {
    protected int numberOfLegs = 6;  // hides parent variable
    short age = 3;

    public void printData() {
        System.out.println(this.label);    // ✅ "buggy"
        System.out.println(super.label);   // ✅ "buggy"

        System.out.println(this.age);      // ✅ 3
        System.out.println(super.age);     // ❌ Compile error: 'age' is not inherited

        System.out.println(numberOfLegs);  // ✅ 6 (child's variable)
    }

    public static void main(String[] args) {
        new Beetle().printData();
    }
}
```

* `super` accesses **only inherited** members.
* `this` accesses **current class members and inherited members**.
* Trying to access non-inherited members via `super` causes **compile-time errors**.

***

## ⚠ Common Mistakes & Exam Traps

| Mistake/Trap                                       | Explanation                                            | Result                                  |
| -------------------------------------------------- | ------------------------------------------------------ | --------------------------------------- |
| Accessing `private` superclass fields              | Private fields are not inherited or accessible         | Compile-time error                      |
| Shadowed variables without `this`                  | Assignment changes parameter only, not instance var    | Silent bug, unexpected results          |
| Declaring top-level class `private` or `protected` | Not allowed for top-level classes                      | Compile-time error                      |
| Using `super` on non-inherited members             | `super` only accesses inherited members                | Compile-time error                      |
| Backwards assignment in setters                    | Assigning instance var to parameter instead of reverse | Logical error, instance var not updated |

***

## 🧠 JVM and Internal Details

* Each instance of a subclass contains **all inherited fields** plus those declared in the subclass.
* When fields with the same name exist in parent and child, they **hide** each other (not override).
* Method calls are **dynamically dispatched** based on the runtime type, but field access is **statically bound** to the declared type.
* The `this` reference points to the **current object instance**, while `super` accesses the parent portion of that instance.
* Access modifiers control **visibility** but do not change memory layout.

***

## 🏆 Exam Essentials: Creating Classes

* **Private members** are never inherited. Access them via public or protected methods.
* **Package-private members** are inherited only if subclass is in the same package.
* **Top-level classes** can be `public` or package-private only; `private` and `protected` are illegal.
* Use `this` to disambiguate when method parameters shadow instance variables.
* `super` accesses **only inherited members**; trying to access child-only members via `super` is a compile error.
* Variable hiding happens when a subclass declares a field with the same name as a superclass field; field access is resolved by **reference type**.
* Methods are dynamically dispatched; fields are not.
* Always watch for **backwards assignment** bugs when parameters have the same name as fields.
* Remember nested classes can have all access modifiers; top-level classes cannot be private/protected.
