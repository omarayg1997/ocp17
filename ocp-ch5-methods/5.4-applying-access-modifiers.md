# Applying Access Modifiers

## Applying Access Modifiers

Access modifiers in Java are critical for establishing the rules of _encapsulation_, a key pillar of object-oriented programming. They allow developers to restrict access to classes, fields, methods, and constructors, helping enforce modular and maintainable code. Understanding them is essential for both mastering Java and passing the OCP 17 exam.

***

### 🔑 Pre-topic Conceptual Overview

#### 💡 Why Use Access Modifiers?

Access modifiers are used to define _who_ can see or use a class's members (methods and fields). This control helps:

* Prevent unintended use of internal APIs
* Enable a clean separation of responsibilities
* Increase maintainability and reduce bugs

Imagine a coffee machine (class). You want users to press buttons, not open it up and mess with the wiring. Access modifiers let you enforce this boundary.

***

### 🔐 Private Access

#### ✅ Rule

* Accessible **only within the same class**.

#### 📘 Example

```
public class FatherDuck {
    private String noise = "quack";
    private void quack() {
        System.out.print(noise);
    }
}
```

#### ⚠️ Access Violation Example

```
public class BadDuckling {
    public void makeNoise() {
        FatherDuck duck = new FatherDuck();
        duck.quack();        // ❗ DOES NOT COMPILE
        System.out.print(duck.noise); // ❗ DOES NOT COMPILE
    }
}
```

#### 🧠 Key Takeaways

* Even if classes are in the same package or file, they **cannot access private members of each other**.
* Useful for strictly hiding implementation details.

***

### 📦 Package (Default) Access

#### ✅ Rule

* Accessible to any class **in the same package**.
* No keyword; absence of any modifier.

#### 📘 Example

```
class MotherDuck {
    String noise = "quack"; // package-private
    void quack() {
        System.out.print(noise);
    }
}

class GoodDuckling {
    void makeNoise() {
        MotherDuck duck = new MotherDuck();
        duck.quack();         // ✅ OK
        System.out.print(duck.noise); // ✅ OK
    }
}
```

#### ❗Access Denied in Another Package

```
public class BadCygnet {
    public void makeNoise() {
        MotherDuck duck = new MotherDuck();
        duck.quack();         // ❗ DOES NOT COMPILE
    }
}
```

#### 🧠 Key Takeaways

* Effective for grouping classes with tight collaboration in a package.
* Not visible outside the package unless changed to `protected` or `public`.

***

### 🛡️ Protected Access

`protected` members are accessible:

* Within the **same package** (just like default/package-private)
* To **subclasses**, **even if those subclasses are in different packages**

#### ✅ Rule

Accessible to:

* Classes in the **same package**
* **Subclasses**, even in **different packages** (with caveats)

#### 📘 Example: Subclass in a Different Package

#### Key point:

**Whether you can access a protected member through a variable depends on the&#x20;**_**type**_**&#x20;of the reference variable, NOT just the runtime object it points to.**

***

#### Example Setup:

* Class `Bird` in package `pond.shore` has a protected method `floatInWater()`.
* Class `Gosling` in package `pond.goose` **extends** `Bird`.

```java
package pond.shore;
public class Bird {
    protected void floatInWater() {
        System.out.println("floating");
    }
}
```

```java
package pond.goose;
import pond.shore.Bird;

public class Gosling extends Bird {
    public void swim() {
        floatInWater();      // ✅ Works because Gosling inherits floatInWater()
    }

    public void helpOtherBirdSwim() {
        Bird other = new Bird();
        other.floatInWater();    // ❌ DOES NOT COMPILE! Why?
    }
}
```

***

#### Why Does `other.floatInWater()` Fail to Compile?

* `floatInWater()` is `protected` in `Bird`.
* Inside subclass `Gosling`, you can call `floatInWater()` **on itself** or **on any instance of `Gosling` (or subclass) only**.
* But **calling `floatInWater()` on a `Bird` reference (like `other`) inside `Gosling` is NOT allowed**, even though `Gosling` is a subclass of `Bird`.

***

#### The rule in simpler terms:

> Inside a subclass, you can only access protected members on objects whose _reference type_ is the subclass or its subclass — **not on a superclass or sibling class reference**, even if the object is actually a subclass instance at runtime.

***

#### ✅ What Works?

```java
public void helpOtherGoslingSwim() {
    Gosling other = new Gosling();
    other.floatInWater();  // ✅ Allowed because 'other' is a Gosling reference
}
```

***

#### ⚠️ Why Does Java Do This?

This rule enforces encapsulation while allowing subclasses access to protected members on _themselves and their own kind_, but **not on unrelated superclass instances**.

It prevents a subclass from accessing protected members of sibling or parent instances that are not part of its own inheritance path in the same package.

***

#### 🧠 Summary Rules

| Reference Type                   | Can Access Protected Member Inside Subclass? | Explanation                             |
| -------------------------------- | -------------------------------------------- | --------------------------------------- |
| Subclass type (e.g., `Gosling`)  | ✅ Yes                                        | Allowed to access protected members     |
| Superclass type (e.g., `Bird`)   | ❌ No                                         | Not allowed to access protected members |
| Same package but unrelated class | ✅ Yes (package-level access)                 | If reference is from the same package   |

***

### 🌍 Public Access

#### ✅ Rule

Accessible **from anywhere** (given proper imports and modules).

#### 📘 Example

```
public class DuckTeacher {
    public String name = "helpful";
    public void swim() {
        System.out.print(name);
    }
}

public class LostDuckling {
    public void swim() {
        DuckTeacher teacher = new DuckTeacher();
        teacher.swim(); // ✅ OK
    }
}
```

#### 💡 Concept

* Public API = open to the world.
* Still subject to **Java modules**, which may hide public APIs from other modules.

***

### 🧠 Reviewing Access Modifiers

| Who Can Access Member | private | package | protected | public |
| --------------------- | ------- | ------- | --------- | ------ |
| Same class            | ✅       | ✅       | ✅         | ✅      |
| Same package          | ❌       | ✅       | ✅         | ✅      |
| Subclass (diff pkg)   | ❌       | ❌       | ✅         | ✅      |
| Unrelated class       | ❌       | ❌       | ❌         | ✅      |

***

### 🧩 Bonus: Static Access Context

#### 📘 Example

```
public class Penguin {
    String name;
    static String nameOfTallestPenguin;
}

public static void main(String[] args) {
    Penguin p1 = new Penguin();
    p1.name = "Lilly";
    p1.nameOfTallestPenguin = "Lilly";

    Penguin p2 = new Penguin();
    p2.name = "Willy";
    p2.nameOfTallestPenguin = "Willy";
}
```

#### 🧠 Key Points

* `static` means one shared copy across all instances.
* Access modifiers still apply to static fields and methods.

***

### 📘 Summary

* Use **`private`** to fully encapsulate internal logic.
* Use **package access** (no modifier) when collaboration within a package is intended.
* Use **`protected`** for controlled inheritance access.
* Use **`public`** for APIs intended for universal access.

#### 💡 Tip

* Practice real code examples.
* Watch for reference type vs. object type when using `protected`.

#### 🧠 Exam Focus

* Tricky questions often test protected behavior across packages.
* Pay close attention to reference types and whether the class is truly a subclass.
