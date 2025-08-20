# Using the List Interface

## 📋 Using the List Interface

* **List Characteristics:**
  * Ordered collection (index-based starting at 0).
  * Allows duplicates.
  * Elements can be accessed, inserted, or removed by index.
  * Dynamic resizing (unlike fixed-size arrays).
* **Use case example:** Keeping an ordered list where duplicates are expected, like a list of animal names.

<figure><img src="../.gitbook/assets/image (64).png" alt=""><figcaption></figcaption></figure>

***

## ⚖️ Comparing List Implementations

#### 📌 ArrayList

* Backed by a resizable array.
* Fast **random access** (`O(1)` for `get()`).
* Slower insertion/removal (except at end) due to element shifting.
* Best for frequent read/access operations.

#### 🔗 LinkedList

* Implements **List** and **Deque**.
* Doubly-linked list structure.
* Fast insertion/removal at start or end (`O(1)`).
* Slower access/removal by index (`O(n)`).
* Ideal when used as a **Deque** (double-ended queue).

***

## 🏭 Creating a List with a Factory

| Method                    | Description                     | Can Add | Can Replace | Can Remove |
| ------------------------- | ------------------------------- | ------- | ----------- | ---------- |
| `Arrays.asList(varargs)`  | Fixed-size list backed by array | ❌ No    | ✔️ Yes      | ❌ No       |
| `List.of(varargs)`        | Immutable list                  | ❌ No    | ❌ No        | ❌ No       |
| `List.copyOf(collection)` | Immutable copy of a collection  | ❌ No    | ❌ No        | ❌ No       |

* `Arrays.asList()` reflects changes on the backing array.
* `List.of()` and `List.copyOf()` return **immutable** lists (modification attempts throw `UnsupportedOperationException`).

***

## 🏗️ Creating a List with a Constructor

* **LinkedList constructors:**
  * `new LinkedList<>()` — empty list.
  * `new LinkedList<>(existingList)` — copy from another list.
* **ArrayList constructors:**
  * `new ArrayList<>()` — empty list.
  * `new ArrayList<>(existingList)` — copy from another list.
  * `new ArrayList<>(initialCapacity)` — set initial array size (capacity).

***

## 🛠️ Working with List Methods

Common methods you **must know**:

| Method                         | Description                                               |
| ------------------------------ | --------------------------------------------------------- |
| `add(E element)`               | Adds element at the end.                                  |
| `add(int index, E element)`    | Inserts element at specified index (shifts others right). |
| `get(int index)`               | Retrieves element at index.                               |
| `remove(int index)`            | Removes element at index (shifts others left).            |
| `remove(Object o)`             | Removes first occurrence of specified object.             |
| `set(int index, E element)`    | Replaces element at index, returns old element.           |
| `replaceAll(UnaryOperator<E>)` | Replaces each element using a lambda function.            |
| `sort(Comparator<? super E>)`  | Sorts list using provided comparator.                     |

* **Exceptions:**
  * `IndexOutOfBoundsException` when index is invalid.
  * `UnsupportedOperationException` if modification not supported.
* **Note on `remove()` overload:**
  * `remove(int)` removes by index.
  * `remove(Object)` removes by element.
  * Watch out when List holds `Integer`s because `remove(2)` is index 2, but `remove(Integer.valueOf(2))` removes the object `2`.

***

## 🔄 Converting from List to an Array

* Use `toArray()` to convert a List to an array:
  * `Object[] arr = list.toArray();` — returns an Object array.
  * `String[] arr = list.toArray(new String[0]);` — returns a typed array (preferred).
* Passing a zero-length array lets Java create a properly sized array automatically.
* Clearing the List after conversion **does not affect** the arrays — arrays are copies.
