# Working with Parallel Streams

### 🧠 **Conceptual Overview and Analogy**

A **serial stream** is like a single cashier processing customers one at a time in a queue.

A **parallel stream**, in contrast, is like opening multiple cashiers: each one serves a different customer concurrently, reducing wait time — if done correctly.

Parallel streams in Java allow your stream pipelines to automatically utilize multiple CPU cores without managing threads manually.

> 💡 **Parallelism = Concurrency + Coordination**

***

### ⚙️ **Creating Parallel Streams**

Java provides **two simple ways** to create parallel streams:

```java
javaCopyEditList<Integer> list = List.of(1, 2, 3);

Stream<Integer> s1 = list.stream().parallel();     // Convert an existing stream
Stream<Integer> s2 = list.parallelStream();        // Create directly from collection
```

#### 📌 Key Points

* Use `stream().parallel()` or `parallelStream()`
* Use `.isParallel()` to check if a stream is parallel
* Not all operations preserve parallelism; be cautious chaining

***

### ⚡ **Performing a Parallel Decomposition**

#### 🔧 **Decomposition in Action**

```java
javaCopyEditprivate static int doWork(int input) {
    try { Thread.sleep(5000); } catch (InterruptedException e) {}
    return input;
}
```

#### ⏳ **Serial Version**

```java
javaCopyEditList.of(1, 2, 3, 4, 5)
    .stream()
    .map(w -> doWork(w))
    .forEach(System.out::print);
```

📤 Output:

```
cssCopyEdit1 2 3 4 5
Time: 25 seconds
```

#### 🚀 **Parallel Version**

```java
javaCopyEditList.of(1, 2, 3, 4, 5)
    .parallelStream()
    .map(w -> doWork(w))
    .forEach(System.out::print);
```

📤 Output:

```
cssCopyEdit3 2 1 5 4
Time: 5 seconds
```

> ⚠️ **Unpredictable order** unless using `forEachOrdered()`.

***

### 🔄 **Processing Parallel Reductions**

#### 1️⃣ **Order-Sensitive Operations**

* Methods like `findAny()`, `limit()`, and `skip()` may behave differently in parallel.
* Use `forEachOrdered()` if **result order matters**:

```java
javaCopyEdit.parallelStream().forEachOrdered(System.out::print);
```

***

#### 2️⃣ **Combining Results with `reduce()`**

**Syntax:**

```java
javaCopyEdit<U> U reduce(U identity,
             BiFunction<U,? super T,U> accumulator,
             BinaryOperator<U> combiner)
```

**✅ Correct Example**

```java
javaCopyEditList.of('w','o','l','f')
    .parallelStream()
    .reduce("", 
            (s1, c) -> s1 + c, 
            (s2, s3) -> s2 + s3);
// Output: wolf
```

**❌ Problematic Example**

```java
javaCopyEditList.of(1, 2, 3)
    .parallelStream()
    .reduce(0, (a, b) -> a - b);  // NOT associative
```

📛 Can output different values due to non-associativity.

> ⚠️ **Exam Tip:** Use the **3-arg `reduce()`** in parallel to supply a proper combiner.

***

#### 3️⃣ **Combining Results with `collect()`**

**Syntax:**

```java
javaCopyEdit<R> R collect(Supplier<R> supplier,
              BiConsumer<R, ? super T> accumulator,
              BiConsumer<R, R> combiner)
```

✅ **Correct Usage with Concurrent Collection**:

```java
javaCopyEditStream.of("w", "o", "l", "f").parallel()
    .collect(ConcurrentSkipListSet::new,
             Set::add,
             Set::addAll);
// Output: [f, l, o, w]
```

> 📌 Always use a **concurrent collection** in parallel collectors to avoid race conditions.

***

#### 4️⃣ **Performing a Parallel Reduction on a Collector**

**✅ Requirements for a Collector to Support Parallelism**

| Condition                                 | Must Be True |
| ----------------------------------------- | ------------ |
| Stream is parallel                        | ✅            |
| Collector is `CONCURRENT`                 | ✅            |
| Either stream or collector is `UNORDERED` | ✅            |

#### 🚫 **Example: Not Parallel**

```java
javaCopyEditstream.parallel().collect(Collectors.toSet());  // Not CONCURRENT
```

#### ✅ **Example: Parallel**

```java
javaCopyEditStream<String> ohMy = Stream.of("lions", "tigers", "bears").parallel();
ConcurrentMap<Integer, String> map = ohMy
    .collect(Collectors.toConcurrentMap(String::length,
                                        k -> k,
                                        (s1, s2) -> s1 + "," + s2));
// Output: {5=lions,bears, 6=tigers}
```

***

### 🧹 **Avoiding Stateful Streams**

#### ❌ **Stateful (Don’t Do This!)**

```java
javaCopyEditpublic List<Integer> addValues(IntStream source) {
    var data = Collections.synchronizedList(new ArrayList<>());
    source.filter(s -> s % 2 == 0)
          .forEach(i -> data.add(i));
    return data;
}
```

* Output is unpredictable in parallel.
* Risk of **side effects** and incorrect order.

#### ✅ **Stateless Alternative**

```java
javaCopyEditpublic List<Integer> addValuesBetter(IntStream source) {
    return source.filter(s -> s % 2 == 0)
                 .boxed()
                 .collect(Collectors.toList());
}
```

* Produces **consistent** and **thread-safe** results.
* Recommended for both serial and parallel streams.

***

### 📝 **Exam Tips Recap**

✅ Know how to create and identify parallel streams\
✅ `reduce()` and `collect()` must use associative/stateless operations\
✅ Use concurrent collections for safe parallel reductions\
✅ Avoid stateful lambda expressions\
✅ Prefer `forEachOrdered()` for consistent output\
✅ Understand how characteristics affect `collect()` parallelism

***

### 🎯 **Final Thought**

Parallel streams are a powerful concurrency feature in Java, but **they require discipline**. Always consider whether your stream operations:

* ✅ Are **stateless**
* ✅ Use **associative** reducers
* ✅ Avoid **side effects**
* ✅ Respect **order**, if needed

Used wisely, they can **drastically improve performance** in compute-heavy, stateless pipelines.
