# Using Concurrent Collections

### 🧠 Pre-topic Conceptual Overview

Imagine several chefs trying to update a shared recipe book at the same time — one adds sugar, another removes salt, and a third rewrites a step — **without any communication or synchronization**. What happens? Chaos, contradictions, or even torn-out pages. This is what happens in multithreaded programs that use **non-thread-safe collections**.

The **Concurrency API** not only manages threads but also provides **collection classes** that are safe to use in concurrent environments. These **concurrent collections** prevent data corruption and unexpected runtime exceptions by ensuring **memory consistency** and **thread safety**.

***

### 📌 **Understanding Memory Consistency Errors**

#### 🔍 What Is a Memory Consistency Error?

* Occurs when **multiple threads** read and write to a shared collection and **see inconsistent data**.
* A **thread may not see a recent write** performed by another thread if synchronization isn't handled properly.
* Java’s **memory model** doesn’t guarantee immediate visibility of updates across threads unless explicit synchronization is used.

#### ❌ Problem with Non-Concurrent Collections

```java
javaCopyEditvar foodData = new HashMap<String, Integer>();
foodData.put("penguin", 1);
foodData.put("flamingo", 2);
for(String key: foodData.keySet())
    foodData.remove(key); // 🚫 ConcurrentModificationException
```

* Even **single-threaded** code like this can throw a `ConcurrentModificationException` if a collection is **modified during iteration**.

#### ✅ Fix: Use a Concurrent Collection

```java
javaCopyEditvar foodData = new ConcurrentHashMap<String, Integer>();
for(String key: foodData.keySet())
    foodData.remove(key); // ✅ No Exception
```

* `ConcurrentHashMap` updates its internal structure **in real time**, allowing safe iteration and modification.

***

### ⚙️ **Working with Concurrent Classes**

Concurrent classes solve issues where multiple threads **modify a collection** simultaneously without synchronization.

#### 🚨 When Should You Use Them?

* When **modifying collections from multiple threads**, even if you think synchronization issues are unlikely.
* When you want to **avoid using explicit synchronized blocks** for performance or readability.

**🚫 You don't need concurrent collections when:**

* The collection is **read-only** (immutable).
* Each thread has its **own copy** of the collection.
* Modifications are already performed inside **synchronized methods or blocks**.

***

### 🧱 **Common Concurrent Collection Classes**

| Class                   | Implements                                                                    | Sorted? | Blocking? |
| ----------------------- | ----------------------------------------------------------------------------- | ------- | --------- |
| `ConcurrentHashMap`     | `Map`, `ConcurrentMap`                                                        | ❌       | ❌         |
| `ConcurrentLinkedQueue` | `Queue`                                                                       | ❌       | ❌         |
| `ConcurrentSkipListMap` | `Map`, `SortedMap`, `NavigableMap`, `ConcurrentMap`, `ConcurrentNavigableMap` | ✅       | ❌         |
| `ConcurrentSkipListSet` | `Set`, `SortedSet`, `NavigableSet`                                            | ✅       | ❌         |
| `CopyOnWriteArrayList`  | `List`                                                                        | ❌       | ❌         |
| `CopyOnWriteArraySet`   | `Set`                                                                         | ❌       | ❌         |
| `LinkedBlockingQueue`   | `Queue`, `BlockingQueue`                                                      | ❌       | ✅         |

> ✅ You are only tested on their **inherited interface methods** like `get()`, `put()`, `offer()`, etc., **not on class-specific methods**.

***

### 🌀 **Understanding Skip and CopyOnWrite Classes**

#### 📚 SkipList Classes

* `ConcurrentSkipListMap`, `ConcurrentSkipListSet`
* Internally **sorted concurrent collections** — similar to `TreeMap` or `TreeSet`.
* Use them when you want **sorted order with thread safety**.

***

#### ✍️ CopyOnWrite Collections

* `CopyOnWriteArrayList`, `CopyOnWriteArraySet`
* **Every modification (add/remove)** creates a **new copy** of the collection.
* **Reads are safe** even while the collection is being modified.
* Ideal when **reads far outnumber writes**.

```java
javaCopyEditList<Integer> favNumbers = new CopyOnWriteArrayList<>(List.of(4, 3, 42));
for (var n : favNumbers) {
    System.out.print(n + " "); // 4 3 42
    favNumbers.add(n + 1);     // Modifying while iterating — OK!
}
System.out.println("\nSize: " + favNumbers.size()); // 6
```

> ✅ Unlike `ArrayList`, this does **not throw `ConcurrentModificationException`**.

🧠 Think of CopyOnWrite as a **mutable wrapper around immutable-like behavior** — the reference doesn’t change, but **the internal data structure is copied** on each write.

***

#### ⚠️ Drawbacks of CopyOnWrite

* Expensive in terms of **memory and performance** for write-heavy operations.
* Each write creates a **new full copy** of the internal array.
* Prefer for **read-heavy, write-rare** scenarios like **event listener lists**.

***

### ⏳ **Using Blocking Queues**

#### 🚦 `LinkedBlockingQueue` and `BlockingQueue`

* A `BlockingQueue` allows operations to **wait (block)** until they can proceed.
* Overloaded methods like `offer()` and `poll()` accept **timeout parameters**.

```java
javaCopyEditBlockingQueue<Integer> queue = new LinkedBlockingQueue<>();
queue.offer(1, 10, TimeUnit.SECONDS); // Waits 10s if queue is full
Integer item = queue.poll(5, TimeUnit.SECONDS); // Waits 5s if queue is empty
```

> Used in **producer-consumer** problems and **work queues** where tasks are fed and consumed concurrently.

***

### 🔄 **Obtaining Synchronized Collections**

#### 🧰 From `Collections` Utility Class

If you already have a **non-concurrent collection**, use `Collections.synchronizedX()` methods to wrap it.

```java
javaCopyEditList<String> syncList = Collections.synchronizedList(new ArrayList<>());
```

#### 📄 Common Utility Methods

| Method                                        | Purpose                           |
| --------------------------------------------- | --------------------------------- |
| `synchronizedCollection(Collection<T> c)`     | Returns synchronized `Collection` |
| `synchronizedList(List<T> list)`              | Synchronized wrapper for `List`   |
| `synchronizedSet(Set<T> set)`                 | For `Set`                         |
| `synchronizedMap(Map<K,V> map)`               | For `Map`                         |
| `synchronizedSortedMap(SortedMap<K,V> map)`   | For `TreeMap`                     |
| `synchronizedNavigableMap(NavigableMap<K,V>)` | For `TreeMap` subclasses          |

#### 🧠 Notes

* These **are not truly concurrent collections** — just **thread-safe wrappers**.
* Every method call is **synchronized**, potentially **slower** than using concurrent classes.
* Ideal when you **must use** a legacy collection (like `ArrayList`) but need basic thread safety.

***

### ✅ Summary: Choosing the Right Tool

| Scenario                                        | Best Tool                       |
| ----------------------------------------------- | ------------------------------- |
| Safe map access from many threads               | `ConcurrentHashMap`             |
| Queue for producer/consumer                     | `LinkedBlockingQueue`           |
| Safe iteration during modification              | `CopyOnWriteArrayList`          |
| Sorted map or set with thread safety            | `ConcurrentSkipListMap` / `Set` |
| Need synchronized wrapper for legacy collection | `Collections.synchronizedX()`   |

***

### 📝 Exam Tips

* ✅ Know that **modifying non-concurrent collections during iteration** (even in one thread) causes `ConcurrentModificationException`.
* ✅ **Concurrent collections do not throw** this exception.
* ✅ **CopyOnWriteArrayList** is safe for **modifying during iteration** but creates a **copy** on every change.
* ✅ Know the **differences between concurrent, synchronized, and immutable collections**.
* ✅ You won’t be tested on the specific methods of `ConcurrentHashMap`, etc., only their inherited behavior.
