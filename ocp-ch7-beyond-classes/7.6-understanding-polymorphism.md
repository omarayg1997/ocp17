# Understanding Polymorphism

### 🧭 Pre-topic Foundation: What Is Polymorphism and Why It Matters?

In the real world, polymorphism is all around us. Imagine a remote control: whether it's a TV remote, AC remote, or projector remote — it presents the same interface (buttons), but what happens behind each button press depends on the specific device. This is the essence of **polymorphism**: _the ability of the same interface to perform different actions depending on the object it's controlling_.

In Java, **polymorphism** allows an object to be accessed through references of different types — such as its own class, any of its parent classes, or interfaces it implements. Despite the change in reference type, the actual object remains the same in memory. This powerful feature enables **flexible, reusable, and extensible designs** in Java.

💡 **Why is Polymorphism Important?**

* It enables **decoupling** of code, promoting better maintainability.
* It supports **interface-based design**, which is essential in Java Collections, Lambdas, Streams, and more.
* It allows **dynamic method dispatch**, enabling runtime decision-making.

***

### 🎭 What Is Polymorphism in Java?

In Java:

* Polymorphism allows a single object to be referenced in **many forms**.
* An object of class `Dog` can be assigned to:
  * `Dog` reference (its own type)
  * `Animal` reference (a superclass)
  * `Pet` reference (an interface)

```java
javaCopyEditDog dog = new Dog();          // same type
Animal a = dog;               // superclass
Pet p = dog;                  // interface
```

✔️ **No casting required** when assigning to a **superclass or interface**.

***

### 🧩 Object vs. Reference

#### 🔍 Explanation:

* In Java, **every object lives in memory**.
* The **reference** is what you hold in your hand.
* The **object type** defines **what exists**.
* The **reference type** defines **what’s accessible**.

```java
javaCopyEditLemur lemur = new Lemur();         // Full access
HasTail hasTail = lemur;           // Can only access HasTail members
Primate primate = lemur;           // Can only access Primate members
```

#### ✅ Rule:

1. Object type decides **what exists**.
2. Reference type decides **what you can access**.

#### ❌ Incorrect Usage:

```java
javaCopyEditSystem.out.println(hasTail.age);          // DOES NOT COMPILE
System.out.println(primate.isTailStriped()); // DOES NOT COMPILE
```

***

### 🔁 Casting Objects

#### 🔍 Explanation:

You can regain access to more specific members by **casting** to a more specific type.

#### ✅ Correct Usage:

```java
javaCopyEditLemur lemur = new Lemur();
Primate primate = lemur;                  // Implicit upcast
Lemur lemur2 = (Lemur)primate;            // Explicit downcast
```

#### ❌ Incorrect Usage:

```java
javaCopyEditLemur lemur3 = primate;  // DOES NOT COMPILE (missing cast)
```

#### ✅ Rules for Casting:

| Operation           | Requires Cast? | Runtime Risk                     |
| ------------------- | -------------- | -------------------------------- |
| Subtype → Supertype | ❌ No           | ✅ Safe                           |
| Supertype → Subtype | ✅ Yes          | ⚠ May throw `ClassCastException` |
| Unrelated types     | ❌ Not allowed  | ❌ Compile error                  |

***

### 🚫 1. Disallowed Casts

#### ❌ Incorrect:

```java
javaCopyEditFish fish = new Fish();
Bird bird = (Bird) fish;  // ❌ DOES NOT COMPILE
```

#### ✅ Rule:

* You **cannot cast** between **unrelated** types.
* Compiler checks this for classes.

***

### 🔁 2. Casting Interfaces

#### ⚠️ Interface Casting Is Trickier

```java
javaCopyEditinterface Canine {}
interface Dog {}
class Wolf implements Canine {}

Wolf wolfy = new Wolf();
Dog badWolf = (Dog) wolfy; // ✅ Compiles but ❗ Runtime Error!
```

#### ❗ Why?

* Compiler cannot know all possible subclasses.
* Allows casting just in case a subtype implements the interface.
* But this may still result in `ClassCastException`.

#### ✅ Compiler Restriction (Final Classes):

```java
javaCopyEditfinal class Wolf implements Canine {}

Dog badWolf = (Dog) new Wolf(); // ❌ DOES NOT COMPILE
```

***

### 🔍 The `instanceof` Operator

#### 🔧 Purpose:

Check if an object **can be cast** safely.

#### ✅ Pattern Matching with `instanceof`:

```java
javaCopyEditif (rodent instanceof Capybara c) {
    // Now safe to use 'c'
}
```

#### ❌ Unrelated Types:

```java
javaCopyEditif (fish instanceof Bird b) { }  // ❌ DOES NOT COMPILE
```

#### ⚠ Use `instanceof` before downcasting to prevent `ClassCastException`.

***

### 🔄 Polymorphism and Method Overriding

#### 🧠 Core Idea:

* When a method is overridden, **the object type determines** which method runs — **even if called from the parent class**.

#### ✅ Example:

```java
javaCopyEditclass Penguin {
    public int getHeight() { return 3; }
    public void printInfo() {
        System.out.print(this.getHeight()); // Will use overridden version
    }
}
public class EmperorPenguin extends Penguin {
    public int getHeight() { return 8; }
    public static void main(String []fish) {
        new EmperorPenguin().printInfo();  // Prints 8
    }
}
```

#### ✅ Key Concept:

* Method calls are **resolved at runtime** — based on the object’s type.

***

### 🪜 Calling the Superclass Version

#### ✅ Use `super.method()` to call overridden method in the parent.

```java
javaCopyEditpublic class EmperorPenguin extends Penguin {
    public int getHeight() { return 8; }
    public void printInfo() {
        System.out.print(super.getHeight());  // Prints 3
    }
}
```

***

### ⚖️ Overriding vs. Hiding Members

| Feature           | Overriding (Instance Method) | Hiding (Static Method/Variable) |
| ----------------- | ---------------------------- | ------------------------------- |
| Resolved          | Runtime (object type)        | Compile-time (reference type)   |
| Inheritance       | Yes                          | No real inheritance             |
| Reference affects | ❌ No                         | ✅ Yes                           |
| Polymorphism?     | ✅ Yes                        | ❌ No                            |

#### ✅ Overriding Example:

```java
javaCopyEditclass Penguin {
    public int getHeight() { return 3; }
}
class Emperor extends Penguin {
    public int getHeight() { return 8; }
}
```

#### ❌ Hiding Example:

```java
javaCopyEditclass Penguin {
    public static int getHeight() { return 3; }
}
class CrestedPenguin extends Penguin {
    public static int getHeight() { return 8; }
}
```

Even though the object is `CrestedPenguin`, if the reference is `Penguin`, it uses the parent’s static method.

***

### 🧠 Hidden Variables and Static Methods

```java
javaCopyEditclass Marsupial {
    protected int age = 2;
    public static boolean isBiped() { return false; }
}
class Kangaroo extends Marsupial {
    protected int age = 6;
    public static boolean isBiped() { return true; }

    public static void main(String[] args) {
        Kangaroo joey = new Kangaroo();
        Marsupial moey = joey;

        System.out.println(joey.isBiped()); // true
        System.out.println(moey.isBiped()); // false

        System.out.println(joey.age); // 6
        System.out.println(moey.age); // 2
    }
}
```

🧨 **Trick**: Even though one object exists in memory, hidden members behave based on **reference type**.

***

### ❌ Don’t Hide Members in Practice

* Hiding variables or static methods is **bad practice**.
* It leads to **unpredictable behavior**, **confusion**, and **hard-to-maintain code**.
* Avoid reusing the same variable names for static members in parent and child classes.

***

### ✅ Exam Essentials

#### 🔑 Key Rules to Memorize:

1. **Upcasting (child → parent)** doesn’t require an explicit cast.
2. **Downcasting (parent → child)** requires an explicit cast.
3. Invalid downcasts throw **`ClassCastException`** at runtime.
4. Unrelated classes **cannot** be cast — compile-time error.
5. Interfaces can be cast more loosely, but invalid ones still fail at runtime.
6. Use `instanceof` to check before casting to prevent runtime exceptions.
7. Overridden instance methods are **resolved at runtime** using object type.
8. Hidden static methods/variables are **resolved at compile time** using reference type.

#### ⚠ Common Traps:

* Forgetting that reference type restricts **accessible members**.
* Expecting polymorphism with static methods — not supported!
* Casting between unrelated types — will not compile.
* Using `instanceof` with unrelated types — compile-time error.
* Confusing method **hiding** and **overriding** — different rules.

#### 🔗 Related Topics:

* `instanceof` with pattern matching (Chapter 3)
* Interfaces and abstract classes
* Inheritance and method overriding (Chapter 6)
* Static methods and fields (Chapter 5)
* Exceptions: `ClassCastException`

***

### 📌 Summary Table: Polymorphism Quick Reference

| Concept              | Description                                  | Casting                 | Runtime Behavior           |
| -------------------- | -------------------------------------------- | ----------------------- | -------------------------- |
| Polymorphism         | Object accessed via multiple reference types | ✅ Upcast, ✅/⚠️ Downcast | ✅ Dynamic method dispatch  |
| Method Overriding    | Subclass method replaces parent method       | ❌ No cast needed        | ✅ Resolved at runtime      |
| Static Method Hiding | Child static method hides parent             | ❌ Not polymorphic       | ❌ Resolved at compile time |
| Variable Hiding      | Child variable hides parent                  | ❌ Not polymorphic       | ❌ Resolved at compile time |
| `instanceof`         | Checks type compatibility                    | ✅ Safe downcasting      | ✅ Prevents exceptions      |

***

🧠 **Final Note**: Mastering polymorphism means mastering **how Java resolves method calls at runtime** versus **what the compiler allows at compile time**. This chapter is fundamental for working with interfaces, collections, lambdas, and beyond.
