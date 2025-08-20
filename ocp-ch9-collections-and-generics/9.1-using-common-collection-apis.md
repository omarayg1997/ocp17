# Using Common Collection APIs

## 📚 Using Common Collection APIs

A **collection** is a group of objects contained in a single object. The **Java Collections Framework** (in `java.util`) provides a set of interfaces and classes to work with collections.

#### 🔹 Main Collection Interfaces

* **List**: Ordered collection, allows duplicates, accessible by integer index.
* **Set**: No duplicate entries allowed.
* **Queue**: Ordered for processing elements.
  * **Deque**: Subinterface of Queue, allows access at both ends.
* **Map**: Maps keys to values, no duplicate keys. (Note: _Map does not implement Collection_, but is part of the framework.)

<figure><img src="../.gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

***

### 💎 Using the Diamond Operator

* Simplifies generics when constructing collections by **omitting repeated type parameters on the right side**.
*   Example:

    ```java
    javaCopyEditList<Integer> list = new ArrayList<>();       // instead of new ArrayList<Integer>();
    Map<Long, List<Integer>> map = new HashMap<>();
    ```
*   **Cannot be used in variable declarations or method parameters:**

    ```java
    javaCopyEditList<> list = new ArrayList<Integer>();  // DOES NOT COMPILE
    void use(List<> data) {}                  // DOES NOT COMPILE
    ```

***

### ➕ Adding Data

* `add(E element)` inserts an element.
* Returns `true` if successful.
* For **List**, always returns `true` (duplicates allowed).
* For **Set**, returns `false` if the element already exists.

Example:

```java
javaCopyEditCollection<String> list = new ArrayList<>();
list.add("Sparrow");  // true
list.add("Sparrow");  // true (duplicates allowed)

Collection<String> set = new HashSet<>();
set.add("Sparrow");   // true
set.add("Sparrow");   // false (duplicate)
```

***

### ❌ Removing Data

* `remove(Object object)` removes a single matching element.
* Returns `true` if an element was removed.
* Only removes the **first occurrence** if duplicates exist.

Example:

```java
javaCopyEditCollection<String> birds = new ArrayList<>();
birds.add("hawk");
birds.add("hawk");

birds.remove("cardinal"); // false (not found)
birds.remove("hawk");     // true (removes one "hawk")
```

***

### 🔢 Counting Elements

* `isEmpty()` checks if collection is empty.
* `size()` returns the number of elements.

Example:

```java
javaCopyEditCollection<String> birds = new ArrayList<>();
birds.isEmpty();  // true
birds.size();     // 0
birds.add("hawk");
birds.size();     // 1
```

***

### 🧹 Clearing the Collection

* `clear()` removes **all elements**.
* After `clear()`, `size()` is 0 and `isEmpty()` returns true.

Example:

```java
javaCopyEditbirds.clear();
birds.isEmpty();  // true
birds.size();     // 0
```

***

### 🔍 Check Contents

* `contains(Object object)` returns true if the collection contains the element.
* Uses `equals()` to check equality.

Example:

```java
javaCopyEditbirds.contains("hawk");  // true
birds.contains("robin"); // false
```

***

### 🚮 Removing with Conditions

* `removeIf(Predicate<? super E> filter)` removes all elements matching the predicate.
* Useful with lambdas or method references.

Example with lambda:

```java
javaCopyEditlist.removeIf(s -> s.startsWith("A"));  // removes elements starting with 'A'
```

Example with method reference:

```java
javaCopyEditset.removeIf(String::isEmpty);           // removes empty strings
```

***

### 🔄 Iterating

* `forEach(Consumer<? super T> action)` accepts a lambda or method reference to process elements.

Example:

```java
javaCopyEditCollection<String> cats = List.of("Annie", "Ripley");
cats.forEach(System.out::println);        // method reference
cats.forEach(c -> System.out.println(c)); // lambda
```

* Other iteration options:
  *   Enhanced for loop:

      ```java
      javaCopyEditfor (String cat : cats) System.out.println(cat);
      ```
  *   Iterator:

      ```java
      javaCopyEditIterator<String> iter = cats.iterator();
      while(iter.hasNext()) {
        System.out.println(iter.next());
      }
      ```

***

### ⚖️ Determining Equality

* `equals(Object object)` compares collections by type and content.
* **List** considers order; **Set** does not.

Example:

```java
javaCopyEditvar list1 = List.of(1, 2);
var list2 = List.of(2, 1);
var set1 = Set.of(1, 2);
var set2 = Set.of(2, 1);

list1.equals(list2);  // false (order matters)
set1.equals(set2);    // true  (order ignored)
list1.equals(set1);   // false (different types)
```

***

#### ⚠️ Watch Out: Unboxing Nulls

* Collections can hold `null` references.
* Attempting to unbox a `null` (e.g., converting `Integer` null to `int`) causes a **NullPointerException**.

Example:

```java
javaCopyEditvar heights = new ArrayList<Integer>();
heights.add(null);
int h = heights.get(0); // throws NullPointerException
```
