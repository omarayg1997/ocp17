# Summary

## 📚 Summary: Optional, Streams, and Collectors Essentials

***

### 🎯 Optional Overview

* `Optional<T>` can **either hold a value or be empty**.
* Common methods:
  * `isPresent()` — check if a value exists.
  * `get()` — retrieve the value (if present).
  * `orElse(T t)` — return a default value if empty.
  * `orElseThrow()` — throw an exception if empty.
  * Functional variants:
    * `ifPresent(Consumer c)` — execute action if value present.
    * `orElseGet(Supplier s)` — lazily provide default.
    * `orElseThrow(Supplier s)` — lazily throw exception.
* Primitive specializations:
  * `OptionalInt`, `OptionalLong`, `OptionalDouble`
  * Use `getAsInt()`, `getAsLong()`, `getAsDouble()` respectively.

***

### 🔄 Stream Pipeline Structure

* **Three parts**:
  1. **Source** — where the data comes from (e.g., collections, arrays).
  2. **Intermediate operations** (zero or more) — transformations like:
     * `filter()`
     * `map()`
     * `flatMap()`
     * `sorted()`
  3. **Terminal operation** — triggers the processing, e.g.:
     * `count()`
     * `forEach()`
     * `allMatch()`
* Streams are **lazily evaluated** — intermediate operations execute only when a terminal operation runs.

***

### 🔢 Primitive Streams

* Specialized streams for primitives:
  * `IntStream`, `LongStream`, `DoubleStream`
* Additional methods for ranges:
  * `range(startInclusive, endExclusive)`
  * `rangeClosed(startInclusive, endInclusive)`
* Useful terminal operations:
  * `average()`
  * `max()`
  * `sum()`
  * `summaryStatistics()` — provides multiple stats at once.

***

### 🧮 Collectors and Grouping

* **Collectors** convert streams into collections or aggregate results.
* **Grouping** creates maps grouped by a classifier function:
  * Example: group strings by length.
* **Partitioning** divides data into two groups (`true` and `false`) based on a predicate.
* **Teeing collector** combines results from two collectors into one object.

***

### 📝 Key Reminders

* Memorize important tables (like Table 10.6 and 10.7) about streams and collectors.
* Watch for **type incompatibilities** when using generics.
* Streams take **lambdas or method references** that execute lazily.
