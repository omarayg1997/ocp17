# Assigning Values

## 📝 Assigning Values

***

### 📚 Conceptual Introduction: Why Understanding Assignment and Casting Matters

Assigning values to variables is one of the most fundamental operations in programming. At first glance, assignment might seem trivial—simply putting a value into a variable—but in Java, the rules around assignment involve subtle interactions with **data types**, **numeric promotion**, and **casting** that can cause compilation errors if not understood.

For the OCP exam, understanding exactly **how Java handles assignments**, when **implicit conversions happen**, when **explicit casts are required**, and how **compound assignment operators** work, is critical. Misunderstanding these rules leads to many tricky exam questions, often involving silent type promotions, overflow, or unexpected behavior of assignment expressions.

***

## 1. Assignment Operator

#### Definition and Behavior

* The **assignment operator `=`** is a **binary operator** that assigns the value on the right-hand side to the variable on the left-hand side.
* Unlike most operators, **assignment is evaluated right to left**.

```java
int herd = 1; // Assigns value 1 to herd
```

#### Important Details

* Java allows **automatic promotion** from smaller to larger data types during assignment (widening conversion).
* However, **assigning a larger type to a smaller type without an explicit cast causes a compiler error**.

| Operator | Example       | Description                               |
| -------- | ------------- | ----------------------------------------- |
| `=`      | `int a = 50;` | Assigns right side value to left variable |

***

## 2. Casting Values

#### What is Casting?

* **Casting** is a **unary operation** that explicitly converts a value from one data type to another.
* Syntax: place the target data type in parentheses **before** the value/expression to be cast.

```java
int fur = (int) 5;
short tail = (short) (4 + 10);
```

#### When is Casting Required?

* **Not needed** when converting from a smaller (narrower) to a larger (wider) data type (e.g., `int` to `long`).
* **Required** when converting from a larger to a smaller data type (narrowing conversion), or from floating-point to integral types.

#### Common Casting Mistakes

* Incorrect casting syntax will cause compile errors:

```java
long feathers = 10(long); // DOES NOT COMPILE - wrong syntax
```

***

### 2.1 Reviewing Primitive Assignments

#### Examples of Compilation Errors Due to Type Mismatch

```java
int fish = 1.0;              // Error: double to int without cast
short bird = 1921222;        // Error: literal out of short range
int mammal = 9f;             // Error: float to int without cast
long reptile = 192_301_398_193_810_323; // Error: literal too large for int
```

* **Double literals (e.g., 1.0)** cannot be assigned to integral variables without casting.
* **Integer literals without suffix** are treated as `int`; large values beyond `int` range must be suffixed with `L` or `l`.
* **Floating-point literals** need an `f` suffix to be `float`; otherwise, they are `double`.

***

### 2.2 Applying Casting

#### Correcting the Above Examples

```java
int fish = (int) 1.0;
short bird = (short) 1921222; // results in overflow to 20678
int mammal = (int) 9f;
long reptile = 192301398193810323L; // literal with L suffix compiles correctly
```

#### Important Notes on Overflow

* Casting from larger to smaller types **can cause overflow**, wrapping values similarly to modulus arithmetic.
* Example:

```java
System.out.print(2147483647 + 1); // Outputs -2147483648 due to overflow
```

* Overflow/underflow issues are typically beyond exam scope but important for production code awareness.

***

### 2.3 Casting Values vs. Variables

* **Literals** that fit the target type do not require casting.

```java
byte hat = 1;
byte gloves = 7 * 10;
short scarf = 5;
short boots = 2 + 1;
```

* **Variables** in expressions are **promoted to int** (if smaller than int) and may cause errors without casting.

```java
short boots = 2 + hat;      // DOES NOT COMPILE - hat promoted to int
byte gloves = 7 * 100;      // DOES NOT COMPILE - overflow
```

***

## 3. Compound Assignment Operators

#### Definition and Use

* Compound assignment operators combine arithmetic/logical operations with assignment.
* Syntax examples:

| Operator | Example     | Description                                              |
| -------- | ----------- | -------------------------------------------------------- |
| `+=`     | `a += 5;`   | Adds right value to left variable, assigns result        |
| `-=`     | `b -= 0.2;` | Subtracts right value from left variable, assigns result |
| `*=`     | `c *= 100;` | Multiplies left variable by right value, assigns result  |
| `/=`     | `d /= 4;`   | Divides left variable by right value, assigns result     |

#### Key Characteristics

* Left side **must be an existing variable**.
* Compound operators **perform implicit casting to the left variable's type** — no explicit cast needed.

**Example: Why `sheep = sheep * goat;` fails but `sheep *= goat;` compiles**

```java
long goat = 10;
int sheep = 5;

sheep = sheep * goat;  // DOES NOT COMPILE: long result assigned to int
sheep *= goat;         // Compiles: implicit cast applied by compound operator
```

***

## 4. Return Value of Assignment Operators

#### Assignment as an Expression

* The assignment operator `=` returns the **value assigned**.
* This means you can chain or nest assignments.

```java
long wolf = 5;
long coyote = (wolf = 3);
System.out.println(wolf);    // 3
System.out.println(coyote);  // 3
```

#### Exam Trap: Assignment inside conditionals

```java
boolean healthy = false;
if (healthy = true) {
    System.out.print("Good!");
}
// Prints "Good!" because assignment returns true, not a comparison
```

* **Beware:** Using `=` instead of `==` inside conditions is a common exam pitfall.

***

## 📌 Summary: Key Points to Remember

| Topic                         | Essential Notes                                                                                      |
| ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| Assignment Operator           | Assigns right side value to left variable; evaluated right to left                                   |
| Casting                       | Required for narrowing conversions; syntax: `(targetType) value`                                     |
| Primitive Assignments         | Implicit casting allowed only widening conversions; literals out of range cause compile errors       |
| Numeric Overflow/Underflow    | Casting can cause wrap-around errors; important to understand but beyond exam scope                  |
| Variables vs. Literals        | Variables promote to int in arithmetic expressions, causing implicit type widening and errors        |
| Compound Assignment Operators | Combine operation and assignment; perform implicit casting to left variable's type                   |
| Assignment Return Value       | Assignment expressions evaluate to assigned value; watch out for confusing assignments in conditions |
