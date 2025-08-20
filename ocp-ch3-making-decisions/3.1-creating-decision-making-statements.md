# Creating Decision-Making Statements

## 🧩 Creating Decision-Making Statements

***

### 🔍 Conceptual Overview: Why Decision-Making Statements Matter

In programming, a program must often make dynamic choices based on inputs or runtime conditions. Unlike operators that compute values, **decision-making statements** guide _which_ code executes, allowing software behavior to adapt without changing the underlying code.

> Imagine a zoo’s software that needs to:
>
> * Remind visitors to bring umbrellas **if it’s raining** ☔
> * Close early **if there’s snow** ❄️
>
> The code logic stays the same, but its execution flow changes based on _conditions_. Decision-making statements enable this adaptive behavior.

***

### 📜 1. Statements and Blocks

#### ✨ What Is a Statement?

* A **statement** is a single complete unit of execution, ending with a semicolon (`;`).
*   Example:

    ```java
    patrons++;
    ```

#### 📦 What Is a Block?

* A **block** groups zero or more statements inside curly braces `{ ... }`.
* Blocks can be used anywhere a single statement is allowed.
*   Example:

    ```java
    {
        patrons++;
    }
    ```

#### 🎯 Target of Decision-Making Statements

* `if` and `else` statements can control either:
  * A **single statement** (without braces)
  * A **block of statements** (with braces)

Examples:

```java
// Single statement target
if(ticketsTaken > 1)
    patrons++;

// Block target
if(ticketsTaken > 1) {
    patrons++;
}
```

> 💡 **Best Practice:** Use braces even for single statements — this improves readability and prevents bugs when adding new code.

***

### 🔹 2. The if Statement

#### 🛠 Purpose

The `if` statement executes a block or statement **only if** a boolean expression evaluates to `true`.

<figure><img src="../.gitbook/assets/image (91).png" alt=""><figcaption></figcaption></figure>

#### 🔧 Syntax and Structure

```java
if (booleanExpression) {
    // Executes if booleanExpression is true
}
```

* The parentheses `()` around the condition are **mandatory**.
* Braces `{}` are **required** if the controlled block has multiple statements; otherwise, optional for a single statement.

#### 💡 Example

```java
int hourOfDay = 10;

if (hourOfDay < 11) {
    System.out.println("Good Morning");
}
```

* Here, the message prints only if `hourOfDay` is less than 11.

#### ⚠️ Common Pitfall: Missing Braces and Indentation

```java
if (hourOfDay < 11)
    System.out.println("Good Morning");
    morningGreetingCount++;
```

* The indentation may mislead you to think `morningGreetingCount++` runs conditionally, but **only the first statement** after `if` is conditional.
* The increment executes **always**.
* Java ignores whitespace/indentation — it respects only braces `{}` for grouping.

***

### 🔹 3. The else Statement

#### 🛠 Purpose

* The `else` clause specifies code to run **if the `if` condition is false**, enabling branching.

<figure><img src="../.gitbook/assets/image (92).png" alt=""><figcaption></figcaption></figure>

#### 🔧 Syntax

```java
if (booleanExpression) {
    // Runs if true
} else {
    // Runs if false
}
```

#### 💡 Example

```java
if (hourOfDay < 11) {
    System.out.println("Good Morning");
} else {
    System.out.println("Good Afternoon");
}
```

#### 🧩 else if — Chaining Conditions

For multiple alternatives, chain with `else if`:

```java
if (hourOfDay < 11) {
    System.out.println("Good Morning");
} else if (hourOfDay < 15) {
    System.out.println("Good Afternoon");
} else {
    System.out.println("Good Evening");
}
```

* Java evaluates conditions top to bottom and executes the block for the _first true_ condition.

***

### 🚫 4. Verifying Boolean Conditions in if

#### ⚠️ Java requires the `if` condition to be a boolean expression explicitly.

Incorrect example (does **not** compile):

```java
int hourOfDay = 1;
if (hourOfDay) { // ❌ DOES NOT COMPILE
    ...
}
```

* Unlike some languages, Java **does not** treat integers as booleans (`0` ≠ `false`, `1` ≠ `true`).

***

### 🌟 5. Shortening Code with Pattern Matching (Java 16+)

#### 🔎 Motivation

* In classic Java, testing object type with `instanceof` is always followed by a **cast** to access subtype-specific methods.
* This leads to repetitive **boilerplate** code.

Example without pattern matching:

```java
void compareIntegers(Number number) {
    if (number instanceof Integer) {
        Integer data = (Integer) number; // cast needed!
        System.out.print(data.compareTo(5));
    }
}
```

#### 🧙‍♂️ Pattern Matching Simplifies This:

Java 16 introduced **pattern matching** to combine the `instanceof` check and cast in one step.

```java
void compareIntegers(Number number) {
    if (number instanceof Integer data) {
        System.out.print(data.compareTo(5));
    }
}
```

* The **pattern variable** `data` is automatically cast to `Integer`  and assigns it to the variable `data` and scoped inside the `if` block.
* This reduces boilerplate and eliminates potential `ClassCastException`.

***

#### 5.1 Pattern Variables and Expressions

* Pattern variables can be used **directly in the condition**:

```java
void printIntegersGreaterThan5(Number number) {
    if (number instanceof Integer data && data.compareTo(5) > 0)
        System.out.print(data);
}
```

* This filters and uses `data` only if it passes both the type and value checks.

***

#### 5.2 Subtypes Requirement

* The **pattern variable type must be a strict subtype** of the tested reference type.
* Example:

```java
Integer value = 123;
if (value instanceof Integer) {}          // Valid
if (value instanceof Integer data) {}     // ❌ DOES NOT COMPILE
```

* Pattern matching forbids the pattern variable to be the same type as the tested variable, enforcing stricter rules for clarity.

***

#### 5.3 Flow Scoping

* Pattern variables have a special scope called **flow scoping**.
* The variable `data` is **only in scope** where the compiler can guarantee the test passed.
* Examples:

```java
void printIntegerTwice(Number number) {
    if (number instanceof Integer data)
        System.out.print(data.intValue());
    System.out.print(data.intValue()); // ❌ DOES NOT COMPILE: data out of scope here
}
```

* However, with a guard return, `data` remains in scope after the if:

```java
void printOnlyIntegers(Number number) {
    if (!(number instanceof Integer data))
        return;
    System.out.print(data.intValue()); // ✅ data in scope here
}
```

* The compiler understands that after the `return`, `number` must be an `Integer`, so `data` is safe to use.

***

#### Flow Scoping with else

Equivalent logic with `else` clarifies scope:

```java
void printOnlyIntegers(Number number) {
    if (!(number instanceof Integer data))
        return;
    else
        System.out.print(data.intValue());
}
```

Or inverted:

```java
void printOnlyIntegers(Number number) {
    if (number instanceof Integer data)
        System.out.print(data.intValue());
    else
        return;
}
```

***

## Summary

* Decision-making statements (`if`, `else`, and pattern matching) are fundamental for controlling program flow dynamically.
* Use blocks `{}` consistently for clarity and to avoid bugs.
* The condition inside `if` **must** be boolean, never integers or other types.
* Pattern matching in `instanceof` (Java 16+) significantly reduces boilerplate by combining type check and cast, scoped by flow analysis.
* Understand the scope and lifecycle of pattern variables to avoid compile errors.
* Always carefully read control flow and brace usage to avoid common pitfalls on exams.

```
 if(value instanceof List) {}
 if(value instanceof List data) {}
```



#### Flow Scoping

The compiler applies flow scoping when working with pattern matching. **Flow scoping**&#x20;means the variable is only in scope when the compiler can definitively determine its type.

```
void printIntegerTwice(Number number) {
 if (number instanceof Integer data)
 System.out.print(data.intValue());
 System.out.print(data.intValue()); // DOES NOT COMPILE
}


// The compiler was able to determine that data was in scope only when number is an Integer.
void printOnlyIntegers(Number number) { 
 if (!(number instanceof Integer data))
 return;
 System.out.print(data.intValue());
}
```
