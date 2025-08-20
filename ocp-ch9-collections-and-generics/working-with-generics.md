# Working with Generics

## ✅ **Working with Generics**

Generics allow classes, interfaces, and methods to operate on objects of various types while providing compile-time type safety. Java generics eliminate the need for casting and prevent `ClassCastException`.

***

### 📦 **Creating Generic Classes**

*   Declared with angle brackets (`<T>`) after the class name:

    ```java
    javaCopyEditpublic class Crate<T> {
       private T contents;
       public void packCrate(T contents) { this.contents = contents; }
       public T lookInCrate() { return contents; }
    }
    ```
* **Naming conventions**:
  * `T`: Type
  * `E`: Element
  * `K`, `V`: Key, Value (for maps)
  * `N`: Number
  * `S`, `U`: Additional types
*   Allows you to instantiate with any type:

    ```java
    javaCopyEditCrate<Elephant> crate = new Crate<>();
    ```
*   You can create **multiple type parameters**:

    ```java
    javaCopyEditpublic class SizeLimitedCrate<T, U> { ... }
    ```

***

### 🧠 **Understanding Type Erasure**

Java uses **type erasure** to remove generic information at compile time for backward compatibility:

```java
javaCopyEditpublic class Crate<T> → public class Crate { private Object contents; }
```

#### 1️⃣ Overloading a Generic Method

*   **Not allowed** if generics erase to the same raw signature:

    ```java
    javaCopyEditvoid chew(List<Object>) {}
    void chew(List<Double>) {} // ❌ DOES NOT COMPILE
    ```

#### 2️⃣ Returning Generic Types

*   Covariant return types allowed:

    ```java
    javaCopyEditpublic List<CharSequence> play(); // in superclass
    public ArrayList<CharSequence> play(); // ✅ Valid override
    public List<String> play(); // ❌ Invalid override — generic type must match exactly
    ```

***

### 📤 **Implementing Generic Interfaces**

Three ways:

1.  **Concrete class with concrete type**:

    ```java
    javaCopyEditclass ShippableRobotCrate implements Shippable<Robot> { ... }
    ```
2.  **Generic class**:

    ```java
    javaCopyEditclass ShippableCrate<U> implements Shippable<U> { ... }
    ```
3.  **Raw type (discouraged)**:

    ```java
    javaCopyEditclass ShippableCrate implements Shippable { ... }
    ```

***

### 🔁 **Writing Generic Methods**

*   Syntax: declare `<T>` before return type:

    ```java
    javaCopyEditpublic static <T> T identity(T t) { return t; }
    ```
*   Required when the method is static or uses a type independent of the class:

    ```java
    javaCopyEditpublic static <T> Crate<T> ship(T t) { return new Crate<T>(); }
    ```
*   ❌ This fails:

    ```java
    javaCopyEditpublic static T noGood(T t) { ... } // Missing type declaration
    ```
*   Optional call syntax:

    ```java
    javaCopyEditBox.<String>ship("package");
    ```

***

### 🧾 **Creating a Generic Record**

Same as with classes:

```java
javaCopyEditpublic record CrateRecord<T>(T contents) {
   public T contents() {
     if (contents == null) throw new IllegalStateException();
     return contents;
   }
}
```

***

### 🧭 **Bounding Generic Types**

Wildcard `?` allows flexibility, especially with inheritance.

#### 1️⃣ Creating Unbounded Wildcards

```java
javaCopyEditpublic void printList(List<?> list) { ... } // Read-only
```

* ✅ Can accept `List<String>`, `List<Object>`, etc.
* ❌ Cannot add elements except `null`

#### 2️⃣ Creating Upper-Bounded Wildcards

```java
javaCopyEditpublic static long total(List<? extends Number> list) { ... }
```

* Allows `List<Integer>`, `List<Double>`, etc.
* ❌ Cannot add any element because the exact subtype is unknown
* The list becomes effectively **read-only**

#### 3️⃣ Creating Lower-Bounded Wildcards

```java
javaCopyEditpublic static void addSound(List<? super String> list) {
  list.add("quack"); // ✅ Safe
}
```

* Accepts `List<String>`, `List<Object>`, etc.
* Can **safely add** `String` elements
* Used when you want to write to a list

***

### 🧩 **Putting It All Together**

#### 1️⃣ Combining Generic Declarations

```java
javaCopyEditclass A {}
class B extends A {}
class C extends B {}
```

| Declaration                                    | Valid? | Explanation                           |
| ---------------------------------------------- | ------ | ------------------------------------- |
| `List<?> list = new ArrayList<A>();`           | ✅      | Unbounded wildcard can hold any type  |
| `List<? extends A> list = new ArrayList<A>();` | ✅      | Upper-bound allows A and subclasses   |
| `List<? super A> list = new ArrayList<A>();`   | ✅      | Lower-bound allows A and superclasses |
| `List<? extends B> list = new ArrayList<A>();` | ❌      | A is not a subclass of B              |
| `List<? super B> list = new ArrayList<A>();`   | ✅      | A is a superclass of B                |
| `List<?> list = new ArrayList<? extends A>();` | ❌      | Cannot instantiate using wildcard     |

***

#### 2️⃣ Passing Generic Arguments

**✅ Valid:**

```java
javaCopyEdit<T> T first(List<? extends T> list) {
  return list.get(0);
}
```

**❌ Invalid:**

```java
javaCopyEdit<T> <? extends T> second(...) // ❌ Return type can't be wildcard
<B extends A> B third(...) { return new B(); } // ❌ Can't instantiate type parameter
<X> void fifth(List<X super B>) // ❌ Missing '?'
```

**✅ Valid (Lower-bound parameter):**

```java
javaCopyEditvoid fourth(List<? super B> list) { ... }
```

***

## ✅ Summary

| Feature               | Purpose                                    | Key Points                                    |
| --------------------- | ------------------------------------------ | --------------------------------------------- |
| **Generic Classes**   | Reusable class types                       | Use `<T>`, works with any type                |
| **Type Erasure**      | Compile-time generics, runtime as `Object` | Prevents overloading by generic types         |
| **Generic Methods**   | Use generics inside methods                | Use `<T>` before return type                  |
| **Bounded Wildcards** | Handle inheritance safely                  | Use `? extends T` (read), `? super T` (write) |
| **Wildcards**         | Flexible APIs                              | Immutable for upper/unbounded                 |
| **Exam Tips**         | Tricky overrides, casts, type safety       | Think in terms of type erasure                |
