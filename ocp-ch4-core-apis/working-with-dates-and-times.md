# Working with Dates and Times

### 📚 Conceptual Overview and Analogy

#### Why We Need Robust Date/Time APIs

Imagine organizing an international video call between teams in New York, London, and Tokyo. Saying "meet at 10:00 AM" isn’t enough. Whose 10:00 AM? Are we considering daylight saving time? What happens when a month has fewer than 31 days? These real-world issues require a flexible, consistent, and immutable way to model time.

#### From Legacy to Modern APIs

Older classes like `java.util.Date` and `java.util.Calendar` were mutable, thread-unsafe, and error-prone (e.g., months were zero-indexed). Java 8 introduced the `java.time` package, inspired by the Joda-Time library, to provide:

* **Immutable** types
* **Type safety** (e.g., dates vs. times vs. date-times)
* **Clear API** for time zones, formatting, and arithmetic

***

## 🛠️ Creating Dates and Times

***

### ✅ Importing Time APIs

```java
import java.time.*;       // core classes like LocalDate, LocalTime
import java.time.temporal.*; // for TemporalUnit and ChronoUnit
import java.time.zone.*;  // for time-zone-related functionality
```

***

### 📦 Four Core Classes (Exam Focus)

| Class           | What It Represents                                     | Time Zone Support |
| --------------- | ------------------------------------------------------ | ----------------- |
| `LocalDate`     | A date only (e.g., 2022-12-25)                         | ❌ No              |
| `LocalTime`     | A time only (e.g., 10:15:30)                           | ❌ No              |
| `LocalDateTime` | Both date and time (e.g., 2022-12-25T10:15)            | ❌ No              |
| `ZonedDateTime` | Date + time + time zone (e.g., 2022-12-25T10:15-05:00) | ✅ Yes             |

***

### 🧭 Getting the Current Time

```java
LocalDate date = LocalDate.now();
LocalTime time = LocalTime.now();
LocalDateTime dateTime = LocalDateTime.now();
ZonedDateTime zoned = ZonedDateTime.now();
```

Each `now()` method uses the system's default clock and time zone.

***

### 📅 Creating Specific Dates/Times

#### 🔹 `LocalDate.of(...)`

```java
LocalDate d1 = LocalDate.of(2022, 1, 20);
LocalDate d2 = LocalDate.of(2022, Month.JANUARY, 20);
```

> Months start at **1**, unlike zero-based arrays. Using an invalid date throws `DateTimeException`.

#### 🔹 `LocalTime.of(...)`

```java
LocalTime t1 = LocalTime.of(6, 15);
LocalTime t2 = LocalTime.of(6, 15, 30);
LocalTime t3 = LocalTime.of(6, 15, 30, 1_000_000); // nanoseconds
```

#### 🔹 `LocalDateTime.of(...)`

```java
LocalDateTime dt1 = LocalDateTime.of(2022, 1, 20, 6, 15);
LocalDateTime dt2 = LocalDateTime.of(date, time);
```

***

### 🌍 Creating Time Zone–Aware Dates

#### Step 1: Get a `ZoneId`

```java
ZoneId zone = ZoneId.of("US/Eastern");
```

#### Step 2: Create a `ZonedDateTime`

```java
ZonedDateTime zdt = ZonedDateTime.of(2022, 1, 20, 6, 15, 30, 0, zone);
// or
ZonedDateTime zdt2 = ZonedDateTime.of(dateTime, zone);
```

> 🔒 You cannot use `new` with these classes. They use static factory methods (factory pattern).



### <mark style="color:$success;">🏭 Factory Method Pattern — Detailed Java Explanation</mark>

***

#### <mark style="color:$success;">🔍 What Is It?</mark>

<mark style="color:$success;">The</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**Factory Method Pattern**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**design pattern**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">used to</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**create objects**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">in a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**controlled way**</mark><mark style="color:$success;">. Instead of calling a constructor using</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`new`</mark><mark style="color:$success;">, you use a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**static method**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(called a</mark> <mark style="color:$success;"></mark>_<mark style="color:$success;">factory method</mark>_<mark style="color:$success;">) that decides</mark> <mark style="color:$success;"></mark>_<mark style="color:$success;">how</mark>_ <mark style="color:$success;"></mark><mark style="color:$success;">the object is created and returned.</mark>

***

#### <mark style="color:$success;">🎯 Real-Life Analogy</mark>

<mark style="color:$success;">Imagine ordering a coffee:</mark>

* <mark style="color:$success;">You</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**don’t go to the factory**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">and build the coffee yourself (that would be like using</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`new`</mark><mark style="color:$success;">).</mark>
* <mark style="color:$success;">You instead</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**ask the barista**</mark><mark style="color:$success;">: “I want a cappuccino.” The barista decides how to prepare it and gives you the finished product.</mark>

<mark style="color:$success;">🟢 You get the right object without worrying about how it was made.</mark>

***

#### <mark style="color:$success;">☕ In Java</mark>

<mark style="color:$success;">Instead of:</mark>

```java
LocalDate date = new LocalDate(2022, 8, 3); // ❌ This doesn't work
```

<mark style="color:$success;">You use a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**factory method**</mark><mark style="color:$success;">:</mark>

```java
LocalDate date = LocalDate.of(2022, 8, 3); // ✅ factory method
```

<mark style="color:$success;">You ask the class: "Please</mark> <mark style="color:$success;"></mark>_<mark style="color:$success;">make me</mark>_ <mark style="color:$success;"></mark><mark style="color:$success;">a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`LocalDate`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">for August 3, 2022."</mark>

***

#### <mark style="color:$success;">🚫 Why Not Use</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`new`</mark><mark style="color:$success;">?</mark>

<mark style="color:$success;">Classes like</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`LocalDate`</mark><mark style="color:$success;">,</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`ZonedDateTime`</mark><mark style="color:$success;">, etc.:</mark>

* <mark style="color:$success;">Are</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**immutable**</mark><mark style="color:$success;">, meaning their state can’t change after creation.</mark>
* <mark style="color:$success;">Have</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**private constructors**</mark><mark style="color:$success;">, so you</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**can’t use**</mark><mark style="color:$success;">**&#x20;**</mark><mark style="color:$success;">**`new`**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">outside the class.</mark>
* <mark style="color:$success;">Must be created through</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**carefully controlled methods**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">to avoid invalid dates, times, or zones.</mark>

***

#### <mark style="color:$success;">✅ Why Use Factory Methods?</mark>

<mark style="color:$success;">Here’s what</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**factory methods**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">help with:</mark>

| Benefit                        | Example / Explanation                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------------------------- |
| ✅ **Validation**               | `LocalDate.of(2022, 13, 1)` → throws error because month 13 is invalid. The factory method checks this. |
| ✅ **Readability**              | `Period.ofDays(10)` is more readable than `new Period(...)`.                                            |
| ✅ **Caching**                  | `Boolean.valueOf(true)` can return a shared instance (no duplication).                                  |
| ✅ **Return subclasses**        | A method might return a different subclass (polymorphism).                                              |
| ✅ **Immutability enforcement** | Prevents mutation and enforces proper state creation.                                                   |

***

#### <mark style="color:$success;">🧱 Structure of Factory Pattern</mark>

<mark style="color:$success;">General idea:</mark>

```java
public class MyClass {
    private MyClass() {} // constructor is private

    public static MyClass of(...) {
        // Validate input, maybe cache, and return a new instance
        return new MyClass(...);
    }
}
```

***

#### <mark style="color:$success;">💡 Examples in Java</mark>

| Class                | Factory Method             |
| -------------------- | -------------------------- |
| `LocalDate`          | `LocalDate.of(2022, 8, 3)` |
| `ZonedDateTime`      | `ZonedDateTime.of(...)`    |
| `Period`             | `Period.ofDays(5)`         |
| `Boolean`            | `Boolean.valueOf(true)`    |
| `List` (via utility) | `List.of(1, 2, 3)`         |

***

#### <mark style="color:$success;">🧠 Summary</mark>

| Feature                  | Factory Method Pattern              |
| ------------------------ | ----------------------------------- |
| 👷‍♂️ Purpose            | Controls object creation            |
| 📦 No `new` keyword      | Uses static method instead          |
| 🧪 Validates input       | Ensures object is created correctly |
| 🔒 Supports immutability | Prevents misuse of constructors     |
| ♻️ May reuse or optimize | Can return shared instances         |

***

## 🔄 Manipulating Dates and Times

***

### 🧊 Immutability Principle

All `java.time` classes are **immutable**. Any change returns a new instance.

```java
var date = LocalDate.of(2022, 1, 20);
date = date.plusDays(2);  // Must reassign!
```

***

### ➕ Adding Values

```java
date = date.plusDays(2);      // 2022-01-22
date = date.plusWeeks(1);     // 2022-01-29
date = date.plusMonths(1);    // 2022-02-28
date = date.plusYears(5);     // 2027-02-28
```

Java adjusts for leap years gracefully. Feb 29 in a non-leap year rolls back to Feb 28.

***

### ➖ Subtracting Values

```java
LocalDateTime dt = LocalDateTime.of(2024, 1, 20, 5, 15);
dt = dt.minusDays(1);
dt = dt.minusHours(10);
dt = dt.minusSeconds(30);
```

***

### ⛓️ Method Chaining

```java
var newDt = LocalDateTime.of(date, time)
                .minusDays(1)
                .minusHours(10)
                .minusSeconds(30);
```

***

### ⚠️ Exam Gotchas

* Forgetting reassignment → no change
* `LocalDate.plusMinutes()` → ❌ Compile error
* Invalid day or month → ❌ Throws `DateTimeException`

***

## 📆 Working with Periods

***

### 📌 What is `Period`?

A `Period` represents a **date-based amount of time**: years, months, days.

#### 🧠 Analogy: Periods are for **calendars** (e.g., monthly rent, yearly subscriptions)

***

### ✍️ Creating Periods

```java
Period p1 = Period.ofYears(1);
Period p2 = Period.of(1, 2, 3); // 1 year, 2 months, 3 days
```

> 🚫 Do NOT chain: `Period.ofYears(1).ofDays(5)` → Only the last one is used!

***

### ➕ Adding Periods

```java
var date = LocalDate.of(2022, 1, 20);
var period = Period.ofMonths(1);

date = date.plus(period); // 2022-02-20
```

You can also pass a period to `LocalDateTime`, but not to `LocalTime`.

***

### 🔁 Looping with Periods

```java
void schedule(LocalDate start, LocalDate end, Period interval) {
    var current = start;
    while (current.isBefore(end)) {
        System.out.println("Event on: " + current);
        current = current.plus(interval);
    }
}
```

***

## ⏱️ Working with Durations

***

### 📌 What is `Duration`?

Represents **time-based amounts** (hours, minutes, seconds, nanoseconds).

#### 🧠 Analogy: Durations are for **clocks** (e.g., stopwatch, elapsed time)

***

### ✍️ Creating Durations

```java
Duration d1 = Duration.ofHours(1);      // PT1H
Duration d2 = Duration.ofMinutes(90);   // PT1H30M
Duration d3 = Duration.of(1, ChronoUnit.DAYS);
```

***

### 📐 Measuring Time Differences

```java
long hours = ChronoUnit.HOURS.between(time1, time2);
```

> ⚠️ Mixing incompatible types throws `DateTimeException`.

***

### 🔧 Truncating Time

```java
LocalTime time = LocalTime.of(3, 12, 45);
LocalTime truncated = time.truncatedTo(ChronoUnit.MINUTES); // 03:12
```

***

### ➕ Adding Durations

```java
LocalTime t = LocalTime.of(6, 15);
Duration d = Duration.ofHours(23);

System.out.println(t.plus(d)); // wraps to next day: 05:15
```

> ⛔ Adding `Duration` to `LocalDate` throws `UnsupportedTemporalTypeException`.

***

## ⚖️ Period vs. Duration

***

| Feature           | Period                       | Duration                     |
| ----------------- | ---------------------------- | ---------------------------- |
| Use Case          | Calendars, schedules         | Clocks, timers               |
| Units Supported   | Years, Months, Days          | Hours, Minutes, Seconds      |
| Works with        | `LocalDate`, `LocalDateTime` | `LocalTime`, `LocalDateTime` |
| Incompatible With | `LocalTime`                  | `LocalDate`                  |

> Period strings start with `"P"`, Duration with `"PT"`.

***

## 🌍 Working with Instants

***

### ⏳ Capturing Elapsed Time

```java
Instant start = Instant.now();
// ... do something ...
Instant end = Instant.now();
System.out.println(Duration.between(start, end).toMillis() + "ms");
```

***

### 🕓 Converting ZonedDateTime to Instant

```java
ZonedDateTime zdt = ZonedDateTime.of(date, time, zone);
Instant instant = zdt.toInstant();
```

> ❌ Cannot convert `LocalDateTime` to `Instant`—no time zone info!

***

## 🕰️ Accounting for Daylight Saving Time

***

### 🌞 Spring Forward (March)

```java
var dt = ZonedDateTime.of(2022, 3, 13, 1, 30, 0, 0, ZoneId.of("US/Eastern"));
System.out.println(dt.plusHours(1)); // 03:30 (skips 2:30)
```

***

### 🍂 Fall Back (November)

```java
var dt = ZonedDateTime.of(2022, 11, 6, 1, 30, 0, 0, ZoneId.of("US/Eastern"));
System.out.println(dt.plusHours(1)); // still 01:30 but with different offset
System.out.println(dt.plusHours(2)); // 02:30
```

***

### 🔁 Time Shift Recap

| Season | Behavior                        | Java Behavior                            |
| ------ | ------------------------------- | ---------------------------------------- |
| Spring | Skip 1 hour (2:00 → 3:00)       | Time jumps ahead                         |
| Fall   | Repeat 1 hour (1:00–2:00 twice) | ZonedDateTime shows two separate offsets |

***

## ✅ Final Exam Tips Summary

* Use factory methods like `of(...)`, never constructors
* Time APIs are immutable—always assign results
* Know valid units per class (e.g., `LocalDate` has no hours)
* Use `Period` for calendar logic, `Duration` for clocks
* DST changes are tested—understand US spring/fall transitions
* Use `ZonedDateTime` when time zones or DST matter
