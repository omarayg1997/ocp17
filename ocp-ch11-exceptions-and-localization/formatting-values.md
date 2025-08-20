# Formatting Values

## Formatting Values

Java applications often present numeric and temporal data to users. This chapter explores how to format numbers, dates, and times effectively. Proper formatting is essential not only for readability but also for ensuring compatibility with international standards and localization.

We will walk through powerful formatting APIs, their motivations, syntax, exceptions, and edge cases—all designed for clarity and exam readiness.

***

### Formatting Numbers

#### 📅 Conceptual Motivation

Think of displaying money, prices, or measurements to end users. A value like `1234.567` could be shown as `$1,234.57`, `001234.56700`, or `1,234.6`. Java allows you to control this display using formatting classes.

#### 🔍 From String.format() to DecimalFormat

While `String.format()` is good for simple scenarios, the `NumberFormat` and `DecimalFormat` classes allow greater control.

#### ✅ Key Classes and Methods

```
public final class DecimalFormat extends NumberFormat {
    public DecimalFormat(String pattern);
    public final String format(double number);
    public final String format(long number);
}
```

#### 📊 Format Symbols (Exam-Relevant)

| Symbol | Meaning                            | Example   |
| ------ | ---------------------------------- | --------- |
| `#`    | Skips digit if not needed          | `$2.2`    |
| `0`    | Pads with zero if digit is missing | `$002.20` |

#### 🔄 Examples

```
double d = 1234.567;
NumberFormat f1 = new DecimalFormat("###,###,###.0");
System.out.println(f1.format(d)); // 1,234.6

NumberFormat f2 = new DecimalFormat("000,000,000.00000");
System.out.println(f2.format(d)); // 000,001,234.56700

NumberFormat f3 = new DecimalFormat("Your Balance $#,###,###.##");
System.out.println(f3.format(d)); // Your Balance $1,234.57
```

> Note: Commas are handled automatically and strings can be prefixed in the format pattern.

***

### Formatting Dates and Times

Java uses classes like `LocalDate`, `LocalTime`, and `LocalDateTime` to represent time. To present these in a human-readable format, use `DateTimeFormatter`.

#### ✅ Example:

```
LocalDate date = LocalDate.of(2022, Month.OCTOBER, 20);
LocalTime time = LocalTime.of(11, 12, 34);
LocalDateTime dt = LocalDateTime.of(date, time);

System.out.println(date.format(DateTimeFormatter.ISO_LOCAL_DATE));      // 2022-10-20
System.out.println(time.format(DateTimeFormatter.ISO_LOCAL_TIME));      // 11:12:34
System.out.println(dt.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME));   // 2022-10-20T11:12:34
```

#### ❌ Incompatible Types Cause Exceptions

```
date.format(DateTimeFormatter.ISO_LOCAL_TIME); // ❌ RuntimeException
time.format(DateTimeFormatter.ISO_LOCAL_DATE); // ❌ RuntimeException
```

***

### Customizing the Date/Time Format

You can define your own pattern using `DateTimeFormatter.ofPattern(String pattern)`.

```
var f = DateTimeFormatter.ofPattern("MMMM dd, yyyy 'at' hh:mm");
System.out.println(dt.format(f)); // October 20, 2022 at 11:12
```

#### 1. Learning the Standard Date/Time Symbols

| Symbol | Meaning      | Example             |
| ------ | ------------ | ------------------- |
| y      | Year         | 22, 2022            |
| M      | Month        | 1, 01, Jan, January |
| d      | Day of month | 5, 05               |
| h      | Hour (1-12)  | 9, 09               |
| m      | Minute       | 45                  |
| s      | Second       | 52                  |
| a      | AM/PM        | AM, PM              |
| z      | Time zone    | EST, PST            |
| Z      | Offset       | -0500               |

> Case matters! `m` is minute, `M` is month.

#### Example with Symbols:

```
var dt = LocalDateTime.of(2022, Month.OCTOBER, 20, 6, 15, 30);
var f1 = DateTimeFormatter.ofPattern("MM/dd/yyyy hh:mm:ss");
System.out.println(dt.format(f1)); // 10/20/2022 06:15:30

var f2 = DateTimeFormatter.ofPattern("MM_yyyy_-_dd");
System.out.println(dt.format(f2)); // 10_2022_-_20

var f3 = DateTimeFormatter.ofPattern("h:mm z");
System.out.println(dt.format(f3)); // ❌ DateTimeException
```

> Use `ZonedDateTime` if time zone info is needed.

#### Table: Symbol Compatibility by Type

| Symbol  | LocalDate | LocalTime | LocalDateTime | ZonedDateTime |
| ------- | --------- | --------- | ------------- | ------------- |
| y, M, d | ✔️        |           | ✔️            | ✔️            |
| h, m, s |           | ✔️        | ✔️            | ✔️            |
| a       |           | ✔️        | ✔️            | ✔️            |
| z, Z    |           |           |               | ✔️            |

#### 2. Selecting a format() Method

Both the date/time object and the formatter object have `format()` methods:

```
System.out.println(dateTime.format(formatter));
System.out.println(formatter.format(dateTime));
```

Both yield the same result.

#### 3. Adding Custom Text Values

If you need static text in the format, use single quotes (`'`) to escape it.

```
var f = DateTimeFormatter.ofPattern("MMMM dd, yyyy 'at' hh:mm");
System.out.println(dt.format(f)); // October 20, 2022 at 06:15
```

#### ⛔ Improper Escaping Causes Exceptions

```
DateTimeFormatter.ofPattern("The time is hh:mm"); // ❌ T is unrecognized symbol
DateTimeFormatter.ofPattern("'Time is: hh:mm: ");  // ❌ Unterminated quote
```

#### 📒 Escaping Single Quotes

```
var g1 = DateTimeFormatter.ofPattern("MMMM dd', Party''s at' hh:mm");
System.out.println(dt.format(g1)); // October 20, Party's at 06:15

var g2 = DateTimeFormatter.ofPattern("'NEW! 'yyyy', yay!'");
System.out.println(dt.format(g2)); // NEW! 2022, yay!
```

***

### 📄 Summary

* Use `DecimalFormat` for advanced number formatting.
* Use `DateTimeFormatter` for formatting date/time objects.
* Custom patterns must match the type (`LocalDate`, `LocalTime`, etc.).
* Use `'` to escape literal text in date/time format patterns.
* Exceptions occur if you use invalid symbols or mismatched types.
