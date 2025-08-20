# 🔄 Full Java Program Lifecycle with Precise JVM Stages

```
public class HelloWorld {

    static String greeting = "Hello, JVM Lifecycle!";

    public static void main(String[] args) {
        sayHello();
    }

    public static void sayHello() {
        System.out.println(greeting);
    }
}
```

#### 🧾 1. **Compilation (javac)**

* **Command**: `javac HelloWorld.java`
* **Output**: `HelloWorld.class` (bytecode)
* **Details**:
  * The compiler converts all methods (`main`, `sayHello`) and variables (`greeting`) to **bytecode**.
  * This bytecode contains instructions in a platform-independent format for the **JVM**.

#### 2. **Class Loading (ClassLoader Subsystem)**

When you run:

```
java HelloWorld
```

JVM loads `HelloWorld.class` into memory using the **ClassLoader subsystem**, in three main phases:

**🔹 a) Loading**

* Loads the `.class` file into JVM memory.

**🔹 b) Linking**

Occurs in 3 sub-steps:

| Step        | What Happens                                                                                    | From Code Example                                                                                                                                                                                                                                      |
| ----------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Verify**  | Bytecode is checked for validity, type safety, and security.                                    | `main()` and `sayHello()` signatures are validated.                                                                                                                                                                                                    |
| **Prepare** | JVM allocates memory for class-level variables (**static** fields), and assigns default values. | `static String greeting = null;` ← default value at this point                                                                                                                                                                                         |
| **Resolve** | Symbolic references are replaced with actual memory references.                                 | <p><code>System.out.println()</code> is linked to the real method in the <code>java.io.PrintStream</code> class, </p><p>If the <code>System</code> class is not already loaded, the JVM <strong>loads</strong> it during the linking phase.</p><p></p> |

**🔹 c) Initialization**

* Actual values are assigned to static fields.
* JVM runs the `<clinit>` method (static initializer block).
*   Now:

    ```
    greeting = "Hello, JVM Lifecycle!";
    ```



#### 🧠 3. **Memory Allocation (Runtime Data Areas)**

JVM allocates memory in several areas:

| Memory Area             | Usage                                         | Related to Code                                                |
| ----------------------- | --------------------------------------------- | -------------------------------------------------------------- |
| **Method Area**         | Stores class metadata, static vars            | Class `HelloWorld`, method info, `greeting`                    |
| **Heap**                | Stores objects                                | String object `"Hello, JVM Lifecycle!"`                        |
| **Java Stack**          | Per-thread, holds stack frames (method calls) | `main()` frame → calls `sayHello()` frame                      |
| **PC Register**         | Stores current executing instruction          | Tracks which bytecode of `main()` is running                   |
| **Native Method Stack** | Used if JNI/native methods are called         | `System.out.println()` eventually calls native code internally |



#### ⚙️ 4. **Execution (Execution Engine)**

The **Execution Engine** executes the bytecode:

**🔸 a) Interpreter**

* At first, JVM interprets each bytecode instruction:
  * Push frame for `main()`
  * Call `sayHello()` → push new frame
  * `System.out.println(greeting);` → executes line by line

**🔸 b) JIT Compiler (Hotspot)**

* If `sayHello()` is called repeatedly (hot method):
  * Profiler detects it as a **hotspot**
  * JIT compiles it to native code
  * Native code is cached for faster repeated execution

_In this small example, JIT likely won’t trigger unless `sayHello()` is called in a loop._

**🔸 c) Native Method Stack / JNI**

* `System.out.println()` calls native methods for I/O
* JVM uses the **Native Method Stack** internally here



#### 🔚 5. **Method Return & Cleanup**

1. `sayHello()` finishes → stack frame is popped
2. `main()` finishes → stack frame is popped
3. After program ends:
   * **Heap** may still have unused objects (like Strings)
   * **Garbage Collector (GC)** reclaims memory if needed



### 🧭 Full Lifecycle Recap (Step-by-Step with Code Mapping)

| Stage                     | JVM Action                                 | Java Code Reference                     |
| ------------------------- | ------------------------------------------ | --------------------------------------- |
| **1. Compile**            | Bytecode generated                         | `javac HelloWorld.java`                 |
| **2. Load**               | Class loaded into JVM                      | `HelloWorld.class`                      |
| **3. Link → Prepare**     | `static String greeting = null;`           | Allocates for static field with default |
| **4. Link → Resolve**     | Resolve `System.out.println` call          | Linked to `java.io.PrintStream.println` |
| **5. Initialize**         | `greeting = "Hello, JVM Lifecycle!"`       | Static value assigned                   |
| **6. Runtime Memory**     | Stack for `main()`, `sayHello()`           | Frames pushed for each method           |
| **7. Execute**            | Run interpreted (or JIT compiled) bytecode | Executes `System.out.println()`         |
| **8. Native Stack (JNI)** | `println()` calls native I/O               | Uses native method stack                |
| **9. Cleanup**            | Frames popped, GC reclaims heap            | Program terminates                      |
