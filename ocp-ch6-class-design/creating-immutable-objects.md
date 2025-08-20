# Creating Immutable Objects

### 🧭 Pre-topic Foundation: Why Immutable Objects Matter in Java

Imagine writing a book. Once printed, the pages cannot be changed or erased. This permanence ensures that every reader sees the exact same story, no matter when or where they read it. In Java programming, **immutable objects** serve a similar purpose: once created, their state cannot be altered.

#### Why does immutability matter?

* **Predictability & Safety:** Immutable objects guarantee the data inside them won't change unexpectedly, reducing bugs.
* **Thread Safety:** Since their state cannot change, immutable objects are inherently safe to share across threads without synchronization.
* **Simplified Reasoning:** Developers can rely on stable objects, which makes code easier to understand and maintain.
* **Security:** Prevents accidental or malicious modifications to sensitive data.

#### Real-world analogy:

Think of an immutable object like a signed contract: once signed (created), the terms cannot be changed without creating a new contract (new object). This concept is fundamental to safe, robust software design.

***

### 🔍 Declaring an Immutable Class

#### ✅ What Is an Immutable Class?

An **immutable class** is a class whose instances cannot be modified after creation. Every field of the instance remains constant throughout its lifetime.

#### ✅ Common Strategy to Create Immutable Classes

1. **Make the class `final`** or make all constructors `private`.\
   This prevents subclassing that could add mutability.
2. **Declare all instance variables `private` and `final`.**\
   Encapsulation ensures control over how variables are accessed.
3. **Do not provide setter methods.**\
   This prevents clients from modifying fields after construction.
4. **Avoid exposing references to mutable internal objects.**\
   If internal fields reference mutable objects (like lists), do not return them directly.
5. **Set all properties in the constructor, making defensive copies as needed.**\
   Defensive copies prevent clients from modifying the original mutable objects passed in.

***

#### ⚠ Common Pitfall: Exposing Mutable Internal Objects

```java
import java.util.*;

public final class Animal {
    private final ArrayList<String> favoriteFoods;

    public Animal() {
        this.favoriteFoods = new ArrayList<>();
        this.favoriteFoods.add("Apples");
    }

    // Dangerous: exposes internal mutable list directly
    public List<String> getFavoriteFoods() {
        return favoriteFoods;
    }
}
```

**Problem:** The caller can modify the returned list and change the internal state, breaking immutability.

```java
var zebra = new Animal();
System.out.println(zebra.getFavoriteFoods()); // [Apples]
zebra.getFavoriteFoods().clear();              // Modifies internal list!
zebra.getFavoriteFoods().add("Cookies");
System.out.println(zebra.getFavoriteFoods()); // [Cookies] - mutation happened
```

***

#### ✅ Correct Approach: Delegate or Wrap Access to Mutable Data

```java
import java.util.*;

public final class Animal {
    private final List<String> favoriteFoods;

    public Animal() {
        this.favoriteFoods = new ArrayList<>();
        this.favoriteFoods.add("Apples");
    }

    public int getFavoriteFoodsCount() {
        return favoriteFoods.size();
    }

    public String getFavoriteFoodsItem(int index) {
        return favoriteFoods.get(index);
    }
}
```

* The internal list is not exposed.
* Only safe read operations provided.
* Caller **cannot mutate** the internal list.

***

#### 🔍 Copy on Read Accessor Methods

Alternatively, **return a copy** of the internal mutable object to protect the original:

```java
public List<String> getFavoriteFoods() {
    return new ArrayList<>(this.favoriteFoods);
}
```

* The caller can modify the returned copy without affecting the internal list.
* However, frequent copying can be **performance costly**.

***

### 🔍 Performing a Defensive Copy

#### ✅ What Is Defensive Copying?

Defensive copying means making a **new copy** of a mutable input object in the constructor or setter so the original cannot be changed outside the class after construction.

#### 💡 Why Defensive Copy?

If the caller passes a mutable object (like a list), just assigning it directly allows the caller to change it later — breaking immutability.

```java
import java.util.*;

public final class Animal {
    private final ArrayList<String> favoriteFoods;

    public Animal(ArrayList<String> favoriteFoods) {
        if (favoriteFoods == null || favoriteFoods.isEmpty())
            throw new RuntimeException("favoriteFoods is required");

        this.favoriteFoods = favoriteFoods; // ❌ Dangerous: external reference assigned directly
    }

    public int getFavoriteFoodsCount() {
        return favoriteFoods.size();
    }

    public String getFavoriteFoodsItem(int index) {
        return favoriteFoods.get(index);
    }
}
```

***

#### ⚠ Pitfall Example: Shared Reference Allows Mutation

```java
var favorites = new ArrayList<String>();
favorites.add("Apples");

var zebra = new Animal(favorites);
System.out.println(zebra.getFavoriteFoodsItem(0)); // Apples

favorites.clear();
favorites.add("Chocolate Chip Cookies");

System.out.println(zebra.getFavoriteFoodsItem(0)); // Cookies! Mutation leaked inside
```

***

#### ✅ Proper Defensive Copy in Constructor

```java
public Animal(List<String> favoriteFoods) {
    if (favoriteFoods == null || favoriteFoods.isEmpty())
        throw new RuntimeException("favoriteFoods is required");

    // Defensive copy to protect internal state
    this.favoriteFoods = new ArrayList<>(favoriteFoods);
}
```

* The internal list is now a **separate copy**.
* External changes to the original list do **not** affect the internal state.

***

### ✅ Exam Essentials: Key Rules & Pitfalls to Memorize

| Topic                      | Key Rules & Behaviors                                                                                                                                                                                                      | Common Traps & How to Avoid Them                                                                                           |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Immutable Class Basics     | <p>- Mark class <code>final</code> or private constructors.<br>- Mark all instance variables <code>private final</code>.<br>- No setters.<br>- Defensive copies on inputs.<br>- Do not expose mutable internal fields.</p> | <p>Forgetting defensive copies for mutable objects (like collections).<br>Returning internal mutable objects directly.</p> |
| Defensive Copying          | Make a new copy of mutable input in constructor.                                                                                                                                                                           | Assigning input references directly breaks immutability.                                                                   |
| Accessor Methods           | Delegate safe read access or return copies.                                                                                                                                                                                | Returning internal mutable objects directly.                                                                               |
| Thread Safety              | Immutable objects are thread-safe by design.                                                                                                                                                                               | Relying on immutability without proper defensive copying can break thread safety.                                          |
| Performance Considerations | Copy-on-read methods protect immutability but may affect performance.                                                                                                                                                      | Overusing defensive copies can degrade performance in hot code paths.                                                      |

***

### 🧑‍🏫 Summary

Creating immutable objects in Java is a best practice for writing safe, predictable, and thread-friendly code. By following the key rules of immutability — such as marking classes final, declaring fields private and final, avoiding setters, and performing defensive copying — you can ensure your objects are truly immutable.

These principles not only help avoid bugs and simplify concurrent programming but are also frequently tested in the OCP exam with tricky variations. Master these concepts along with their pitfalls and you will be well-prepared.

***

### 🔍 Fully Runnable Example: Immutable Animal Class

```java
import java.util.*;

public final class Animal {
    private final List<String> favoriteFoods;

    public Animal(List<String> favoriteFoods) {
        if (favoriteFoods == null || favoriteFoods.isEmpty()) {
            throw new IllegalArgumentException("favoriteFoods is required");
        }
        // Defensive copy
        this.favoriteFoods = new ArrayList<>(favoriteFoods);
    }

    public int getFavoriteFoodsCount() {
        return favoriteFoods.size();
    }

    public String getFavoriteFoodsItem(int index) {
        return favoriteFoods.get(index);
    }

    // Returns a copy to protect internal state
    public List<String> getFavoriteFoods() {
        return new ArrayList<>(favoriteFoods);
    }

    public static void main(String[] args) {
        List<String> foods = new ArrayList<>();
        foods.add("Apples");

        Animal zebra = new Animal(foods);
        System.out.println(zebra.getFavoriteFoodsItem(0)); // Apples

        foods.clear();
        foods.add("Chocolate Chip Cookies");

        System.out.println(zebra.getFavoriteFoodsItem(0)); // Still Apples — immutable!

        List<String> zebraFoods = zebra.getFavoriteFoods();
        zebraFoods.add("Bananas");  // Modifies copy only

        System.out.println(zebra.getFavoriteFoodsCount()); // 1 — internal list unchanged
    }
}
```
