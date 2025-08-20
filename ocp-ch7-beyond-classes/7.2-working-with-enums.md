# Working with Enums

### 🧭 Pre-topic Foundation: Why Enums Matter

Imagine managing a system for a zoo that keeps track of seasonal visitor patterns. You could use `String` or `int` constants to represent the seasons:

```java
javaCopyEditpublic static final int WINTER = 0;
public static final int SPRING = 1;
```

But what happens if someone accidentally uses `3` or `"summer"`? These approaches lack **type safety**, are hard to maintain, and prone to runtime errors.

Enter **Enums** — short for _Enumerations_. Enums allow you to define a fixed set of **named constants**, bringing clarity, safety, and expressiveness to your code. They're ideal for modeling concepts like:

* Days of the week (e.g., `MONDAY`, `TUESDAY`)
* Directions (e.g., `NORTH`, `SOUTH`)
* Traffic light states (`RED`, `YELLOW`, `GREEN`)
* States in a state machine

Unlike `int` or `String` constants, **enums are objects**, making them powerful participants in Java's object-oriented universe. This also means you can add fields, methods, and even implement interfaces — which we'll explore in this chapter.

***

## 🔧 Creating Simple Enums

```java
javaCopyEditpublic enum Season {
    WINTER, SPRING, SUMMER, FALL
}
```

This is a **simple enum** — just a list of named values.

#### ✅ How it works

* Each value (`WINTER`, `SPRING`, etc.) is a **public static final constant**.
* All values are **created once** when the enum is first used — no more, no less.
* The semicolon at the end is **optional** if the enum only contains values.

#### 💡 Why and When to Use

Enums are used when you have:

* A finite, fixed set of constants known at **compile time**.
* A desire for **type safety**, better code readability, and compiler checks.

Examples:

```java
javaCopyEditvar s = Season.SUMMER;
System.out.println(s);               // SUMMER
System.out.println(s == Season.SUMMER); // true
```

#### ⚠️ Pitfall

Enums **cannot be extended**:

```java
javaCopyEditpublic enum ExtendedSeason extends Season {} // ❌ DOES NOT COMPILE
```

All enum values are fixed — they cannot be subclassed or added to later.

***

### 1️⃣ Calling the `values()`, `name()`, and `ordinal()` Methods

#### 🔍 `values()` method

Returns an array of all enum constants in the order they were declared:

```java
javaCopyEditfor (Season season : Season.values()) {
    System.out.println(season.name() + " " + season.ordinal());
}
```

#### 📌 Output:

```
nginxCopyEditWINTER 0
SPRING 1
SUMMER 2
FALL 3
```

* `name()` returns the **exact string** used in declaration.
* `ordinal()` gives the **zero-based position** of the enum value.

#### ⚠️ Exam Trap

You **cannot** compare an enum to an `int`:

```java
javaCopyEditif (Season.SUMMER == 2) {} // ❌ DOES NOT COMPILE
```

***

### 2️⃣ Calling the `valueOf()` Method

#### ✅ What it Does

Converts a **String** to an enum value:

```java
javaCopyEditSeason s = Season.valueOf("SUMMER"); // ✅ OK
```

#### ⚠️ Case-sensitive!

```java
javaCopyEditSeason t = Season.valueOf("summer"); // ❌ Throws IllegalArgumentException
```

#### 💡 Use Case

* Useful when parsing **user input**, **config files**, or **legacy data**.

***

## 🎯 Using Enums in `switch` Statements

```java
javaCopyEditSeason summer = Season.SUMMER;
switch (summer) {
    case WINTER -> System.out.print("Get out the sled!");
    case SUMMER -> System.out.print("Time for the pool!");
    default -> System.out.print("Is it summer yet?");
}
```

#### ✅ Rules:

* Use **enum values directly** in `case` (e.g., `SUMMER`, not `Season.SUMMER`)
* Do **not** use enum name prefix or `int` literals.

```java
javaCopyEditcase Season.WINTER -> // ❌ DOES NOT COMPILE
case 0 -> // ❌ DOES NOT COMPILE
```

#### ⚠️ Exam Trap

In a `switch`, **only** enum constants (not class-qualified names or ints) are allowed.

***

## 🏗️ Adding Constructors, Fields, and Methods

#### 🧱 Enums are Classes Too!

You can enrich enums with **fields**, **constructors**, and **methods**:

```java
javaCopyEditpublic enum Season {
    WINTER("Low"), SPRING("Medium"), SUMMER("High"), FALL("Medium");

    private final String expectedVisitors;

    private Season(String expectedVisitors) {
        this.expectedVisitors = expectedVisitors;
    }

    public void printExpectedVisitors() {
        System.out.println(expectedVisitors);
    }
}
```

#### ✅ Key Rules:

* Enum constructors are **implicitly private** (do not declare them `public` or `protected`)
* The **semicolon** is **required** after the enum values if fields/methods are present
* Enum fields are often declared `private final` to ensure **immutability**

#### ⚠️ JVM Behavior Insight

When any enum value is referenced, **all enum instances** are initialized:

```java
javaCopyEditpublic enum OnlyOne {
    ONCE(true);
    private OnlyOne(boolean b) {
        System.out.print("constructing,");
    }
}
```

```java
javaCopyEditSystem.out.print("begin,");
OnlyOne x = OnlyOne.ONCE;
OnlyOne y = OnlyOne.ONCE;
System.out.print("end");
```

Output:

```
arduinoCopyEditbegin,constructing,end
```

Constructor runs **once**, even if accessed multiple times.

***

## 🧠 Per-Constant Behavior (Polymorphism in Enums)

Enums can override methods **per constant**, just like abstract classes:

```java
javaCopyEditpublic enum Season {
    WINTER {
        public String getHours() { return "10am-3pm"; }
    },
    SPRING {
        public String getHours() { return "9am-5pm"; }
    },
    SUMMER {
        public String getHours() { return "9am-7pm"; }
    },
    FALL {
        public String getHours() { return "9am-5pm"; }
    };

    public abstract String getHours();
}
```

#### 🔄 Shared vs Overridden Implementations

You can provide a default method and override **only when needed**:

```java
javaCopyEditpublic enum Season {
    WINTER {
        public String getHours() { return "10am-3pm"; }
    },
    SUMMER {
        public String getHours() { return "9am-7pm"; }
    },
    SPRING, FALL;

    public String getHours() { return "9am-5pm"; }
}
```

#### 🧩 Implementing Interfaces

Enums can implement interfaces like any class:

```java
javaCopyEditpublic interface Weather {
    int getAverageTemperature();
}

public enum Season implements Weather {
    WINTER, SPRING, SUMMER, FALL;

    public int getAverageTemperature() {
        return 30;
    }
}
```

***

## 📋 Exam Essentials

#### ✅ Key Rules to Memorize

| Concept                       | Rule                                                                 |
| ----------------------------- | -------------------------------------------------------------------- |
| Enum syntax                   | `enum` keyword, comma-separated values, optional semicolon if simple |
| Enum comparison               | Use `==` or `.equals()`, not `int` comparisons                       |
| `valueOf()`                   | Case-sensitive, exact match required                                 |
| `ordinal()`                   | Zero-based index of enum value                                       |
| Switch with enums             | Use enum constants directly, not qualified names or numbers          |
| Enum fields and constructors  | Constructors are private, fields should be final                     |
| Method overrides per constant | Use anonymous class bodies per enum constant                         |
| Enum implementing interfaces  | Valid and useful for polymorphic behavior                            |

#### ⚠️ Common Traps

* Using lowercase with `valueOf()` → throws `IllegalArgumentException`
* Using `Season.SUMMER` in a `switch` `case` → won't compile
* Comparing `enum` with `int` → won't compile
* Declaring enum constructor as `public` → won't compile

***

## 🔗 Integration With OCP Exam Topics

* **Classes and Objects**: Enums behave like special classes — they can have constructors, methods, fields, and implement interfaces.
* **Control Flow**: `switch` statements with enums are tested often — ensure you understand valid syntax.
* **Encapsulation & Immutability**: Enums enforce immutable patterns, perfect for modeling constant sets.
* **Polymorphism**: Use per-constant method overrides and interface implementations for clean, flexible design.
* **String & Parsing**: `valueOf()` use cases often show up in input parsing scenarios.

***

## 🧪 Practice Tip

**Know your enums like the back of your hand.** Java exam authors love to trip you up with case sensitivity, missing semicolons, or illegal `switch` syntax. Build muscle memory by writing small examples until enum behavior becomes intuitive.
