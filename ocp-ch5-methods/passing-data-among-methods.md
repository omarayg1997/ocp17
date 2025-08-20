# Passing Data among Methods

## 📘 Passing Data among Methods

Java’s method parameter passing and data transfer mechanisms are fundamental both to mastering the language and to excelling on the OCP Java 17 exam. This chapter dives deeply into the nuanced concepts behind passing primitives and objects, returning data, and the powerful but sometimes tricky mechanisms of autoboxing and unboxing. It explains **why** Java behaves the way it does, **how** to reason about data flow, and **what pitfalls** to watch for in practice and on the exam.

***

### 🔰 Pre-Topic Conceptual Overview

#### 💡 Java Is Always Pass-By-Value

* Java **copies** the value of variables when passing them to methods — it never passes references “by reference.”
* For **primitives**, the actual value is copied.
* For **object references**, the reference itself is copied, **not the object**.

***

#### 🎯 Why This Matters

Understanding this distinction is critical because it explains:

* Why assigning a parameter inside a method does not affect the caller’s variable.
* Why calling methods on objects _can_ change the caller’s object state.
* Why swapping variables inside a method won’t affect caller variables.
* How return values work to communicate data back to the caller.

***

### 🔷 Table of Contents

* Passing Objects
* Returning Objects
* Autoboxing and Unboxing Variables

***

### Passing Objects

#### 🔎 Behavior with Primitives vs Objects

**Primitives — Pass-By-Value of the Actual Value**

```java
public static void main(String[] args) {
    int num = 4;
    newNumber(num);
    System.out.print(num); // Outputs 4
}

public static void newNumber(int num) {
    num = 8; // Only modifies local copy
}
```

* The `num` inside `newNumber()` is a **copy** of the original.
* Changing it has **no effect** on the `num` in `main()`.

***

**Objects — Pass-By-Value of the Reference**

```java
public static void main(String[] args) {
    String name = "Webby";
    speak(name);
    System.out.print(name); // Outputs "Webby"
}

public static void speak(String name) {
    name = "Georgette"; // Only reassigns local copy
}
```

* Reassigning the parameter `name` inside `speak()` doesn’t affect the caller.
* The **reference is copied**, but the parameter variable is independent.

***

**Modifying Object State via Methods**

```java
public static void main(String[] args) {
    var name = new StringBuilder("Webby");
    speak(name);
    System.out.print(name); // Outputs "WebbyGeorgette"
}

public static void speak(StringBuilder s) {
    s.append("Georgette"); // Modifies object state shared by caller and callee
}
```

* The reference is copied, but both variables point to the **same object**.
* Calling methods on the object **can modify shared state** visible to the caller.

***

#### 💡 Conceptual Illustration: Pass-By-Value of References

* Imagine passing a **copy of a house key** (`reference`) rather than the whole house.
* You can use your copy to enter and modify the house, and the owner will see the changes.
* But if you replace your key copy with a new key inside the method, it doesn’t affect the owner’s key.

***

#### ⚠️ Exam Pitfalls

* Expect questions that use **same variable names** in caller and callee to confuse you.
* Remember: **Assignments to parameters do NOT modify caller variables.**
* **Only modifying the object referred to by a reference affects the caller.**

***

### Returning Objects

#### 🔄 Returning Data from Methods

* Methods return a **copy** of the primitive or a **copy of the reference** to an object.
* The caller can then assign or ignore the returned value.
* Ignoring return values can lead to tricky exam traps.

***

#### 🧪 Example

```java
public class ZooTickets {
    public static void main(String[] args) {
        int tickets = 2;          // tickets = 2
        String guests = "abc";    // guests = "abc"
        
        addTickets(tickets);      // ignored return, tickets still 2
        guests = addGuests(guests); // guests = "abcd"
        
        System.out.println(tickets + guests); // outputs "2abcd"
    }

    public static int addTickets(int tickets) {
        tickets++;
        return tickets;
    }

    public static String addGuests(String guests) {
        guests += "d";
        return guests;
    }
}
```

***

#### ✅ Key Points

* Line 5: `addTickets(tickets)` returns `3` but the return value is **ignored**, so `tickets` in `main` stays `2`.
* Line 6: `guests` is reassigned to the returned string `"abcd"`.
* Returned values must be **assigned or used** to affect the caller’s variable.

***

#### ⚠️ Exam Trick

* You might see code where return values are **discarded**—make sure to track variable values carefully.
* Write down variable states step-by-step on exam questions.

***

### Autoboxing and Unboxing Variables

#### 💡 Conceptual Motivation

Java introduced **autoboxing/unboxing** to smooth the friction between primitive types (`int`, `char`, etc.) and their wrapper classes (`Integer`, `Character`, etc.).

* Autoboxing: automatic conversion from primitive → wrapper class.
* Unboxing: automatic conversion from wrapper → primitive.

***

#### ✅ Basic Examples

```java
int quack = 5;
Integer quackquack = quack;  // Autoboxing: int → Integer
int quackquackquack = quackquack; // Unboxing: Integer → int
```

***

#### More Autoboxing Examples

```java
Short tail = 8;             // Autoboxing
Character p = Character.valueOf('p');
char paw = p;               // Unboxing
Boolean nose = true;        // Autoboxing
Integer e = Integer.valueOf(9);
long ears = e;              // Unboxing, then widening primitive conversion (int → long)
```

***

#### ⚠️ Limits and Tricky Cases

* Java **does NOT** combine autoboxing and widening in one step when assigning to wrapper classes.

```java
Long badGorilla = 8; // DOES NOT COMPILE
```

* `8` is an `int`, can be widened to `long`, or autoboxed to `Integer`, but **not autoboxed to Long directly**.
* Contrast this with:

```java
long goodGorilla = 8; // Compiles fine (widening primitive conversion)
```

***

#### ❗ Null and Unboxing

```java
Character elephant = null;
char badElephant = elephant; // NullPointerException at runtime
```

* Null references can be assigned to wrapper types.
* But unboxing a null reference triggers a **NullPointerException**.
* Watch for this especially in exam questions involving autoboxing/unboxing.

***

#### 🧩 Autoboxing and Method Calls

```java
public class Chimpanzee {
    public void climb(long t) {}
    public void swing(Integer u) {}
    public void jump(int v) {}
    
    public static void main(String[] args) {
        var c = new Chimpanzee();
        c.climb(123);      // int → long widening
        c.swing(123);      // int → Integer autoboxing
        c.jump(123L);      // DOES NOT COMPILE (long → int narrowing not automatic)
    }
}
```

* Widening primitive conversions happen automatically.
* Autoboxing happens automatically.
* **Narrowing conversions require explicit casts** and are not combined with autoboxing.

***

#### ⚠️ Another Autoboxing Trap

```java
public class Gorilla {
    public void rest(Long x) {
        System.out.print("long");
    }

    public static void main(String[] args) {
        var g = new Gorilla();
        g.rest(8); // DOES NOT COMPILE
    }
}
```

* The literal `8` is an `int`.
* Java can either widen to `long` or autobox to `Integer`, but **cannot do both** (int → long → Long).
* You must explicitly cast: `g.rest((long)8);`

***

### 📊 Summary Table: Pass-By-Value Behavior

| Scenario                              | Behavior                            | Effect on Caller                       |
| ------------------------------------- | ----------------------------------- | -------------------------------------- |
| Passing primitive (e.g., int)         | Pass copy of value                  | Caller unaffected by method changes    |
| Passing object reference              | Pass copy of reference              | Caller can see changes to object state |
| Assigning new reference inside method | Reassign parameter only             | Caller unaffected                      |
| Returning primitive or object         | Copy of value or reference returned | Caller can assign or ignore            |

***

### ✅ Key Takeaways for Exam & Practice

* Java **always uses pass-by-value**.
* Assigning a new value to a parameter **never affects the caller**.
* Modifying the **object state through a reference** affects all references to that object.
* Returning a value requires explicit assignment to update caller’s variable.
* Autoboxing/unboxing simplifies code but watch for **null** and **conversion limits**.
* Be mindful of **widening**, **narrowing**, and **boxing** conversion rules.
* Remember: the compiler **does not combine** widening + boxing in one step.
* Write down variable states stepwise for exam clarity.
