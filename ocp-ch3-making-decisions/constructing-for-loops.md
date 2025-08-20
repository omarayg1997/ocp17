# Constructing for Loops

## 🔄 Constructing for Loops

***

### 🔍 Pre-topic Conceptual Explanation: Why For Loops?

Loops are fundamental for automating repetitive tasks in programming. While **while** and **do/while** loops are versatile, some common repetitive tasks occur so frequently that Java provides a specialized loop structure that is concise and expressive: the **for loop**.

Imagine you want to print a sequence of numbers or iterate over a collection. Writing this with `while` loops requires multiple lines to manage initialization, condition checking, and updates, leading to verbose and error-prone code. The **for loop** packages these elements together in a single, elegant statement that increases readability and reduces boilerplate.

**Analogy:**\
Think of the for loop as a pre-programmed robot with a built-in checklist:

* First, set things up (initialization).
* Then, check if it should continue (condition).
* Finally, update its progress (increment/decrement).\
  This cycle repeats until told to stop — all efficiently packed into one instruction line.

***

## 1️⃣ The for Loop

<figure><img src="../.gitbook/assets/image (97).png" alt=""><figcaption></figcaption></figure>

***

#### ⚙️ Syntax and Structure

```java
for (initialization; booleanExpression; updateStatement) {
    // loop body
}
```

* **Initialization:** Runs once before the loop starts, typically declaring and initializing loop control variables.
* **Boolean Expression:** Evaluated before every iteration; if `true`, the loop body runs; if `false`, loop exits.
* **Update Statement:** Executes after each iteration, commonly increments or decrements loop variables.

***

#### 💡 Why Use the for Loop?

* **Compactness:** Combines loop control logic in one place.
* **Scoping:** Variables declared in initialization exist only within the loop.
* **Clarity:** Easier to understand loop flow at a glance compared to separate `while` parts.

***

#### 🔎 Example: Basic For Loop Printing 0 to 4

```java
for (int i = 0; i < 5; i++) {
    System.out.print(i + " ");
}
// Output: 0 1 2 3 4 
```

**How it works:**

* `int i = 0` initializes `i`.
* The condition `i < 5` is checked before each iteration.
* Loop body prints `i`.
* After each iteration, `i++` increments `i`.
* When `i` reaches 5, the loop stops.

***

#### ⚠️ Exam-Relevant Scope Rule

Variables declared in the initialization block are **only accessible within the for loop**:

```java
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}
System.out.println(i);  // DOES NOT COMPILE
```

* Declaring `i` outside the loop allows using it after the loop:

```java
int i;
for (i = 0; i < 10; i++) {
    System.out.println(i);
}
System.out.println(i);  // Compiles and prints 10
```

***

## 1.1️⃣ Printing Elements in Reverse

***

Reversing iteration is a common use case and slightly trickier than counting up.

***

#### 🔎 Example: Printing 4 3 2 1 0

```java
for (int counter = 4; counter >= 0; counter--) {
    System.out.print(counter + " ");
}
// Output: 4 3 2 1 0
```

***

#### 🔍 Key Nuances

* Start at 4, not 5 (to avoid printing 5).
* Termination condition uses `>= 0` (not just `> 0`) to include zero.
* Decrement operator `counter--` reduces the counter each loop.

***

#### ⚠️ Exam Tip

**Decrementing loops are often used on the exam to test your understanding.** Pay special attention to:

* Initial value of the loop variable.
* Loop continuation condition (strict `>`, `>=`, or others).
* Whether the update increments or decrements the variable.

***

## 1.2️⃣ Working with for Loops: Variations & Edge Cases

***

#### 🔄 1. Infinite Loop with for

```java
for (;;) {
    System.out.println("Hello World");
}
```

* All three sections (initialization, condition, update) are optional.
* Omitting the condition defaults to `true`, creating an infinite loop.
* Semicolons are mandatory.

***

#### 🔄 2. Multiple Variables in Initialization and Update

```java
int x = 0;
for (long y = 0, z = 4; x < 5 && y < 10; x++, y++) {
    System.out.print(y + " ");
}
System.out.print(x);
// Output: 0 1 2 3 4 5
```

* You can declare multiple variables of the same type in the initialization section, separated by commas.
* The boolean expression can involve multiple conditions.
* Multiple variables can be updated in the update section.
* Variables declared **outside** the loop (like `x`) can be used after the loop.

***

#### 🔄 3. Redeclaring Variables (Does Not Compile)

```java
int x = 0;
for (int x = 4; x < 5; x++)  // DOES NOT COMPILE
    System.out.print(x + " ");
```

* Variables cannot be redeclared in the for loop if already declared outside.
* Fix by removing type declaration in the for loop:

```java
int x = 0;
for (x = 0; x < 5; x++)
    System.out.print(x + " ");
```

***

#### 🔄 4. Incompatible Data Types in Initialization (Does Not Compile)

```java
int x = 0;
for (long y = 0, int z = 4; x < 5; x++)  // DOES NOT COMPILE
    System.out.print(y + " ");
```

* All variables declared in the initialization section must be of the **same type**.
* Mixing types (long and int here) causes compile error.

***

#### 🔄 5. Using Loop Variables Outside Loop (Does Not Compile)

```java
for (long y = 0, x = 4; x < 5 && y < 10; x++, y++)
    System.out.print(y + " ");
System.out.print(x);  // DOES NOT COMPILE
```

* Variables declared in the initialization section have **loop scope only**.
* Using them outside the loop causes a compile error.

***

#### ⚠️ Coding Best Practice: Avoid Modifying Loop Variables Inside Body

```java
for (int i = 0; i < 10; i++)
    i = 0;  // Poor practice, unpredictable behavior

for (int j = 1; j < 10; j++)
    j++;    // Also poor practice, complicates flow
```

* Modifying loop variables inside the loop body can lead to confusing and hard-to-debug code.
* Keep updates in the for loop update statement.

***

## 2️⃣ The for-each Loop

<figure><img src="../.gitbook/assets/image (98).png" alt=""><figcaption></figcaption></figure>

***

#### ⚙️ Purpose and Motivation

* Designed for iterating **over arrays and collections** with minimal boilerplate.
* Removes manual index tracking and bounds checking.
* Cleaner, more readable code when you just need to access each element.

***

#### ⚙️ Syntax and Structure

```java
for (datatype item : collection) {
    // Use item
}
```

* `datatype` matches the element type of the array or collection.
* `item` is a local variable assigned to each element on every iteration.
* `collection` is either an array or an object implementing `Iterable`.

***

#### 💡 What can appear on the right side?

* Built-in Java arrays.
* Objects implementing `java.lang.Iterable` (e.g., `List`, `Set`).
* **Not supported:** `Map` directly (though you can iterate over `Map.keySet()` or `Map.values()` which are collections).

***

#### 🔎 Example: Iterating Over Array of Strings

Traditional for loop:

```java
public void printNames(String[] names) {
    for (int counter = 0; counter < names.length; counter++)
        System.out.println(names[counter]);
}
```

Equivalent for-each loop:

```java
public void printNames(String[] names) {
    for (var name : names)
        System.out.println(name);
}
```

***

#### 🔎 Example: Iterating Over List

```java
public void printNames(List<String> names) {
    for (var name : names)
        System.out.println(name);
}
```

* Cleaner code without manual index.
* `var` can be used to infer the type (Java 10+).

***

#### ⚠️ Type Compatibility and Compilation Errors

```java
String birds = "Jay";
for (String bird : birds)  // DOES NOT COMPILE
    System.out.print(bird + " ");
```

* `String` is **not** an array or `Iterable`, so cannot be used in a for-each loop.

```java
String[] sloths = new String[3];
for (int sloth : sloths)  // DOES NOT COMPILE
    System.out.print(sloth + " ");
```

* Types must match. The array is `String[]` but loop variable is `int`.
* The loop variable type must be compatible with the array or collection element type.

***

## ⚖️ Summary Table: for vs for-each Loop

| Feature                   | for Loop                                  | for-each Loop                        |
| ------------------------- | ----------------------------------------- | ------------------------------------ |
| Use case                  | General repetition with index and control | Iterating over arrays or collections |
| Syntax complexity         | Initialization, condition, update needed  | Simple: variable and collection only |
| Variable scope            | Loop control variable scoped inside loop  | Loop variable scoped inside loop     |
| Supports modifying index  | Yes                                       | No (no index variable)               |
| Supports infinite loops   | Yes                                       | No                                   |
| Applicable to collections | No (needs manual iteration)               | Yes, for `Iterable` and arrays       |

***

## 📝 Exam Key Points to Remember

* Understand the components of a basic for loop and their order: initialization, condition, update.
* Know variable scoping rules: variables declared in the for loop cannot be used outside.
* Recognize common errors: redeclaring variables, mixing types in initialization, using loop variables outside the loop.
* Know how to write and read loops counting forwards and backwards, paying attention to boundaries and conditions.
* Use for-each loops for cleaner iteration over arrays and collections that implement `Iterable`.
* Know what can and cannot be used in a for-each loop.
* Avoid modifying loop variables inside the loop body for clean, predictable code.
* Understand infinite for loops via empty conditions `for(;;)`.
