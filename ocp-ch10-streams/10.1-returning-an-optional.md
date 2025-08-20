# Returning an Optional

## ✅ Returning an Optional

Java’s `Optional<T>` is a **container object** that may or may not contain a non-null value. It provides a clean, null-safe way to represent optional or absent data, helping avoid the pitfalls of null references.

<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

***

### 📦 Creating an Optional

Instead of returning `null` to indicate missing data, return an `Optional` to clearly express presence or absence.

#### Why use Optional?

Imagine calculating an average of scores:

* If scores exist → return the average wrapped in an `Optional` (e.g., `Optional[95.0]`)
* If no scores → no valid average → return `Optional.empty()` to indicate absence.

#### Common factory methods to create Optionals:

* `Optional.empty()` — creates an empty Optional (no value)
* `Optional.of(value)` — creates Optional containing a **non-null** value (throws NPE if value is null)
* `Optional.ofNullable(value)` — creates Optional containing value if non-null, else empty

#### Example: average() method returning Optional

```java
javaCopyEditpublic static Optional<Double> average(int... scores) {
    if (scores.length == 0) return Optional.empty();
    int sum = 0;
    for (int score : scores) sum += score;
    return Optional.of((double) sum / scores.length);
}
```

#### Calling the method

```java
javaCopyEditSystem.out.println(average(90, 100)); // Optional[95.0]
System.out.println(average());        // Optional.empty
```

***

### 🔎 Dealing with an Empty Optional

Handling values inside an Optional safely and cleanly is essential.

#### 1. Using `isPresent()` and `get()`

```java
javaCopyEditOptional<Double> opt = average(90, 100);
if (opt.isPresent()) {
    System.out.println(opt.get()); // prints 95.0
}
```

> ⚠️ **Warning:** Calling `get()` on an empty Optional throws `NoSuchElementException`.

```java
javaCopyEditOptional<Double> opt = average();
System.out.println(opt.get()); // ❌ Throws exception
```

***

### 🔧 Examples of Handling Optional Gracefully

#### `ifPresent()`

Runs the given action only if a value exists:

```java
javaCopyEditopt.ifPresent(System.out::println); // prints value if present
```

Acts like `if (isPresent()) { ... }` but more functional and concise.

***

#### `orElse()` and `orElseGet()`

Provide a default value if Optional is empty:

```java
javaCopyEditSystem.out.println(opt.orElse(Double.NaN));             // returns default value eagerly
System.out.println(opt.orElseGet(() -> Math.random())); // computes default lazily
```

* `orElse()` always evaluates the default value, even if not needed.
* `orElseGet()` evaluates the default **only if** Optional is empty (preferred if default is costly to compute).

***

#### `orElseThrow()` and `orElseThrow(Supplier)`

Throw exceptions when value is absent:

```java
javaCopyEditSystem.out.println(opt.orElseThrow()); // Throws NoSuchElementException if empty

System.out.println(opt.orElseThrow(() -> new IllegalStateException())); 
// Throws custom exception if empty
```

> ⚠️ Don’t use `orElseGet(() -> new Exception())` unless `Optional` is of exception type — this causes compilation errors due to type mismatch.

***

### 🤔 Is Optional the Same as null?

No! `Optional` is a **better alternative** to returning `null` because:

* It clearly indicates the possible absence of a value.
* It forces callers to handle absence explicitly, improving code safety.
* It avoids NullPointerExceptions and reduces boilerplate null checks.

***

### ✅ Summary Points for the Exam

* `Optional` is a container that may or may not hold a **non-null** value.
* Use `Optional.empty()` to represent no value (avoid `null`).
* Use `Optional.ofNullable(value)` when value might be null.
* Calling `get()` on empty Optional throws `NoSuchElementException`.
* Prefer safer methods like `ifPresent()`, `orElse()`, `orElseGet()`, and `orElseThrow()`.
* Use functional style to avoid complex `if/else` and null checks.
* Be mindful of **type compatibility** when using suppliers in `orElseGet()` and `orElseThrow()`.
