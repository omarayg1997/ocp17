# Understanding Arrays

### 🔍 Pre-Topic Conceptual Overview

Arrays are one of the most fundamental data structures in Java, underlying many other complex objects and APIs such as `String` and `StringBuilder`. Conceptually, think of an array as a **fixed-size container** or a "row of mailboxes" in memory, each capable of holding a value of a particular type. Unlike collections such as `ArrayList`, arrays have a fixed length once created, allowing for efficient, contiguous memory storage and fast indexed access.

* **Why use arrays?**\
  Arrays are simple, fast, and memory-efficient for storing a fixed number of elements, especially primitives. Many Java core classes like `String` and `StringBuilder` internally rely on arrays.
* **Arrays and Objects:**\
  Arrays themselves are objects stored on the heap, but the array variables hold references to these objects. This distinction is critical for understanding aliasing, equality, and method calls.

***

### 🧱 Strings, StringBuilders, and Arrays: Core Concepts

* Both `String` and `StringBuilder` internally use a `char[]` array to store character sequences.
* `String` is **immutable**: its internal array never changes after construction.
* `StringBuilder` is **mutable** and grows dynamically: if the internal array fills up, it allocates a larger array and copies content over.
* Arrays underlie these classes, demonstrating their fundamental role.

***

### 🧮 Creating an Array of Primitives

#### Syntax and Initialization

```java
int[] numbers = new int[3];    // creates int array of size 3 with default values 0
int[] moreNumbers = new int[] {42, 55, 99}; // creates with explicit initializer
int[] anonArray = {1, 2, 3};   // anonymous array initializer
```

#### Key Points

* Arrays hold **fixed-size** data; size is set once at creation.
* Indexing starts at **0** and goes to `length - 1`.
* Default values for primitive arrays:
  * `int`, `short`, `byte`, `long` → `0`
  * `float`, `double` → `0.0`
  * `boolean` → `false`
  * `char` → `'\u0000'` (null char)
* Variable is a **reference to the array object** (not the array itself).

#### Bracket Placement & Multiple Declarations

```java
int[] arr1;      // recommended
int arr2[];      // valid but less common

int[] ids, types;  // both arrays
int ids[], types;  // ids is array, types is int primitive!
```

**Exam tip:** Mixed declarations like the last line are confusing—prefer declaring one variable per statement.

***

### 🧩 Creating an Array with Reference Variables

```java
String[] bugs = {"cricket", "beetle", "ladybug"};
String[] alias = bugs;
```

* Arrays of objects hold **references** to objects, not objects themselves.
* Both `bugs` and `alias` refer to the **same array object** (aliasing).
* Uninitialized reference arrays default to `null`.
* Creating a reference array allocates space for references (initialized to `null`), **not** for actual objects.

#### What does `bugs` refer to?

* **`bugs` is a reference variable that points to the entire array object** stored on the heap.
* This **array object** is an object that holds references (pointers) to the individual `String` objects inside it.

***

#### What about each `"cricket"`, `"beetle"`, and `"ladybug"`?

* Each element inside the array (`"cricket"`, `"beetle"`, `"ladybug"`) is a **separate `String` object** (or string literal interned in the String pool).
* The **array object stores references** to these individual `String` objects.

***

#### So to sum up:

| Reference                       | Refers To                                                                    |
| ------------------------------- | ---------------------------------------------------------------------------- |
| `bugs`                          | The **array object** (an object on heap that stores references)              |
| `bugs[0]`, `bugs[1]`, `bugs[2]` | The **individual `String` objects** `"cricket"`, `"beetle"`, and `"ladybug"` |

***

#### And `alias`?

* `alias` is **another reference variable that points to the same array object** as `bugs`.
* So, `alias == bugs` is `true` because both refer to the **same array object**.
* However, both `alias[0]` and `bugs[0]` refer to the **same `"cricket"` String object**, and similarly for other elements.

***

#### Visual analogy:

```
pgsqlCopyEditbugs  ---------------------+
                            |
                            v
                  +--------------------+
                  |  Array Object       |  -- contains references -->
                  |  [ ref to "cricket" ] -----> String object "cricket"
                  |  [ ref to "beetle" ] -----> String object "beetle"
                  |  [ ref to "ladybug"] -----> String object "ladybug"
                  +--------------------+

alias -----------------------+
                            |
                            +----------------------> same Array Object as bugs
```

***

#### Key takeaway:

* `bugs` and `alias` both refer to **one array object**.
* That array object holds references to **multiple individual String objects**.
* The array object and each individual String object are separate objects.

#### Printing and Equality

* Printing an array variable directly: prints a type and hash code (e.g., `[Ljava.lang.String;@160bc7c0`).
* Use `Arrays.toString(array)` to print contents nicely.
* `equals()` on arrays checks **reference equality**, not contents.

***

### ⚠️ Array Covariance and Casting

### <mark style="color:$success;">1. Typed Reference</mark>

* <mark style="color:$success;">A</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**typed reference**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is a variable whose declared type exactly matches the type of the object it refers to, or a more specific subtype.</mark>
* <mark style="color:$success;">It means the compiler knows</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**precisely what kind of objects**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">the reference can point to and enforces type rules accordingly.</mark>

#### <mark style="color:$success;">Example:</mark>

```java
String[] strings = {"a", "b", "c"};
```

* <mark style="color:$success;">Here,</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`strings`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**typed reference**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">of type</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`String[]`</mark><mark style="color:$success;">.</mark>
* <mark style="color:$success;">The compiler</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**expects**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">the variable</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`strings`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">to always point to an array of</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`String`</mark><mark style="color:$success;">.</mark>
* <mark style="color:$success;">So, if you try to do:</mark>

```java
strings[0] = new StringBuilder(); // Compile-time error
```

* <mark style="color:$success;">The compiler rejects it immediately because a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`StringBuilder`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**not**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`String`</mark><mark style="color:$success;">.</mark>



### <mark style="color:$success;">2. Supertype Reference</mark>

* <mark style="color:$success;">A</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**supertype reference**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is a variable declared with a type that is a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**superclass or superinterface**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">of the actual object it points to.</mark>
* <mark style="color:$success;">It means the variable has a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**more general type**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">than the object it refers to.</mark>
* <mark style="color:$success;">The compiler only knows the reference’s declared type and enforces rules accordingly — which might be broader or less strict than the actual object’s type.</mark>

#### <mark style="color:$success;">Example:</mark>

```java
String[] strings = {"a", "b", "c"};
Object[] objects = strings;  // Object[] is a supertype reference here
```

* <mark style="color:$success;">`objects`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is declared as</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`Object[]`</mark><mark style="color:$success;">, which is a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**supertype**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">of</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`String[]`</mark><mark style="color:$success;">.</mark>
* <mark style="color:$success;">The compiler only enforces that elements assigned to</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`objects`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">are of type</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`Object`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">or its subtypes — which is very broad.</mark>
* <mark style="color:$success;">So this compiles:</mark>

```java
objects[0] = new StringBuilder(); // Compiles because StringBuilder IS-A Object
```

* <mark style="color:$success;">But at runtime, since the actual array is still a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`String[]`</mark><mark style="color:$success;">, the JVM</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**rejects**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">inserting a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`StringBuilder`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">with an</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`ArrayStoreException`</mark><mark style="color:$success;">.</mark>

### <mark style="color:$success;">Summary</mark>

<table><thead><tr><th>Term</th><th>Meaning</th><th width="149">Example</th><th>Compiler Type Enforcement</th><th>Runtime Behavior</th></tr></thead><tbody><tr><td><strong>Typed Reference</strong></td><td>Variable declared with the exact or more specific type</td><td><code>String[] strings</code></td><td>Enforces exact type rules (e.g., only String allowed)</td><td>Matches compile-time expectations</td></tr><tr><td><strong>Supertype Reference</strong></td><td>Variable declared with a broader (super) type</td><td><code>Object[] objects = strings;</code></td><td>Enforces broader rules (any Object allowed)</td><td>JVM checks actual array type, may throw runtime exception</td></tr></tbody></table>

### <mark style="color:$success;">Intuition Analogy</mark>

* <mark style="color:$success;">**Typed Reference**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is like a parking spot reserved</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**only for red cars**</mark><mark style="color:$success;">.</mark>
* <mark style="color:$success;">**Supertype Reference**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is like a parking spot reserved</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**for any car**</mark><mark style="color:$success;">.</mark>
* <mark style="color:$success;">If you try to park a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**blue truck**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(incompatible type) in a spot meant only for red cars, the guard (compiler) will stop you right away (compile-time error).</mark>
* <mark style="color:$success;">But if you park a blue truck in a general car spot, the guard allows it (compiles), but if the lot is actually reserved only for red cars (the actual array type), the security camera (JVM runtime) will catch you and kick you out (ArrayStoreException).</mark>
* <mark style="color:$success;">Java arrays are</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**covariant**</mark><mark style="color:$success;">:</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`String[]`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">is a subtype of</mark> <mark style="color:$success;"></mark><mark style="color:$success;">`Object[]`</mark><mark style="color:$success;">.</mark>





### What is Array Covariance?

* **Covariance** means that an array type preserves the subtype relationship of its element types.
* In Java, **if `String` is a subtype of `Object`, then `String[]` is considered a subtype of `Object[]`**.
* This means you can assign a `String[]` array reference to an `Object[]` variable without explicit casting.

#### Example:

```java
String[] strings = {"hello"};
Object[] objects = strings;  // Valid assignment because of covariance
```

Here, `objects` points to the **same array object** as `strings`.

***

### Why Does Java Allow This?

* Arrays in Java are **reified** — they keep track of their actual element type at runtime.
* Covariance helps with flexibility, allowing code written for `Object[]` to work with arrays of subtypes, like `String[]`.
* This fits with Java's type system, but with **runtime type checks** to maintain safety.

***

### Casting Back to the Original Type

If you have an `Object[]` reference that actually points to a `String[]` array, you can cast it back explicitly:

```java
String[] againStrings = (String[]) objects;
```

* This cast is necessary because at compile time, `objects` is declared as `Object[]`.
* The cast tells the compiler "I know this is actually a `String[]` at runtime."

***

### Type Safety at Compile Time vs Runtime

#### Compile-time Checks

* When you use a **typed reference**, the compiler enforces that only compatible element types can be assigned.
* For example:

```java
againStrings[0] = new StringBuilder();  // DOES NOT compile
```

* `againStrings` is a `String[]` reference, so the compiler knows you can only assign `String` objects to its elements.
* Trying to assign a `StringBuilder` (not a subtype of `String`) results in a **compile-time error**.

#### Runtime Checks (Due to Covariance)

* But when you access the array through a **supertype reference** (`Object[] objects`), the compiler only knows you can assign any `Object` to elements:

```java
objects[0] = new StringBuilder();  // Compiles fine
```

* However, **at runtime**, the actual array object is a `String[]`.
* Since `String[]` can only hold `String` objects, the JVM performs a check.
* Assigning a `StringBuilder` causes the JVM to throw an:

```
java.lang.ArrayStoreException
```

<mark style="color:$success;">**For variables:**</mark>

*   <mark style="color:$success;">You</mark> <mark style="color:$success;"></mark>_<mark style="color:$success;">tell</mark>_ <mark style="color:$success;"></mark><mark style="color:$success;">the compiler: “Trust me, I know this is safe.” The compiler</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**allows**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">the cast but inserts runtime checks to verify it.</mark>\ <mark style="color:$success;">Example:</mark>

    ```java
    Object o = new StringBuilder();
    String s = (String) o;  // Compiles fine, but can throw ClassCastException at runtime
    ```

***

#### <mark style="color:$success;">Why does casting defer the error to runtime?</mark>

* <mark style="color:$success;">Java arrays</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**remember their element type at runtime**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">(unlike generics which use type erasure).</mark>
* <mark style="color:$success;">This runtime check prevents</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**breaking type safety**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">even though the compile-time type system allows the assignment via the supertype reference.</mark>
* <mark style="color:$success;">When you write a cast, the compiler’s job is to make sure the cast syntax is legal — that the cast could</mark> <mark style="color:$success;"></mark>_<mark style="color:$success;">possibly</mark>_ <mark style="color:$success;"></mark><mark style="color:$success;">succeed.</mark>
* <mark style="color:$success;">The compiler</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**cannot**</mark> <mark style="color:$success;"></mark><mark style="color:$success;">know the actual object type stored in the variable at runtime because the variable’s static type is more general (</mark><mark style="color:$success;">`Object`</mark> <mark style="color:$success;"></mark><mark style="color:$success;">in the above example).</mark>
* <mark style="color:$success;">So the compiler accepts the cast, but the</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**JVM inserts a check at runtime**</mark><mark style="color:$success;">:</mark>
  * <mark style="color:$success;">If the actual object is compatible with the cast target (</mark><mark style="color:$success;">`String`</mark><mark style="color:$success;">), it proceeds.</mark>
  * <mark style="color:$success;">Otherwise, it throws a</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**`ClassCastException`**</mark>  <mark style="color:$success;">or</mark> <mark style="color:$success;"></mark><mark style="color:$success;">**`ArrayStoreException`**</mark>  <mark style="color:$success;">for arrays.</mark>

***

### Summary Table

| Scenario                                          | Compile-time Behavior | Runtime Behavior             |
| ------------------------------------------------- | --------------------- | ---------------------------- |
| `String[] s = {...}; s[0] = new StringBuilder();` | Compile-time error    | N/A                          |
| `Object[] o = s; o[0] = new StringBuilder();`     | Compiles successfully | Throws `ArrayStoreException` |
| `Object[] o = s; o[0] = "some String";`           | Compiles successfully | Runs successfully            |

***

### Exam Notes and Tips

* **Arrays are covariant** in Java, meaning `String[]` can be assigned to `Object[]`.
* **Generics in Java are not covariant** — this is an important difference (e.g., `List<String>` is NOT a subtype of `List<Object>`).
* Using an array reference of a supertype to store incompatible element types can compile but will **fail at runtime with `ArrayStoreException`**.
* The exam may test:
  * Your understanding that covariance allows the assignment of `String[]` to `Object[]`.
  * What causes `ArrayStoreException`.
  * The difference between compile-time and runtime checks.
* Always remember that **runtime checks protect the actual array’s element type safety**.

***

### Additional Example to Illustrate

```java
public class ArrayCovarianceExample {
    public static void main(String[] args) {
        String[] strings = {"hello", "world"};
        Object[] objects = strings;  // Allowed

        objects[0] = "Java";         // Works fine, String assigned to String[]

        // The following line compiles but fails at runtime:
        objects[1] = new StringBuilder("Oops");  // Throws ArrayStoreException!
    }
}
```

***

### 🔍 Using an Array

#### Accessing Elements and Length

```java
String[] mammals = {"monkey", "chimp", "donkey"};
System.out.println(mammals.length);  // 3
System.out.println(mammals[0]);      // monkey
```

* Arrays are **zero-indexed**.
* `length` is a **field**, **not** a method: `mammals.length` (no parentheses).
* Length returns the total allocated size, regardless of element content.

#### Looping Over Arrays

```java
int[] numbers = new int[10];
for (int i = 0; i < numbers.length; i++) {
    numbers[i] = i + 5;
}
```

* Use `<` in loop condition, **not `<=`**, to avoid `ArrayIndexOutOfBoundsException`.
* Enhanced for-loop alternative for readability:

```java
for (int num : numbers) {
    System.out.println(num);
}
```

***

### ⚠️ Array Index Boundaries and Exceptions

* Valid indices are `0` through `length - 1`.
* Access outside this range throws `ArrayIndexOutOfBoundsException`.

Examples that throw:

```java
numbers[10] = 3;                // invalid for array of size 10
numbers[numbers.length] = 5;    // invalid: max index is length - 1
for (int i = 0; i <= numbers.length; i++) {  // invalid boundary
    numbers[i] = i;
}
```

***

### 🔄 Sorting Arrays with `Arrays.sort()`

#### Importing

```java
import java.util.Arrays;
```

#### Sorting Primitives

```java
int[] numbers = {6, 9, 1};
Arrays.sort(numbers);  // sorts in-place
System.out.println(Arrays.toString(numbers));  // [1, 6, 9]
```

#### Sorting Strings

```java
String[] strings = {"10", "9", "100"};
Arrays.sort(strings);
System.out.println(Arrays.toString(strings));  // [10, 100, 9]
```

* Sorts lexicographically (alphabetical order), not numerically.
* `"100"` comes before `"9"` because `'1' < '9'`.
* Use custom `Comparator` for numeric sorting (covered later).

#### Looping Through Sorted Arrays

* Both traditional for-loop and enhanced for-loop are common.
* Be familiar with both styles for the exam.

***

### 🔎 Searching Arrays with `Arrays.binarySearch()`

#### Requirements

* Array **must be sorted** before searching.
* If unsorted, result is **undefined and unpredictable**.

#### Behavior When Target Found

Returns the **index** of the target.

```java
int[] numbers = {2,4,6,8};
Arrays.binarySearch(numbers, 4);  // returns 1
```

#### Behavior When Target Not Found

Returns a negative value:

```
-(insertion_point) - 1
```

* `insertion_point` is where the element _would_ be inserted to maintain order.

Examples:

| Search Target | Insertion Point | Return Value |
| ------------- | --------------- | ------------ |
| 1             | 0               | -1           |
| 3             | 1               | -2           |
| 9             | 4 (end)         | -5           |

Example code:

```java
System.out.println(Arrays.binarySearch(numbers, 1));  // -1
System.out.println(Arrays.binarySearch(numbers, 3));  // -2
System.out.println(Arrays.binarySearch(numbers, 9));  // -5
```

#### Exam Tip

* Know the difference between found and not found results.
* Recognize undefined behavior on unsorted arrays.

***

### ⚖️ Comparing Arrays: `compare()` and `mismatch()`

#### Using `Arrays.compare()`

* Compares two arrays lexicographically.
* Returns:

| Return Value | Meaning                              |
| ------------ | ------------------------------------ |
| Negative     | First array is "smaller" than second |
| Zero         | Arrays are equal                     |
| Positive     | First array is "larger" than second  |

**Comparison rules:**

* If arrays differ in length but all elements match up to shorter length, shorter array is smaller.
* `null` is considered smaller than any non-null.
* For strings, shorter prefix is smaller.
* Numeric values compare naturally.
* Uppercase letters < lowercase letters in lex order.

Examples:

```java
Arrays.compare(new int[] {1, 2}, new int[] {1});       // positive (first longer)
Arrays.compare(new String[] {"a"}, new String[] {"aa"}); // negative (prefix rule)
Arrays.compare(new String[] {"a"}, new String[] {"A"});  // positive (uppercase < lowercase)
```

#### Using `Arrays.mismatch()`

* Returns index of first mismatch between two arrays.
* Returns `-1` if arrays are equal.

Examples:

```java
Arrays.mismatch(new int[] {1}, new int[] {1});          // -1 (equal)
Arrays.mismatch(new String[] {"a"}, new String[] {"A"}); // 0 (first element differs)
Arrays.mismatch(new int[] {1, 2}, new int[] {1});       // 1 (second element missing)
```

***

### 🧱 Working with Multidimensional Arrays

#### Declaration Styles

```java
int[][] vars1;   // 2D array (recommended)
int vars2[][];   // also valid
int[] vars3[];   // valid but confusing
```

#### Creating Multidimensional Arrays

```java
String[][] rectangle = new String[3][2];  // 3 rows, 2 columns
```

#### Assigning Values

```java
rectangle[0][1] = "set";
```

#### Jagged Arrays (Non-Rectangular)

```java
int[][] jagged = { {1, 4}, {3}, {9, 8, 7} };
```

* Inner arrays can have different lengths.
* You can initialize the first dimension and assign inner arrays later:

```java
int[][] arr = new int[4][];
arr[0] = new int[5];
arr[1] = new int[3];
```

#### Looping Through Multidimensional Arrays

**Traditional nested for-loops**

```java
for (int i = 0; i < rectangle.length; i++) {
    for (int j = 0; j < rectangle[i].length; j++) {
        System.out.print(rectangle[i][j] + " ");
    }
    System.out.println();
}
```

**Enhanced for-loops**

```java
for (String[] row : rectangle) {
    for (String val : row) {
        System.out.print(val + " ");
    }
    System.out.println();
}
```

***

## 🔑 Summary and Exam Highlights

* Arrays are fixed-size containers storing primitives or references.
* Arrays are objects stored on the heap; variables hold references.
* `String` and `StringBuilder` rely on internal `char[]`.
* Arrays are zero-indexed with length field (no parentheses).
* Be careful with bracket placement and multiple declarations.
* Covariant arrays can cause runtime exceptions (ArrayStoreException).
* Use `Arrays.sort()` to sort arrays in-place.
* Use `Arrays.binarySearch()` on sorted arrays; undefined behavior if unsorted.
* Use `Arrays.compare()` and `Arrays.mismatch()` to compare arrays.
* Multidimensional arrays are arrays of arrays and can be jagged.
* Always loop within bounds to avoid exceptions.
* Know enhanced and traditional for-loop syntax for arrays.
* Use `Arrays.toString()` to print array contents nicely.
