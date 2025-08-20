# Working with Built-in Functional Interfaces

## 🔷 **Working with Built-in Functional Interfaces**

* Java provides **many general-purpose functional interfaces** in `java.util.function`.
* Using built-in interfaces avoids writing your own for common lambda use cases.
* Interfaces use **generics** with `<T>`, `<U>`, `<R>` for input and return types:
  * `T` = input type 1
  * `U` = input type 2 (if needed)
  * `R` = return type

***

## 1️⃣ Implementing Supplier

* `Supplier<T>` provides a value of type `T` with no input parameters.
* Method: `T get()`

**Example:**

```java
javaCopyEditSupplier<LocalDate> s1 = LocalDate::now;
Supplier<LocalDate> s2 = () -> LocalDate.now();

LocalDate d1 = s1.get();
LocalDate d2 = s2.get();
```

* Also works with constructor references:

```java
javaCopyEditSupplier<StringBuilder> s = StringBuilder::new;
System.out.println(s.get()); // prints empty string builder
```

***

## 2️⃣ Implementing Consumer and BiConsumer

* `Consumer<T>` consumes a value (input) but returns nothing (`void`).
* Method: `void accept(T t)`
* `BiConsumer<T, U>` consumes two values, returns nothing.
* Method: `void accept(T t, U u)`

**Examples:**

```java
javaCopyEditConsumer<String> c1 = System.out::println;
c1.accept("Annie"); // prints "Annie"

var map = new HashMap<String, Integer>();
BiConsumer<String, Integer> b1 = map::put;
b1.accept("chicken", 7);
```

***

## 3️⃣ Implementing Predicate and BiPredicate

* `Predicate<T>` tests a condition on `T`, returns `boolean`.
* Method: `boolean test(T t)`
* `BiPredicate<T, U>` tests condition on two inputs.
* Method: `boolean test(T t, U u)`

**Examples:**

```java
javaCopyEditPredicate<String> p1 = String::isEmpty;
System.out.println(p1.test("")); // true

BiPredicate<String, String> b1 = String::startsWith;
System.out.println(b1.test("chicken", "chick")); // true
```

***

## 4️⃣ Implementing Function and BiFunction

* `Function<T, R>` transforms `T` to `R`.
* Method: `R apply(T t)`
* `BiFunction<T, U, R>` transforms `(T, U)` to `R`.
* Method: `R apply(T t, U u)`

**Examples:**

```java
javaCopyEditFunction<String, Integer> f1 = String::length;
System.out.println(f1.apply("cluck")); // 5

BiFunction<String, String, String> b1 = String::concat;
System.out.println(b1.apply("baby ", "chick")); // baby chick
```

***

## 5️⃣ Implementing UnaryOperator and BinaryOperator

* **Specialized Function interfaces** where input and output types are the same.
* `UnaryOperator<T>` extends `Function<T, T>`
  * Method: `T apply(T t)`
* `BinaryOperator<T>` extends `BiFunction<T, T, T>`
  * Method: `T apply(T t1, T t2)`

**Examples:**

```java
javaCopyEditUnaryOperator<String> u1 = String::toUpperCase;
System.out.println(u1.apply("chirp")); // CHIRP

BinaryOperator<String> b1 = String::concat;
System.out.println(b1.apply("baby ", "chick")); // baby chick
```

***

## 6️⃣ Checking Functional Interfaces

* Know **method name**, **return type**, and **number of parameters** for these interfaces.
* Examples to identify interfaces:

| Situation                                     | Functional Interface                                                                         |
| --------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Returns String, no parameters                 | `Supplier<String>`                                                                           |
| Returns Boolean, takes one String parameter   | `Function<String, Boolean>` (not Predicate, since `Predicate` returns `boolean` primitive)   |
| Returns Integer, takes two Integer parameters | `BinaryOperator<Integer>` or `BiFunction<Integer,Integer,Integer>` (prefer `BinaryOperator`) |

***

## 7️⃣ Using Convenience Methods on Functional Interfaces

* Many interfaces provide **default methods** to combine or chain logic.

| Interface | Methods & Description                                 |
| --------- | ----------------------------------------------------- |
| Predicate | `and()`, `or()`, `negate()` — combine or invert tests |
| Consumer  | `andThen()` — runs consumers in sequence              |
| Function  | `andThen()`, `compose()` — chain function calls       |

**Example combining Predicates:**

```java
javaCopyEditPredicate<String> egg = s -> s.contains("egg");
Predicate<String> brown = s -> s.contains("brown");

Predicate<String> brownEggs = egg.and(brown);
Predicate<String> otherEggs = egg.and(brown.negate());
```

**Example chaining Consumers:**

```java
javaCopyEditConsumer<String> c1 = x -> System.out.print("1: " + x);
Consumer<String> c2 = x -> System.out.print(",2: " + x);

Consumer<String> combined = c1.andThen(c2);
combined.accept("Annie"); // Output: 1: Annie,2: Annie
```

**Example chaining Functions:**

```java
javaCopyEditFunction<Integer, Integer> before = x -> x + 1;
Function<Integer, Integer> after = x -> x * 2;

Function<Integer, Integer> combined = after.compose(before);
System.out.println(combined.apply(3)); // 8
```

***

## 8️⃣ Learning the Functional Interfaces for Primitives

Java provides specialized functional interfaces for primitives to avoid boxing/unboxing overhead.

***

#### 8.1 Functional Interfaces for **boolean**

* `BooleanSupplier`
  * Method: `boolean getAsBoolean()`

**Example:**

```java
javaCopyEditBooleanSupplier b1 = () -> true;
BooleanSupplier b2 = () -> Math.random() > 0.5;
System.out.println(b1.getAsBoolean()); // true
System.out.println(b2.getAsBoolean()); // true or false randomly
```

***

#### 8.2 Functional Interfaces for **double, int, and long**

| Interface          | Return Type | Method Name      | Parameters (#) |
| ------------------ | ----------- | ---------------- | -------------- |
| DoubleSupplier     | double      | `getAsDouble()`  | 0              |
| IntSupplier        | int         | `getAsInt()`     | 0              |
| LongSupplier       | long        | `getAsLong()`    | 0              |
| DoubleConsumer     | void        | `accept(double)` | 1              |
| IntConsumer        | void        | `accept(int)`    | 1              |
| LongConsumer       | void        | `accept(long)`   | 1              |
| DoublePredicate    | boolean     | `test(double)`   | 1              |
| IntPredicate       | boolean     | `test(int)`      | 1              |
| LongPredicate      | boolean     | `test(long)`     | 1              |
| DoubleFunction\<R> | R           | `apply(double)`  | 1              |
| IntFunction\<R>    | R           | `apply(int)`     | 1              |
| LongFunction\<R>   | R           | `apply(long)`    | 1              |

* Many primitive functional interfaces remove generics and use method names indicating primitive types.
* Example: to convert a double to int:

```java
javaCopyEditDoubleToIntFunction f1 = x -> 1;
int result = f1.applyAsInt(1.0);
```

***

## **Summary Tips**

* Memorize **Table 8.4** (common generic functional interfaces) and **Table 8.6** (primitive variants).
* Use **method names** and **parameters count** to identify interfaces.
* Use **convenience default methods** to compose or chain functional interfaces for cleaner code.
* Understand that **method references** are a concise way to implement these interfaces.
* Practice mapping lambda signatures to correct functional interfaces.
