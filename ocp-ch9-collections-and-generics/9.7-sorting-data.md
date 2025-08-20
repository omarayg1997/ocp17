# Sorting Data

## ✅ Sorting Data

***

### 📦 Creating a Comparable Class

Java provides the `Comparable<T>` interface for classes whose instances can be **naturally ordered**, typically for use in **sorting and ordered collections** like `TreeSet`, `TreeMap`, and `Collections.sort()`.

```java
javaCopyEditpublic interface Comparable<T> {
   int compareTo(T o);
}
```

#### 🧠 Rules of `compareTo()`:

* Returns `0` → this object equals the argument
* Returns `< 0` → this object is less than the argument
* Returns `> 0` → this object is greater than the argument

#### ✅ Example – Comparing by name:

```java
javaCopyEditpublic class Duck implements Comparable<Duck> {
  private String name;
  public Duck(String name) { this.name = name; }
  public String toString() { return name; }

  public int compareTo(Duck d) {
    return name.compareTo(d.name);
  }
}
```

**Sorting:**

```java
javaCopyEditCollections.sort(listOfDucks); // uses compareTo
```

***

#### 1️⃣ Casting the `compareTo()` Argument

If generics aren't used, you must **cast the argument**:

```java
javaCopyEditpublic class LegacyDuck implements Comparable {
  private String name;
  public int compareTo(Object obj) {
    LegacyDuck d = (LegacyDuck) obj;
    return name.compareTo(d.name);
  }
}
```

➡️ Without generics, `compareTo()` takes `Object`, requiring **explicit casting**.

***

#### 2️⃣ Checking for `null`

Always check for `null` before comparing:

```java
javaCopyEditpublic int compareTo(MissingDuck quack) {
  if (quack == null) throw new IllegalArgumentException();
  if (this.name == null && quack.name == null) return 0;
  if (this.name == null) return -1;
  if (quack.name == null) return 1;
  return name.compareTo(quack.name);
}
```

📌 **Null name sorts first**\
📌 **Null object throws an exception**

***

#### 3️⃣ Keeping `compareTo()` and `equals()` Consistent

It's recommended (but not required) that:

```
textCopyEditx.equals(y) == true ⟺ x.compareTo(y) == 0
```

**Inconsistent Example:**

```java
javaCopyEditpublic class Product implements Comparable<Product> {
  private int id;
  private String name;

  public boolean equals(Object obj) {
    return obj instanceof Product && ((Product) obj).id == this.id;
  }

  public int compareTo(Product obj) {
    return this.name.compareTo(obj.name); // different logic than equals!
  }
}
```

⚠️ Inconsistent implementations can cause unexpected behavior in sorted collections like `TreeSet`.

***

### 📊 Comparing Data with a Comparator

A `Comparator<T>` is used for **external or custom sorting** when:

* Class doesn't implement `Comparable`
* Multiple or dynamic sort orders are needed

#### ✅ Syntax (Anonymous Class or Lambda):

```java
javaCopyEditComparator<Duck> byWeight = (d1, d2) -> d1.getWeight() - d2.getWeight();
Collections.sort(ducks, byWeight);
```

Or using **method reference**:

```java
javaCopyEditComparator<Duck> byWeight = Comparator.comparing(Duck::getWeight);
```

***

### 🔁 Comparing Comparable and Comparator

| Feature                | `Comparable`       | `Comparator`              |
| ---------------------- | ------------------ | ------------------------- |
| Package                | `java.lang`        | `java.util`               |
| Method                 | `compareTo()`      | `compare()`               |
| Parameters             | 1                  | 2                         |
| Must be implemented by | Class to be sorted | Separate class or lambda  |
| Lambda-friendly        | ❌ No               | ✅ Yes                     |
| Usage                  | Natural ordering   | Custom/alternative orders |

🚨 **Common Exam Trick:**

```java
javaCopyEditnew Comparator<Duck>() {
  public int compareTo(Duck d1, Duck d2) { ... } // ❌ DOES NOT COMPILE
}
```

✅ Must be `public int compare(Duck d1, Duck d2)`

***

### 🧮 Comparing Multiple Fields

Use **multi-field comparisons** for tie-breaking.

#### Manual comparison:

```java
javaCopyEditpublic int compare(Squirrel s1, Squirrel s2) {
  int result = s1.getSpecies().compareTo(s2.getSpecies());
  if (result != 0) return result;
  return s1.getWeight() - s2.getWeight();
}
```

#### Better: method chaining with helper methods:

```java
javaCopyEditComparator<Squirrel> c = Comparator
    .comparing(Squirrel::getSpecies)
    .thenComparingInt(Squirrel::getWeight);
```

#### Sorting in reverse:

```java
javaCopyEditComparator<Squirrel> c = Comparator.comparing(Squirrel::getSpecies).reversed();
```

***

#### Table – Helper Methods for Building a `Comparator`

| Method               | Description                          |
| -------------------- | ------------------------------------ |
| `comparing(f)`       | Compare using object field or method |
| `comparingInt(f)`    | Compare using `int` result           |
| `comparingDouble(f)` | Compare using `double` result        |
| `naturalOrder()`     | Uses `compareTo()` of object         |
| `reverseOrder()`     | Reverses the natural order           |

***

#### Table – Chained Comparator Methods

| Method                   | Purpose                        |
| ------------------------ | ------------------------------ |
| `reversed()`             | Reverses current comparator    |
| `thenComparing(f)`       | Adds next field for comparison |
| `thenComparingInt(f)`    | Like above, but for `int`      |
| `thenComparingDouble(f)` | Like above, but for `double`   |
| `thenComparingLong(f)`   | Like above, but for `long`     |

***

### 🔍 Sorting and Searching

#### Collections.sort()

* Sorts list using:
  * `compareTo()` (natural order)
  * OR a custom `Comparator`

🛑 Requires elements to be `Comparable` or pass `Comparator`\
🧨 Otherwise: **Compile-time error**

```java
javaCopyEditCollections.sort(rabbits); // ❌ DOES NOT COMPILE — Rabbit not Comparable
```

✅ Use comparator:

```java
javaCopyEditComparator<Rabbit> c = (r1, r2) -> r1.id - r2.id;
Collections.sort(rabbits, c);
```

#### Descending order:

```java
javaCopyEditCollections.sort(rabbits, c);
Collections.reverse(rabbits);
```

***

#### Collections.binarySearch()

🔍 Requires list to be **sorted correctly**

```java
javaCopyEditCollections.binarySearch(list, value[, comparator]);
```

#### Binary Search Rules:

* If element found → return index
* If not found → return `-(insertionPoint) - 1`

```java
javaCopyEditList<Integer> list = Arrays.asList(6, 9, 1, 8);
Collections.sort(list);  // [1, 6, 8, 9]
System.out.println(Collections.binarySearch(list, 3)); // -2
```

⚠️ Search with **wrong order comparator** = **undefined result**:

```java
javaCopyEditCollections.binarySearch(names, "Hoppy", Comparator.reverseOrder()); // unpredictable
```

***

### 🧱 TreeSet and TreeMap with Non-Comparable Types

```java
javaCopyEditSet<Rabbit> rabbits = new TreeSet<>();
rabbits.add(new Rabbit()); // ❌ ClassCastException
```

✔️ Fix: pass comparator to the constructor:

```java
javaCopyEditSet<Rabbit> rabbits = new TreeSet<>((r1, r2) -> r1.id - r2.id);
```

***

### 📋 Sorting a List

Java 8+ allows calling `sort()` directly on a `List`:

```java
javaCopyEditbunnies.sort((b1, b2) -> b1.compareTo(b2));
```

✅ This is equivalent to `Collections.sort(list, comparator)`

🛑 You **cannot sort**:

* A `Set` or `Map` (they are unordered)
* An unsorted list using binarySearch()
