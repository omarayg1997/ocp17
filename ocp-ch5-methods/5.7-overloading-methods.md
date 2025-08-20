# Overloading Methods

## 📘 Overloading Methods

Method overloading is a core feature in Java that allows you to create multiple methods with the same name but different parameter lists within the same class. This chapter provides a comprehensive exploration of method overloading, explaining the **why**, **how**, and **when** behind it. It covers everything from basic rules to complex resolution scenarios involving primitives, reference types, autoboxing, arrays, and varargs — all essential for both mastering Java and acing the OCP Java 17 exam.

***

### 🔰 Pre-Topic Conceptual Explanation

#### 💡 Why Overload Methods?

* **Code readability and usability:** Overloading lets you offer multiple ways to perform conceptually similar operations without inventing new method names. This improves code clarity and API design.
* **Polymorphic method signatures:** Overloading is a form of compile-time polymorphism that allows the same operation to work with different input types or numbers of arguments.
* **Backward compatibility and evolution:** Overloaded methods let APIs grow gracefully by adding new variants without breaking existing clients.

#### 🎯 How Does Overloading Work?

* The **method signature** — method name + parameter types (number, order, and type) — determines uniqueness.
* Return types, access modifiers, and thrown exceptions do **not** affect overloading.
* At **compile-time**, Java uses static type information to resolve which overloaded method to call based on the most specific match.

***

### Table of Contents

* Reference Types
* Primitives
* Autoboxing
* Arrays
* Varargs
* Putting It All Together

***

### Reference Types

#### 💡 Key Concept: Most Specific Match for Reference Types

Java resolves overloaded methods by selecting the most specific applicable method at compile time.

***

#### Example:

```java
public class Pelican {
    public void fly(String s) {
        System.out.print("string");
    }
    public void fly(Object o) {
        System.out.print("object");
    }

    public static void main(String[] args) {
        var p = new Pelican();
        p.fly("test");  // Calls fly(String) - prints "string"
        System.out.print("-");
        p.fly(56);      // Autoboxes int -> Integer, no exact match, calls fly(Object) - prints "object"
    }
}
```

* `fly("test")` picks the **String** overload — most specific.
* `fly(56)` autoboxes to `Integer`, no `fly(Integer)`, so falls back to `fly(Object)`.

***

#### More Complex Example:

```java
import java.time.*;
import java.util.*;

public class Parrot {
    public static void print(List<Integer> i) {
        System.out.print("I");
    }
    public static void print(CharSequence c) {
        System.out.print("C");
    }
    public static void print(Object o) {
        System.out.print("O");
    }

    public static void main(String[] args){
        print("abc");                // String implements CharSequence → prints "C"
        print(Arrays.asList(3));    // Matches List<Integer> → prints "I"
        print(LocalDate.of(2019, Month.JULY, 4)); // Matches Object → prints "O"
    }
}
```

***

#### ✅ Exam Points

* When overloaded methods accept related reference types, Java picks the **most specific** overload (subclass/interface).
* If no exact match, it chooses the closest superclass or interface.
* Autoboxing and widening apply only after exact matches fail.

***

### Primitives

#### 💡 Key Concept: Exact Match First, Then Widening

Java attempts to find an exact primitive match first; if none exists, it widens to a larger primitive type.

***

#### Example:

```java
public class Ostrich {
    public void fly(int i) {
        System.out.print("int");
    }
    public void fly(long l) {
        System.out.print("long");
    }

    public static void main(String[] args) {
        var p = new Ostrich();
        p.fly(123);   // exact match int → prints "int"
        System.out.print("-");
        p.fly(123L);  // exact match long → prints "long"
    }
}
```

* `p.fly(123)` calls the **int** version.
* `p.fly(123L)` calls the **long** version.
* If the `int` method is removed, the call `p.fly(123)` widens to `long`.

***

#### ⚠️ Exam Trick

* Java **will widen** primitives **but will not narrow automatically**.
* Widening is considered **before** autoboxing.

***

### Autoboxing

#### 💡 Concept: Autoboxing and Overloading Preference

* Java prefers exact primitive matches over autoboxing.
* Autoboxing happens only if no exact primitive or widening match exists.

***

#### Example:

```java
public class Kiwi {
    public void fly(int numMiles) {
        System.out.println("primitive int");
    }
    public void fly(Integer numMiles) {
        System.out.println("Integer wrapper");
    }

    public static void main(String[] args) {
        Kiwi k = new Kiwi();
        k.fly(3);  // calls primitive int version
    }
}
```

* Calling `fly(3)` calls the **primitive int** method.
* Autoboxing to `Integer` occurs only if no primitive or widening match exists.

***

#### ⚠️ Exam Traps

* Autoboxing does **not** combine with widening automatically.
* Conflicts can occur if you overload with both primitive and wrapper types.
* Method calls prefer primitive matches over boxed ones.

***

### Arrays

#### 💡 Arrays Are Explicit Types, No Autoboxing Here

Overloading methods with array parameters requires careful attention — Java treats arrays strictly by their declared types.

***

#### Example:

```java
public static void walk(int[] ints) { }
public static void walk(Integer[] integers) { }
```

* These two methods **can coexist** since their parameter types differ (`int[]` vs `Integer[]`).
* Autoboxing does **not** apply to arrays — no conversion from `int[]` to `Integer[]`.

***

### Varargs

#### 💡 Varargs Are Arrays Under the Hood — Signature Collision

* Varargs (`int...`) compile to an array parameter (`int[]`).
* You **cannot overload** a method that differs only by varargs vs array of the same type.

***

#### Example — Does Not Compile

```java
public class Toucan {
    public void fly(int[] lengths) { }
    public void fly(int... lengths) { } // DOES NOT COMPILE
}
```

* Both compile to the same signature: `fly(int[])`.
* Overloading is **not allowed** with identical signatures.

***

#### Varargs Call Behavior

```java
fly(new int[] {1, 2, 3}); // Calls either version if both existed (hypothetically)
fly(1, 2, 3);             // Only varargs version can be called this way
```

***

### Putting It All Together

#### 📋 Official Method Selection Order (Table Summary)

When resolving overloaded methods, Java searches in the following order:

| Priority Order | Description                   | Example Signature                    |
| -------------- | ----------------------------- | ------------------------------------ |
| 1. Exact Match | Parameter types match exactly | `String glide(String s)`             |
| 2. Widening    | Smaller primitive → larger    | `String glide(long i, long j)`       |
| 3. Autoboxing  | Primitive → Wrapper class     | `String glide(Integer i, Integer j)` |
| 4. Varargs     | Variable arguments (arrays)   | `String glide(int... nums)`          |

***

#### Example:

```java
public class Glider {
    public static String glide(String s) { return "1"; }
    public static String glide(String... s) { return "2"; }
    public static String glide(Object o) { return "3"; }
    public static String glide(String s, String t) { return "4"; }

    public static void main(String[] args) {
        System.out.print(glide("a"));           // "1" Exact String
        System.out.print(glide("a", "b"));      // "4" Exact two Strings
        System.out.print(glide("a", "b", "c")); // "2" Varargs fallback
    }
}
```

* Calls are resolved to the **most specific** applicable method.
* Varargs are the **last resort**.

***

### ✅ Summary of Rules and Exam Tips

* Overloading depends **only on method name and parameter list** (types, number, order).
* Return types, access modifiers, `static` keyword, and exception lists **do not affect** overloading.
* Cannot overload two methods that differ only by return type or `static` modifier.
* Overloading resolution prefers:
  1. Exact matches
  2. Widening primitives
  3. Autoboxing
  4. Varargs
* Varargs are arrays under the hood; varargs and array overloads with same element type **conflict**.
* Autoboxing **does not combine** with widening conversions.
* Beware of ambiguous overloads, especially mixing primitives, wrappers, and varargs.
* Always track method signatures, not parameter names.
* Use casting to resolve ambiguities if needed.
* Familiarize yourself with common library examples (`System.out.println()`, `StringBuilder.append()`), which heavily use overloading.
