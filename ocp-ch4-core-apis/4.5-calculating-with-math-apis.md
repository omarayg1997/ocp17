# Calculating with Math APIs

### 🌟 Conceptual Introduction: Why Math APIs Matter

#### 📌 The Role of Math in Programming

At the heart of software lies computation. Whether you’re building a simulation, a game, a financial tool, or simply rounding a user’s input, you’ll frequently deal with numeric operations. Java provides a robust utility class — `Math` — for common mathematical functions that are:

* ✅ Fast and reliable (implemented in native code)
* ✅ Carefully tested and platform-independent
* ✅ Guaranteed to behave consistently across JVMs

#### 🎯 Why Use Math APIs?

Instead of writing custom logic for basic numeric operations, you should leverage Java’s `Math` class:

* It reduces errors.
* It improves performance and readability.
* It ensures cross-platform consistency.

#### 🧠 Analogy

Think of `Math` as your scientific calculator — always ready to help you:

* Find the larger/smaller of two values.
* Round, floor, or ceil a decimal.
* Raise a number to a power.
* Generate random values.

***

### 🔍 Overview of the Math Class

The `java.lang.Math` class is:

* A **final class** (cannot be extended)
* Contains **only static methods** — no need to instantiate
* Provides precise numerical operations, including:
  * Absolute value, rounding, trigonometry
  * Exponential and logarithmic calculations
  * Comparison utilities

For the OCP exam, the focus is on basic but essential operations.

***

### 🧮 Finding the Minimum and Maximum

#### ✅ Purpose

* `Math.min()` returns the smaller of two values.
* `Math.max()` returns the larger of two values.

Useful for comparisons in logic, conditional evaluations, and boundaries.

#### 🔢 Method Overloads

Each method supports four primitive types:

```java
int min(int a, int b)
long min(long a, long b)
float min(float a, float b)
double min(double a, double b)

int max(int a, int b)
long max(long a, long b)
float max(float a, float b)
double max(double a, double b)
```

#### 🧪 Behavior

* Negative values are treated as smaller than positive ones.
* Handles primitive types only — not wrapper objects (e.g., no `Math.min(Integer, Integer)`).

#### 🧾 Code Examples

```java
int maxVal = Math.max(3, 7);     // returns 7
int minVal = Math.min(7, -9);    // returns -9
double result = Math.max(2.5, 3.1); // returns 3.1
```

#### 🎓 Exam Tips

* **Watch the types!** The two arguments must be the same primitive type.
* Be cautious with casting: `Math.min(10, 20.0)` won’t compile.
* Great for spotting tricky method calls in MCQs.

***

### 🔁 Rounding Numbers

#### ✅ Purpose

Use `Math.round()` to round a floating-point number to the nearest whole number.

* Decimal ≥ 0.5 → rounds **up**
* Decimal < 0.5 → rounds **down**

#### 📚 Method Signatures

```java
long round(double value)   // rounds double to long
int round(float value)     // rounds float to int
```

#### 🧾 Code Examples

```java
long a = Math.round(123.45);   // 123
long b = Math.round(123.50);   // 124
int c = Math.round(123.45f);   // 123
int d = Math.round(123.99f);   // 124
```

#### 📌 Notes

* The result is always **toward the nearest whole number**.
* Uses **"half up"** rounding — same as financial rounding.

#### 🎓 Exam Tips

* **Return type depends on input type**: float → int, double → long.
* Round is **not truncation**: it may increase the value!

***

### ⬆️⬇️ Determining the Ceiling and Floor

#### ✅ Purpose

* `Math.ceil()` rounds **up** to the next whole number.
* `Math.floor()` rounds **down** to the previous whole number.

#### 🎯 Motivation

Use these when precision matters:

* Ceil: for capacity/reservation systems (e.g., 2.1 → 3 seats)
* Floor: for discount systems (e.g., 2.9 → 2 units charged)

#### 📚 Method Signatures

```java
double ceil(double value)
double floor(double value)
```

#### 🧾 Code Examples

```java
double ceilA = Math.ceil(3.14);     // 4.0
double ceilB = Math.ceil(5.0);      // 5.0

double floorA = Math.floor(3.14);   // 3.0
double floorB = Math.floor(5.99);   // 5.0
```

#### ⚠️ Notes

* Always returns a `double`, even for whole number inputs.
* Unlike `round()`, ceil/floor are **directional**:
  * Ceil moves value up.
  * Floor moves value down.

***

### 💥 Calculating Exponents

#### ✅ Purpose

Use `Math.pow(base, exponent)` to raise a number to a power.

#### 📚 Method Signature

```java
double pow(double base, double exponent)
```

#### 🧾 Code Examples

```java
double squared = Math.pow(5, 2);     // 25.0
double root = Math.pow(16, 0.5);     // 4.0
double negative = Math.pow(-2, 3);   // -8.0
```

#### 🔍 Notes

* Result is always `double`, even for exact integers.
* Supports fractional exponents for roots (e.g., cube root: `Math.pow(x, 1.0/3)`)

#### ❗ Limitations

* Precision may be slightly off due to floating-point math.
* Negative bases with fractional exponents may yield NaN.

#### 🎓 Exam Tips

* You don’t need to **solve** the math — just understand return type and usage.
* `Math.pow(4, 0.5)` returns `2.0`, not `2`.

***

### 🎲 Generating Random Numbers

#### ✅ Purpose

Use `Math.random()` to generate a pseudo-random `double` in range `[0.0, 1.0)`.

#### 📚 Method Signature

```java
double random()
```

#### 🧾 Code Examples

```java
double r = Math.random();  // example: 0.72394
```

#### 📌 Behavior

* Output is **≥ 0.0 and < 1.0** — **never** reaches 1.0
* Always positive (no negatives)
* Generates a new value each call (non-deterministic unless seeded)

#### 🔢 Practical Example: Getting Random Int

To simulate a random `int` from 0 to 9:

```java
int rand = (int)(Math.random() * 10);
```

#### 🎓 Exam Tips

* `Math.random()` always returns a `double`
* Make sure to **cast** when converting to `int`
* **Exclusive upper bound**: result is never exactly `1.0`

***

### ⚠️ Additional Note: java.util.Random (Beyond Exam Scope)

Although not on the exam, Java also includes a more flexible `Random` class for generating:

* Random integers within a range
* Booleans, longs, floats, etc.

For advanced use, prefer `Random`, `ThreadLocalRandom`, or `SecureRandom`.

***

### 🧾 Summary Table

| Operation     | Method          | Return Type | Rounds  | Direction  |
| ------------- | --------------- | ----------- | ------- | ---------- |
| Minimum value | `Math.min(a,b)` | primitive   | N/A     | N/A        |
| Maximum value | `Math.max(a,b)` | primitive   | N/A     | N/A        |
| Round         | `Math.round()`  | int/long    | Nearest | Up if ≥ .5 |
| Ceiling       | `Math.ceil()`   | double      | Up      | Always     |
| Floor         | `Math.floor()`  | double      | Down    | Always     |
| Power         | `Math.pow()`    | double      | N/A     | N/A        |
| Random        | `Math.random()` | double      | N/A     | 0.0 to <1  |

***

### ✅ Final Exam Tips

* Watch for **return types**: don’t confuse `int`, `long`, `double`.
* Understand **directional behavior** of rounding vs ceil/floor.
* Avoid **type mismatches** (e.g., `Math.min(5, 4.0)` fails).
* Know **ranges and limits** of `Math.random()`.
