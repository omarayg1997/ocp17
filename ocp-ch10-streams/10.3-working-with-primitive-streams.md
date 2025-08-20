# Working with Primitive Streams

## 🧠 Working with Primitive Streams

### 📘 Conceptual Overview and Analogy

In Java, a **stream pipeline** allows you to process a sequence of elements using declarative, functional-style operations. However, when working with **primitive types** (like `int`, `long`, and `double`), using the regular `Stream<T>` class incurs **performance costs** due to boxing and unboxing between primitive values and their wrapper classes (like `Integer`, `Double`).

To overcome this, Java provides **primitive stream types** — `IntStream`, `LongStream`, and `DoubleStream`. These classes offer optimized performance and include **specialized methods** for numeric operations like `sum()`, `average()`, and `range()`.

Think of primitive streams as **highways built for small cars (primitives)** — they're faster and don't carry the overhead of regular traffic (object streams).

***

### 🧱 Primitive Stream Types

* `IntStream` → for `int`, `short`, `byte`, `char`
* `LongStream` → for `long`
* `DoubleStream` → for `double`, `float`

#### ✅ Why Use Primitive Streams?

* Avoids unnecessary boxing/unboxing.
* Offers specialized math/statistics methods.
* Enables performance-optimized pipelines.
* Required when working with APIs that demand primitive processing.

***

### 🌊 Creating Primitive Streams

#### 🛠 Factory Methods

```java
javaCopyEditDoubleStream empty = DoubleStream.empty(); // Empty stream

DoubleStream oneValue = DoubleStream.of(3.14);
DoubleStream varargs = DoubleStream.of(1.0, 1.1, 1.2);
```

#### ♾ Infinite Streams

```java
javaCopyEditDoubleStream random = DoubleStream.generate(Math::random);
random.limit(3).forEach(System.out::println); // Infinite, limited to 3
```

```java
javaCopyEditDoubleStream fractions = DoubleStream.iterate(0.5, d -> d / 2);
fractions.limit(3).forEach(System.out::println); // 0.5, 0.25, 0.125
```

#### 🔢 Counting with `iterate()`

```java
javaCopyEditIntStream count = IntStream.iterate(1, n -> n + 1).limit(5);
count.forEach(System.out::print); // Output: 12345
```

#### 📏 Preferred: `range()` and `rangeClosed()`

```java
javaCopyEditIntStream range = IntStream.range(1, 6); // 1 to 5
IntStream rangeClosed = IntStream.rangeClosed(1, 5); // 1 to 5 inclusive
```

* `range(start, end)` → exclusive of `end`
* `rangeClosed(start, end)` → inclusive of `end`

🧠 **Exam Tip**: Know the difference between `range()` and `rangeClosed()` — this is a favorite exam trap!

***

### 🔄 Mapping Between Stream Types

#### 🎯 Object to Primitive

```java
javaCopyEditStream<String> objStream = Stream.of("penguin", "fish");
IntStream intStream = objStream.mapToInt(String::length); // 7, 4
```

#### 🧳 Primitive to Object

```java
javaCopyEditIntStream ints = IntStream.of(1, 2, 3);
Stream<Integer> boxed = ints.boxed(); // Stream<Integer>
```

#### 🌐 Flat Mapping

```java
javaCopyEditList<Integer> nums = List.of(1, 2, 3);
IntStream flat = nums.stream().flatMapToInt(x -> IntStream.of(x));
```

🧠 **Use Case**: When converting nested collections into a flat stream of primitives.

***

### 🧩 Using Optionals with Primitive Streams

#### ❗ Motivation

Primitive streams do **not** use `Optional<T>` (which would require boxing), but instead use:

* `OptionalInt`
* `OptionalDouble`
* `OptionalLong`

#### 🧪 Example: Calculating an Average

```java
javaCopyEditIntStream stream = IntStream.rangeClosed(1, 10);
OptionalDouble average = stream.average();

System.out.println(average.getAsDouble()); // 5.5
```

* `getAsXxx()` — returns primitive value.
* `orElseGet()` — fallback value.
* `ifPresent()` — acts only if a value exists.

#### 🔍 Behavior with `sum()`

```java
javaCopyEditLongStream longs = LongStream.of(5, 10);
long sum = longs.sum(); // Always returns a long
```

🧠 **Key Point**: `sum()` returns 0 on empty streams — not an Optional.

***

### 📊 Summarizing Statistics

#### ❓ Problem

Streams are **consumed** after a terminal operation. So, calling `min()`, `max()`, and `average()` would require **multiple traversals** — unless we use:

#### 📦 Solution: `summaryStatistics()`

```java
javaCopyEditprivate static int range(IntStream ints) {
    IntSummaryStatistics stats = ints.summaryStatistics();
    if (stats.getCount() == 0) throw new RuntimeException();
    return stats.getMax() - stats.getMin();
}
```

#### 📌 Provided Stats:

* `getMin()`
* `getMax()`
* `getAverage()`
* `getSum()`
* `getCount()`

```java
javaCopyEditIntStream s = IntStream.of(10, 20, 30);
int result = range(s); // 20 (30 - 10)
```

🧠 **Exam Tip**: Remember that `summaryStatistics()` is a one-pass solution for multiple terminal operations.

***

### 📚 Exam Essentials Recap

✅ Know the three primitive stream types: `IntStream`, `LongStream`, `DoubleStream`\
✅ Use `range()` and `rangeClosed()` for efficient looping\
✅ Primitive streams avoid boxing — optimized performance\
✅ Specialized `OptionalXxx` classes replace `Optional<T>`\
✅ Use `summaryStatistics()` when multiple metrics are needed in one pass\
✅ Know how to map between primitive and object streams

* Summary statistics provide:

| Method       | Description                        |
| ------------ | ---------------------------------- |
| getCount()   | Number of elements                 |
| getAverage() | Average (double, 0 if empty)       |
| getSum()     | Sum (int, long, or double)         |
| getMin()     | Minimum value (max value if empty) |
| getMax()     | Maximum value (min value if empty) |
