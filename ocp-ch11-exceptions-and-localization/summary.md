# Summary

## 📘 Chapter Summary: Building Resilient and Adaptable Java Applications

This chapter focused on developing Java applications that **respond well to change** by covering key concepts such as exception handling, resource management, formatting, and localization.

***

### ⚠️ Exception Handling

#### Types of Exceptions

* **Checked Exceptions**
  * Subclass of `Exception` but **not** `RuntimeException`
  * Must be **handled or declared** with `throws`
  * Examples: `IOException`, `SQLException`
* **Unchecked Exceptions**
  * Subclass of `RuntimeException` or `Error`
  * Do **not** need to be handled or declared
  * Examples: `NullPointerException`, `ArithmeticException`
  * **Catching `Error` is discouraged** — `Error` represents serious system issues

#### Custom Exceptions

* You can create **checked exceptions** by extending `Exception`
* You can create **unchecked exceptions** by extending `RuntimeException`
* Define **custom constructors and messages** to improve debugging via stack traces

***

### 🔄 Automatic Resource Management (ARM)

* Use **try-with-resources** to automatically close resources implementing `AutoCloseable`
* Resources are closed in **reverse order of declaration** when try block finishes
* **Suppressed exceptions** occur if multiple exceptions are thrown (e.g., in try block and during resource closing)

***

### 🧮 Formatting Numbers and Dates

* Java provides built-in classes to **format numbers and dates** per locale (e.g., `NumberFormat`, `DateTimeFormatter`)
* You can create **custom formatters** to control output style
* Be able to **read and understand custom formats** on the exam

***

### 🌍 Localization & Internationalization

#### The `Locale` Class

* Represents a geographic or cultural region
* Uses a **lowercase language code** (e.g., `en` for English) and optional **uppercase country code** (e.g., `US` for United States)
* Examples:
  * `en` — English
  * `en_US` — U.S. English

#### Locale-Specific Formatting

* Format numbers and dates according to locale using formatters
* New in Java 17: **CompactNumberFormat** for shorter numeric formats (e.g., `1.2M` for 1,200,000)

***

### 📚 Resource Bundles

* Store **key/value pairs** in properties files for localized text
* Java **searches bundles from most specific to most general** for requested locale:
  1. Requested language + country
  2. Requested language only
  3. Default locale language + country
  4. Default locale language only
  5. Default (base) resource bundle
* Once a matching bundle is found, Java looks **only within its hierarchy** to resolve keys
* If a key is missing anywhere in this hierarchy, a `MissingResourceException` is thrown at runtime

***

### 🔑 Final Takeaway

By mastering these concepts:

* Exception handling and proper resource management make your applications **robust and maintainable**
* Formatting and localization make your programs **adaptable to international users**
* Resource bundles separate code and locale-specific data, allowing **easy addition of new languages without code changes**

You will be able to write Java applications that **last longer** and are better equipped to handle **unexpected runtime events** and diverse user bases.
