# Creating Objects

## 🧱 Creating Objects

Creating objects is one of the foundational principles in Java. Without objects, Java would be nothing more than a procedural language. Objects bring encapsulation, identity, and behavior to your programs. This chapter helps you understand how Java **instantiates objects**, how **fields are initialized**, and how **constructors and initializers** play a role in object creation.

***

### 🔍 Conceptual Overview: Why Object Creation Matters

In real life, if a “class” is a blueprint (e.g., for a car), an “object” is the actual car you drive. You can’t drive a blueprint; you need a working object.

In Java, the **class** defines the structure (fields) and behavior (methods). To use it, you must **instantiate** it—create an object of that class. This process involves allocating memory, initializing fields, and executing constructor logic.

***

### 🚧 Calling Constructors

#### 🧰 Syntax for Object Creation

To create an object, use the `new` keyword followed by a constructor call:

```java
Park p = new Park();
```

* `Park` is the **class name**
* `p` is the **reference variable**
* `new Park()` creates the object in memory using a **constructor**

#### 🧩 What Is a Constructor?

A **constructor** is a special method-like block that:

* Has the **same name** as the class
* Has **no return type** (not even `void`)
* Is used to initialize the object’s fields

```java
public class Chick {
  public Chick() {
    System.out.println("in constructor");
  }
}
```

#### 🚫 Common Constructor Pitfall

Be cautious of this trap:

```java
public class Chick {
  public void Chick() { } // NOT a constructor
}
```

* Looks like a constructor
* But it has a `void` return type → it's just a method, **not called** on object creation

#### 🛠 Initializing Fields in Constructors

You can initialize fields **directly on the declaration line** or **inside the constructor**:

```java
public class Chicken {
  int numEggs = 12; // initialized here
  String name;

  public Chicken() {
    name = "Duke"; // initialized here
  }
}
```

#### 🧵 Default Constructor

* If **no constructor is written**, Java automatically provides a **default no-arg constructor** that does nothing.
* If **you write any constructor**, the default one is **not added** automatically.

📌 **Exam Tip**: Know when Java adds the default constructor and when it doesn’t. See more in Chapter 6.

***

### ✍️ Reading and Writing Member Fields

#### 📦 Instance Variables (Fields)

Fields are variables defined at the **class level** (but not marked `static`). Each object has its **own copy**.

```java
public class Swan {
  int numberEggs; // instance variable

  public static void main(String[] args) {
    Swan mother = new Swan();
    mother.numberEggs = 1; // write
    System.out.println(mother.numberEggs); // read
  }
}
```

#### 🧠 Field Access

* Fields can be accessed **directly via the object reference**
* Access can be **read or write**
* Chapter 5 introduces **encapsulation** to control field access

#### 🧠 Initialization Using Other Fields

Fields can be initialized using values of previously declared fields:

```java
public class Name {
  String first = "Theodore";
  String last = "Moose";
  String full = first + last; // uses 'first' and 'last'
}
```

📌 Line 4 both **reads** `first` and `last` and **writes** to `full`

***

### 🧱 Executing Instance Initializer Blocks

#### 🧩 What Is an Instance Initializer?

* A **code block** `{ ... }` outside any method or constructor
* Runs **every time an object is created**, right after field initialization and **before** the constructor
* Part of the object’s initialization sequence

#### 👁 Example: Identify Code Blocks

```java
public class Bird {
  public static void main(String[] args) {
    { System.out.println("Feathers"); } // block inside method
  }

  { System.out.println("Snowy"); } // instance initializer
}
```

* 4 blocks in total:
  1. Class block
  2. Method block (`main`)
  3. Code block inside method (prints “Feathers”)
  4. Instance initializer (prints “Snowy”)

#### 🚫 Invalid Initializer

Instance initializers **must be outside methods**:

```java
{ System.out.println("init"); } // valid
void doSomething() {
  { System.out.println("invalid"); } // ❌ not an initializer block when used inside a method — it's just a block scope.
}
```

📌 **Exam Tip**: Distinguish between a **code block** and an **instance initializer**. Only the latter contributes to object initialization.\
&#x20;<mark style="color:$success;">📌</mark>  <mark style="color:$success;"></mark><mark style="color:$success;">**Code block inside method doesn't serve a special purpose**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">like initializer blocks do — it’s just a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**scoped block**</mark><mark style="color:$success;">.</mark>

***

### 🧮 Following the Order of Initialization

#### 🧬 Initialization Sequence (For Non-static Code)

When creating an object:

1. **Fields** are initialized in the order they appear
2. **Instance initializers** run in declaration order
3. **Constructor** runs

#### 🔍 Example 1: Order Matters

```java
public class Chick {
  private String name = "Fluffy"; // 1
  { System.out.println("setting field"); } // 2
  public Chick() {
    name = "Tiny";                    // 3
    System.out.println("setting constructor");
  }

  public static void main(String[] args) {
    Chick chick = new Chick();       // 0 - entry
    System.out.println(chick.name);  // 4
  }
}
```

**Output:**

```
setting field
setting constructor
Tiny
```

* Field `name` initialized to `"Fluffy"`
* Instance initializer prints message
* Constructor sets `name = "Tiny"` and prints another message

📌 **Exam Tip**: Know that fields and initializers run **in order of declaration**, followed by the constructor.

#### 🧪 Example 2: Referencing Before Initialization

```java
{ System.out.println(name); } // ❌ DOES NOT COMPILE
private String name = "Fluffy";
```

* You **cannot access a field before it is declared**
* Fields must be **declared before use**, even in instance initializers

#### 🧪 Example 3: Full Sequence

```java
public class Egg {
  public Egg() {
    number = 5;
  }

  public static void main(String[] args) {
    Egg egg = new Egg();
    System.out.println(egg.number);
  }

  private int number = 3;
  { number = 4; }
}
```

**Output:**

```
5
```

* Step-by-step:
  * `number = 3` (field init)
  * `number = 4` (instance initializer)
  * `number = 5` (constructor)
  * Final value: **5**

📌 **Exam Tip**: Expect initialization order questions on the exam.

***

### 🧠 Summary and Key Takeaways

* ✅ Constructors initialize new objects and must have no return type
* ✅ Java provides a **default constructor** only if none is written
* ✅ Instance variables are **object-specific** and can be read/written using a reference
* ✅ Instance initializer blocks `{}` are executed **after field declarations** and **before constructors**
* ✅ Fields and initializer blocks execute **in the order they appear**
* ✅ The constructor executes **last**, after all fields and initializer blocks

***

### 🧪 Exam Traps to Watch For

<table><thead><tr><th>Situation</th><th width="374">What to Remember</th></tr></thead><tbody><tr><td>Method with same name as class</td><td>Not a constructor if it has a return type</td></tr><tr><td>Access field before declared</td><td>Compile error</td></tr><tr><td></td><td></td></tr><tr><td>Wild guesses about initialization order</td><td>Fields → Instance blocks → Constructor</td></tr><tr><td>Relying on default constructor when another constructor exists</td><td>Default is <strong>not provided</strong></td></tr></tbody></table>

