# Creating Threads with the Concurrency API

## 📘 Creating Threads with the Concurrency API

### 🧠 Pre-topic Conceptual Overview: Why Not Just Use Threads?

Multithreading with `Thread` objects is straightforward — but quickly becomes **messy** when managing many tasks, waiting for results, or handling errors. Think of it like manually managing people in a large office with post-it notes. It works for one or two tasks, but it doesn't scale.

👉 **Enter the Concurrency API**, a toolkit in `java.util.concurrent` that automates thread creation, scheduling, result retrieval, and pooling — turning chaotic thread handling into orderly task orchestration.

***

### 🧩 Introducing the Single-Thread Executor

#### ✅ Motivation

You often want to perform background tasks without manually starting and managing threads. The `ExecutorService` interface handles that for you.

#### 🔧 Creating a Single-Thread Executor

```java
javaCopyEditExecutorService service = Executors.newSingleThreadExecutor();
```

This creates an executor that uses **a single worker thread** to execute tasks **sequentially**, regardless of when they are submitted.

#### 🧪 Example

```java
javaCopyEditExecutorService service = Executors.newSingleThreadExecutor();
Runnable printInventory = () -> System.out.println("Printing inventory");
Runnable printRecords = () -> {
    for (int i = 0; i < 3; i++) System.out.println("Record " + i);
};
try {
    System.out.println("begin");
    service.execute(printInventory);
    service.execute(printRecords);
    service.execute(printInventory);
    System.out.println("end");
} finally {
    service.shutdown();
}
```

**Possible output (non-deterministic):**

```
pgsqlCopyEditbegin
Printing inventory
Record 0
Record 1
end
Record 2
Printing inventory
```

* The **main thread continues** without waiting.
* Tasks are **processed sequentially** by the executor thread.

***

### 🛑 Shutting Down a Thread Executor

<figure><img src="../.gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>

#### 💡 Why Shutdown?

An executor starts a **non-daemon** thread. If not shut down, the app may **never terminate**.

#### 🔽 Shutdown Lifecycle

| Phase         | Accepts New Tasks? | isShutdown | isTerminated |
| ------------- | ------------------ | ---------- | ------------ |
| Active        | ✅ Yes              | false      | false        |
| Shutting Down | ❌ No               | true       | false        |
| Terminated    | ❌ No               | true       | true         |

#### 🧨 Methods

* `shutdown()`\
  → Rejects new tasks, allows current tasks to complete
* `shutdownNow()`\
  → Attempts to cancel all running and queued tasks (not guaranteed)

#### 🔥 Exam Tip

Calling `shutdown()` **doesn't stop current tasks**, only prevents new ones.

***

### 📤 Submitting Tasks

#### 1. `execute(Runnable)` → Fire-and-forget

```java
javaCopyEditservice.execute(() -> System.out.println("Task running"));
```

* No result tracking
* No error handling

#### 2. `submit(...)` → Returns a `Future` 🎯

```java
javaCopyEditFuture<?> f = service.submit(() -> System.out.println("Hello"));
```

* Works with both `Runnable` and `Callable`
* Allows you to **track task status**
* Preferred over `execute()` even when result isn't needed

| Method Signature      | Description         |
| --------------------- | ------------------- |
| `submit(Runnable)`    | Returns `Future<?>` |
| `submit(Callable<T>)` | Returns `Future<T>` |
| `execute(Runnable)`   | Returns `void`      |

***

### ⏳ Waiting for Results

#### 1️⃣ Introducing Callable

```java
javaCopyEditCallable<Integer> task = () -> 42;
```

* Like `Runnable`, but:
  * **Returns a value**
  * **Can throw checked exceptions**

```java
javaCopyEditFuture<Integer> future = service.submit(task);
System.out.println(future.get());  // 42
```

#### 2️⃣ Future API

| Method                          | Description                                       |
| ------------------------------- | ------------------------------------------------- |
| `get()`                         | Waits indefinitely for result                     |
| `get(timeout, unit)`            | Waits for given time or throws `TimeoutException` |
| `isDone()`                      | True if completed or cancelled                    |
| `isCancelled()`                 | True if task was cancelled                        |
| `cancel(mayInterruptIfRunning)` | Attempts to cancel                                |

#### 🧪 Example: Waiting with Timeout

```java
javaCopyEditFuture<?> result = service.submit(() -> {
    for (int i = 0; i < 1_000_000; i++) counter++;
});
result.get(10, TimeUnit.SECONDS); // null for Runnable
```

* **Returns `null`** for `Runnable`
* **Blocks** until task is done or timeout occurs
* Use `TimeUnit.SECONDS`, `MINUTES`, etc.

***

#### 3️⃣ Waiting for All Tasks to Finish

Instead of polling multiple `Future`s, you can do:

```java
javaCopyEditservice.shutdown();
service.awaitTermination(1, TimeUnit.MINUTES);
if (service.isTerminated()) System.out.println("Finished!");
```

* `awaitTermination()` blocks until all tasks finish or time runs out
* Combine with `isTerminated()` to check status

***

### ⏰ Scheduling Tasks

#### ✅ Use Case: Run tasks in the **future** or **repeatedly**

```java
javaCopyEditScheduledExecutorService service = Executors.newSingleThreadScheduledExecutor();
```

#### ⏳ Methods (all return `ScheduledFuture`)

| Method                                    | Description                    |
| ----------------------------------------- | ------------------------------ |
| `schedule(Runnable, delay, unit)`         | Run once after delay           |
| `schedule(Callable, delay, unit)`         | Callable variant               |
| `scheduleAtFixedRate(..., period, ...)`   | Repeat at fixed intervals      |
| `scheduleWithFixedDelay(..., delay, ...)` | Repeat after previous finishes |

#### 🧪 Example

```java
javaCopyEditRunnable task = () -> System.out.println("Feeding animals");
service.schedule(task, 10, TimeUnit.SECONDS);
```

#### ⚠️ Be Careful:

* `scheduleAtFixedRate()` keeps submitting tasks even if previous ones haven’t finished
* `scheduleWithFixedDelay()` **waits until prior task finishes** before scheduling next

***

### 🚀 Increasing Concurrency with Pools

All earlier examples used only **one thread**. You can increase throughput with **thread pools**.

#### 🔧 Executor Factory Methods

| Method                        | Description                                |
| ----------------------------- | ------------------------------------------ |
| `newSingleThreadExecutor()`   | One thread, ordered                        |
| `newCachedThreadPool()`       | Unlimited threads (as needed), reuses idle |
| `newFixedThreadPool(int)`     | Fixed # of threads                         |
| `newScheduledThreadPool(int)` | For scheduling with multiple threads       |

#### 📌 Example

```java
javaCopyEditExecutorService pool = Executors.newFixedThreadPool(3);
pool.submit(() -> System.out.println("Task 1"));
pool.submit(() -> System.out.println("Task 2"));
```

* Can process tasks **in parallel** if multiple threads are available

***

### 📋 Summary

* Use the **Concurrency API** (`ExecutorService`, `Callable`, `Future`) to manage threads safely and efficiently
* Prefer `submit()` over `execute()` for result tracking
* Always **shutdown** your executor
* Use `Callable` for return values and exceptions
* Use `Future.get(timeout)` to avoid blocking forever
* Use **scheduled executors** for delayed or periodic tasks
* Use **thread pools** to handle multiple tasks concurrently
