# 🔧 JVM Runtime Data Areas

## JVM Runtime Data Areas (Memory Model Overview):

When a Java program runs, the **JVM creates several memory areas**, some shared across threads and others private per thread. These areas are essential for class loading, method execution, object storage, and native operations.

### 🧠 1. Method Area (Shared Among Threads)

**Definition**:\
A _shared memory area_ that stores class-level metadata and information. There's **only one Method Area per JVM**.

**Stored Items**:

* Class structure (per loaded `.class` file):
  * Fully qualified class name
  * Class loader reference
  * Superclass info
  * Interfaces implemented
* **Runtime Constant Pool** (resolves symbolic references to actual memory addresses)
* Field metadata:
  * Names, types, access modifiers, attributes
* Method metadata:
  * Method names, return types, parameter types, access modifiers
  * Method code:
    * Bytecode
    * Operand stack size
    * Local variable table
    * Exception handling table

**Thread Safety**:\
Must be synchronized since it's accessed by multiple threads.

**Note**:\
This is the logical part; physically it may be part of the heap or metaspace (post-Java 8).

**Example:**

```
 public class Example {
    static int counter = 0; // stored in Method Area

    public static void staticMethod() {
        System.out.println("Hello from static method"); // method bytecode stored here
    }
}
```

🧠 **Explanation**:

* The `Example` class metadata and `staticMethod()` bytecode go to the **Method Area**.
* The static field `counter` also resides in the Method Area.



### 🧱 2. Heap Area (Shared Among Threads)

**Definition**:\
The runtime memory area for all **objects**, **arrays**, and their **instance variables**.

**Key Points**:

* **All class instances** and **arrays** live here.
* GC (Garbage Collection) runs on this space.
* Also shared between all threads.
* Not inherently thread-safe → synchronization needed in multithreaded access.

**Example:**

```
public class Person {
    String name;

    Person(String name) {
        this.name = name;
    }

    public static void main(String[] args) {
        Person p = new Person("Alice"); // this object goes to Heap
    }
}
```

🧠 **Explanation**:

* The `Person` object (`p`) and its `name` ("Alice") are stored in the **Heap**.
* Every time you use `new`, an object is created in the Heap.



### 🪜 3. Java Stack Area (One Per Thread)

**Definition**:\
Each Java thread gets its **own stack**, which stores method frames during execution.

**Structure**: Each **stack frame** includes:

1. **Local Variable Array**:
   * Index-based array for parameters and local variables.
   * Index `0`: reference to the current object (`this` for instance methods).
   * Next: method parameters, followed by local variables.
2. **Operand Stack**:
   * Used during method execution for intermediate computation.
   * Instructions push/pop data here.
   * Size determined at compile time.
3. **Frame Data / Constant Pool Reference**:
   * Symbolic info, including method info, exception handler table, etc.

**Lifecycle**:

* A frame is created when a method is invoked and removed when it returns.
* Frames are added/popped in LIFO order.

**Errors**:

* `StackOverflowError`: stack too deep (e.g., recursion).
* `OutOfMemoryError`: insufficient memory for new frames.

**Example:**

```
public class Calculator {
    public int add(int a, int b) {
        int result = a + b; // stored in local variables
        return result;
    }

    public static void main(String[] args) {
        Calculator c = new Calculator();
        int sum = c.add(10, 20); // method frame created on Stack
    }
}
```

🧠 **Explanation**:

* When `add(10, 20)` is called:
  * A **stack frame** is created.
  * `a`, `b`, and `result` are stored in the **Local Variable Array** of that frame.
* After the method returns, its frame is **popped** from the Stack.



### 📍 4. PC Register (Program Counter — One Per Thread)

**Definition**:\
Each thread has its own **Program Counter Register**, which **holds the memory address of the current instruction** in the method being executed.

**Behavior**:

* Points to the next bytecode instruction.
* If the thread is executing a **native method**, PC is undefined.

**Example:**

```
public class Loop {
    public static void main(String[] args) {
        for (int i = 0; i < 3; i++) {
            System.out.println("Step " + i); // PC points to each instruction
        }
    }
}
```

🧠 **Explanation**:

* For each iteration of the loop, the **PC Register** holds the address of the current instruction.
* As the loop progresses, the PC is updated to the next bytecode address.



### ⚙️ 5. Native Method Stack (One Per Thread)

**Definition**:\
Stores **native method calls** (methods written in languages like C/C++ via JNI).

**Function**:

* Works alongside the Java stack but is used only for native (non-Java) code.
* Also stores native local variables and return values.

```
public class NativeExample {
    static {
        System.loadLibrary("native-lib"); // Load native library
    }

    // native method implemented in C
    public native void sayHello();

    public static void main(String[] args) {
        new NativeExample().sayHello(); // pushed onto Native Method Stack
    }
}
```

🧠 **Explanation**:

* When `sayHello()` is called, it uses the **Native Method Stack**.
* Native code is executed via JNI (Java Native Interface).



Notes:

* **Current instruction** means the **specific bytecode operation** currently being executed.
* **Current method** is the method in which that instruction resides.

🧠 **Example:**\
In a method `add()`, if you're currently executing `iadd` (integer addition bytecode), then:

* The **current instruction** is `iadd`.
* The **current method** is `add()`.

This is what the **PC Register** tracks: the memory address (instruction pointer) **inside** the currently running method.



**Java Native Interface (JNI)** is a **bridge** that allows Java code to **call or be called by** code written in other programming languages (especially C or C++).

```
public class NativeExample {
    public native void printMessage(); // Native method
    static {
        System.loadLibrary("nativeLib"); // Load C/C++ library
    }
}
```

The **Native Method Stack** is used **only when** a Java method calls a **native (non-Java)** method through **JNI**.

The **Stack Area** is used for **all normal Java method calls**.
