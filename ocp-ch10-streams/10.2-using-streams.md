# Using Streams

## ✅ Using Streams

***

### 🔁 Understanding the Pipeline Flow

Streams provide a **declarative, pipeline-based** way to process sequences of data — like an assembly line where data flows through stages performing operations lazily until a final result is produced.

* **🟢 Source:** Where data originates (collections, arrays, generators).
* **🔄 Intermediate Operations:** Transform data and return a new stream; they are **lazy** and only execute when needed.
* **🏁 Terminal Operation:** Triggers processing and produces the final result or side-effect.

#### Key Concepts

* **⏳ Lazy Evaluation:** Intermediate operations build the pipeline but don’t run until a terminal operation is called.
* **⬇️ Pull-Based Model:** Terminal operation pulls elements through the pipeline one by one.
* **⚡ Short-Circuiting:** Some operations like `limit()` or `anyMatch()` stop processing early for efficiency.

<figure><img src="../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>



<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>



<figure><img src="../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

***

### 🌊 Creating Stream Sources

#### 1️⃣ Creating Finite Streams

Finite streams have a known size:

*   **From explicit values:**

    ```java
    javaCopyEditStream<String> s = Stream.of("a", "b", "c");
    ```
*   **From collections:**

    ```java
    javaCopyEditList<String> list = List.of("x", "y", "z");
    Stream<String> streamFromList = list.stream();
    ```
*   **From arrays:**

    ```java
    javaCopyEditString[] array = {"1", "2", "3"};
    Stream<String> streamFromArray = Arrays.stream(array);
    ```

#### 2️⃣ Creating Infinite Streams

Infinite streams produce unlimited data; use with care:

*   **Using generate():**

    ```java
    javaCopyEditStream<String> infiniteStream = Stream.generate(() -> "Elsa");
    infiniteStream.limit(3).forEach(System.out::println); // Elsa Elsa Elsa
    ```
*   **Using iterate():**

    ```java
    javaCopyEditStream<Integer> infiniteNumbers = Stream.iterate(1, n -> n + 1);
    infiniteNumbers.skip(5).limit(2).forEach(System.out::println); // 6 7
    ```

> 💡 **Always use `limit()` or similar to avoid infinite loops with infinite streams.**

#### 3️⃣ Reviewing Stream Creation Methods

* Use finite streams when size is known and bounded.
* Use infinite streams for data that can be generated on-demand but always limit.
* Understanding stream sources helps with performance and correct usage.

***

### 📍 Using Common Terminal Operations

Terminal operations consume the stream and produce a result or side effect.

#### 1️⃣ Counting

Count elements in a stream:

```java
javaCopyEditlong count = Stream.of("a", "b", "c").count(); // 3
```

#### 2️⃣ Finding the Minimum and Maximum

Find minimum or maximum element with a comparator:

```java
javaCopyEditOptional<String> min = Stream.of("apple", "banana", "pear").min(String::compareTo);
min.ifPresent(System.out::println); // apple
```

#### 3️⃣ Finding a Value

*   Find any element (useful in parallel streams):

    ```java
    javaCopyEditStream<String> s = Stream.of("a", "b", "c");
    s.findAny().ifPresent(System.out::println); // could be any element
    ```
*   Find the first element:

    ```java
    javaCopyEditStream<String> s2 = Stream.of("a", "b", "c");
    s2.findFirst().ifPresent(System.out::println); // a
    ```

#### 4️⃣ Matching

Match elements with predicates:

```java
javaCopyEditboolean anyStartsWithA = Stream.of("apple", "banana").anyMatch(s -> s.startsWith("a")); // true
boolean allStartWithA = Stream.of("apple", "avocado").allMatch(s -> s.startsWith("a")); // true
boolean noneStartWithZ = Stream.of("apple", "banana").noneMatch(s -> s.startsWith("z")); // true
```

#### 5️⃣ Iterating

Perform an action for each element:

```java
javaCopyEditStream.of("a", "b", "c").forEach(System.out::print); // abc
```

> ⚠️ **Streams cannot be reused after a terminal operation. Calling a terminal operation closes the stream.**

#### 6️⃣ Reducing

Combine elements into one value:

```java
javaCopyEdit// Sum integers starting from 0
int sum = Stream.of(1, 2, 3).reduce(0, (a, b) -> a + b); // 6

// Multiply without identity - returns Optional
Optional<Integer> product = Stream.of(3, 5, 6).reduce((a, b) -> a * b);
product.ifPresent(System.out::println); // 90

// Reduce with different types (count characters)
int length = Stream.of("w", "o", "l", "f!").reduce(
    0,
    (i, s) -> i + s.length(),
    Integer::sum);
System.out.println(length); // 5
```

#### 7️⃣ Collecting

Collect elements into collections or other data structures.

*   **Manual collector:**

    ```java
    javaCopyEditStringBuilder sb = Stream.of("w", "o", "l", "f")
        .collect(StringBuilder::new, StringBuilder::append, StringBuilder::append);
    System.out.println(sb); // wolf
    ```
*   **Using predefined collectors:**

    ```java
    javaCopyEditList<String> list = Stream.of("w", "o", "l", "f").collect(Collectors.toList());
    Set<String> set = Stream.of("w", "o", "l", "f").collect(Collectors.toSet());
    TreeSet<String> sortedSet = Stream.of("w", "o", "l", "f").collect(Collectors.toCollection(TreeSet::new));
    ```

***

### 🔄 Using Common Intermediate Operations

Intermediate operations are lazy and return a new stream.

#### 1️⃣ Filtering

Keep elements that satisfy a predicate:

```java
javaCopyEditStream.of("monkey", "gorilla", "bonobo")
    .filter(s -> s.startsWith("m"))
    .forEach(System.out::println); // monkey
```

#### 2️⃣ Removing Duplicates

Remove duplicate elements:

```java
javaCopyEditStream.of("duck", "duck", "goose")
    .distinct()
    .forEach(System.out::println); // duck goose
```

#### 3️⃣ Restricting by Position

Skip and limit elements:

```java
javaCopyEditStream.iterate(1, n -> n + 1)
    .skip(5)
    .limit(2)
    .forEach(System.out::println); // 6 7
```

#### 4️⃣ Mapping

Transform elements:

```java
javaCopyEditStream.of("monkey", "gorilla", "bonobo")
    .map(String::length)
    .forEach(System.out::println); // 6 7 6
```

#### 5️⃣ Using flatMap

Flatten nested streams:

```java
javaCopyEditStream.of(List.of("a"), List.of("b", "c"))
    .flatMap(List::stream)
    .forEach(System.out::println); // a b c
```

#### 6️⃣ Sorting

Sort elements:

```java
javaCopyEditStream.of("c", "b", "a")
    .sorted()
    .forEach(System.out::println); // a b c

Stream.of("c", "b", "a")
    .sorted(Comparator.reverseOrder())
    .forEach(System.out::println); // c b a
```

> ⚠️ `sorted(Comparator::reverseOrder)` **won't compile** — use method call syntax instead.

#### 7️⃣ Taking a Peek

Useful for debugging pipelines:

```java
javaCopyEditStream.of("one", "two", "three")
    .peek(s -> System.out.println("peeked: " + s))
    .map(String::toUpperCase)
    .forEach(System.out::println);
```

> ⚠️ Avoid mutating data inside `peek()`; it's intended only for debugging.

***

### 🧠 Putting Together the Pipeline

Example combining multiple operations:

```java
javaCopyEditList<String> list = List.of("java", "code", "stream", "api");

list.stream()
    .filter(s -> s.length() == 4)
    .sorted()
    .limit(2)
    .forEach(System.out::println);
// Output:
// code
// java
```

**Step-by-step:**

1. Create a stream from the list.
2. Filter strings of length 4.
3. Sort alphabetically.
4. Limit to first two.
5. Print each element.

> ⚠️ **Caution:** Using `sorted()` on infinite streams causes the program to hang, as it waits for all elements. Always apply `limit()` before `sorted()` on infinite streams.
