# Working with Binary  Arithmetic Operators

## 🧮 Working with Binary Arithmetic Operators

***

### 📚 Conceptual Introduction: Why Understand Binary Arithmetic Operators?

Imagine you are managing a zoo’s inventory system: keeping track of animals, their food, ticket sales, and other numeric data. In such scenarios, you constantly perform calculations — adding new animals, subtracting sold tickets, multiplying quantities of food, or determining remainders of supplies.

In Java, **binary arithmetic operators** allow you to express these calculations cleanly and efficiently. They operate on two operands — hence _binary_ — and are the backbone of numeric computations in programming. Mastery of these operators, their precedence, and how Java handles data types is fundamental both for writing correct programs and for passing the OCP Java certification exam.

***

## 1. Arithmetic Operators

#### What Are They?

Binary arithmetic operators operate on _two numeric values_ (operands) to produce a numeric result.

| Operator | Example | Description                              |
| -------- | ------- | ---------------------------------------- |
| `+`      | `a + b` | Addition: sums two numeric values        |
| `-`      | `c - d` | Subtraction: subtracts second from first |
| `*`      | `e * f` | Multiplication: multiplies two values    |
| `/`      | `g / h` | Division: divides first by second        |
| `%`      | `i % j` | Modulus: remainder after division        |

***

#### Operator Precedence

* **Multiplication (`*`), division (`/`), and modulus (`%`)** have **higher precedence** than addition (`+`) and subtraction (`-`).
* Operators with higher precedence are evaluated _before_ those with lower precedence.
* Operators with the same precedence are evaluated **left to right**.

**Example:**

```java
int price = 2 * 5 + 3 * 4 - 8;
// Step 1: Multiply first due to precedence
// price = 10 + 12 - 8;
// Step 2: Evaluate left to right
// price = 22 - 8;
// price = 14;
```

> **Exam tip:** Operator precedence questions are common. Always evaluate multiplicative operations before additive ones unless parentheses change the order.

***

## 1.1 Adding Parentheses

#### Changing the Order of Operation

You can override default precedence using **parentheses** `()` to group expressions, ensuring parts are evaluated first.

**Example:**

```java
int price = 2 * ((5 + 3) * 4 - 8);
// Evaluate innermost parentheses first
// 5 + 3 = 8
// price = 2 * (8 * 4 - 8);
// 8 * 4 = 32
// price = 2 * (32 - 8);
// 32 - 8 = 24
// price = 2 * 24;
// price = 48;
```

> **Practical tip:** Use parentheses to improve code clarity, not just to change evaluation order.

***

#### Verifying Parentheses Syntax

* Parentheses must be **balanced** — every opening `(` must have a corresponding closing `)`.
* Parentheses must be **properly nested** — a closing parenthesis matches the most recent unmatched opening parenthesis.
* Java **does not** allow brackets `[]` or braces `{}` to substitute parentheses in expressions.

**Examples:**

```java
long pigeon = 1 + ((3 * 5) / 3;  // ❌ DOES NOT COMPILE - unbalanced parentheses
int blueJay = (9 + 2) + 3) / (2 * 4;  // ❌ DOES NOT COMPILE - improperly balanced parentheses
short robin = 3 + [(4 * 2) + 4];  // ❌ DOES NOT COMPILE - brackets used instead of parentheses
```

***

## 1.2 Division and Modulus Operators

#### Understanding Division `/`

* Performs **integer division** if both operands are integers: the result is the quotient without any fractional part (floor division).
* For example, `10 / 3` evaluates to `3`, discarding the remainder.

#### Understanding Modulus `%`

* Returns the **remainder** after division.
* Useful for tasks like checking even/odd numbers or cycling through indices.
* `9 % 3` is `0` because 9 divides evenly by 3.
* `11 % 3` is `2` because 3 goes into 11 three times with remainder 2.

**Examples:**

```java
System.out.println(9 / 3);  // 3
System.out.println(9 % 3);  // 0

System.out.println(10 / 3); // 3
System.out.println(10 % 3); // 1

System.out.println(11 / 3); // 3
System.out.println(11 % 3); // 2
```

***

#### Modulus Behavior Notes

* Modulus values range from `0` up to `divisor - 1` for **positive dividends**.
* For **negative dividends**, modulus results can be negative (exam does not require mastery of negative modulus).
* Modulus can also be applied to floating-point numbers (not required for exam).

***

## 2. Numeric Promotion

#### What is Numeric Promotion?

Java automatically converts ("promotes") operands to compatible types during arithmetic operations to avoid data loss or unexpected behavior.

***

#### Numeric Promotion Rules

1. **If operands have different types, promote to the larger data type** (e.g., `int` promoted to `long`).
2. **If one operand is floating-point, promote integral operand to floating-point**.
3. **Small integral types (`byte`, `short`, `char`) are promoted to `int` before arithmetic operations.**
4. The **result** type matches the promoted operand types.

***

#### Why Does This Matter?

* It prevents silent data loss by ensuring operations happen at a compatible, sufficiently large type.
* Sometimes causes unexpected type mismatches requiring explicit casting.
* Common source of exam questions, especially involving smaller types.

***

#### Examples Illustrating Promotion

```java
int x = 1;
long y = 33;
var z = x * y;  // x promoted to long, z is long
```

```java
double x = 39.21;
float y = 2.1f;  // Correct: float literal suffix f required
var z = x + y;   // y promoted to double, z is double
```

```java
short x = 10;
short y = 3;
var z = x * y;  // Both promoted to int, z is int
// short z = x * y;  // DOES NOT COMPILE without casting
```

```java
short w = 14;
float x = 13;
double y = 30;
var z = w * x / y;
// w promoted to int, then to float, then final result promoted to double
```

***

## Summary and Exam Tips

| Concept              | Key Points                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| Arithmetic Operators | `+`, `-`, `*`, `/`, `%` — apply to numeric types except boolean                                              |
| Operator Precedence  | `*`, `/`, `%` > `+`, `-`; evaluate left to right for same precedence                                         |
| Parentheses          | Change evaluation order; must be balanced and properly nested                                                |
| Division vs Modulus  | Division discards remainder; modulus returns remainder                                                       |
| Numeric Promotion    | Smaller types promoted to int; operations promote to larger operand type; final result matches promoted type |
| Common Pitfalls      | Implicit promotions can cause compile errors without casting; floating literals default to double            |

***

#### Final Advice

* Always evaluate complex expressions step-by-step, respecting operator precedence and promotion rules.
* Use parentheses liberally to ensure clarity.
* Remember, for the exam, _understanding the flow of operations and types is more important than memorizing every detail_.
