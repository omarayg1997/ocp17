# 🔧 Execution Engine (EE)

The **Execution Engine** is the core part of the JVM responsible for **executing the bytecode** that has been loaded, linked, and initialized. Once the `.class` files are prepared and ready, the Execution Engine starts executing their instructions.

It does **not execute Java code directly**, but **Java bytecode**, which gets converted into **native machine code** either:

* **Line-by-line (via Interpreter)**, or
* **By compiling blocks of bytecode into native code (via JIT Compiler)**

#### 🧩 Components of the Execution Engine

#### 3.1) 🗣️ **Interpreter**

* **Function**: Reads and executes bytecode **line-by-line**, without converting it to native code.
* **Pros**:
  * Faster startup time (no compilation).
  * Simple and quick for **short-lived code**.
* **Cons**:
  * Slower execution over time since every method call is **interpreted repeatedly**.
* **Use Case**: Ideal for code that's executed infrequently or only once.

📌 Example:

```
public void printHello() {
    System.out.println("Hello");
}
```

If this method is called only once, the interpreter just runs the bytecode once without compiling it.



#### 3.2) 🚀 **Just-In-Time (JIT) Compiler**

* **Function**: Converts bytecode into **native machine code** **on the fly**, during execution.
* **Stored**: Native code is **cached** so the next time the method is called, it runs much faster.
* **Pros**:
  * Greatly improves performance for **frequently called methods**.
* **Cons**:
  * Initial overhead of compilation.
  * Cache uses memory, so JVM must decide **wisely** what to compile.

***

#### 📊 Adaptive Optimization (Hotspot Compilation)

JIT uses **profiling** to determine what to compile:

* JVM monitors which **methods** or **code blocks** are executed repeatedly (called **hotspots**).
* Once a threshold is reached, it compiles them into native code.
* If a method **stops being a hotspot**, JVM can discard compiled native code to **save memory** and revert to interpretation.

✅ Example:

```
for (int i = 0; i < 100000; i++) {
    calculateSum();
}
```

* The `calculateSum()` method becomes a **hotspot** due to repetition.
* The **JIT compiler** will compile it into native code for faster execution.



#### 🔧 JIT Compiler Internals (Steps)

| Step | Component                       | Role                                                          |
| ---- | ------------------------------- | ------------------------------------------------------------- |
| 1    | **Intermediate Code Generator** | Converts bytecode to intermediate form                        |
| 2    | **Code Optimizer**              | Performs optimizations like loop unrolling, method inlining   |
| 3    | **Target Code Generator**       | Converts optimized intermediate code into native machine code |
| 4    | **Profiler**                    | Monitors execution and identifies hotspots                    |

#### 🔁 Summary: Interpreter vs. JIT

| Feature          | Interpreter      | JIT Compiler               |
| ---------------- | ---------------- | -------------------------- |
| Execution        | Line-by-line     | Full method/block compiled |
| Speed            | Slower           | Faster                     |
| Compilation Time | None             | Yes, but cached            |
| Ideal For        | Short-lived code | Frequently used code       |
| Memory Usage     | Low              | Higher (due to cache)      |
