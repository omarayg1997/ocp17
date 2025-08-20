# Creating and Manipulating Strings

## 📘 Chapter X: Creating and Manipulating Strings

***

### 🧠 Pre-Topic Concepts: Why Are Strings So Special?

In Java, Strings are _everywhere_. You use them in method parameters, logging, user input, configuration, data exchange, UI labels, and more. The `String` class is:

* **Immutable**: Once created, a string cannot be changed.
* **Memory-managed**: Java uses a _String pool_ to store and reuse literals.
* **Optimized for performance and security**.

#### 🔏 Analogy: String as a Immutable Document

Imagine printing a physical document. Once printed, you cannot change it, but you can:

* Make copies
* Edit copies
* Store different versions

Likewise, calling a method like `toUpperCase()` or `replace()` returns a _new_ String, leaving the original unchanged.

***

### 🔹 Concatenating Strings

String concatenation is the process of **joining text together** to form new strings. In Java, it's performed using the `+` operator or the `+=` shorthand.

#### ✅ Motivations and Use Cases

* Displaying combined messages (`"Hello, " + name`)
* Constructing dynamic SQL or HTML
* Generating logs or reports
* Preparing formatted outputs

#### 🔧 Java’s Rules for `+` Operator

```java
int a = 2;
String b = "3";
System.out.println(a + b); // "23"
```

**🟩 The Three Golden Rules:**

1. If **both operands are numbers**, Java performs **numeric addition**.
2. If **either operand is a String**, Java performs **concatenation**.
3. Evaluation proceeds **left to right**.

**🧠 Example Breakdown:**

```java
int three = 3;
String four = "4";
System.out.println(1 + 2 + three + four);
```

* 1 + 2 → 3
* 3 + 3 → 6
* 6 + "4" → "64"

✅ Final Output: `"64"`

***

#### ➕ Using `+=` with Strings

The `+=` operator appends a value to the existing string:

```java
String s = "1";
s += "2"; // "12"
s += 3;   // "123"
```

It’s equivalent to: `s = s + 3`

***

#### ⚠️ Exam Tip

* String concatenation can behave unexpectedly if you mix types.
* Always evaluate from **left to right**.
* Watch out for `null` — it’s converted to the literal `"null"` when concatenated.



#### ⚠️ Handling `null` During String Concatenation

When you concatenate `null` with a `String`, Java **implicitly calls `String.valueOf()`** on the `null` reference, which results in the literal string `"null"`.

**✅ Example 1: Concatenating a `null` Reference**

```java
String name = null;
String result = "Hello, " + name;
System.out.println(result); // Output: Hello, null
```

**💡 Explanation:**

* `"Hello, " + name` → `"Hello, " + String.valueOf(null)`
* `String.valueOf(null)` → `"null"`
* Final result: `"Hello, null"`

***

#### ⚠️ Common Exam Trap

```java
String message = null;
message += " world";
System.out.println(message); // Output: null world
```

**🧠 What Happens Internally:**

* `message = message + " world"`
* `message = null + " world"` → becomes `"null world"`

***

#### ✅ Best Practice Tip

If you're not sure whether a value might be `null`, and you want to avoid `"null"` in your output:

```java
String name = null;
String safeName = name == null ? "" : name;
System.out.println("User: " + safeName); // Output: User:
```

***

### 🔹 Important String Methods

Java’s `String` class contains many methods, but the following are essential for the exam and real-world coding.

#### 🧱 Key Concepts

* **Zero-based indexing**: First character is at index 0.
* **Immutability**: All string methods return a new string; original remains unchanged.

***

#### 🔢 `length()` — Count Characters

```java
String name = "animals";
System.out.println(name.length()); // 7
```

* Returns the **total number of characters**.
* Not zero-based.

***

#### 🔤 `charAt(int index)` — Get a Character

```java
System.out.println("abc".charAt(1)); // 'b'
```

* Index must be: `0 <= index < length()`
* ❌ `charAt(5)` on a 3-char string throws `StringIndexOutOfBoundsException`.

***

#### 🔍 `indexOf()` — Find Location of Character or Substring

```java
String name = "animals";
System.out.println(name.indexOf('a'));       // 0 → finds first 'a'
System.out.println(name.indexOf("al"));      // 4 → finds start of substring "al"
System.out.println(name.indexOf('a', 4));    // 4 → finds 'a' starting from index 4
System.out.println(name.indexOf("al", 5));   // -1 → starts at index 5, doesn't find "al"
```

* Returns **first matching index**, or `-1` if not found.
* Accepts both `char` and `String`.

#### Searching for a Substring:

This looks for the **entire substring "al"**, not just the `'a'`.

```java
javaCopyEditString name = "animals";

System.out.println(name.indexOf("al"));  // 4
System.out.println(name.indexOf("am"));  // -1  ->  "am" does not appear as a sequence.
```

#### Explanation:

The string `"animals"` looks like this:

| Index | Character |
| ----- | --------- |
| 0     | 'a'       |
| 1     | 'n'       |
| 2     | 'i'       |
| 3     | 'm'       |
| 4     | 'a'       |
| 5     | 'l'       |
| 6     | 's'       |

We're asking: **"Where does the substring 'al' start?"**

* `"al"` appears starting at index **4**.
* So, `indexOf("al")` returns **4**.

#### 🚫 Important:

* It **does not** return the index of just the first `'a'` — that's what `indexOf('a')` is for.
* It checks **two characters together**: `'a'` at index 4 and `'l'` at index 5.

***

#### ✂️ `substring(begin, end)` — Extract Part of String

```java
String name = "animals";
System.out.println(name.substring(3));       // "mals"
System.out.println(name.substring(3, 7));    // "mals"
System.out.println(name.substring(3, 3));    // "" (empty string)
```

* End index is **exclusive**.
* Must follow `beginIndex <= endIndex <= length()`, else exception.

***

#### 🔠 `toUpperCase()` / `toLowerCase()`

```java
"Java".toUpperCase(); // "JAVA"
"JAVASCRIPT".toLowerCase(); // "javascript"
```

* Converts letter case.
* Other characters remain unchanged.

***

#### ⚖️ `equals()` vs `equalsIgnoreCase()`

```java
"abc".equals("ABC"); // false
"abc".equalsIgnoreCase("ABC"); // true
```

* `equals()` → case-sensitive.
* `equalsIgnoreCase()` → ignores case.

***

#### 🧪 `startsWith()` / `endsWith()` / `contains()`

```java
"banana".startsWith("ban"); // true
"banana".endsWith("na");    // true
"banana".contains("ana");   // true
```

* All are case-sensitive.
* `contains()` uses `CharSequence`.

***

#### 🔁 `replace()`

```java
"abcabc".replace('a', 'A');      // "AbcAbc"
"abcabc".replace("a", "A");      // "AbcAbc"
"abcabc".replace("ab", "AB");    // "ABcABc"
```

* Replaces **all occurrences**.
* Two forms: `char` or `CharSequence`.

***

#### ✨ `strip()`, `trim()`, `stripLeading()`, `stripTrailing()`

These methods are used to remove **whitespace** from the beginning and/or end of a `String`. However, the exact type of whitespace they recognize differs, especially for `strip()` vs `trim()`.

#### `trim()` – Classic Whitespace Removal

```java
javaCopyEditString text = "\t Hello \n";
System.out.println(text.trim());  // Output: "Hello"
```

* Removes **leading and trailing characters** with ASCII values **≤ 32**
* Recognizes standard whitespace: space (`' '`), tab (`'\t'`), newline (`'\n'`), carriage return (`'\r'`), etc.
* Does **not** remove certain **Unicode** whitespace characters (e.g., `\u2003` — em space)



#### `strip()` – Unicode-Aware Trimming (Java 11+)

```java
javaCopyEditString text = "\u2003Hello\u2003"; // em space
System.out.println(text.strip());  // Output: "Hello"
System.out.println(text.trim());   // Output: same input with em space
```

* Uses Unicode-aware **`Character.isWhitespace()`**
* Removes **all kinds of whitespace**, including Unicode (like non-breaking or em spaces)

✅ **Preferred** in modern Java programs for accurate whitespace cleanup.



#### `stripLeading()` and `stripTrailing()`

These work like `strip()`, but only on one side:

```java
javaCopyEditString t = "\u2003  hi!  \u2003";
System.out.println(t.stripLeading());   // "hi!  \u2003"
System.out.println(t.stripTrailing());  // "\u2003  hi!"
```

* `stripLeading()` removes whitespace from the start only
* `stripTrailing()` removes it from the end only



#### 📊 Escape Characters Reference Table

| Escape   | Meaning           | Unicode  | Notes                                 |
| -------- | ----------------- | -------- | ------------------------------------- |
| `\n`     | Newline           | `U+000A` | Moves cursor to next line             |
| `\r`     | Carriage return   | `U+000D` | Returns cursor to beginning of line   |
| `\t`     | Tab               | `U+0009` | Moves cursor forward to next tab stop |
| `\b`     | Backspace         | `U+0008` | Deletes one character backward        |
| `\'`     | Single quote      | `U+0027` | Useful inside single-quoted chars     |
| `\"`     | Double quote      | `U+0022` | Useful inside string literals         |
| `\\`     | Backslash         | `U+005C` | Escapes a backslash                   |
| `\f`     | Form feed         | `U+000C` | Rarely used (page break in printers)  |
| `\uXXXX` | Unicode character | varies   | Represents any character via Unicode  |

#### 🧠 Exam Tips

* ✅ `strip()` is Unicode-aware — better than `trim()` for internationalized apps.
* ❌ `trim()` does **not** remove em-spaces or other Unicode whitespace.
* ✅ Use `stripLeading()` / `stripTrailing()` if you only want to remove from one end.
* These methods do **not modify the original string** — they return a **new string**.

***

#### ↕️ `indent()` and `stripIndent()`

```java
String block = """
    a
    b
    c""";

System.out.println(block.stripIndent()); // removes leading whitespace
System.out.println(block.indent(2));     // adds two spaces per line
```

* `indent(n)` adjusts indentation line-by-line.
* `stripIndent()` removes common leading spaces.

***

#### 🪄 `translateEscapes()`

```java
String str = "1\\t2";
System.out.println(str);                // prints: 1\t2
System.out.println(str.translateEscapes()); // prints: 1    2
```

* Translates escape sequences like `\\t`, `\\n`, etc.

***

#### 🚦 `isEmpty()` vs `isBlank()`

```java
"".isEmpty();      // true
"  ".isEmpty();    // false
"  ".isBlank();    // true
```

* `isEmpty()` → length == 0.
* `isBlank()` → whitespace only or empty.

***

#### 🎨 Formatting with `format()` and `formatted()`

```java
String name = "Kate";
int orderId = 5;
System.out.println("Hello %s, order %d".formatted(name, orderId));
```

* `%s`, `%d`, `%.2f` are **format specifiers**.
* `String.format()` or instance method `formatted(...)`.

***

#### 🧮 Example With Flags and Widths

```java
double pi = 3.14159;
System.out.format("[%012.2f]", pi); // [00000003.14]
```

* Width: total space.
* Precision: decimals.
* Zero-padding: prefix with `0`.

***

### 🔹 Method Chaining: Fluent String Manipulation

#### 🧠 What Is It?

You can call multiple methods in a single expression. Since all String methods return new strings, they can be chained:

```java
String result = " AniMaL "
    .trim()
    .toLowerCase()
    .replace('a', 'A');
System.out.println(result); // "AnimAl"
```

Each call:

1. `.trim()` → "AniMaL"
2. `.toLowerCase()` → "animal"
3. `.replace('a', 'A')` → "AnimAl"

***

#### 🧪 Immutability in Action

```java
String a = "abc";
String b = a.toUpperCase();          // "ABC"
b = b.replace("B", "2").replace('C', '3');
System.out.println("a=" + a);        // "abc"
System.out.println("b=" + b);        // "A23"
```

* `a` remains unchanged.
* `b` is reassigned multiple times — each replace returns a new string.

***

### 🎯 Final Exam Strategy Checklist

✅ Understand:

* Immutability: every operation returns a new string.
* String concatenation rules: left-to-right, switch to text on first String.
* Method chaining: how intermediate results change the final outcome.
* When exceptions are thrown: especially for `charAt()` and `substring()`.
* Differences between: `equals()` vs `==`, `isEmpty()` vs `isBlank()`, `strip()` vs `trim()`.

***

### 📚 Recap: What You Should Now Know

| Feature                          | Behavior / Notes                                          |
| -------------------------------- | --------------------------------------------------------- |
| String immutability              | Methods return new strings, originals unchanged           |
| `+` operator                     | Left-to-right eval, switches to string concat when needed |
| `length()`                       | Returns count of characters (not zero-based)              |
| `charAt()`, `indexOf()`          | Retrieve or locate characters/substrings                  |
| `substring()`                    | Inclusive-exclusive range, beware bounds                  |
| Case, compare, contains          | Common operations; all case-sensitive unless stated       |
| `strip()` vs `trim()`            | Unicode vs basic whitespace                               |
| `indent()`, `translateEscapes()` | Useful with text blocks                                   |
| `format()`, `formatted()`        | Build elegant, readable output                            |
