# Writing Simple Lambdas

### 🔷 OVERVIEW: Writing Simple Lambdas

#### 🔹 What is a Lambda Expression?

* A **lambda expression** is a **block of code** that:
  * Has **parameters** and a **body**
  * Can be **passed around** like a value
  * **Does not have a name**
* It is similar to an **unnamed method inside an anonymous class**.
* Java lambdas are **much simpler than closures** in some other languages (e.g., JavaScript, Python).

#### 🔹 Purpose in Java:

* Enables **functional programming** in an **object-oriented** language.
* Makes code **more readable**, **concise**, and **flexible**.
* Allows you to **pass behavior** to methods, instead of creating new classes.

***

### 🧪 LOOKING AT A LAMBDA EXAMPLE

#### ✅ Example Setup

```java
javaCopyEditpublic record Animal(String species, boolean canHop, boolean canSwim) { }

public interface CheckTrait {
    boolean test(Animal a);
}
```

* `Animal` is a record with 3 fields.
* `CheckTrait` is a **functional interface** (1 abstract method: `test`).
* This interface allows different checks on animals to be passed as behavior.

***

#### ❌ Traditional (Pre-Lambda) Way

```java
javaCopyEditpublic class CheckIfHopper implements CheckTrait {
    public boolean test(Animal a) {
        return a.canHop();
    }
}
```

* A new **class** is written just to check if the animal can hop.
* Then used like this:

```java
javaCopyEditprint(animals, new CheckIfHopper());
```

This works, but:

* It’s **verbose**.
* Requires **extra files or classes** for simple checks.
* Doesn’t scale well for one-off or inline logic.

***

#### ✅ Lambda Solution

```java
javaCopyEditprint(animals, a -> a.canHop());
```

Advantages:

* **Cleaner** and **shorter**.
* Expresses the intent **inline**, where it’s needed.
* No need to define a whole new class.

Other Lambda uses:

```java
javaCopyEditprint(animals, a -> a.canSwim());        // checks swimmers
print(animals, a -> !a.canSwim());       // checks non-swimmers
```

➡️ This is called **deferred execution**:

* The lambda is written **now**, but executed **later**, inside `print()`.

***

### 🧩 LEARNING LAMBDA SYNTAX

#### ✅ Basic Lambda Syntax

```java
javaCopyEdita -> a.canHop()
```

#### 🔍 Lambda Parts:

1. **Parameter list**: `a`
2. **Arrow token**: `->`
3. **Body**: `a.canHop()`

This form is **simple** and **concise** — called the **expression form**.

***

#### 🧱 Verbose Form (Full Syntax)

```java
javaCopyEdit(Animal a) -> { return a.canHop(); }
```

* Parentheses are **required** if:
  * There’s **more than one parameter**
  * The parameter **has a type declared**

***

#### 🔄 Mixing Styles (Both are valid)

```java
javaCopyEdita -> { return a.canHop(); }             // Braces with return
(Animal a) -> a.canHop()                // Typed param, expression body
```

You can mix and match these styles depending on needs and clarity.

***

### 📏 Syntax Rules (Exam-Relevant!)

| Rule                                                | Explanation                               |
| --------------------------------------------------- | ----------------------------------------- |
| ✅ **Parentheses optional** for 1 parameter, untyped | `a -> a.canHop()`                         |
| ✅ **Parentheses required** if type declared         | `(Animal a) -> a.canHop()`                |
| ✅ **Braces required** if multiple statements        | `(a) -> { doSomething(); return x; }`     |
| ❌ **Return keyword invalid** without braces         | `a -> return a.canHop();` → ❌             |
| ✅ **Can omit `return` & `;`** if no braces          | `a -> a.canHop()`                         |
| ✅ **s -> {}** is valid                              | Empty body, no return or semicolon needed |

***

### ✅ Examples of VALID Lambdas (Table 8.1)

| Lambda Expression                              | # of Parameters | Explanation           |
| ---------------------------------------------- | --------------- | --------------------- |
| `() -> true`                                   | 0               | Always returns `true` |
| `x -> x.startsWith("test")`                    | 1               | Inferred type         |
| `(String x) -> x.startsWith("test")`           | 1               | Explicit type         |
| `(x, y) -> { return x.startsWith("test"); }`   | 2               | With block and return |
| `(String x, String y) -> x.startsWith("test")` | 2               | Expression form       |

***

### ❌ Common Syntax Mistakes (from Table 8.2 - mentioned but not listed)

* **Parentheses** must be used if:
  * You specify **types**
  * You use **more than one parameter**

Examples that will **not compile**:

* `String x -> x.length()` → ❌ missing parentheses around typed param
* `(x, y -> x + y)` → ❌ missing parentheses for multiple params

***

### ⚠️ Assigning Lambdas to `var`

```java
javaCopyEditvar invalid = (Animal a) -> a.canHop(); // ❌ DOES NOT COMPILE
```

Why?

* `var` **requires a known target type** (context).
* Lambdas need to be assigned to a **functional interface**.
* Java cannot infer the type **just from the lambda**.

✅ Correct usage:

```java
javaCopyEditCheckTrait check = (Animal a) -> a.canHop();
```

***

### ✅ Key Takeaways

| Concept              | Summary                                                            |
| -------------------- | ------------------------------------------------------------------ |
| Lambda               | Anonymous block of behavior, passed like data                      |
| Context              | Java uses the method signature to infer types                      |
| Functional Interface | Must have **exactly one abstract method**                          |
| Syntax Flexibility   | Parentheses, types, braces, return, and semicolons can be optional |
| Deferred Execution   | Lambda is passed now, but executed later                           |
| `var` Limitations    | Can't use `var` with lambda directly — needs explicit target type  |
