# Using the StringBuilder Class

## 📙 Chapter X: Using the StringBuilder Class

***

### 🧠 Pre-Topic Concepts: Why Not Just Use String?

In Java, `String` objects are **immutable**, meaning once created, their contents cannot change. This design is intentional: it ensures thread-safety, security (like for passwords), and caching in the **String pool**.

However, this immutability becomes inefficient when you need to repeatedly modify a string—especially in loops or when assembling large outputs dynamically.

#### 🔧 Analogy: String vs. StringBuilder

* **String** is like a sealed envelope: if you want to change the message inside, you need a new envelope.
* **StringBuilder** is like a whiteboard: you can write, erase, and rewrite multiple times without replacing the board.

#### ⚠️ Inefficiency of String Concatenation in Loops

```
String alpha = "";
for(char current = 'a'; current <= 'z'; current++) {
    alpha += current;
}
System.out.println(alpha);
```

**What Happens Behind the Scenes:**

* Java creates a new `String` object on each `+=` operation because strings are immutable.
* This creates **27 `String` objects** in memory:
  * One empty string `""`
  * One new string per loop iteration (total 26 from 'a' to 'z')
* Intermediate strings are discarded and become eligible for garbage collection.

#### 🚫 This is Wasteful

* Creates memory pressure
* Increases GC (Garbage Collection) workload
* Slows performance in intensive loops or data processing

***

### 🔄 The Efficient Alternative: `StringBuilder`

Java offers `StringBuilder` as a **mutable, efficient alternative** for string concatenation in single-threaded contexts.

```
StringBuilder alpha = new StringBuilder();
for(char current = 'a'; current <= 'z'; current++) {
    alpha.append(current);
}
System.out.println(alpha);
```

#### ✅ Why This Is Better:

* Only **one** `StringBuilder` object is created
* Characters are appended directly to its internal buffer
* **No intermediate objects** are created

***

### 🔄 Mutability and Chaining

#### 🏛️ Mutability: One Object, Many Changes

Unlike `String`, `StringBuilder` allows in-place modification:

```
StringBuilder sb = new StringBuilder("start");
sb.append("+middle");
sb.append("+end");
System.out.println(sb); // start+middle+end
```

Only **one object** is modified throughout.

#### ⛓️ Method Chaining

All `StringBuilder` methods return a reference to itself, enabling chaining.

**Method chaining** is a coding style where **multiple methods are called on the same object**, one after another, **in a single statement**.

Method chaining **depends** on each method returning an object (not `void`).

Each call to `append()` returns the same `StringBuilder`, allowing us to call the next method **on the result of the previous one**, like links in a chain.

```
StringBuilder sb = new StringBuilder("start");
sb.append("+middle").append("+end");
```

#### 🧰 Shared References Can Be Tricky

If this **`b =`** **`b.append("f").append("g");`** not exist it will be just **Shared References Example.**

```
StringBuilder a = new StringBuilder("abc");
StringBuilder b = a.append("de");          // Shared Reference
b = b.append("f").append("g");             // Method chaining
System.out.println("a=" + a); // abcdefg
System.out.println("b=" + b); // abcdefg
```

* Both `a` and `b` reference the **same object**
* Modifications are reflected in all references

***

### 📁 Creating a `StringBuilder`

#### ✅ Empty Builder

```
StringBuilder sb1 = new StringBuilder();
```

* Creates a builder with default capacity (usually 16 characters)

#### 🔢 Builder with Initial Value

```
StringBuilder sb2 = new StringBuilder("animal");
```

* Initializes the builder with a predefined string

#### 🔺 Builder with Initial Capacity

```
StringBuilder sb3 = new StringBuilder(50);
```

* Pre-allocates internal buffer for 50 characters
* Efficient when you know the final size

***

### 🔍 Important `StringBuilder` Methods

#### ✍️ Reading Values (Non-Mutating Methods)

These methods **do not modify** the builder:

```
StringBuilder sb = new StringBuilder("animals");
String sub = sb.substring(sb.indexOf("a"), sb.indexOf("al")); // "anim"
int len = sb.length(); // 7
char ch = sb.charAt(6); // 's'
System.out.println(sub + " " + len + " " + ch);
```

* `substring(int, int)` → returns a **String**
* `indexOf(String)` → finds the index of substring
* `length()` → returns the number of characters
* `charAt(int)` → gets a character at given index

#### 📅 Appending Values

```
StringBuilder sb = new StringBuilder().append(1).append('c');
sb.append("-").append(true);
System.out.println(sb); // 1c-true
```

* Many overloads: `int`, `char`, `String`, `boolean`, `double`, etc.
* Supports chaining

#### 📄 Inserting Data

```
StringBuilder sb = new StringBuilder("animals");
sb.insert(7, "-");   // animals-
sb.insert(0, "-");   // -animals-
sb.insert(4, "-");   // -ani-mals-
System.out.println(sb);
```

* `insert(int, String)` shifts existing characters to the right

#### 🔌 Deleting Characters

```
StringBuilder sb = new StringBuilder("abcdef");
sb.delete(1, 3);    // adef
sb.delete(1, 100);  // a (removes to end, no exception)
```

* `delete(int start, int end)` → removes characters from start to before end
* `deleteCharAt(int)` → removes one char at index
* Index out-of-bounds throws exception

```
// StringIndexOutOfBoundsException
sb.deleteCharAt(5);
```

#### 🔄 Replacing Parts

```
StringBuilder builder = new StringBuilder("pigeon dirty");
builder.replace(3, 6, "sty");   // pigsty dirty
builder.replace(3, 100, "");    // pig
```

* `replace(int, int, String)` removes and inserts in one step
* End index may exceed builder length

#### 🔄 Reversing Content

```
StringBuilder sb = new StringBuilder("ABC");
sb.reverse();
System.out.println(sb); // CBA
```

* `reverse()` changes order of characters in-place

***

### ❗️ Key Exam Tips and Rules

| Feature             | Behavior / Notes                                                            |
| ------------------- | --------------------------------------------------------------------------- |
| Immutability        | `StringBuilder` is mutable; `String` is not                                 |
| Append/Insert       | Return same builder for chaining                                            |
| `substring()`       | Returns a new `String`, not a `StringBuilder`                               |
| Index Safety        | Most methods throw `IndexOutOfBoundsException` if invalid index is accessed |
| Capacity Management | Initial capacity reduces resizing overhead                                  |
| Shared References   | All variables referencing same builder reflect all changes                  |

***

### 📃 Recap: When and Why to Use `StringBuilder`

* Use when **modifying strings repeatedly** (especially in loops)
* Prefer over `String` for **performance** in single-threaded operations
* Use `StringBuffer` **only** when synchronization is needed (rare, and not on exam)
