# Comparing Values

## 🧮 Comparing Values

***

### 📚 Conceptual Introduction: The Importance of Comparison in Java

Comparing values is a fundamental programming operation that underlies control flow, decision-making, and logical reasoning in programs. Whether you’re checking if two values are equal, ordering numbers, or determining if an object is of a particular type, Java provides a variety of comparison operators designed for different needs.

At first glance, these operators seem straightforward, but Java’s strong typing, numeric promotion rules, object reference semantics, and short-circuit logic create nuanced behaviors. For the OCP exam, understanding **how these operators work with primitives and objects**, **the subtleties of equality vs equivalence**, and **the behavior of logical and conditional operators** is essential for writing and reasoning about correct, efficient, and safe code.

***

## 1. Equality Operators

#### Overview

* Equality operators test whether two operands represent the **same value** or **same object reference**.
* They return a boolean: `true` or `false`.

| Operator | Meaning    | Applies to              | Notes                                                                                                 |
| -------- | ---------- | ----------------------- | ----------------------------------------------------------------------------------------------------- |
| `==`     | Equals     | Primitives & references | <p>For primitives: compares values<br>For objects: compares references (same object or both null)</p> |
| `!=`     | Not equals | Primitives & references | Opposite of `==`                                                                                      |

#### Important Exam Rules

* You **cannot mix types** with equality operators (e.g., boolean with int, String with float) — causes compiler errors.

```java
boolean monkey = true == 3;        // DOES NOT COMPILE
boolean ape = false != "Grape";    // DOES NOT COMPILE
boolean gorilla = 10.2 == "Koko";  // DOES NOT COMPILE
```

#### Equality with Objects

* `==` checks if **references** point to the **same object** or both are `null`.
* Example with `File` objects:

```java
var monday = new File("schedule.txt");
var tuesday = new File("schedule.txt");
var wednesday = tuesday;

System.out.println(monday == tuesday);  // false (different objects)
System.out.println(tuesday == wednesday); // true (same reference)
```

* Even if two objects represent the same data, `==` returns false unless they are the **same instance**.

#### Null Equality

* Comparing `null` with `null` returns `true`.

```java
System.out.print(null == null); // true
```

* This differs from some other languages where comparisons with `null` may always be false.

***

## 2. Relational Operators

Relational operators compare numeric values and return `boolean` results based on ordering.

***

### 2.1 Numeric Comparison Operators

| Operator | Meaning                  | Example  | Explanation                                    |
| -------- | ------------------------ | -------- | ---------------------------------------------- |
| `<`      | Less than                | `a < b`  | True if left is strictly less than right       |
| `<=`     | Less than or equal to    | `a <= b` | True if left is less than or equal to right    |
| `>`      | Greater than             | `a > b`  | True if left is strictly greater than right    |
| `>=`     | Greater than or equal to | `a >= b` | True if left is greater than or equal to right |

#### Important Notes

* If operands differ in data types, smaller is **promoted** to larger type before comparison.
* Examples:

```java
int gibbonNumFeet = 2, wolfNumFeet = 4, ostrichNumFeet = 2;

System.out.println(gibbonNumFeet < wolfNumFeet);   // true
System.out.println(gibbonNumFeet <= wolfNumFeet);  // true
System.out.println(gibbonNumFeet >= ostrichNumFeet);// true
System.out.println(gibbonNumFeet > ostrichNumFeet); // false
```

* Notice `>` returns `false` when values are equal (strictly greater).

***

### 2.2 instanceof Operator

#### Purpose

* Tests if an object reference is an instance of a **specific class or interface** at runtime.
* Returns `true` if the reference points to an object **compatible with the type** on the right side.

```java
if (obj instanceof String) { 
    // true if obj is a String or subclass
}
```

#### Motivation

* Supports **polymorphism** by allowing code to check and act based on an object's actual type when the reference type is more general (like `Object` or a superclass).

#### Example:

```java
Integer zooTime = Integer.valueOf(9);
Number num = zooTime;
Object obj = zooTime;

System.out.println(zooTime instanceof Integer);  // true
System.out.println(num instanceof Number);       // true
System.out.println(obj instanceof Object);       // true
```

* Only one object exists, but multiple references to it of different types.
* Useful for writing flexible code that behaves differently based on object types.

#### Common Use Case with Casting

```java
public void openZoo(Number time) {
    if (time instanceof Integer)
        System.out.print((Integer)time + " O'clock");
    else
        System.out.print(time);
}
```

* Use `instanceof` **before casting** to avoid `ClassCastException`.
* Casting gives access to members only available in the narrower type.

#### Exam Notes: Invalid Uses and `null`

* Compiler error if `instanceof` is used with **incompatible types** (e.g., `Number instanceof String`).
* `instanceof` always returns `false` for `null` references.

```java
System.out.print(null instanceof Object); // false
Object noObjectHere = null;
System.out.print(noObjectHere instanceof String); // false
```

* `instanceof` on `null` literal on right side does not compile:

```java
System.out.print(null instanceof null); // DOES NOT COMPILE
```

***

## 3. Logical Operators

Logical operators work with boolean values and return boolean results.

<figure><img src="../.gitbook/assets/image (90).png" alt=""><figcaption></figcaption></figure>

***

| Operator     | Symbol | Description                             |
| ------------ | ------ | --------------------------------------- |
| AND          | `&`    | True only if **both** operands are true |
| Inclusive OR | \`     | \`                                      |
| Exclusive OR | `^`    | True if **exactly one** operand is true |

***

#### Truth Tables

| x     | y     | x & y | x \| y | x ^ y |
| ----- | ----- | ----- | ------ | ----- |
| true  | true  | true  | true   | false |
| true  | false | false | true   | true  |
| false | true  | false | true   | true  |
| false | false | false | false  | false |

***

#### Examples:

```java
boolean eyesClosed = true;
boolean breathingSlowly = true;

boolean resting = eyesClosed | breathingSlowly; // true
boolean asleep = eyesClosed & breathingSlowly;  // true
boolean awake = eyesClosed ^ breathingSlowly;   // false
```

***

## 4. Conditional Operators (Short-Circuit Operators)

| Operator        | Symbol | Description                                                                  |
| --------------- | ------ | ---------------------------------------------------------------------------- |
| Conditional AND | `&&`   | True only if both are true; **right operand not evaluated if left is false** |
| Conditional OR  | \`     |                                                                              |

#### Why Use Conditional Operators?

* They **short-circuit** evaluation, meaning if the overall result can be determined from the left operand alone, the right operand is not evaluated.
* This is essential to **avoid side effects or exceptions**.

#### Example: Avoiding NullPointerException

```java
if (duck != null && duck.getAge() < 5) {
    // Safe: duck.getAge() only called if duck != null
}
```

* Using `&` instead of `&&` here would evaluate both operands always and may cause `NullPointerException`.

***

### 4.1 Avoiding a NullPointerException

* Logical AND (`&`) always evaluates both sides, possibly causing exceptions.
* Conditional AND (`&&`) evaluates the right side **only if necessary**, preventing exceptions in many cases.

***

### 4.2 Checking for Unperformed Side Effects

* Because conditional operators skip right-side evaluation sometimes, **side effects on the right may not happen**.

```java
int rabbit = 6;
boolean bunny = (rabbit >= 6) || (++rabbit <= 7);
System.out.println(rabbit); // Outputs 6, ++rabbit not evaluated
```

* The right side `( ++rabbit <= 7 )` is never evaluated because left side is `true`.
* **Exam trick:** Understand when increments or method calls are skipped due to short-circuiting.

***

## 📌 Summary: Key Exam Takeaways

| Concept                         | Notes and Rules                                                                                      |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Equality Operators              | `==` compares primitives by value; objects by reference; no mixing incompatible types                |
| Object Equality                 | `==` tests if references are same; `null == null` is true                                            |
| Numeric Relational Operators    | `<, <=, >, >=` only on numeric types; smaller types promoted before comparison                       |
| `instanceof` Operator           | Tests object membership in a class/interface; returns false on null; must use compatible types       |
| Logical Operators (`&`, \`      | `,` ^\`)                                                                                             |
| Conditional Operators (`&&`, \` |                                                                                                      |
| Null Safety                     | Use conditional AND (`&&`) to avoid `NullPointerException` when checking null before dereferencing   |
| Side Effects                    | Short-circuit operators may skip right-side code execution (e.g., increments) — watch for exam traps |
