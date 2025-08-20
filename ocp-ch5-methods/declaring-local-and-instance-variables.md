# Declaring Local and Instance Variables

### 💡 Conceptual Overview

In Java, variables are the core mechanism by which state is stored and manipulated. Understanding how variables behave within different scopes—whether local to a method or tied to the state of an object—is essential for writing predictable, maintainable, and correct code.

This section explores how Java distinguishes between:

* 🧭 **Local variables** — defined within methods or code blocks
* 🧩 **Instance variables** — tied to individual objects
* 🛡️ **Modifiers** — how `final`, `volatile`, and `transient` impact these variables
* 🧠 **Effectively final variables** — important in lambdas and anonymous classes

This distinction is critical not only for the OCP exam but also for real-world applications where clarity and correctness in variable scope and mutability are essential.

***

### 🔷 Local Variables

Local variables are declared within a method, constructor, or block and are destroyed once the block finishes execution.

#### 📌 Properties

* Exist only during method/block execution.
* Must be initialized before use.
* Do not have default values.

#### 🔍 Example

```java
public void feedAnimals() {
    int snack = 10;          // local variable
    if (snack > 4) {
        long dinnerTime = snack++;
    }
    System.out.println(snack); // Accessible
    // dinnerTime is not accessible here
}
```

#### ⚠️ Warning

❗ Local variables do not get default values. You must initialize them before use.

***

### 🏷️ Local Variable Modifiers

Only one modifier applies to local variables:

#### ✅ `final` Modifier

* Once assigned, the variable cannot be reassigned.
* You can initialize later, but only once.
* Useful to protect against unintended changes.

**💡 Motivation**

Marking variables as `final` improves code readability and safety—helpful in long or complex methods.

#### 🔍 Example

```java
public void checkup(boolean isWeekend) {
    final int rest;
    if (isWeekend) rest = 5;
    else rest = 20;
    System.out.println(rest);
}
```

#### ⚠️ Compilation Rule

```java
final int rest;
if (isWeekend) rest = 5;
System.out.println(rest); // ❗ DOES NOT COMPILE if 'else' branch doesn't assign
```

#### 🧪 Mutation vs Reference

* Primitives: Immutable if final
* Objects: Final applies to the reference, not object state

```java
final int[] friends = new int[5];
friends[0] = 1;       // ✅ Allowed
friends = null;       // ❌ Not allowed
```

***

### 🧠 Effectively Final Variables

Variables that are **not explicitly marked as final** but **are never reassigned** are called _effectively final_.

#### ✅ Why it matters

Required for:

* Lambdas
* Anonymous/local classes

#### 🔍 Example

```java
public String zooFriends() {
    String name = "Harry the Hippo";
    var size = 10;

    if (size > 100) size++;

    return name;
}
```

#### ✅ Effectively final:

* `name`: assigned once, never changed
* `wet`: (if declared and set once) is OK

#### ❌ Not effectively final:

* `size`: potentially reassigned

#### 💡 Tip

If you're unsure, just add `final`—if it compiles, it was effectively final.

***

### 🧪 Final Parameters

* All method and constructor parameters are implicitly local.
* Same rules of final and effectively final apply.
* Important in lambdas and inner classes.

```java
public void processAnimals(final String name) {
    // name = "Leo"; ❌ Illegal
}
```

***

### 🧩 Instance Variables

Declared at class level, associated with objects—not methods or blocks.

#### 🧾 Default Initialization

* Unlike local variables, instance variables are automatically initialized:
  * `int → 0`
  * `boolean → false`
  * `Object → null`

#### ✅ Example

```java
public class Lion {
    int hunger = 4;  // instance variable
}
```

***

### 🛡️ Instance Variable Modifiers

| Modifier    | Description                               | Chapter |
| ----------- | ----------------------------------------- | ------- |
| `final`     | Must be assigned once per object          | 5       |
| `volatile`  | Value may be modified by multiple threads | 13      |
| `transient` | Excluded from serialization               | 14      |

***

#### ✅ `final` for Instance Variables

* Must be initialized either:
  * At declaration
  * In constructor
  * In instance initializer

```java
public class PolarBear {
    final int age = 10;
    final int fishEaten;
    final String name;

    { fishEaten = 10; }               // Instance initializer
    public PolarBear() {
        name = "Robert";             // Constructor initialization
    }
}
```

#### ❗ Compiler Enforcement

* Fails if a final variable is not initialized.
* Fails if reassigned after first assignment.

***

#### ⚠️ Important Notes

* The compiler does not assign default values to final instance variables.
* You must ensure proper assignment paths through all constructors.

***

### 📝 Summary Cheat Sheet

| 🔖 Feature              | Local Variables    | Instance Variables        |
| ----------------------- | ------------------ | ------------------------- |
| Scope                   | Method/block       | Whole object              |
| Default value           | ❌ Must be assigned | ✅ Automatically assigned  |
| Can be `final`          | ✅                  | ✅                         |
| Can be `volatile`       | ❌                  | ✅                         |
| Can be `transient`      | ❌                  | ✅                         |
| Lifetime                | Temporary          | As long as object lives   |
| Must initialize `final` | Before first use   | In declaration/init block |

***

### 🧠 Exam Tips

✅ Use `final` to protect variables from reassignment.

❗ Don’t forget: local variables don’t get default values.

⚠️ Be careful with branching logic—every execution path must assign a value to final variables.

💡 Understand what “effectively final” means—it’s critical for lambdas.

🛠️ Practice tracing variable scopes in code examples—questions often test visibility and lifecycle.
