# Loading Properties

## 📂 Loading Properties

Java programs often need to support multiple languages and regions, called **localization** or **internationalization (i18n)**. Instead of hardcoding user text inside the program, we externalize these strings into **resource bundles**—collections of locale-specific key/value pairs. This allows Java to load the correct language dynamically at runtime, enabling one program to serve multiple locales.

***

### 🧠 Conceptual Explanation & Analogy

> Imagine you have a zoo application originally designed for U.S. visitors. Now you want to support zoos in France and Canada, where people speak different languages.\
> Resource bundles are like **dictionaries** your program uses to translate key words like `hello` or `open` into the user’s language.\
> This lets your program **adapt dynamically** without changing code, just by switching resource bundles.

***

## 🛠 Creating a Resource Bundle

#### 📄 What Is a Resource Bundle?

* A resource bundle is a set of locale-specific text values, usually stored in a **properties file**.
* Properties files use simple `key=value` pairs:

```properties
propertiesCopyEdithello=Hello
open=The zoo is open
```

#### 🏷 Naming Convention

* The file name format is:\
  `BaseName_language_COUNTRY.properties`

| File Name              | Locale            | Purpose                |
| ---------------------- | ----------------- | ---------------------- |
| `Zoo_en.properties`    | English (generic) | English text           |
| `Zoo_fr.properties`    | French (generic)  | French text            |
| `Zoo_en_US.properties` | English (U.S.)    | U.S.-specific English  |
| `Zoo_fr_FR.properties` | French (France)   | France-specific French |

#### 💡 Example

Create these two files:

`Zoo_en.properties`

```properties
propertiesCopyEdithello=Hello
open=The zoo is open
```

`Zoo_fr.properties`

```properties
propertiesCopyEdithello=Bonjour
open=Le zoo est ouvert
```

***

#### 🔧 Code Example: Using ResourceBundle

```java
javaCopyEditpublic static void printWelcomeMessage(Locale locale) {
    ResourceBundle rb = ResourceBundle.getBundle("Zoo", locale);
    System.out.println(rb.getString("hello") + ", " + rb.getString("open"));
}

public static void main(String[] args) {
    Locale us = new Locale("en", "US");
    Locale france = new Locale("fr", "FR");
    printWelcomeMessage(us);      // Output: Hello, The zoo is open
    printWelcomeMessage(france);  // Output: Bonjour, Le zoo est ouvert
}
```

***

## 🎯 Picking a Resource Bundle

Java picks the **best matching resource bundle** for the requested locale by checking in this order:

1. Resource bundle for requested **language + country** (e.g., `Zoo_fr_FR.properties`)
2. Resource bundle for requested **language only** (e.g., `Zoo_fr.properties`)
3. Resource bundle for **default locale’s language + country** (e.g., `Zoo_en_US.properties`)
4. Resource bundle for **default locale’s language only** (e.g., `Zoo_en.properties`)
5. The **default bundle** with no locale (e.g., `Zoo.properties`)
6. If none found → throws `MissingResourceException`

***

#### 📝 Exam Rule Summary: Resource Bundle Search Order

| Step | What Java Looks For                  |
| ---- | ------------------------------------ |
| 1    | Requested locale: language + country |
| 2    | Requested locale: language only      |
| 3    | Default locale: language + country   |
| 4    | Default locale: language only        |
| 5    | Default bundle (no locale)           |
| 6    | Exception if none found              |

***

## 🔄 Selecting Resource Bundle Values

* Once Java finds the **matching resource bundle**, it can also **inherit keys** from its parents by climbing the hierarchy.
* For example, if `hello` is missing in `Zoo_en_CA.properties`, Java looks in `Zoo_en.properties`, then `Zoo.properties`.
* This allows partial localization — only override keys you want to change per locale.

***

#### 🧩 Example: Property Lookup Across Bundles

Given these bundles:

| Bundle                 | Keys                          |
| ---------------------- | ----------------------------- |
| Zoo.properties         | `name=Vancouver Zoo`          |
| Zoo\_en.properties     | `hello=Hello`, `open=is open` |
| Zoo\_en\_US.properties | `name=The Zoo`                |
| Zoo\_en\_CA.properties | `visitors=Canada visitors`    |

If you request locale `en_CA`:

* `hello` → from `Zoo_en.properties` (since `Zoo_en_CA.properties` lacks it)
* `name` → from `Zoo.properties` (missing in en\_CA and en)
* `open` → from `Zoo_en.properties`
* `visitors` → from `Zoo_en_CA.properties`

***

#### 🔍 Code Example:

```java
javaCopyEditLocale.setDefault(new Locale("en", "US"));
Locale locale = new Locale("en", "CA");
ResourceBundle rb = ResourceBundle.getBundle("Zoo", locale);

System.out.print(rb.getString("hello") + ". ");   // Hello
System.out.print(rb.getString("name") + " ");    // Vancouver Zoo
System.out.print(rb.getString("open") + " ");    // is open
System.out.print(rb.getString("visitors"));      // Canada visitors
```

***

## ⚠️ What if a Property Is Missing?

* If you call `rb.getString("missingKey")` and no bundle in the hierarchy has it, Java throws a runtime **`MissingResourceException`**.
* **Exam Tip:** Always ensure keys exist or handle exceptions gracefully.

***

## 🧮 Formatting Messages

#### Why format messages?

* Sometimes text needs to include **dynamic values**, e.g., names or numbers.
* Resource bundles store templates with **placeholders** like `{0}`, `{1}`, etc.

#### How to format?

* Use `java.text.MessageFormat` to substitute parameters into strings from resource bundles.

***

#### 📋 Example:

Properties file contains:

```properties
propertiesCopyEdithelloByName=Hello, {0} and {1}
```

Java code:

```java
javaCopyEditString template = rb.getString("helloByName");
String message = MessageFormat.format(template, "Tammy", "Henry");
System.out.println(message);  // Output: Hello, Tammy and Henry
```

***

## 🔑 Using the Properties Class

* `java.util.Properties` is a subclass of `Hashtable` specialized for string keys and values.
* It works similarly to a `Map<String, String>` but with extra features useful for configuration.

#### Common uses

* Loading configuration files
* Providing **default values** for missing keys

***

#### 📦 Properties Example

```java
javaCopyEditProperties props = new Properties();
props.setProperty("name", "Our zoo");
props.setProperty("open", "10am");

System.out.println(props.getProperty("camel"));           // null (no such key)
System.out.println(props.getProperty("camel", "Bob"));    // Bob (default value)
System.out.println(props.getProperty("open"));            // 10am
```

***

#### ⚠️ Important distinction

* `getProperty(key)` allows a **default fallback value**: `getProperty(key, defaultValue)`
* The `get(key, defaultValue)` method **does not exist** in `Properties` (will cause compilation error).

***

## Summary of Exam-Relevant Points

* Resource bundles externalize locale-specific strings for **localization**.
* Properties files use `key=value` format, and naming must match locale conventions.
* Use `ResourceBundle.getBundle(String baseName, Locale locale)` to load bundles.
* Java searches bundles in order of specificity: requested locale → default locale → fallback.
* If key missing, Java climbs hierarchy but throws `MissingResourceException` if nowhere found.
* Use `MessageFormat` to insert parameters into localized messages.
* `Properties` class is useful for simple string maps with default values, but `getProperty` must be used for default fallbacks.
* Remember the **bundle search order** and **exception behavior** for the exam.
