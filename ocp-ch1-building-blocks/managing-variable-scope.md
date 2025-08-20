# Managing Variable Scope

## 📦 Managing Variable Scope

> **🧠 Conceptual Motivation:**\
> Think of variable scope like access to a room in a house. You can only use (access) a variable if you’re “in the room” where it’s defined. Different variables live in different “rooms” (code blocks), and the size of the room determines how long and where the variable is accessible. Managing scope carefully avoids confusion, name clashes, and bugs, and it’s a fundamental concept in writing clean, maintainable Java code.

***

### 🔒 Limiting Scope

#### What is Scope?

* The **scope** of a variable is the **region of the code where the variable is accessible**.
* Variables declared inside a block (`{ ... }`) are **only accessible within that block**.
* Method parameters have scope for the **entire method body**.
* Local variables declared inside a method or block have smaller scopes.

#### Example: Local Scope Within Method Blocks

```java
public void eatIfHungry(boolean hungry) {
    if (hungry) {
        int bitesOfCheese = 1;  // bitesOfCheese scoped only inside if-block
    }
    System.out.println(bitesOfCheese); // ❌ DOES NOT COMPILE
}
```

* `hungry` has method-wide scope.
* `bitesOfCheese` only exists within the `if` block.
* Attempting to access `bitesOfCheese` outside the block causes a compile-time error.

#### Nested Blocks and Scope Hierarchy

* Inner blocks can access variables from outer blocks.
* Outer blocks **cannot** access variables declared in inner blocks.

```java
public void eatIfHungry(boolean hungry) {
    if (hungry) {
        int bitesOfCheese = 1;
        {
            var teenyBit = true;
            System.out.println(bitesOfCheese);  // ✅ Accessible
        }
    }
    System.out.println(teenyBit); // ❌ DOES NOT COMPILE
}
```

* `teenyBit` only exists inside the inner `{}` block.
* `bitesOfCheese` is accessible inside inner block because it’s declared in the outer block.
* Outside the blocks, `teenyBit` is unknown.

***

### 🔎 Tracing Scope

Understanding scope requires identifying **code blocks** and tracking when variables enter and leave scope.

#### Example: Multiple Blocks

```java
public void eatMore(boolean hungry, int amountOfFood) {
    int roomInBelly = 5;
    if (hungry) {
        var timeToEat = true;
        while (amountOfFood > 0) {
            int amountEaten = 2;
            roomInBelly -= amountEaten;
            amountOfFood -= amountEaten;
        }
    }
    System.out.println(amountOfFood);
}
```

#### Step 1: Identify Blocks and Their Boundaries

| Block  | Start Line | End Line |
| ------ | ---------- | -------- |
| Method | 11         | 22       |
| if     | 13         | 20       |
| while  | 15         | 19       |

#### Step 2: Determine Variable Scope

| Variable       | Declared At  | Scope Range (Lines) | Notes                         |
| -------------- | ------------ | ------------------- | ----------------------------- |
| `hungry`       | Method param | 11 – 22             | Method parameter, full method |
| `amountOfFood` | Method param | 11 – 22             | Method parameter, full method |
| `roomInBelly`  | 12           | 12 – 22             | Local variable in method      |
| `timeToEat`    | 14           | 14 – 20             | Local variable in if block    |
| `amountEaten`  | 16           | 16 – 19             | Local variable in while block |

#### Summary:

* Variables declared in inner blocks are only accessible inside those blocks.
* Variables declared in outer blocks are accessible inside nested inner blocks.
* Method parameters have the largest scope inside the method.

***

### 🏛 Applying Scope to Classes

#### Instance Variables (Fields)

* Declared at class level (outside methods).
* Scope: **from declaration until the object is eligible for garbage collection**.
* Each object instance has its own copy.

#### Class Variables (Static Fields)

* Declared with `static` keyword.
* Scope: **from declaration until the program terminates**.
* Shared among all instances of the class.

#### Local Variables

* Scope limited to the block/method where declared.
* Lost when the block ends.

#### Example: Mixed Variable Scopes in a Class

```java
public class Mouse {
    final static int MAX_LENGTH = 5;  // Class variable (static)
    int length;                       // Instance variable

    public void grow(int inches) {    // inches is local parameter
        if (length < MAX_LENGTH) {
            int newSize = length + inches; // local variable inside if-block
            length = newSize;
        }
    }
}
```

| Variable     | Type           | Scope                                  |
| ------------ | -------------- | -------------------------------------- |
| `MAX_LENGTH` | Class variable | From declaration until program ends    |
| `length`     | Instance var   | From declaration until object is GC’d  |
| `inches`     | Method param   | From method start until method ends    |
| `newSize`    | Local var      | From declaration until end of if-block |

***

### 📋 Reviewing Scope Rules

| Variable Type      | Scope                                                  |
| ------------------ | ------------------------------------------------------ |
| Local variables    | From declaration until end of the enclosing block      |
| Method parameters  | Entire body of the method                              |
| Instance variables | From declaration until the object is garbage collected |
| Class variables    | From declaration until the program terminates          |

***

### 🧾 Exam Tips on Variable Scope

* Local variables only exist within the block they are declared.
* Blocks are defined by braces `{ ... }`. Understand where each block begins and ends.
* Inner blocks can access variables declared in outer blocks; outer blocks cannot access inner block variables.
* Method parameters are accessible throughout the entire method.
* Instance and class variables are accessible across methods and last longer.
* Compiler errors often arise from using variables **outside their scope**.
* Always trace the **nearest enclosing block** to check variable accessibility.
* Be prepared for exam questions mixing multiple nested blocks and scopes to test understanding.

***

## Summary

Managing variable scope is foundational in Java programming. It ensures that variables exist only where they make sense, preventing accidental misuse and improving code clarity. The scope hierarchy — from local variables inside blocks, to method parameters, instance fields, and static fields — mirrors variable lifetime and visibility. Mastery of this topic is critical for writing clean, bug-free code and excelling in the OCP Java exam.
