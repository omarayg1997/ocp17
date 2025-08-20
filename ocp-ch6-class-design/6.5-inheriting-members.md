# Inheriting Members

### 🧭 Pre-topic Foundation: Why Inheritance Matters in Java

Inheritance is one of the core pillars of object-oriented programming (OOP) and a fundamental concept in Java. It enables code reuse, extensibility, and polymorphism, making programs easier to maintain, evolve, and understand.

**Analogy:**\
Think of a car manufacturer designing a "Vehicle" blueprint with common features like start(), stop(), and accelerate(). Instead of redesigning these features for every new vehicle type (e.g., Car, Truck, Motorcycle), each specific vehicle **inherits** from Vehicle, reusing the basic functionality and adding or customizing features as needed.

This approach minimizes duplication (don’t repeat yourself), centralizes maintenance, and promotes flexibility — if the basic start() method changes, every vehicle benefits automatically.

Inheritance also enables **polymorphism**, where a reference of type Vehicle can point to any subtype (Car, Truck), allowing code to work generically with multiple types and behave differently depending on the actual object.

***

## 1. Overriding a Method

#### ✅ What is Method Overriding?

Overriding happens when a subclass provides a new implementation for a method inherited from its superclass **with the same method signature** (method name + parameters). The overriding method can modify behavior specific to the subclass, supporting polymorphism.

* **Signature = method name + parameter list** (Return type, access modifier, and exceptions are not part of the signature but have overriding rules.)
* The overridden method in the subclass must have a compatible return type, accessibility, and exceptions.

***

#### 💡 Motivation and Use Cases

* **Custom behavior:** You want subclasses to behave differently while reusing the general contract defined in the superclass.
* **Polymorphism:** Allows calling subclass-specific methods through a superclass reference.
* **Code reuse:** Share common code in superclass and customize only needed behavior in subclasses.

***

#### 🔍 Example: Overriding with `super`

```java
public class Marsupial {
    public double getAverageWeight() {
        return 50;
    }
}

public class Kangaroo extends Marsupial {
    @Override
    public double getAverageWeight() {
        return super.getAverageWeight() + 20; // Calls parent method
    }

    public static void main(String[] args) {
        System.out.println(new Marsupial().getAverageWeight());  // 50.0
        System.out.println(new Kangaroo().getAverageWeight());   // 70.0
    }
}
```

* `super.getAverageWeight()` calls the parent method.
* Without `super`, calling `getAverageWeight()` recursively in the subclass would cause a **StackOverflowError**.

***

#### ⚠ Pitfall: Infinite Recursion in Overriding

```java
@Override
public double getAverageWeight() {
    return getAverageWeight() + 20; // Calls itself → infinite recursion
}
```

* Avoid calling the method itself inside its body unless through `super`.
* The compiler won’t catch this; it causes a runtime error.

***

## 1.1 Rule #1: Method Signatures

* Overriding requires **exact same method name and parameter list**.
* Different parameter list = method **overloading**, not overriding.
* Overloading is static (compile-time polymorphism), overriding is dynamic (runtime polymorphism).

***

## 1.2 Rule #2: Access Modifiers

* Overriding method **cannot be more restrictive** than the overridden method.
* Example: Parent method is `public`, child cannot override it with `private` or `protected`.
* **Why?** To avoid ambiguity and maintain polymorphism.

```java
public class Camel {
    public int getNumberOfHumps() {
        return 1;
    }
}

public class BactrianCamel extends Camel {
    private int getNumberOfHumps() { // DOES NOT COMPILE
        return 2;
    }
}
```

***

## 1.3 Rule #3: Checked Exceptions

* Overriding method **cannot throw new or broader checked exceptions** than the parent method.
* It may throw **fewer or narrower** exceptions or any unchecked exceptions.
* **Checked exceptions**: exceptions the compiler forces you to handle or declare (`IOException`, `FileNotFoundException`).
* **Unchecked exceptions** (e.g., `RuntimeException`) can be freely declared.

```java
public class Reptile {
    protected void sleep() throws IOException {}
    protected void hide() {}
    protected void exitShell() throws FileNotFoundException {}
}

public class GalapagosTortoise extends Reptile {
    @Override
    public void sleep() throws FileNotFoundException {}      // OK: narrower exception
    @Override
    public void hide() throws FileNotFoundException {}       // DOES NOT COMPILE: new checked exception
    @Override
    public void exitShell() throws IOException {}            // DOES NOT COMPILE: broader exception
}
```

***

## 1.4 Rule #4: Covariant Return Types

* The overriding method’s return type must be the **same or subtype** (covariant) of the overridden method’s return type.
* Covariance allows returning a more specific type in subclass methods.

```java
public class Rhino {
    protected CharSequence getName() {
        return "rhino";
    }
    protected String getColor() {
        return "grey, black, or white";
    }
}

public class JavanRhino extends Rhino {
    @Override
    public String getName() {    // Valid: String is a subtype of CharSequence
        return "javan rhino";
    }

    @Override
    public CharSequence getColor() {  // DOES NOT COMPILE: CharSequence not subtype of String
        return "grey";
    }
}
```

**Test for covariance:** Can the overriding return type be assigned to a variable of the overridden return type without casting?

***

## 2. Marking Methods with the `@Override` Annotation

#### ✅ What is `@Override`?

* A **metadata annotation** to signal intention to override a method.
* Helps the compiler catch mistakes like method signature mismatches.

```java
public class Fish {
    public void swim() {}
}

public class Shark extends Fish {
    @Override
    public void swim() {}  // OK

    // This would fail to compile:
    // @Override
    // public void swim(int speed) {}  // No matching method to override
}
```

***

## 3. Redeclaring Private Methods

#### ✅ What Happens with Private Methods?

* Private methods are **not inherited**, so they cannot be overridden.
* Child class can declare a new method with the same name and signature, but it’s a **completely new method**, unrelated to the parent’s.
* No overriding rules apply to this new method.

```java
public class Beetle {
    private String getSize() {
        return "Undefined";
    }
}

public class RhinocerosBeetle extends Beetle {
    private int getSize() {  // New method, no override, different return type OK
        return 5;
    }
}
```

***

## 4. Hiding Static Methods

#### ✅ What is Method Hiding?

* Static methods belong to the class, not instances.
* Static methods **cannot be overridden**, but they can be **hidden** by declaring a new static method with the same signature in the subclass.
* Hiding obeys the same rules as overriding, plus the **new rule**:

> The method in the child class **must also be static** if the parent method is static.

***

#### 💡 Why Hiding Matters

* Static method calls are resolved at **compile time** based on the reference type, not the runtime object.
* This is different from instance methods (overriding), which are resolved at **runtime**.

***

#### 🔍 Example: Hiding Static Methods

```java
public class Bear {
    public static void eat() {
        System.out.println("Bear is eating");
    }
}

public class Panda extends Bear {
    public static void eat() {
        System.out.println("Panda is chewing");
    }

    public static void main(String[] args) {
        eat(); // Prints "Panda is chewing"
    }
}
```

* If `Panda.eat()` is removed, `Bear.eat()` is called.

***

#### ⚠ Common Compile Errors with Static Hiding

```java
public class Bear {
    public static void sneeze() {}
    public void hibernate() {}
    public static void laugh() {}
}

public class SunBear extends Bear {
    public void sneeze() {}             // DOES NOT COMPILE (cannot override static method with instance)
    public static void hibernate() {}  // DOES NOT COMPILE (cannot hide instance method with static)
    protected static void laugh() {}   // DOES NOT COMPILE (less accessible than public)
}
```

***

## 5. Hiding Variables

#### ✅ What Happens with Variables?

* Variables **cannot be overridden** in Java.
* If a subclass declares a variable with the same name as a parent class variable, the subclass variable **hides** the parent variable.
* Both variables exist independently, and which one is accessed depends on the **reference type**, **not** the runtime object.

***

#### 🔍 Example: Variable Hiding

```java
class Carnivore {
    protected boolean hasFur = false;
}

public class Meerkat extends Carnivore {
    protected boolean hasFur = true;

    public static void main(String[] args) {
        Meerkat m = new Meerkat();
        Carnivore c = m;
        System.out.println(m.hasFur);  // true (Meerkat's variable)
        System.out.println(c.hasFur);  // false (Carnivore's variable)
    }
}
```

* Method overriding is polymorphic (runtime-based).
* Variable hiding is **not** polymorphic — depends on reference type.

***

## 6. Writing final Methods

#### ✅ What is a Final Method?

* A method marked `final` **cannot be overridden or hidden** in subclasses.
* Enforces immutability of method behavior for subclasses.
* Applies to **both** instance and static methods.

***

#### 🔍 Example: Final Methods

```java
public class Bird {
    public final boolean hasFeathers() {
        return true;
    }

    public final static void flyAway() {}
}

public class Penguin extends Bird {
    public final boolean hasFeathers() {  // DOES NOT COMPILE
        return false;
    }

    public final static void flyAway() {} // DOES NOT COMPILE
}
```

* The subclass **cannot** override or hide these methods.
* If methods were private, the subclass could redeclare them because private methods are not inherited.

***

## 📚 Exam Essentials: Inheriting Members

| Aspect                          | Key Points to Memorize                                                                                          | Common Traps & How to Avoid                                              |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Overriding method signature** | Must match name and parameter types exactly; return type can be covariant.                                      | Confusing overloading vs overriding; overloading is not polymorphic      |
| **Access modifiers**            | Overriding method cannot be less accessible than overridden method.                                             | Using more restrictive access causes compile errors                      |
| **Checked exceptions**          | Cannot throw new or broader checked exceptions than the overridden method; unchecked exceptions allowed freely. | Declaring new checked exceptions causes compile errors                   |
| **Covariant returns**           | Overriding method's return type must be subtype of overridden method’s return type.                             | Returning incompatible types causes compile errors                       |
| **@Override annotation**        | Use to catch override mistakes at compile time; not mandatory but recommended.                                  | Omitting or misusing can cause silent bugs                               |
| **Private methods**             | Cannot be overridden; redeclaring creates a new unrelated method.                                               | Mistaking redeclaration for overriding                                   |
| **Static methods**              | Cannot be overridden; can be hidden by static methods with the same signature.                                  | Mixing static and instance methods with the same signature causes errors |
| **Variable hiding**             | Variables with same name in subclass hide parent variables; no polymorphism.                                    | Confusing variable hiding with method overriding                         |
| **Final methods**               | Cannot be overridden or hidden; enforces fixed behavior.                                                        | Trying to override final methods causes compile errors                   |

***

#### Integration with OCP Exam Topics:

* Polymorphism (Chapter on Polymorphism & Inheritance) relies on correct method overriding.
* Exception handling (Checked exceptions in overriding).
* Access control rules (visibility and encapsulation).
* Annotations (use of `@Override`).
* Understanding static context vs instance context is key for method hiding.
* Distinguishing variable hiding from method overriding is critical to avoid tricky exam pitfalls.
