# Applying switch Statements

## 📘 Applying switch Statements

***

### 🔍 Conceptual Overview: Why Use switch?

Imagine you want to run different code based on a variable’s value — like printing a day of the week. While `if-else` chains work, they get messy and hard to maintain when many branches exist. The **switch** statement and expression help:

* Evaluate a **single variable once**.
* Jump to the matching **case branch** cleanly.
* Improve **readability** and **maintainability**.
* Reduce errors common in long `if-else` chains.

> **Analogy:** Think of switch as a multi-way traffic signal directing a single car (variable) onto different roads (code blocks) depending on its color (value). It’s much easier than checking all traffic rules (`if-else`) repeatedly.

***

### 🛠 The switch Statement

<figure><img src="../.gitbook/assets/image (93).png" alt=""><figcaption></figcaption></figure>

***

#### ⚙️ Structure and Syntax

```java
switch(variableToTest) {
    case constant1:
        // statements
        break;
    case constant2, constant3:  // Combining cases (Java 14+)
        // statements
        break;
    default:
        // default statements
        break;
}
```

* `switch` keyword followed by **parentheses** around the variable to test.
* Curly braces `{}` enclose all `case` and optional `default` branches.
* Each `case` tests against a **compile-time constant** matching the variable’s type.
* The optional `default` branch runs if no case matches.
* `break` statements **terminate** the switch to prevent "fall-through" (executing subsequent cases).

***

#### ⚠️ Common Exam Syntax Errors

| Error Example               | Reason                                        |
| --------------------------- | --------------------------------------------- |
| `switch month { ... }`      | Missing parentheses around variable           |
| `switch(month) case 1: ...` | Missing curly braces `{}`                     |
| `case 1: 2: ...`            | Use comma `,` to combine cases, not colon `:` |

***

#### 1️⃣ Exiting with `break` Statements

* **Purpose:** Stops execution in the current case and exits the switch.
* **Without break:** Execution continues ("falls through") to subsequent cases, often unintentionally.
* **Exam trap:** Missing `break` can cause unexpected output from multiple cases.

**Example:**

```java
public void printSeason(int month) {
    switch(month) {
        case 1, 2, 3: System.out.print("Winter");
        case 4, 5, 6: System.out.print("Spring");
        default: System.out.print("Unknown");
        case 7, 8, 9: System.out.print("Summer");
        case 10, 11, 12: System.out.print("Fall");
    }
}
```

Calling `printSeason(2)` prints:

```
WinterSpringUnknownSummerFall
```

Because there are **no break statements**, all cases after the match run.

***

#### 2️⃣ Selecting switch Data Types

Allowed types for the switch variable:

* Primitive: `int`, `byte`, `short`, `char`
* Corresponding wrappers: `Integer`, `Byte`, `Short`, `Character`
* `String`
* `enum` constants
* `var` (if type resolves to one of the above)

**Not Allowed:**

* `boolean` and `Boolean` (too limited or no meaningful cases)
* `long`, `float`, `double` and their wrappers (floating-point ranges too broad)

***

#### 3️⃣ Determining Acceptable Case Values

* Must be **compile-time constants** of the **same type** as the switch variable.
* Allowed: literals, enum constants, or `final` variables initialized with literals.
* Not allowed: non-final variables, runtime method calls, or variables not initialized inline.

**Example:**

```java
final int bananas = 1;
int apples = 2;
final int cookies = getCookies();

switch(numberOfAnimals) {
    case bananas:       // OK (final, compile-time constant)
    case apples:        // ERROR (not final)
    case getCookies():  // ERROR (method call, runtime)
    case cookies:       // ERROR (final but assigned by method)
    case 3 * 5:         // OK (compile-time constant expression)
}
```

***

### ✨ The switch Expression (Java 14+)

<figure><img src="../.gitbook/assets/image (94).png" alt=""><figcaption></figcaption></figure>

***

#### Overview

* More concise, **returns a value**.
* Can be assigned to a variable.
* Supports **expression** or **block** branches.
* Must return **consistent data types** if returning a value.
* Supports combining case values with commas.
* Requires `default` unless all values are covered or no value is returned.

***

#### Syntax

```java
var result = switch(variableToTest) {
    case constant1 -> expression;
    case constant2, constant3 -> {
        // block code
        yield expression;
    }
    default -> expression;
};
```

* Uses **arrow operator `->`** (not lambda).
* Semicolon **required after each case expression** and after the entire switch expression.
* Blocks use `yield` to return values (mandatory if block returns a value).

***

#### 1️⃣ Returning Consistent Data Types

All branches must yield compatible types:

```java
int size = switch(measurement) {
    case 5 -> 1;            // int
    case 10 -> (short) 2;   // short promoted to int, OK
    default -> 5;           // int
    case 20 -> "3";         // ERROR, String not assignable to int
    case 40 -> 4L;          // ERROR, long not assignable to int
    case 50 -> null;        // ERROR, null not assignable to int
};
```

***

#### 2️⃣ Applying a case Block

When using a block `{}`, you **must use `yield`** to provide a return value.

```java
var name = switch(fish) {
    case 1 -> "Goldfish";                    // expression form
    case 2 -> { yield "Trout"; }             // block form with yield
    case 3 -> {
        if(length > 10) yield "Blobfish";
        else yield "Green";
    }
    default -> "Swordfish";
};
```

**Common errors:**

* Missing `yield` in block → does not compile.
* Incomplete branches without return → does not compile.

***

#### 3️⃣ Covering All Possible Values

* A switch expression **that returns a value must cover all possible inputs**.
* If some values are missing, a `default` branch is required.
* When switching on an enum, you can cover **all enum constants** instead of providing a `default`.
* Without full coverage, the compiler throws an error.

**Example with enum:**

```java
enum Season { WINTER, SPRING, SUMMER, FALL }

String getWeather(Season s) {
    return switch(s) {
        case WINTER -> "Cold";
        case SPRING -> "Rainy";
        case SUMMER -> "Hot";
        case FALL -> "Warm";
    }; // No default needed: all cases covered
}
```

> **Note:** If enum gains new values later, code without `default` breaks compilation, requiring maintenance.

***

## Summary Table

| Topic                       | Key Points                                                                               | Exam Tips                                             |
| --------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **switch statement**        | Single variable tested; case + default branches; optional breaks to prevent fall-through | Watch for missing braces, parentheses, commas         |
| **break statements**        | Terminate switch; prevent fall-through                                                   | Missing breaks cause multiple cases to run            |
| **Allowed data types**      | int/Integer, byte/Byte, short/Short, char/Character, String, enums                       | boolean, long, float, double NOT allowed              |
| **Case values**             | Compile-time constants of the same type                                                  | final + initialized literals allowed; no method calls |
| **switch expressions**      | Returns a value; concise; uses arrow `->` and `yield`                                    | Semicolons required; yield mandatory in blocks        |
| **Consistent return types** | All branches must return compatible types                                                | Mixing incompatible types causes compile errors       |
| **Exhaustiveness**          | All values covered or `default` required                                                 | For enums, cover all constants or provide default     |
