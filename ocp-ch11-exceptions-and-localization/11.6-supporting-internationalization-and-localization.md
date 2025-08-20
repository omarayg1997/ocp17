# Supporting Internationalization and  Localization

## ✨ Supporting Internationalization and Localization

### 🔎 Pre-Topic Analogy and Motivation

Imagine you're running a global zoo website. A user in the US reads a date like "4/1/22" as **April 1st**, but a user in the UK would read it as **January 4th**. They may also expect to see the word "behaviours" instead of "behaviors." This is the heart of **localization**. To build globally usable applications:

* **Internationalization (i18n)** is designing a system to support multiple locales.
* **Localization (l10n)** is the act of adapting the system to a specific locale (e.g., changing language, number/date format).

Even if your app initially supports only one locale, using internationalization techniques **future-proofs** your code.

***

### 🌐 Picking a Locale

<figure><img src="../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

#### What is a Locale?

A `Locale` represents a **language** and optionally a **country/region**. Java uses `java.util.Locale` for this purpose.

```
Locale locale = Locale.getDefault();
System.out.println(locale); // e.g., en_US
```

* Format: `language_COUNTRY` (e.g., `en_US`, `fr`, `es_CO`)
* Language is always lowercase; country is uppercase.

#### ❌ Invalid Locale Examples (Exam Tip)

* `US` ✖️ (Missing language)
* `enUS` ✖️ (Missing underscore)
* `US_en` ✖️ (Wrong order)
* `EN` ✖️ (Uppercase language)

Correct examples:

* `en`
* `en_US`

#### Creating Locales

1. **Built-in constants**:

```
System.out.println(Locale.GERMAN);   // de
System.out.println(Locale.GERMANY);  // de_DE
```

2. **Constructor**:

```
new Locale("fr")           // French
new Locale("hi", "IN")     // Hindi in India
```

3. **Builder pattern** (Flexible order):

```
Locale l1 = new Locale.Builder().setLanguage("en").setRegion("US").build();
Locale l2 = new Locale.Builder().setRegion("US").setLanguage("en").build();
```

#### Overriding the Default Locale

```
System.out.println(Locale.getDefault());
Locale.setDefault(new Locale("fr"));
System.out.println(Locale.getDefault()); // fr
```

> ⚠️ Only affects that Java program run, not system-wide.

***

### 📅 Localizing Numbers

Locale affects how numbers, currency, and percentages are formatted.

#### 🔢 1. Formatting Numbers

Use `java.text.NumberFormat`:

**Example:**

```
int attendees = 3_200_000 / 12;
System.out.println(NumberFormat.getInstance(Locale.US).format(attendees));       // 266,666
System.out.println(NumberFormat.getInstance(Locale.GERMANY).format(attendees));  // 266.666
System.out.println(NumberFormat.getInstance(Locale.CANADA_FRENCH).format(attendees)); // 266 666
```

**Factory Methods**

| Description     | Method                             |
| --------------- | ---------------------------------- |
| General         | getInstance(), getNumberInstance() |
| Currency        | getCurrencyInstance()              |
| Percent         | getPercentInstance()               |
| Integer only    | getIntegerInstance()               |
| Compact numbers | getCompactNumberInstance()         |

> ⚠️ **Not thread-safe** — avoid using in static variables.

#### 💲 Formatting Currency

```
double price = 48;
System.out.println(NumberFormat.getCurrencyInstance(Locale.US).format(price)); // $48.00
System.out.println(NumberFormat.getCurrencyInstance(Locale.UK).format(price)); // £48.00
```

> Use `BigDecimal` for precise currency operations.

#### ✅ Formatting Percentages

```
double successRate = 0.802;
System.out.println(NumberFormat.getPercentInstance(Locale.US).format(successRate)); // 80%
System.out.println(NumberFormat.getPercentInstance(Locale.GERMANY).format(successRate)); // 80 %
```

***

#### 🔄 2. Parsing Numbers

Convert formatted strings into numbers:

```
String s = "40.45";
System.out.println(NumberFormat.getInstance(Locale.US).parse(s));   // 40.45
System.out.println(NumberFormat.getInstance(Locale.FRANCE).parse(s)); // 40
```

> ⚠️ Throws **checked** exception `ParseException`

**Parsing Currency:**

```
String income = "$92,807.99";
NumberFormat nf = NumberFormat.getCurrencyInstance();
double value = (Double) nf.parse(income);
System.out.println(value); // 92807.99
```

> `.parse()` returns `Number`, so casting is required.

***

#### 🪙 3. Formatting with CompactNumberFormat

New in Java 17! Compact format is used for **abbreviated numbers**:

```
var formatters = Stream.of(
    NumberFormat.getCompactNumberInstance(),
    NumberFormat.getCompactNumberInstance(Locale.US, Style.SHORT),
    NumberFormat.getCompactNumberInstance(Locale.US, Style.LONG),
    NumberFormat.getCompactNumberInstance(Locale.GERMAN, Style.SHORT),
    NumberFormat.getCompactNumberInstance(Locale.GERMAN, Style.LONG),
    NumberFormat.getNumberInstance()
);

formatters.map(f -> f.format(7_123_456)).forEach(System.out::println);
```

**Sample Output**:

```
7M
7M
7 million
7 Mio.
7 Millionen
7,123,456
```

> ★ SHORT uses symbols (M), LONG uses full words (million)

**Summary of Compact Formatting**:

* Finds range: thousand (K), million (M), etc.
* Keeps 3 significant digits
* Rounds appropriately

***

### 📆 Localizing Dates

Use `java.time.format.DateTimeFormatter`:

#### Factory Methods

| Description | Method                                                                  |
| ----------- | ----------------------------------------------------------------------- |
| Date        | ofLocalizedDate(style)                                                  |
| Time        | ofLocalizedTime(style)                                                  |
| Date & Time | ofLocalizedDateTime(style) or ofLocalizedDateTime(dateStyle, timeStyle) |

#### Example:

```
var dt = LocalDateTime.of(2022, Month.OCTOBER, 20, 15, 12);
DateTimeFormatter formatter = DateTimeFormatter.ofLocalizedDateTime(SHORT, SHORT);
System.out.println(formatter.format(dt));
System.out.println(formatter.withLocale(new Locale("it", "IT")).format(dt));
```

Output:

```
10/20/22, 3:12 PM
20/10/22, 15:12
```

> 🔎 Notice differences in order and 24-hour format

***

### 🏛️ Specifying a Locale Category

Java allows **fine-grained locale control** via `Locale.Category` enum.

#### Enum Values

| Value     | Description                                         |
| --------- | --------------------------------------------------- |
| `DISPLAY` | Affects text/language display (e.g., menu labels)   |
| `FORMAT`  | Affects formatting (e.g., currency, numbers, dates) |

#### Example:

```
Locale spain = new Locale("es", "ES");
Locale.setDefault(new Locale("en", "US"));
printCurrency(spain, 1.23); // $1.23, Spanish

Locale.setDefault(Category.DISPLAY, spain);
printCurrency(spain, 1.23); // $1.23, español

Locale.setDefault(Category.FORMAT, spain);
printCurrency(spain, 1.23); // 1,23 €, español
```

#### Method:

```
public static void printCurrency(Locale locale, double money) {
    System.out.println(
        NumberFormat.getCurrencyInstance().format(money)
        + ", " + locale.getDisplayLanguage()
    );
}
```

> Use this when DISPLAY and FORMAT need different locales.

***

### 🔹 Summary for the Exam

* Locale = language + country (language lowercase, country uppercase, separated by `_`)
* Know `NumberFormat` and its factory methods
* `CompactNumberFormat` — Java 17 feature, SHORT vs LONG
* `DateTimeFormatter` + `FormatStyle` + `withLocale()`
* `Locale.Category` = DISPLAY vs FORMAT control
* `parse()` throws `ParseException`
* Be alert for invalid locales in exam questions

> ✉️ Remember: **Localization is what your user sees; Internationalization is how you support it.**
