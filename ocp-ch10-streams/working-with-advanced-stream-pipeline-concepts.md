# Working with Advanced Stream Pipeline Concepts

## 🧠 **Working with Advanced Stream Pipeline Concepts**

Java Streams offer an elegant way to process sequences of data using declarative, functional-style programming. In this chapter, we explore advanced stream behaviors: how streams relate to their underlying data source, how to chain `Optional` results, how to split data for parallel processing with `Spliterator`, and how to use a variety of powerful collectors for transformation and aggregation.

***

### 🔄 **Linking Streams to the Underlying Data**

#### 📌 Concept:

Streams are **lazily evaluated**. This means the operations on a stream don’t execute until a terminal operation (like `count()` or `collect()`) is called. Until then, the stream acts more like a blueprint for how to fetch and process data from the underlying source.

#### 🧠 Analogy:

Think of a stream like a recipe: it knows where to get ingredients (source), what steps to apply (intermediate operations), and only when you're ready to eat (terminal operation), does the cooking actually happen.

#### ✅ Key Points:

* Streams reflect the **current** state of the underlying data source at the moment a terminal operation is run.
* Modifying a collection after creating the stream but before the terminal operation will affect what the stream sees.

#### 🔍 Code Example:

```java
javaCopyEditvar cats = new ArrayList<String>();
cats.add("Annie");
cats.add("Ripley");
var stream = cats.stream(); // Stream is not evaluated yet
cats.add("KC");             // Modifies underlying source
System.out.println(stream.count()); // Outputs 3
```

***

### 🔗 **Chaining Optionals**

#### 🧠 Why it matters:

Chaining allows us to apply a sequence of transformations to an `Optional` without deeply nested `if` statements. It's clean, readable, and expressive.

#### ✅ Functional Chain:

* `map()`: transforms the contained value.
* `filter()`: keeps the value if a condition is met.
* `ifPresent()`: runs a Consumer if a value is present.
* `flatMap()`: unwraps nested Optionals.

#### ❌ Problem with Naive Use:

```java
javaCopyEditOptional<Integer> optional = Optional.of(4);
Optional<Optional<Integer>> result = optional.map(x -> Optional.of(x + 1)); // Nested Optional
```

#### ✅ Solution: `flatMap()` to flatten

```java
javaCopyEditOptional<Integer> result = optional.flatMap(x -> Optional.of(x + 1));
```

#### 🧪 Three Scenarios:

1. `Optional.empty()`: passes silently through map, filter, and ifPresent never triggers.
2. `Optional.of(4)`: filter returns empty if condition not met.
3. `Optional.of(123)`: passes all checks, prints "123".

***

### 🍴 **Using a Spliterator**

#### 🧠 Motivation:

For parallelism or splitting data processing tasks manually, the `Spliterator` allows dividing a data source into parts.

#### 🧠 Analogy:

Like dividing a bag of food into smaller bags for multiple kids to feed animals at a zoo.

#### ✅ Key Methods:

| Method                       | Description                                                            |
| ---------------------------- | ---------------------------------------------------------------------- |
| `trySplit()`                 | Attempts to partition the remaining elements into a new `Spliterator`. |
| `tryAdvance(Consumer)`       | Processes one element if available.                                    |
| `forEachRemaining(Consumer)` | Processes all remaining elements.                                      |

#### 🔍 Example:

```java
javaCopyEditvar data = List.of("a", "b", "c", "d", "e", "f");
Spliterator<String> spl1 = data.spliterator();
Spliterator<String> spl2 = spl1.trySplit();
spl2.forEachRemaining(System.out::print); // half of data
spl1.forEachRemaining(System.out::print); // rest of data
```

#### ⚠️ Infinite Streams:

Spliterators on infinite streams (e.g., from `Stream.iterate()`) don’t have a defined size. Avoid `forEachRemaining()` on infinite data!

***

### 📦 **Collecting Results**

The `collect()` terminal operation uses **Collectors** to gather data into collections, maps, statistics, etc.

***

#### 1️⃣ **Using Basic Collectors**

* `joining(delimiter)`: Concatenates strings
* `averagingInt(func)`: Averages numbers
* `toList()`, `toSet()`, `toCollection(Supplier)`: Collects into specified container types

🔍 Example:

```java
javaCopyEditStream.of("lions", "tigers", "bears")
  .collect(Collectors.joining(", ")); // "lions, tigers, bears"
```

```java
javaCopyEditStream.of("lions", "tigers", "bears")
  .collect(Collectors.averagingInt(String::length)); // 5.33...
```

***

#### 2️⃣ **Collecting into Maps**

✅ Syntax:

```java
javaCopyEditCollectors.toMap(keyMapper, valueMapper, mergeFunction, mapSupplier)
```

#### ⚠️ Exception Risk:

If two elements map to the same key and no merge function is provided, an `IllegalStateException` is thrown.

🔍 Example with merge:

```java
javaCopyEditStream.of("lions", "tigers", "bears")
  .collect(Collectors.toMap(
    String::length,
    s -> s,
    (s1, s2) -> s1 + "," + s2)); // Handles duplicate key lengths
```

To specify map type:

```java
javaCopyEditTreeMap<Integer, String> map = Stream.of(...)
  .collect(Collectors.toMap(..., TreeMap::new));
```

***

#### 3️⃣ **Grouping, Partitioning, and Mapping**

**📊 `groupingBy()`**

Groups stream elements by a classifier function:

```java
javaCopyEditStream.of("lions", "tigers", "bears")
  .collect(Collectors.groupingBy(String::length));
```

✔ Variants:

* `Collectors.groupingBy(Function)`
* `Collectors.groupingBy(Function, Collector)`
* `Collectors.groupingBy(Function, Supplier, Collector)`

**🔍 Changing Map and Value Types:**

```java
javaCopyEditCollectors.groupingBy(String::length, TreeMap::new, Collectors.toSet())
```

***

**⚖️ `partitioningBy()`**

Special case of grouping — two groups only: `true` and `false`.

```java
javaCopyEditStream.of("lions", "tigers", "bears")
  .collect(Collectors.partitioningBy(s -> s.length() <= 5));
```

✔ Always returns `Map<Boolean, List<T>>`

***

**🧩 `mapping()` — Nesting Collectors**

Used inside grouping/partitioning to transform elements.

```java
javaCopyEditStream.of("lions", "tigers", "bears")
  .collect(Collectors.groupingBy(
    String::length,
    Collectors.mapping(
      s -> s.charAt(0),
      Collectors.minBy((a, b) -> a - b))));
```

📌 Returns: `Map<Integer, Optional<Character>>`

***

#### 4️⃣ **Teeing Collectors**

✅ Motivation:\
Use when you want to collect two results at once (e.g., two joinings), and merge them into a single object.

🔍 Example:

```java
javaCopyEditrecord Separations(String spaceSeparated, String commaSeparated) {}

var result = Stream.of("x", "y", "z")
  .collect(Collectors.teeing(
    Collectors.joining(" "),
    Collectors.joining(","),
    Separations::new));
```

🧠 Only one pass over the stream, yet two aggregations.

***

### 📝 Exam Tips

* Know which collectors return which types (`toList()`, `joining()`, `averagingInt()`).
* Understand when `mergeFunction` is required in `toMap()`.
* `groupingBy()` allows flexible downstream collectors.
* `partitioningBy()` always returns two entries (`true` and `false`).
* `flatMap()` avoids nested `Optional<Optional<T>>`.
* `Spliterator` appears on the exam in **basic form only** (not custom implementations).
* Recognize `Collectors.mapping()` and `Collectors.teeing()` in shorter static-import form.
