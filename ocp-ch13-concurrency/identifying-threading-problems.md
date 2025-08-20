# Identifying Threading Problems

### 🧠 Pre-topic Conceptual Analogy

Think of a busy zoo with animals, caretakers, and visitors all interacting. Some animals want food, others water. Workers must clean pens, and visitors register online. If two caretakers block each other at a narrow gate, or two visitors reserve the same seat online at the same time — **conflicts occur**.

Multithreaded programs work similarly: **threads compete for resources**, and if access isn’t coordinated carefully, you risk delays, errors, or system failure. These are known as **threading problems**.

Although the Java **Concurrency API** helps reduce such problems by handling complex interactions internally, **it doesn’t eliminate them**. Recognizing and managing threading issues is a vital skill for any Java developer — and essential for the OCP exam.

***

### 🧭 **Understanding Liveness**

**Liveness** refers to a program’s ability to **make progress** — that is, to complete tasks and respond in a **timely** way.

A **liveness problem** happens when a thread:

* **waits forever** (BLOCKED or WAITING),
* or **keeps trying** but never succeeds (REPEATED BLOCKING),\
  causing the system to stall or "freeze."

#### 🔺 Three Critical Liveness Problems to Know for the Exam:

***

#### 1️⃣ **Deadlock**

**❓What Is It?**

Two or more threads are **permanently blocked**, each waiting for the other to release a resource.

**🦊 Fox Analogy (Zoo Story)**

* Foxy grabs **food** and then wants **water**.
* Tails grabs **water** and then wants **food**.
* Neither gives up their current resource.
* Result? Both wait **forever** — **deadlock**!

**🔐 Code Example:**

```java
javaCopyEditclass Food {}
class Water {}

public record Fox(String name) {
  public void eatAndDrink(Food food, Water water) {
    synchronized(food) {
      System.out.println(name() + " Got Food!");
      move();
      synchronized(water) {
        System.out.println(name() + " Got Water!");
      }
    }
  }

  public void drinkAndEat(Food food, Water water) {
    synchronized(water) {
      System.out.println(name() + " Got Water!");
      move();
      synchronized(food) {
        System.out.println(name() + " Got Food!");
      }
    }
  }

  public void move() {
    try { Thread.sleep(100); } catch (InterruptedException e) {}
  }

  public static void main(String[] args) {
    var foxy = new Fox("Foxy");
    var tails = new Fox("Tails");
    var food = new Food();
    var water = new Water();
    var service = Executors.newScheduledThreadPool(10);
    try {
      service.submit(() -> foxy.eatAndDrink(food, water));
      service.submit(() -> tails.drinkAndEat(food, water));
    } finally {
      service.shutdown();
    }
  }
}
```

**🧠 Key Points:**

* Happens when **lock order is inconsistent**.
* Threads **never release resources**.
* System appears "frozen".

***

#### 2️⃣ **Starvation**

**❓What Is It?**

A thread is **perpetually denied** access to a resource because other threads keep grabbing it first.

**🦊 Fox Analogy:**

Foxy keeps **trying** to eat, but faster, greedier foxes always get to the food before her.

She’s **alive** and **active**, but **never makes progress** — she **starves**.

**🧠 Key Points:**

* Common in **non-fair locking systems**.
* Can happen if **thread priorities** or access ordering are unbalanced.
* Starving thread **never completes** its task.

***

#### 3️⃣ **Livelock**

**❓What Is It?**

Threads are **not blocked** — they’re **active** — but they’re stuck in a loop **releasing and reacquiring resources** endlessly.

**🦊 Fox Analogy:**

Foxy and Tails both detect a deadlock and drop their resources. They then try again — Foxy grabs **water**, Tails grabs **food**, and they repeat the process forever.

They’re **alive**, running back and forth, but **no one eats**.

**🧠 Key Points:**

* A type of **active deadlock**.
* Threads try to avoid conflict, but fail.
* Difficult to detect because threads look responsive.

***

### 🧩 **Managing Race Conditions**

<figure><img src="../.gitbook/assets/image (50).png" alt=""><figcaption></figcaption></figure>

#### ❓What Is a Race Condition?

A **race condition** occurs when **two or more threads** try to perform operations on shared data **at the same time**, leading to **incorrect or unpredictable results**.

#### 👥 Zoo Website Analogy

* Olivia and Sophia both try to **create an account** with the username `"ZooFan"` at the same time.

**🧪 Possible Results:**

1. ❌ **Both succeed** – catastrophic: two accounts with same username!
2. ⚠️ **Both fail** – safe but annoying (retry needed).
3. ✅ **One succeeds, one fails** – preferred solution: consistent data.

#### 🧠 Exam-Relevant Points:

* A race condition often occurs when **thread operations are not atomic**.
* Can happen in both **reads and writes**, especially when:
  * Checking then updating (check-then-act).
  * Multiple steps should be **synchronized together**.

#### 🛡️ How to Prevent It:

* Use **synchronized blocks**, **locks**, or **atomic classes** (`AtomicInteger`, etc.).
* Use **thread-safe data structures** like `ConcurrentHashMap`.
* **Avoid shared mutable state**, or isolate thread-specific data.

***

### 🔍 Summary Table: Threading Problems

| Type       | Threads Blocked? | Threads Active? | Repeats Forever?         | Description                                      |
| ---------- | ---------------- | --------------- | ------------------------ | ------------------------------------------------ |
| Deadlock   | ✅ Yes            | ❌ No            | ✅ Yes                    | Each thread waits forever for the other.         |
| Starvation | ❌ No             | ✅ Yes           | ✅ Yes                    | Thread waits indefinitely due to being outpaced. |
| Livelock   | ❌ No             | ✅ Yes           | ✅ Yes                    | Threads stay active but never progress.          |
| Race Cond. | ❌ No             | ✅ Yes           | ❌ No (but invalid state) | Threads collide, producing bad data.             |

***

### ✅ Exam Tips

* Know **definitions** and **behavioral patterns** of **deadlock**, **starvation**, **livelock**, and **race conditions**.
* Understand how **locks, synchronization, and concurrent structures** help prevent or mitigate them.
* **Deadlock** is caused by circular waiting for locks.
* **Starvation** is usually a priority or scheduling issue.
* **Livelock** is failed cooperation between threads trying to avoid deadlock.
* A **race condition** results in unpredictable or incorrect data due to lack of proper coordination.
