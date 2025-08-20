# Applying Unary Operators

## 🧮 Applying Unary Operators

***

### 📚 Conceptual Introduction: Why Unary Operators Matter

In Java, **operators** are the fundamental tools for performing computations and controlling program flow. Among them, **unary operators** are unique because they operate on exactly _one_ operand. Understanding unary operators is essential because they allow concise manipulation of variables—such as toggling boolean values, incrementing counters, or negating numbers—common tasks in everyday programming and a frequent focus on the OCP exam.

Unary operators can simplify your code and express intent clearly. However, their subtle behavior, especially differences between _pre-_ and _post-_ forms of increment/decrement, often leads to tricky exam questions and bugs if misunderstood.

***

### 🔄 Complement and Negation Operators

#### What are they?

Unary complement and negation operators manipulate single operands by inverting or negating their values. These operators include:

| Operator | Example | Description                                                       |
| -------- | ------- | ----------------------------------------------------------------- |
| `!`      | `!a`    | Logical complement: inverts a boolean value                       |
| `~`      | `~b`    | Bitwise complement: inverts all bits in an integer                |
| `+`      | `+c`    | Unary plus: indicates a positive numeric value (usually implicit) |
| `-`      | `-d`    | Unary negation: negates a numeric value                           |

***

#### Logical Complement `!`

* Flips a boolean’s value from `true` to `false` or vice versa.
* Used extensively for boolean logic toggling.

```java
javaCopyEditboolean isAsleep = false;
System.out.println(isAsleep);   // false
isAsleep = !isAsleep;
System.out.println(isAsleep);   // true
```

**Exam tip:**

* You **cannot** apply `!` to numeric values; it only works on booleans.
* Beware of confusing logical complement with bitwise complement or negation.

***

#### Bitwise Complement `~`

* Inverts every bit of an integer operand (`byte`, `short`, `char`, `int`, `long`).
* For example, the bits of `3` (`0011`) become `1100` which represents `-4` in two’s complement form.

```java
int value = 3;          // binary: 0000...0011
int complement = ~value; // binary: 1111...1100
System.out.println(value);       // 3
System.out.println(complement);  // -4
```

**Quick rule for exam:**

> `~value` = `-value - 1`

```java
System.out.println(-1 * value - 1);     // -4
System.out.println(-1 * complement - 1); // 3
```

***

#### Unary Plus `+` and Negation `-`

* Unary plus (`+`) explicitly indicates a positive number but is rarely needed since numbers are positive by default.
* Unary negation (`-`) flips the sign of a numeric operand.

```java
double temp = 1.21;
System.out.println(temp);      // 1.21
temp = -temp;
System.out.println(temp);      // -1.21
temp = -temp;
System.out.println(temp);      // 1.21
```

> **Note:** Use parentheses when applying multiple negations to avoid confusion with decrement operators (`--`).

***

#### ✋ Common Compilation Errors

* Applying unary operators to incompatible types causes compilation errors:

```java
int pelican = !5;       // ❌ Does not compile: ! is not for numbers
boolean penguin = -true; // ❌ Does not compile: - is not for booleans
boolean peacock = !0;    // ❌ Does not compile: cannot apply ! to int
```

* Java does **not** implicitly relate `1` to `true` or `0` to `false` (unlike C/C++). The boolean type is distinct.

***

### 🔼 Increment and Decrement Operators

#### What are they?

These unary operators increase or decrease a numeric variable’s value by exactly 1, with subtle differences depending on their position relative to the operand:

| Operator       | Example | Description                                         |
| -------------- | ------- | --------------------------------------------------- |
| Pre-increment  | `++x`   | Increments `x` by 1, then returns the **new** value |
| Pre-decrement  | `--x`   | Decrements `x` by 1, then returns the **new** value |
| Post-increment | `x++`   | Returns the **original** value, then increments `x` |
| Post-decrement | `x--`   | Returns the **original** value, then decrements `x` |

***

#### Example illustrating pre- vs post- increment:

```java
int attendance = 0;
System.out.println(attendance);    // 0
System.out.println(++attendance);  // 1 (increment then print)
System.out.println(attendance);    // 1
System.out.println(attendance--);  // 1 (print then decrement)
System.out.println(attendance);    // 0
```

* **Pre-increment (`++x`)**: increment first, then use the updated value.
* **Post-increment (`x++`)**: use current value first, then increment after.

***

#### 🧠 Exam Focus: Increment/Decrement Pitfalls

* The **return value** difference between pre- and post- forms can cause subtle logic errors.
* These operators have **higher precedence** than most binary operators, so they’re evaluated early.
* Understand exactly when the variable changes and what the expression evaluates to.
* Expect exam questions testing your ability to trace values through complex expressions with `++` and `--`.

***

## Summary Table of Unary Operators

| Operator | Type               | Applies to     | Result                                                          | Exam Notes                                 |
| -------- | ------------------ | -------------- | --------------------------------------------------------------- | ------------------------------------------ |
| `!`      | Logical complement | boolean        | flips `true` ↔ `false`                                          | Only booleans; no numeric use              |
| `~`      | Bitwise complement | integral types | flips every bit (0→1 and 1→0)                                   | Memorize `~x = -x - 1`                     |
| `+`      | Unary plus         | numeric        | positive sign (usually implicit)                                | Rarely needed                              |
| `-`      | Unary negation     | numeric        | negates the value                                               | Cannot apply to boolean                    |
| `++`     | Increment          | numeric        | adds 1; pre returns new value; post returns original value      | High precedence; know pre vs post behavior |
| `--`     | Decrement          | numeric        | subtracts 1; pre returns new value; post returns original value | Same as increment                          |

***

## Final Notes

* **Do not mix incompatible types** with unary operators.
* Use **parentheses** to clarify intent and avoid confusing negation with decrement.
* Practice tracing values with **pre-** and **post-** forms to master evaluation order.
* These operators form the foundation for concise and idiomatic Java expressions, critical for both coding and exam success.
