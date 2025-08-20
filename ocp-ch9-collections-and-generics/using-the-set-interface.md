# Using the Set Interface

## 🔲 Using the Set Interface

* **Purpose of Set:**
  * A **Set** is a collection that **does not allow duplicate elements**.
  * Useful when you want to track **unique items only** (e.g., unique animals to see at the zoo).
  * **Order does not matter** in a Set.
  * When an element is seen or processed, you can remove it from the Set to track outstanding elements.

<figure><img src="../.gitbook/assets/image (65).png" alt=""><figcaption></figcaption></figure>

***

## ⚖️ Comparing Set Implementations

#### 🗃️ HashSet

* Stores elements in a **hash table**.
* Uses the **hashCode()** method of objects for efficient storage and retrieval.
* Important to have a **good hashCode() implementation**:
  * Good hash codes reduce collisions.
  * Collisions lead to slower performance because equals() must be used more often.
* Provides **constant time (O(1))** for adding elements and checking existence.
* Does **not preserve insertion order** or sorted order.
* Most commonly used Set implementation.

#### 🌲 TreeSet

* Stores elements in a **sorted tree structure** (usually a Red-Black tree).
* Maintains elements in **natural sorted order** (or by a Comparator if provided).
* Adding elements and existence checks take **logarithmic time (O(log n))**.
* Slower than HashSet but useful when you need a sorted Set.
* Elements must implement **Comparable**, or you must provide a Comparator.



<figure><img src="../.gitbook/assets/image (66).png" alt=""><figcaption></figcaption></figure>

***

## 🛠️ Working with Set Methods

* **Creating immutable Sets:**
  *   Use factory methods:

      ```java
      javaCopyEditSet<Character> letters = Set.of('z', 'o', 'o');    // duplicates ignored
      Set<Character> copy = Set.copyOf(letters);         // immutable copy
      ```
  * These create **immutable sets** that throw `UnsupportedOperationException` if modified.
*   **Basic operations with HashSet example:**

    ```java
    javaCopyEditSet<Integer> set = new HashSet<>();
    boolean b1 = set.add(66);  // true (added)
    boolean b2 = set.add(10);  // true (added)
    boolean b3 = set.add(66);  // false (duplicate, not added)
    boolean b4 = set.add(8);   // true (added)
    set.forEach(System.out::println);  // prints elements in arbitrary order
    ```

    * The `add()` method returns **true** only if the element was not already present.
    * The iteration order is **not guaranteed** (usually hash order).
* **Equality and hashing:**
  * `equals()` determines element equality.
  * `hashCode()` determines which bucket an element is stored in.
  * Ideal hash codes are well-distributed for performance.
*   **Basic operations with TreeSet example:**

    ```java
    javaCopyEditSet<Integer> set = new TreeSet<>();
    set.add(66);
    set.add(10);
    set.add(66);  // ignored duplicate
    set.add(8);
    set.forEach(System.out::println);  // prints elements in sorted order: 8, 10, 66
    ```

    * Elements are printed in **sorted order**.
    * Requires elements to implement `Comparable`.

***

## ⚠️ Exam Tips & Important Notes

* **Set vs List:**
  * Set disallows duplicates; List allows duplicates.
  * Set doesn’t guarantee order (except TreeSet which is sorted).
* **HashSet performance:**
  * Fastest for most operations if order doesn’t matter.
* **TreeSet requirements:**
  * Elements must be comparable or supplied with a Comparator.
* **Immutable Sets:**
  * Created via factory methods, cannot be modified.
* **Duplicate elements:**
  * Adding a duplicate returns `false` and does not change the Set.
* **Iteration order:**
  * HashSet: unpredictable.
  * TreeSet: sorted.
* **hashCode() and equals():**
  * Must be consistent — equal objects must have equal hash codes.
