# Writing while Loops

## 🌀 Writing while Loops

***

### 🔍 Pre-topic Conceptual Explanation: The Power and Purpose of Loops

In programming, performing repetitive tasks is extremely common: imagine printing numbers 1 to 100, processing records in a database, or simulating an action multiple times. Without loops, you would have to write repetitive code blocks manually, leading to long, hard-to-maintain programs.

**Loops** are control structures designed to execute a block of code repeatedly, making programs concise, readable, and flexible. Unlike a chain of `if-else` statements which can become cumbersome and inefficient, loops can automate repetitive tasks dynamically based on runtime conditions.

**Analogy:** Think of loops as a conveyor belt in a factory. Instead of manually placing the same part repeatedly, the conveyor belt keeps moving, allowing repeated actions efficiently until the task is complete.

***

## 1️⃣ The while Statement

<figure><img src="../.gitbook/assets/image (95).png" alt=""><figcaption></figcaption></figure>

***

#### ⚙️ Syntax and Structure

```java
while (booleanExpression) {
    // body: one or more statements
}
```

* The `while` keyword starts the loop.
* The **booleanExpression** is evaluated _before_ each iteration.
* If `true`, the body executes; if `false`, the loop terminates immediately.
* Curly braces `{}` are **required** when the body has multiple statements; optional for a single statement.

***

#### 💡 How it Works: Pre-test Loop

* The condition is checked _before_ executing the loop body.
* The body may execute **zero or more times**.
* If the condition is initially false, the body does not execute at all.

***

#### 🔎 Example: Counting Prices

```java
int counter = 0;
while (counter < 10) {
    double price = counter * 10;
    System.out.println(price);
    counter++;
}
```

* Prints multiples of 10 from 0 to 90.
* The variable `counter` changes on each iteration, moving towards termination.

***

#### 🔄 Practical Use: Modeling Actions with Conditions

```java
int roomInBelly = 5;

public void eatCheese(int bitesOfCheese) {
    while (bitesOfCheese > 0 && roomInBelly > 0) {
        bitesOfCheese--;
        roomInBelly--;
    }
    System.out.println(bitesOfCheese + " pieces of cheese left");
}
```

* The loop runs as long as _both_ conditions hold.
* Demonstrates **compound boolean conditions** for flexible termination.
* Shows state changes in multiple variables impacting loop continuation.

***

#### ⚠️ Exam-Relevant Rule: Zero or More Executions

```java
int full = 5;
while (full < 5) {
    System.out.println("Not full!");
    full++;
}
```

* The condition is false initially (`5 < 5` is false).
* **Loop body executes zero times.**
* Important to remember: `while` loops may not run at all if the condition is false initially.

***

## 2️⃣ The do/while Statement

<figure><img src="../.gitbook/assets/image (96).png" alt=""><figcaption></figcaption></figure>

***

#### ⚙️ Syntax and Structure

```java
do {
    // body statements
} while (booleanExpression);
```

* Executes the body **at least once** before testing the condition.
* The boolean condition is evaluated _after_ each iteration.
* The loop continues as long as the condition is true.
* **Semicolon** `;` is required after the closing `while(...)` line.

***

#### 💡 How it Works: Post-test Loop

* Guarantees **at least one execution** of the body.
* Useful when the body must run before the condition is checked.

***

#### 🔎 Example: Single Execution Guaranteed

```java
int lizard = 0;

do {
    lizard++;
} while (false);

System.out.println(lizard); // prints 1
```

* Even though the condition is false, body runs once.
* The `lizard` value increments before condition check.

***

## 3️⃣ Infinite Loops: The Danger Zone ⚠️

***

#### ❗ What is an Infinite Loop?

A loop that **never terminates** because its condition always evaluates to true. This can cause:

* Application freezing or crashing.
* Resource exhaustion (memory leaks, CPU hogging).
* Logical errors and data corruption.

***

#### 🔎 Example of an Infinite Loop

```java
int pen = 2;
int pigs = 5;

while (pen < 10)
    pigs++;  // pen is never changed → loop never ends
```

* The condition `(pen < 10)` always true.
* `pen` does not change inside the loop, so loop never terminates.

***

#### ✅ How to Avoid Infinite Loops

* Ensure **loop control variables change** in the loop body to progress toward termination.
* Use **increment/decrement** operations or other logic that will eventually make the condition false.
* Validate loop logic during development and testing.
* Remember, **loops without changing conditions or with unreachable exit criteria cause infinite loops**.

***

#### 🔄 Exam Tip: Analyze Loop Termination

* Always check if the loop variables or conditions change inside the loop.
* Beware of loops where variables are **never modified** or **condition can never be false**.
* Consider edge cases where loops might exit immediately or run forever.

***

## ⚖️ Summary Comparison: while vs do/while

| Feature                   | while                               | do/while                              |
| ------------------------- | ----------------------------------- | ------------------------------------- |
| Condition evaluation time | Before the loop body                | After the loop body                   |
| Minimum executions        | Zero                                | At least one                          |
| Use case                  | When zero or more iterations needed | When one or more iterations needed    |
| Syntax nuances            | No semicolon after closing brace    | Semicolon required after `while(...)` |

***

## ⚙️ Key Takeaways for the OCP Exam

* **while loop:** Pre-test loop, may run zero times, condition in parentheses required.
* **do/while loop:** Post-test loop, always runs once, semicolon required after `while(...)`.
* Loop body with multiple statements requires curly braces `{}`.
* Variables controlling the loop must be modified appropriately to avoid infinite loops.
* Compound boolean conditions control complex loop terminations.
* Infinite loops cause runtime problems; always ensure termination conditions can be met.

***

This chapter's content equips you with the core knowledge to use loops effectively and avoid common pitfalls, essential for both practical programming and OCP Java exam success.
