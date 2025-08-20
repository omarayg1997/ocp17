# Writing Thread-Safe Code

### 🧠 Conceptual Introduction: Why Thread-Safety Matters

Imagine multiple zoo workers counting sheep at the same time. If they all read and update a shared counter (`sheepCount`) simultaneously without any coordination, they may overwrite each other’s work, leading to incorrect results.

This scenario illustrates the core problem of **thread-safety**—when multiple threads access and modify shared data simultaneously, it may lead to **race conditions**, **inconsistent state**, and unpredictable behavior.

***

### 📘 Understanding Thread-Safety

<figure><img src="../.gitbook/assets/image (48).png" alt=""><figcaption></figcaption></figure>

* **Thread-safety** ensures that shared resources are accessed and modified in a way that prevents data corruption or inconsistent state.
* **Race condition**: Occurs when two threads perform operations on the same variable, and the outcome depends on the timing of their execution.

#### 🐑 Example: SheepManager (Not Thread-Safe)

```java
javaCopyEditprivate int sheepCount = 0;

private void incrementAndReport() {
    System.out.print((++sheepCount) + " ");
}
```

```java
javaCopyEditExecutorService service = Executors.newFixedThreadPool(20);
for (int i = 0; i < 10; i++)
    service.submit(() -> manager.incrementAndReport());
```

**Output may vary**:

```
cppCopyEdit1 2 3 4 5 6 7 8 9 10 // or with duplicates or missing numbers
```

💡 Even though it looks correct, the `++sheepCount` is **not atomic** — it reads and writes separately. If two threads read the same value before either writes, they both increment and write the same number, losing one increment.

***

### 🔁 Accessing Data with `volatile`

* `volatile` ensures that reads/writes go directly to **main memory**, guaranteeing **visibility** of changes across threads.
* But it **does not make operations atomic**.
* Still **not thread-safe** for compound actions like `++sheepCount`.

```java
javaCopyEditprivate volatile int sheepCount = 0;
```

📌 Used **rarely** in real applications, but may appear on the exam.

***

### 💣 Protecting Data with Atomic Classes

<figure><img src="../.gitbook/assets/image (49).png" alt=""><figcaption></figcaption></figure>

Atomic operations guarantee that actions like incrementing a counter happen **as a single, uninterrupted step**.

#### ✅ Example with `AtomicInteger`

```java
javaCopyEditprivate AtomicInteger sheepCount = new AtomicInteger(0);

private void incrementAndReport() {
    System.out.print(sheepCount.incrementAndGet() + " ");
}
```

* All values from 1 to 10 are printed, though **order is still unpredictable**.
* Useful when you only need to protect a **single variable**.

#### 📚 Common Atomic Classes (java.util.concurrent.atomic)

| Class           | Description                    |
| --------------- | ------------------------------ |
| `AtomicBoolean` | Atomic operations on `boolean` |
| `AtomicInteger` | Atomic operations on `int`     |
| `AtomicLong`    | Atomic operations on `long`    |

#### 🔧 Common Atomic Methods

| Method              | Description        |
| ------------------- | ------------------ |
| `get()`             | Get current value  |
| `set(value)`        | Set to a new value |
| `incrementAndGet()` | Pre-increment      |
| `getAndIncrement()` | Post-increment     |
| `decrementAndGet()` | Pre-decrement      |
| `getAndDecrement()` | Post-decrement     |

***

### 🔐 Improving Access with `synchronized` Blocks

* `synchronized` allows **only one thread** at a time to execute a block of code.
* It uses a **monitor lock** — any `Object` can be used as a monitor.

```java
javaCopyEditsynchronized(manager) {
    // Critical section
}
```

#### 🔁 Example: Fixing SheepManager

```java
javaCopyEditprivate void incrementAndReport() {
    synchronized(this) {
        System.out.print((++sheepCount) + " ");
    }
}
```

🧠 All threads still run concurrently, but only **one can enter** the synchronized block at a time.

***

### 🔒 Synchronizing on Methods

Java allows adding `synchronized` directly to method declarations.

#### 🧪 Instance Method

```java
javaCopyEditsynchronized void sing() {
    System.out.print("La la la!");
}
```

Equivalent to:

```java
javaCopyEditvoid sing() {
    synchronized(this) {
        System.out.print("La la la!");
    }
}
```

#### 🧪 Static Method

```java
javaCopyEditstatic synchronized void dance() {
    System.out.print("Dance!");
}
```

Equivalent to:

```java
javaCopyEditstatic void dance() {
    synchronized(SheepManager.class) {
        System.out.print("Dance!");
    }
}
```

* Synchronizing static methods uses the **class object** as the monitor.

***

### 🤹‍♂️ Understanding the Lock Framework

#### 1️⃣ Applying a `ReentrantLock`

* More flexible than `synchronized`.
* Needs **explicit unlocking**, typically in a `try-finally`.

```java
javaCopyEditLock lock = new ReentrantLock();
try {
    lock.lock();
    // Critical section
} finally {
    lock.unlock();
}
```

* Use **ReentrantLock** when you need:
  * Timed access
  * Fairness
  * Try-and-fail access

#### 2️⃣ Attempting to Acquire a Lock

**🔍 `tryLock()`**

* Immediately returns `true` or `false` based on availability.

```java
javaCopyEditif (lock.tryLock()) {
    try {
        System.out.println("Got lock");
    } finally {
        lock.unlock();
    }
} else {
    System.out.println("Didn't get lock");
}
```

**⏱ `tryLock(timeout, TimeUnit)`**

* Waits up to a time limit for the lock.

```java
javaCopyEditif (lock.tryLock(10, TimeUnit.SECONDS)) {
    try {
        System.out.println("Entered protected code");
    } finally {
        lock.unlock();
    }
}
```

#### 3️⃣ Acquiring the Same Lock Twice

```java
javaCopyEditlock.tryLock();
lock.lock(); // Acquired twice
lock.unlock(); // Released only once — ❌ IllegalMonitorStateException
```

✅ You must call `unlock()` **once for each `lock()`**.

***

#### 4️⃣ Reviewing the Lock Framework

| Method                   | Description                            |
| ------------------------ | -------------------------------------- |
| `lock()`                 | Waits and acquires lock                |
| `unlock()`               | Releases lock                          |
| `tryLock()`              | Tries to acquire lock without blocking |
| `tryLock(timeout, unit)` | Waits for lock for specified duration  |

💡 `ReentrantLock` also supports:

* **Fairness** policy: ensures first-come-first-serve lock granting.
* **Interruptible waits** (not covered on exam).

***

### 🧱 Orchestrating Tasks with a `CyclicBarrier`

Used to **synchronize phases** among multiple threads.

#### 🦁 Zoo Example: Cleaning a Lion Pen

```java
javaCopyEditpublic void performTask(CyclicBarrier c1, CyclicBarrier c2) {
    removeLions();
    c1.await(); // Wait until all threads remove lions
    cleanPen();
    c2.await(); // Wait until all threads clean pen
    addLions();
}
```

* Each `CyclicBarrier` releases all threads **after a set number** of threads reach it.
* Can also run a **Runnable** after barrier is triggered.

```java
javaCopyEditCyclicBarrier c2 = new CyclicBarrier(4, () -> System.out.println("*** Pen Cleaned!"));
```

💡 Use `try/catch` for `InterruptedException` and `BrokenBarrierException`.

***

#### 🔁 Reusing `CyclicBarrier`

* After a barrier is broken (limit reached), it **resets** automatically.
* Can be used **again** for another round of synchronization.

```java
javaCopyEdit// With 15 threads and a limit of 5:
CyclicBarrier barrier = new CyclicBarrier(5);
// This barrier will be triggered 3 times.
```

***

### ✅ Summary: Best Practices for Thread-Safety

| Technique                | Use When                                     |
| ------------------------ | -------------------------------------------- |
| `volatile`               | For simple visibility (rarely used)          |
| Atomic classes           | Protecting single variable access            |
| `synchronized`           | Protecting a method or block                 |
| `Lock` (`ReentrantLock`) | Need try/fail access or fairness             |
| `CyclicBarrier`          | Need to coordinate between threads in phases |

***

### 📝 Exam Tips

* Atomic classes are **thread-safe**, but only for **single variables**.
* `++x` is **not thread-safe**, even with `volatile`.
* Always match `lock()` with `unlock()`, even when using `tryLock()`.
* `synchronized` instance methods lock on `this`; static methods lock on the `Class`.
* Know how `CyclicBarrier.await()` works — blocks until **all threads arrive**.
