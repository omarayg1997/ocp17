# Summary

## ✅ **Concurrency: Chapter Summary**

***

### 🧵 **Understanding Threads and Task Execution**

#### 🔹 **Creating and Running Threads**

* Define tasks using:
  * `Runnable` for simple logic (no return value)
  * `Callable<T>` for tasks that return a result
* Threads can be started with `new Thread(runnable).start()` or using executor services.

#### 🔹 **Managing Thread Lifecycle**

* Pause threads using `Thread.sleep(milliseconds)`
* Interrupt threads gracefully with `Thread.interrupt()` and check `Thread.isInterrupted()`

***

### 🛠️ **Using the Concurrency API**

#### 🔹 **ExecutorService Essentials**

* Simplifies thread management
* Submit tasks via:
  * `execute(Runnable)` (no result)
  * `submit(Callable<T>)` (returns `Future<T>`)
* Supports:
  * `newSingleThreadExecutor()`
  * `newFixedThreadPool(n)`
  * `newScheduledThreadPool(n)`

#### 🔹 **Shutting Down ExecutorService**

* Use `shutdown()` to stop accepting new tasks
* Use `awaitTermination()` to wait for tasks to complete

***

### 🔐 **Writing Thread-Safe Code**

#### 🔹 **Why Thread Safety Matters**

* Multiple threads accessing/modifying shared data can lead to corruption

#### 🔹 **Tools for Thread Safety**

* ✅ `AtomicInteger`, `AtomicReference`, etc. – lock-free, high-performance
* ✅ `synchronized` methods/blocks – ensures only one thread can execute at a time
* ✅ `Lock` and `ReentrantLock` – more flexible than `synchronized`
* ✅ `CyclicBarrier` – wait for multiple threads to reach a common point
* ✅ `volatile` – ensures visibility of shared data changes across threads

***

### 📦 **Using Concurrent Collections**

* Prevent `ConcurrentModificationException` in multithreaded contexts
* Common classes:
  * `ConcurrentHashMap`
  * `CopyOnWriteArrayList`
  * `CopyOnWriteArraySet`
* ✅ CopyOnWrite collections create a **new copy** on modification – good for **many reads, few writes**

***

### ⚠️ **Identifying Threading Problems**

#### 1️⃣ **Deadlock**

* Two or more threads wait **forever** for each other’s locks
* Solution: Lock ordering, try-locks

#### 2️⃣ **Starvation**

* A thread is **continuously denied** access to a resource due to high competition
* Solution: Use fair locks or thread priorities cautiously

#### 3️⃣ **Livelock**

* Threads actively react to each other but **make no progress**
* Think: polite people both stepping aside continuously

#### 4️⃣ **Race Conditions**

* Multiple threads **interleave in a way that leads to incorrect or unpredictable results**
* Solution: Synchronize shared access or use atomic classes

***

### 🚀 **Working with Parallel Streams**

#### 🔹 **Creating Parallel Streams**

*   Two options:

    ```java
    javaCopyEditlist.stream().parallel()
    list.parallelStream()
    ```

#### 🔹 **Benefits**

* Utilizes multiple cores
* Better performance for CPU-intensive or IO-blocking tasks

#### 🔹 **Caution**

* Order is **not guaranteed** (unless using `forEachOrdered`)
* Some operations (like `findAny`, `limit`, `skip`) can behave differently

***

### 🔄 **Parallel Reductions and Decompositions**

#### 1️⃣ **Reduce Operation**

*   Three-arg version recommended for parallel streams:

    ```java
    javaCopyEditreduce(identity, accumulator, combiner)
    ```
* Must be **associative**, **stateless**, and **non-interfering**

#### 2️⃣ **Collect Operation**

*   Also supports a **three-arg form**:

    ```java
    javaCopyEditcollect(supplier, accumulator, combiner)
    ```
* Use concurrent collections (like `ConcurrentSkipListSet`) to avoid issues

#### 3️⃣ **Collector Characteristics**

* To be a true parallel reduction, the collector must be:
  * `CONCURRENT`
  * `UNORDERED` or used on an unordered stream

```java
javaCopyEditCollectors.toConcurrentMap(...)
Collectors.groupingByConcurrent(...)
```

***

### ❌ **Avoiding Stateful Lambda Expressions**

#### ❗ Why Avoid Them?

* Lead to side effects and race conditions in parallel streams

#### ❌ Example (Stateful):

```java
javaCopyEditList<Integer> data = Collections.synchronizedList(new ArrayList<>());
stream.parallel().forEach(i -> data.add(i));
```

#### ✅ Recommended (Stateless):

```java
javaCopyEditstream.filter(i -> i % 2 == 0)
      .boxed()
      .collect(Collectors.toList());
```

***

### 📚 **What You Should Know for the Exam**

✅ How to create and manage threads using `Runnable`, `Callable`, and `ExecutorService`\
✅ When to use different thread-safe constructs (atomic classes, synchronized, locks)\
✅ Understand concurrency collections and their trade-offs\
✅ Recognize and describe **deadlock**, **starvation**, **livelock**, and **race conditions**\
✅ Understand how parallel streams work, especially:

* Creation methods
* Performance benefits and ordering trade-offs
* Proper use of `reduce()` and `collect()`
* Avoiding stateful operations
