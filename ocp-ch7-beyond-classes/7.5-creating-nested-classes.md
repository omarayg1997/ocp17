# Creating Nested Classes

### 🧭 Pre-topic Foundation: Why Nested Classes?

In object-oriented programming, structure and organization are essential. As systems grow, developers often need small helper types that logically _belong to_ or _are part of_ a single class. Rather than creating entirely new top-level types, Java provides **nested classes** — a feature that enables defining a class _within_ another class.

#### 🔧 Real-World Analogy:

Imagine a building (outer class) with rooms (inner classes). Each room is part of the building, and in some cases, cannot exist without it (like a bathroom). Other times, the room might be independently accessible (like a garage).

Nested classes offer encapsulation, grouping, and scoping — the same way you might keep tools for each room inside that room instead of laying them out in the hallway.

#### 🧩 Why Use Nested Classes?

* To group logically related classes.
* To limit the visibility of helper classes to enclosing classes.
* To access members (including private ones) of the enclosing class.
* To keep code clean and readable when used in moderation.
* To reduce boilerplate when a small class is needed just once.

But **⚠️ misusing** nested classes can cause code to become **tightly coupled, harder to test, and unreadable**. Understanding their design and limitations is critical for both clean coding and OCP exam success.

***

## 🧱 Declaring an Inner Class

An **inner class** is a non-static class defined _at the member level_ of another class. It behaves like an instance member (like a field or method) and retains a strong link to the enclosing class instance.

#### ✅ Properties of an Inner Class

* Can be marked with any access modifier (`public`, `protected`, `default`, `private`)
* Can extend another class and implement interfaces
* Can be `abstract` or `final`
* Can access all members (even `private`) of the outer class

***

### 1️⃣ Instantiating an Instance of an Inner Class

#### 📌 Example:

```java
javaCopyEditpublic class Home {
    private String greeting = "Hi";

    protected class Room {
        public int repeat = 3;
        public void enter() {
            for (int i = 0; i < repeat; i++) greet(greeting);
        }
        private static void greet(String msg) {
            System.out.println(msg);
        }
    }

    public void enterRoom() {
        var room = new Room(); // ✅ OK: instance context
        room.enter();
    }

    public static void main(String[] args) {
        var home = new Home();
        home.enterRoom(); // prints "Hi" three times
    }
}
```

#### 💡 Insights:

* Inner classes need an **instance** of the outer class.
* Static methods like `main()` can’t directly create inner class instances without a reference to the outer object.

#### 🧠 Syntax in Static Context:

```java
javaCopyEditHome home = new Home();
Home.Room room = home.new Room(); // awkward but correct
```

***

### 2️⃣ Referencing Members of an Inner Class

Java supports accessing **shadowed variables** by explicitly qualifying them:

```java
javaCopyEditpublic class A {
    private int x = 10;
    class B {
        private int x = 20;
        class C {
            private int x = 30;
            public void allTheX() {
                System.out.println(x);         // 30
                System.out.println(this.x);    // 30
                System.out.println(B.this.x);  // 20
                System.out.println(A.this.x);  // 10
            }
        }
    }
}
```

#### ⚠ Exam Trap:

You may see this odd variable resolution in the exam. While legal, it's rarely advisable in production code.

***

### ⚠ Common Compilation Errors

```java
javaCopyEditpublic class Fox {
    private class Den {}

    public void goHome() {
        new Den();           // ✅ OK: instance method
    }

    public static void visitFriend() {
        new Den();           // ❌ Compile Error: No Fox instance
    }
}
```

```java
javaCopyEditpublic class Squirrel {
    public void visitFox() {
        new Fox.Den();       // ❌ Compile Error: Den is private
    }
}
```

***

## 🏗️ Creating a static Nested Class

A **static nested class** is a class declared at member level with the `static` modifier.

#### ✅ Properties:

* Does _not_ require an instance of the outer class to instantiate.
* Cannot access **non-static** (instance) members of the outer class directly.
* Can have `private`, `protected`, or `public` modifiers.
* Acts like a top-level class in most ways.

#### 📌 Example:

```java
javaCopyEditpublic class Park {
    static class Ride {
        private int price = 6;
    }

    public static void main(String[] args) {
        var ride = new Ride(); // ✅ OK: no Park instance needed
        System.out.println(ride.price);
    }
}
```

#### 🧠 Design Note:

Use a static nested class when:

* It doesn't need to interact with outer instance members.
* It logically belongs to the outer class for scoping or clarity.

***

## 🧾 Writing a Local Class

A **local class** is a nested class defined **inside a method**, constructor, or initializer block.

#### ✅ Rules:

* No access modifiers allowed.
* Can be `final` or `abstract`.
* Can access:
  * Instance members of the outer class (if method is non-static)
  * Local variables that are **final** or **effectively final**

#### 📌 Example:

```java
javaCopyEditpublic class PrintNumbers {
    private int length = 5;

    public void calculate() {
        final int width = 20;

        class Calculator {
            public void multiply() {
                System.out.println(length * width); // 100
            }
        }

        Calculator c = new Calculator();
        c.multiply();
    }
}
```

#### ⚠ Why Only Final or Effectively Final?

The compiler captures local variables by value, passing them to the inner class's constructor. If the variable changes, it breaks the snapshot guarantee.

#### ❌ Example That Fails:

```java
javaCopyEditpublic void processData() {
    int width = 10;
    class Worker {
        public int compute() {
            return width * 2;  // ❌ Not effectively final
        }
    }
    width = 20; // reassignment
}
```

***

## 🕵️ Defining an Anonymous Class

An **anonymous class** is a one-off implementation of an interface or abstract class, defined inline without a name.

#### ✅ Syntax:

```java
javaCopyEditSaleTodayOnly sale = new SaleTodayOnly() {
    int dollarsOff() { return 3; }
};
```

#### 📌 Use Case:

Short-term, single-use implementation without cluttering code with extra class declarations.

#### ✅ Implementing an Interface:

```java
javaCopyEditinterface SaleTodayOnly {
    int dollarsOff();
}

SaleTodayOnly sale = new SaleTodayOnly() {
    public int dollarsOff() { return 3; }
};
```

#### ⚠ Semicolon Required:

```java
javaCopyEditSaleTodayOnly sale = new SaleTodayOnly() {
    int dollarsOff() { return 3; }
}; // ← Don't forget this!
```

#### ⚠ You Can’t Extend a Class _and_ Implement Interface:

```java
javaCopyEdit// ❌ Not possible with anonymous class
new SomeClass() implements Interface1, Interface2 { ... }
```

Use a named local class instead if multiple inheritance is needed.

#### 📌 Anonymous Class as Instance Variable:

```java
javaCopyEditpublic class Gorilla {
    interface Climb {}
    Climb climbing = new Climb() {}; // ✅ anonymous implementation
}
```

***

### 🔄 Anonymous Classes vs Lambdas

```java
javaCopyEdit// Anonymous Class
redButton.setOnAction(new EventHandler<ActionEvent>() {
    public void handle(ActionEvent e) {
        System.out.println("Clicked!");
    }
});

// Lambda (modern Java)
redButton.setOnAction(e -> System.out.println("Clicked!"));
```

Use **lambdas** when implementing **functional interfaces**. Anonymous classes are still useful when:

* You need to extend a class.
* You need to define fields or multiple methods.

***

## 📊 Reviewing Nested Classes

### 🧾 Table: Modifiers in Nested Classes

| Modifier Type    | Inner Class | Static Nested | Local Class | Anonymous Class |
| ---------------- | ----------- | ------------- | ----------- | --------------- |
| Access Modifiers | ✅ All       | ✅ All         | ❌ None      | ❌ None          |
| `abstract`       | ✅           | ✅             | ✅           | ❌               |
| `final`          | ✅           | ✅             | ✅           | ❌               |

***

### 🧾 Table: Access Capabilities

| Capability                              | Inner Class | Static Nested | Local Class (method)        | Anonymous Class (method)    |
| --------------------------------------- | ----------- | ------------- | --------------------------- | --------------------------- |
| Access enclosing class instance vars    | ✅           | ❌             | ✅ (if instance)             | ✅ (if instance)             |
| Access method-local variables           | ❌           | ❌             | ✅ (final/effectively final) | ✅ (final/effectively final) |
| Can extend class or implement interface | ✅           | ✅             | ✅                           | ✅ (only one)                |

***

## 🎯 Exam Essentials

### ✅ Key Rules to Memorize

* **Inner classes** require an outer class instance to instantiate.
* **Static nested classes** cannot access instance members of the outer class.
* **Local and anonymous classes** can only access final or _effectively final_ local variables.
* An **anonymous class** must implement exactly **one interface or abstract class**.
* All **nested classes (even anonymous)** can now declare **static methods** (Java 16+).
* **Inner and static nested classes** can use access modifiers; **local/anonymous cannot**.

### ⚠ Common Exam Traps

* Attempting to instantiate an inner class from a `static` context without an outer instance.
* Reassigning a local variable accessed in a local/anonymous class (breaks effective finality).
* Expecting anonymous class to extend class _and_ implement interface (not allowed).
* Using an inner class in another class without proper access modifier or outer instance.

### 🔗 Related Topics Integration

* **Lambda Expressions**: Often replaces anonymous classes for concise functional logic.
* **Access Control**: Nested classes interact with private fields — helps reinforce access rules.
* **Modifiers & Inheritance**: Understanding what combinations are allowed in nested classes.
