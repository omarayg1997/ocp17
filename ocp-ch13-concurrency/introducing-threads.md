# Introducing Threads

## 🧵 Introducing Threads

***

### 🧠 Pre-topic Conceptual Overview

Think of a Java program as a kitchen where cooking happens. Each **task** (like boiling water or chopping veggies) is a **unit of work**. A **thread** is like a cook handling one task at a time. The **process** (your Java application) is the whole kitchen with shared utensils, tools, and ingredients (shared memory). Whether one cook (thread) does all the work or multiple cooks do their tasks simultaneously makes the difference between **single-threaded** and **multi-threaded** processes.

<figure><img src="../.gitbook/assets/image (45).png" alt=""><figcaption></figcaption></figure>

***

### ⚙️ Understanding Thread Concurrency

**Concurrency** allows multiple threads to work seemingly at the same time—even if there are fewer CPUs than threads.

#### 🔁 How Does Concurrency Work?

* The **thread scheduler** (part of the OS) decides which thread runs and for how long.
* If more threads exist than CPU cores, the scheduler alternates them—this is known as **context switching**.
* **Context switch**: Saving the state of a paused thread and loading another’s—comes with overhead.

#### 📊 Thread Priorities

* Java threads can have **priority values** (integers).
* Higher-priority threads are more likely to be selected by the scheduler, but **execution order is never guaranteed**.

***

### 🧵 Creating a Thread

The most common way to define tasks is by using the `Runnable` interface—a **functional interface**:

```java
javaCopyEdit@FunctionalInterface
public interface Runnable {
    void run();
}
```

#### ✅ Starting a Thread

```java
javaCopyEditnew Thread(() -> System.out.print("Hello")).start();
System.out.print("World");
```

* Output: Could be `HelloWorld` or `WorldHello` (non-deterministic).
* Why? Thread scheduling is unpredictable.

#### 📚 Example with Multiple Threads

```java
javaCopyEditRunnable printInventory = () -> System.out.println("Printing inventory");
Runnable printRecords = () -> {
    for (int i = 0; i < 3; i++) System.out.println("Printing record: " + i);
};

System.out.println("begin");
new Thread(printInventory).start();
new Thread(printRecords).start();
new Thread(printInventory).start();
System.out.println("end");
```

Possible Output:

```
arduinoCopyEditbegin
Printing record: 0
Printing inventory
end
...
```

#### ⚠️ Exam Warning: `run()` vs `start()`

```java
javaCopyEditnew Thread(printInventory).run();  // Runs in the current thread (no concurrency)
```

* `run()` just calls the method synchronously.
* Only `start()` begins a **new thread**.

***

### 👥 Distinguishing Thread Types

#### 🧑‍💻 User-Defined vs 👻 System Threads

* **User-defined threads**: Created by your code (e.g., in `main()`).
* **System threads**: Managed by JVM (e.g., garbage collection).

#### 🌙 Daemon Threads

* A **daemon thread** does not prevent the JVM from shutting down.
* If all remaining threads are daemons, the JVM exits.

```java
javaCopyEditThread t = new Thread(() -> pause());
t.setDaemon(true); // Thread may never print anything if main exits early
t.start();
```

📌 By default, **user-defined threads are not daemons**.

***

### 🔁 Managing a Thread’s Life Cycle

<figure><img src="../.gitbook/assets/image (46).png" alt=""><figcaption></figcaption></figure>

Every thread in Java transitions through **six states** (use `thread.getState()`):

```
scssCopyEditNEW → RUNNABLE → (BLOCKED / WAITING / TIMED_WAITING) → TERMINATED
```

#### 🚦 State Transitions

| State          | Description                                  | Trigger                 |
| -------------- | -------------------------------------------- | ----------------------- |
| NEW            | Thread created but not started               | Constructor             |
| RUNNABLE       | Ready to run or currently running            | `start()`               |
| BLOCKED        | Waiting to enter a synchronized block        | Acquiring monitor       |
| WAITING        | Waiting indefinitely (e.g., `join()`)        | `wait()`, `join()`      |
| TIMED\_WAITING | Waiting for specified time (e.g., `sleep()`) | `Thread.sleep(ms)`      |
| TERMINATED     | Finished execution or uncaught exception     | End of `run()` or error |

📌 You don’t need to memorize all transitions, but you must recognize **RUNNABLE ≠ running**, and understand **waiting vs sleeping**.

***

### ⏳ Polling with Sleep

Polling is when one thread **repeatedly checks** if another task is complete.

#### ❌ Bad Polling (Burns CPU)

```java
javaCopyEditwhile(counter < 1_000_000) {
    System.out.println("Not reached yet");
}
```

* Spins without delay—wastes CPU.

#### ✅ Improved with `Thread.sleep()`

```java
javaCopyEditwhile(counter < 1_000_000) {
    System.out.println("Not reached yet");
    Thread.sleep(1000); // Pauses 1 second
}
```

* Thread enters **TIMED\_WAITING**, freeing CPU time.

***

### ⛔ Interrupting a Thread

Instead of relying on polling, threads can notify others when they're done.

```java
javaCopyEditThread mainThread = Thread.currentThread();
new Thread(() -> {
    for (int i = 0; i < 1_000_000; i++) counter++;
    mainThread.interrupt(); // Interrupt the main thread
}).start();
```

* If the main thread is in `sleep()`, calling `interrupt()` throws an `InterruptedException`.
* Output:

```
makefileCopyEditNot reached yet
Interrupted!
Reached: 1000000
```

#### 🧠 Notes on `interrupt()`

* Works only if the thread is in `WAITING` or `TIMED_WAITING`.
* No effect on a RUNNABLE thread unless it checks `Thread.isInterrupted()`.

***

### 📌 Summary

* A **thread** is the smallest unit of execution in a **process**.
* Java threads share memory within a process and are scheduled by the **OS scheduler**.
* Use `Runnable` and `Thread` to create tasks and run them asynchronously.
* Always use `start()` to run a thread; calling `run()` runs it on the current thread.
* Threads can be:
  * **User threads** (you create them),
  * **System threads** (JVM-created),
  * **Daemon threads** (don’t block JVM shutdown).
* Threads move through 6 lifecycle states.
* Use `Thread.sleep()` to reduce CPU usage during polling.
* Prefer **interrupting** threads to avoid wasteful polling.
* Shared state between threads (like a counter) can lead to issues—we'll address those in thread safety.
