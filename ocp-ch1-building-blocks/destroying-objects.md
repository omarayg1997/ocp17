# Destroying Objects

🗑️ Destroying Objects

> **🧠 Conceptual Motivation:**\
> In everyday life, we accumulate things we no longer need—old mail, trash, or broken gadgets. Just as a house needs regular cleaning to avoid clutter, a running program must manage memory efficiently to avoid running out of space. Java automates this cleanup through **garbage collection**: the process that reclaims memory by removing objects that are no longer needed. Understanding how and when objects become eligible for garbage collection is key for effective Java programming and a vital topic for the OCP exam.

***

### ♻️ Understanding Garbage Collection

#### What Is Garbage Collection?

* Garbage collection (GC) is **automatic memory management** performed by the JVM.
* It **frees memory** on the heap by deleting objects that the program can no longer access.
* This process prevents memory leaks and program crashes due to exhausted memory.

#### The Heap: Where Objects Live

* Objects are stored on the **heap**, a large pool of memory allocated to the JVM.
* If the heap fills up because unreachable objects aren’t removed, the program crashes with an **OutOfMemoryError**.
* Garbage collection **frees heap space** by deleting objects no longer in use.

#### Eligibility for Garbage Collection

* An object becomes **eligible for garbage collection** when it is **no longer reachable** by any live thread or static reference.
* Two ways an object can become unreachable:
  1. **No references point to the object** anymore.
  2. **All references to the object have gone out of scope**.

#### Garbage Collection Is Non-Deterministic

* Just because an object is eligible for GC does **not mean it is collected immediately**.
* The JVM decides **when** to perform garbage collection based on its own algorithms and heuristics.
* Developers can **request GC** using `System.gc();`, but it’s only a suggestion, and the JVM may ignore it.

#### Analogy: Garbage Collection as Mail Pickup

* Think of making an object eligible for GC like putting a package in your mailbox.
* You can “seal” and “label” the package (object becomes unreachable), but **when the mail carrier picks it up** (GC actually runs) is out of your control.
* You can call the post office to request pickup (`System.gc();`), but they might or might not come immediately.

***

### 🔍 Tracing Eligibility

<figure><img src="../.gitbook/assets/image (86).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (87).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (88).png" alt=""><figcaption></figcaption></figure>

#### Objects vs. References

* **References** are variables that _point_ to objects on the heap.
* **Objects** are the actual data stored in memory; they **do not have names**.
* You manipulate references to work with objects.
* You **cannot assign objects directly**; only references can be assigned.
* Garbage collection works on **objects**, not references.

#### Example: Tracking Object Eligibility for GC

```java
javaCopyEditpublic class Scope {
    public static void main(String[] args) {
        String one, two;                // Step 1: declare references
        one = new String("a");          // Step 2: create object "a", one -> "a"
        two = new String("b");          // Step 3: create object "b", two -> "b"
        one = two;                     // Step 4: one -> "b" (previous "a" unreferenced)
        String three = one;             // Step 5: three -> "b"
        one = null;                    // Step 6: one -> null, "b" still referenced by two, three
    }
}
```

* Initially, `"a"` is referenced only by `one`.
* `"b"` is referenced by `two`.
* After `one = two;`, `one` now points to `"b"`, and `"a"` has no references → **eligible for GC**.
* `"b"` is referenced by `two` and `three` → **not eligible**.
* Setting `one = null;` removes one reference to `"b"`, but `"b"` still has `two` and `three`.
* Objects become eligible for GC when **no references point to them**.

***

### 💡 Exam-Relevant Details and Nuances

* The JVM controls **when** GC actually runs — you do not.
* `System.gc();` can request GC but **does not guarantee it will happen**.
* Understanding **reachability** and **scope** of references is critical.
* Always differentiate between a **reference variable** and the **object it refers to**.
* An object can become eligible for GC **even if references still exist but those references are out of scope**.
* Be prepared for exam questions that **trace variable assignments and object references** to determine eligibility.
* Drawing diagrams or boxes and arrows is a helpful strategy to track references and object reachability during study or exam.

***

### 📝 Summary

| Concept                 | Explanation                                                            |
| ----------------------- | ---------------------------------------------------------------------- |
| Garbage Collection (GC) | Automatic process freeing heap memory by deleting unreachable objects. |
| Heap                    | Memory area where Java objects live.                                   |
| Eligibility for GC      | When no references point to an object or references go out of scope.   |
| References vs. Objects  | References are variables pointing to unnamed heap objects.             |
| `System.gc()`           | Suggests JVM run GC; not guaranteed to do so immediately.              |
| GC Timing               | Non-deterministic; JVM decides when to run.                            |

***

This knowledge equips you to understand Java’s memory management model, avoid memory leaks, and ace OCP exam questions on garbage collection and object lifecycle.
