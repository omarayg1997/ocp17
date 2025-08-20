# Summary

#### Summary of Chapter on Strings, Arrays, Math, and Date/Time APIs

#### ✅ **String**

* Immutable sequence of characters.
* Constructors are optional; string literals use the string pool.
* `+` operator concatenates Strings (creates new String if either operand is String).
* `==` checks reference equality (same object).
* `equals()` checks value/content equality.
* Common methods: `length()`, `substring()`, `indexOf()`, `toLowerCase()`, etc.

#### ✅ **StringBuilder**

* Mutable sequence of characters.
* Most methods return `this` for chaining.
* More efficient for frequent modifications than `String`.
* `==` and `equals()` check reference equality (not content).
* Use `toString()` to convert to `String`.

#### ✅ **Arrays**

* Fixed-size structure for primitives or object references.
* Declaration: `int[] a = new int[5];`
* Access via 0-based indexing: `a[0]`, `a[a.length - 1]`.
* `Arrays.sort()` for sorting.
* `Arrays.binarySearch()` for search in sorted arrays.
* `Arrays.compare()` and `Arrays.mismatch()` for comparing arrays.
* Support varargs (`...`) in method parameters.
* Multidimensional arrays can be jagged (e.g., `int[][] a = new int[2][];`).

#### ✅ **Math Class**

* Static utility methods: `Math.min()`, `Math.max()`, `Math.round()`, `Math.random()`.
* Most methods work on all numeric types; some limited to `double`/`float`.

#### ✅ **Date and Time APIs (java.time)**

* `LocalDate` → date only.
* `LocalTime` → time only.
* `LocalDateTime` → both date and time.
* Immutable classes; use factory methods: `now()`, `of(...)`.
* Use `plusXxx()` / `minusXxx()` to modify values (returns new instance).
* `Period` represents a human-readable amount of time (e.g., `Period.ofDays(5)`).
