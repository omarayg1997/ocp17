# Summary

## Java Collections Framework & Generics — Organized Summary

***

### 1. Java Collections Framework Overview

* **Main Data Structure Types:**
  * **List:** Ordered collection, allows duplicates.
  * **Set:** No duplicates allowed.
  * **Queue:** Elements ordered for processing.
  * **Map:** Maps unique keys to values.
* **Key Interfaces and Relationships:**
  * `Collection` interface is the parent of **List**, **Set**, and **Queue**.
  * **Deque** extends **Queue** (double-ended queue).
  * `Map` interface is separate; it does **not** extend `Collection`.

***

### 2. Important Collection Implementations

| Collection Type | Implementations | Characteristics                       |
| --------------- | --------------- | ------------------------------------- |
| **List**        | `ArrayList`     | Resizable array, fast random access.  |
|                 | `LinkedList`    | Efficient add/remove at start or end. |
| **Set**         | `HashSet`       | Uses `hashCode()`; unordered.         |
|                 | `TreeSet`       | Sorted; no `null` values allowed.     |
| **Queue/Deque** | `ArrayDeque`    | Double-ended queue; efficient.        |
|                 | `LinkedList`    | Acts as both List and Deque.          |
| **Map**         | `HashMap`       | Uses `hashCode()`; unordered keys.    |
|                 | `TreeMap`       | Sorted keys; no `null` keys allowed.  |

***

### 3. Sorting Interfaces

* **Comparable Interface**
  * Method: `int compareTo(T other)`
  * Returns:
    * Negative if _this_ < _other_
    * Zero if equal
    * Positive if _this_ > _other_
  * Used to define natural ordering inside the class being compared.
* **Comparator Interface**
  * Method: `int compare(T o1, T o2)`
  * Returns:
    * Negative if _o1_ < _o2_
    * Zero if equal
    * Positive if _o1_ > _o2_
  * Can be defined anywhere, often via lambdas, for custom sorting.

***

### 4. Generics Basics

* Generics allow classes and methods to operate on **type parameters**.
* Define generic class with syntax: `class ClassName<T> { ... }`
* Type parameters often use single uppercase letters: `T`, `E`, `K`, `V`, etc.

***

### 5. Wildcards in Generics

* **Unbounded Wildcard `<?>`**
  * Means **any type**.
  * Example: `List<?>` can hold any type of list.
* **Upper-Bounded Wildcard `<? extends Type>`**
  * Accepts types **that extend** a specific class/interface.
  * Example: `List<? extends Number>` can be a list of Integer, Double, etc.
  * **Cannot add** elements to such lists due to type safety.
* **Lower-Bounded Wildcard `<? super Type>`**
  * Accepts types that are a **superclass** of a specific type.
  * Example: `List<? super Number>` accepts List\<Number>, List\<Object>.
  * **Can add** elements of the specified type or its subclasses.

***

### 6. Important Notes on Wildcards and Adding Elements

* You **cannot add** an item to a list declared with:
  * `List<?>` (unbounded wildcard)
  * `List<? extends Type>` (upper-bounded wildcard)
* This is because the compiler cannot guarantee the safety of adding an element.
