# Creating Abstract Classes

### 🧭 Pre-topic Foundation: Why Abstract Classes Matter in Java Design

Imagine you're building a zoo simulation. You have many types of animals: lions, wolves, foxes, and more. All of them share some common traits (like eating and sleeping), but you don't want someone to create a generic "Animal" without specifying what kind it is. You want to enforce that every animal must be a specific kind.

**Abstract classes** solve this by allowing you to create a common blueprint for related classes but preventing the creation of generic instances that don't make sense on their own.

* **Real-world metaphor:** Think of an abstract class as an "incomplete recipe." It gives you the general instructions and some ingredients, but some parts are left blank, requiring a chef (subclass) to fill in the details before cooking (instantiating).
* **Why it fits in Java programming:**
  * Promotes **code reuse** by sharing common code in a superclass.
  * Enforces **polymorphism** by defining methods subclasses must implement.
  * Prevents **instantiation of generic base types** that are too vague to be meaningful.
* **Design evolution:**
  * Java introduced abstract classes early on to support partial implementation.
  * Abstract classes are a middle ground between interfaces (fully abstract) and concrete classes.
  * They allow **both concrete behavior and abstract contracts** in a single class.

***

### 🔍 Introducing Abstract Classes

#### ✅ What Is an Abstract Class?

* A class declared with the `abstract` keyword.
* **Cannot be instantiated directly.**
* May contain **abstract methods** (methods without a body).
* Can also contain **concrete methods** (with implementation), variables, constructors, and static methods.

#### 💡 Why and When to Use Abstract Classes?

* To provide a **common base class** with shared code.
* To **force subclasses** to provide specific implementations of certain methods.
* When you want to **partially implement a class** but leave some behavior undefined.

#### ✅ How It Works (Example)

```java
public abstract class Canine {
    public abstract String getSound();   // Abstract method

    public void bark() {                 // Concrete method
        System.out.println(getSound());
    }
}

public class Wolf extends Canine {
    public String getSound() {
        return "Wooooooof!";
    }
}

public class Fox extends Canine {
    public String getSound() {
        return "Squeak!";
    }
}

public class TestCanine {
    public static void main(String[] args) {
        Canine c = new Fox();
        c.bark();   // Outputs: Squeak!
    }
}
```

* `Canine` cannot be instantiated (`new Canine()` is illegal).
* Subclasses **must** implement `getSound()`.
* Calling `bark()` calls the subclass implementation of `getSound()`.

***

### 🔍 Declaring Abstract Methods

#### ✅ What Is an Abstract Method?

* A method declared with the `abstract` keyword and **no body**.
* Syntax ends with a **semicolon** instead of braces.
* Only **instance methods** can be abstract (not static, variables, or constructors).
* Must be declared in an **abstract class**.

#### ⚠ Common Pitfalls & Exam Traps

*   **Abstract method with a body:**

    ```java
    public abstract void swim() {} // ❌ Does not compile
    ```
*   **Abstract method in a non-abstract class:**

    ```java
    public class Egret {
        public abstract void peck();  // ❌ Does not compile
    }
    ```
*   **Abstract variable:**

    ```java
    public abstract String name; // ❌ Does not compile
    ```

#### ✅ Motivations & Use Cases

* To **force subclasses** to provide implementations.
* To provide a **common interface with default shared code** in abstract classes.

***

### 🔍 Creating a Concrete Class

#### ✅ What Is a Concrete Class?

* A **non-abstract class**.
* It **must implement all inherited abstract methods** from abstract superclasses or interfaces.
* It **can be instantiated**.

#### 💡 Example: Implementing Abstract Methods

```java
public abstract class Animal {
    public abstract String getName();
}

public class Walrus extends Animal {
    // ❌ Does not compile because getName() is not implemented
}

public class Elephant extends Animal {
    public String getName() {
        return "Elephant";
    }
}
```

* `Elephant` compiles because it implements `getName()`.
* `Walrus` does not compile because it inherits an abstract method but doesn't implement it and is not abstract.

#### 🧠 Internal Detail

* The **first concrete subclass** must implement _all_ inherited abstract methods.
* Abstract classes can extend concrete classes and vice versa.

***

### 🔍 Creating Constructors in Abstract Classes

#### ✅ How Constructors Work in Abstract Classes

* Abstract classes **can have constructors**.
* Their constructors are called when a **concrete subclass is instantiated**.
* Constructors can call abstract methods — but beware that subclass implementations will be used.

#### 💡 Example

```java
abstract class Mammal {
    abstract String chew();

    public Mammal() {
        System.out.println(chew());  // Calls subclass implementation
    }
}

public class Platypus extends Mammal {
    String chew() {
        return "yummy!";
    }

    public static void main(String[] args) {
        new Platypus();  // Prints "yummy!"
    }
}
```

* The constructor of `Mammal` runs during `Platypus` instantiation.
* The abstract method `chew()` called in the constructor uses the subclass's implementation.

***

### ⚠ Spotting Invalid Declarations

#### 1️⃣ Abstract Method Syntax Errors

| Code Snippet                                  | Reason it Fails                               |
| --------------------------------------------- | --------------------------------------------- |
| `public abstract long eat()`                  | Missing semicolon (`;`) at end of declaration |
| `public abstract void swim() {}`              | Abstract methods cannot have a body           |
| `public abstract int getAge() { return 10; }` | Same as above                                 |
| `public abstract void sleep;`                 | Missing parentheses for method parameters     |
| `public void goInShell();`                    | Non-abstract method must have a body          |

***

#### 2️⃣ Abstract and Final Modifiers are Incompatible

* **Abstract** means subclass **must override**.
* **Final** means subclass **cannot override**.
* These modifiers **cannot be combined** on the same class or method.

```java
public abstract final class Tortoise { }       // ❌ Does not compile
public abstract final void walk();             // ❌ Does not compile
```

***

#### 3️⃣ Abstract and Private Modifiers are Incompatible

* Abstract methods **must be visible** to subclasses to implement them.
* Private methods are **not inherited**.
* Therefore, a method **cannot be both abstract and private**.

```java
public abstract class Whale {
    private abstract void sing();               // ❌ Does not compile
}
```

* Changing private to protected or public requires overriding method to have equal or greater visibility:

```java
public abstract class Whale {
    protected abstract void sing();
}

public class HumpbackWhale extends Whale {
    private void sing() {                        // ❌ Does not compile, visibility reduced
        System.out.println("Singing");
    }
}
```

***

#### 4️⃣ Abstract and Static Modifiers are Incompatible

* Static methods belong to the class, not instances.
* Static methods **cannot be abstract** because abstract implies an instance-level method to override.

```java
abstract class Hippopotamus {
    abstract static void swim();                 // ❌ Does not compile
}
```

***

### ✅ Exam Essentials: Key Rules & Common Pitfalls

| Topic                            | Must-Know Facts                                                                                                       | Common Exam Traps                                           |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Abstract Classes                 | <p>- Cannot instantiate directly.<br>- Can contain abstract &#x26; concrete methods.<br>- Can have constructors.</p>  | Forgetting abstract keyword on class with abstract methods. |
| Abstract Methods                 | <p>- Must be declared in abstract classes.<br>- Must not have a body.<br>- Ends with semicolon.</p>                   | Abstract method with body or in non-abstract class.         |
| Concrete Classes                 | <p>- Must implement all inherited abstract methods.<br>- First concrete subclass is responsible for all.</p>          | Forgetting to implement inherited abstract methods.         |
| Abstract + Final Modifiers       | - Cannot use together.                                                                                                | Confusing final for abstract methods or classes.            |
| Abstract + Private Modifiers     | - Cannot combine, because private methods are not inherited and thus can’t be implemented.                            | Declaring abstract private methods.                         |
| Abstract + Static Modifiers      | - Cannot combine, as static methods cannot be abstract.                                                               | Declaring abstract static methods.                          |
| Constructors in Abstract Classes | <p>- Can exist.<br>- Called during subclass instantiation.<br>- May call abstract methods (runtime polymorphism).</p> | Assuming abstract classes cannot have constructors.         |

***

### 🧑‍🏫 Summary

Abstract classes are a fundamental building block in Java's object-oriented design, allowing developers to create partial implementations that enforce subclass contracts. Understanding how to create, extend, and implement abstract classes and methods is essential for crafting robust, reusable, and polymorphic code.

Mastering the rules around abstract methods, concrete subclasses, and method modifiers (abstract, final, private, static) ensures your code is both correct and flexible—qualities highly tested on the OCP exam.
