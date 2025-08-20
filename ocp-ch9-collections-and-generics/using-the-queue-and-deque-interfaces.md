# Using the Queue and Deque Interfaces

## 🔁 Using the Queue and Deque Interfaces

* **Queue** (FIFO - First-In, First-Out):
  * Elements are **added at the back** and **removed from the front**.
  * Think of a **line (or "queue") of people** waiting — first in line is first served.
  * Common usage: task processing, order scheduling, etc.
* **Deque** (Double-Ended Queue):
  * Pronounced "**deck**".
  * Allows **insertion and removal from both front and back**.
  * Can be used as:
    * A **FIFO queue** (like a line).
    * A **LIFO stack** (like a stack of plates — Last-In, First-Out).
  * Much more flexible than a regular Queue.



<figure><img src="../.gitbook/assets/image (67).png" alt=""><figcaption></figcaption></figure>

***

## ⚖️ Comparing Deque Implementations

#### 🔗 LinkedList

* Implements both **List** and **Deque** interfaces.
* Offers full functionality for **index-based access**, **FIFO**, and **LIFO** operations.
* Slightly less efficient than purpose-built queue structures.

#### 🧱 ArrayDeque

* Specialized for use as a **Deque** (faster than LinkedList for queue/stack usage).
* Does **not** support `null` elements.
* Ideal for **queue and stack** operations (use this over `Stack` or `LinkedList` when only queue behavior is needed).

***

## 🛠️ Working with Queue and Deque Methods

***

### 📬 Queue Interface

#### ➕ Adding Elements

| Method       | Behavior                                             |
| ------------ | ---------------------------------------------------- |
| `add(E e)`   | Adds to back; throws `IllegalStateException` if full |
| `offer(E e)` | Adds to back; returns `false` if full                |

#### 👀 Reading Without Removal

| Method      | Behavior                                                |
| ----------- | ------------------------------------------------------- |
| `element()` | Returns front; throws `NoSuchElementException` if empty |
| `peek()`    | Returns front; returns `null` if empty                  |

#### 🗑️ Removing Elements

| Method     | Behavior                                                |
| ---------- | ------------------------------------------------------- |
| `remove()` | Removes front; throws `NoSuchElementException` if empty |
| `poll()`   | Removes front; returns `null` if empty                  |

**✅ Example:**

```java
javaCopyEditQueue<Integer> queue = new LinkedList<>();
queue.add(10);
queue.add(4);
System.out.println(queue.remove()); // 10 (removed)
System.out.println(queue.peek());   // 4 (still in queue)
```

***

### 🧮 Deque Interface (Double-Ended Queue)

Deque extends Queue and provides **more methods** to operate from both ends.

#### ➕ Adding Elements

| Action       | Method (throws) | Method (safe)     |
| ------------ | --------------- | ----------------- |
| Add to front | `addFirst(E e)` | `offerFirst(E e)` |
| Add to back  | `addLast(E e)`  | `offerLast(E e)`  |

#### 👀 Reading Without Removal

| Action     | Throws exception | Returns null  |
| ---------- | ---------------- | ------------- |
| From front | `getFirst()`     | `peekFirst()` |
| From back  | `getLast()`      | `peekLast()`  |

#### 🗑️ Removing Elements

| Action     | Throws exception | Returns null  |
| ---------- | ---------------- | ------------- |
| From front | `removeFirst()`  | `pollFirst()` |
| From back  | `removeLast()`   | `pollLast()`  |

<figure><img src="../.gitbook/assets/image (68).png" alt=""><figcaption></figcaption></figure>

**✅ Example:**

```java
javaCopyEditDeque<Integer> deque = new LinkedList<>();
deque.addFirst(1); // [1]
deque.addLast(2);  // [1, 2]
System.out.println(deque.peekFirst()); // 1
System.out.println(deque.pollLast());  // 2
System.out.println(deque.pollFirst()); // 1
System.out.println(deque.peek());      // null (empty)
```

***

### 📦 Deque as a Stack (LIFO Behavior)

Deque can act as a **stack** by using special stack-style methods:

| Function          | Method                             |
| ----------------- | ---------------------------------- |
| Push (add to top) | `push(E e)` → same as `addFirst()` |
| Pop (remove top)  | `pop()` → same as `removeFirst()`  |
| Peek top          | `peek()` → same as `peekFirst()`   |

<figure><img src="../.gitbook/assets/image (69).png" alt=""><figcaption></figcaption></figure>

**✅ Example:**

```java
javaCopyEditDeque<Integer> stack = new ArrayDeque<>();
stack.push(1); // [1]
stack.push(2); // [2, 1]
System.out.println(stack.pop()); // 2
System.out.println(stack.peek()); // 1
```

***

## 📚 Key Concepts to Remember

* **Queue**: FIFO – first in, first out.
* **Deque**: Can function as either FIFO or LIFO.
* **ArrayDeque** is better than `LinkedList` or `Stack` for pure queue/stack behavior.
* **Null elements** are **not allowed** in an `ArrayDeque`.
* Use `offer/poll/peek` methods when you want **fail-safe** (null-returning) operations.
* Use `add/remove/element` when you want **strict behavior** (exceptions on failure).
* All of these interfaces are part of the **java.util** package.
