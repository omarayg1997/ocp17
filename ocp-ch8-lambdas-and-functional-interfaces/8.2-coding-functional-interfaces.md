# Coding Functional Interfaces

### 1️⃣ Defining a Functional Interface

#### What Is a Functional Interface?

* An **interface with exactly one abstract method**.
* Also called a **Single Abstract Method (SAM) interface**.
* Lambdas can be assigned to variables of functional interface types.

***

#### Example

```java
javaCopyEdit@FunctionalInterface
public interface Sprint {
    void sprint(int speed);
}
```

* `Sprint` is a **functional interface** because it has only one abstract method: `sprint(int)`.
* Classes implementing this interface must implement that one method.

***

#### The `@FunctionalInterface` Annotation

* Marks the interface **explicitly** as a functional interface.
* The compiler will **error** if the interface does **not** satisfy the functional interface rules.
* The annotation is **optional**:
  * You can have a functional interface without the annotation.
  * The **presence of exactly one abstract method** defines a functional interface, not the annotation.
* Java’s own functional interfaces sometimes **have** this annotation, sometimes not.

***

#### Interfaces and Functional Interface Status (Examples)

Given:

```java
javaCopyEditpublic interface Dash extends Sprint {}
public interface Skip extends Sprint {
    void skip();
}
public interface Sleep {
    private void snore() {}
    default int getZzz() { return 1; }
}
public interface Climb {
    void reach();
    default void fall() {}
    static int getBackUp() { return 100; }
    private static boolean checkHeight() { return true; }
}
```

* `Dash`: **Functional interface**
  * Inherits one abstract method `sprint()` from `Sprint`.
* `Skip`: **Not a functional interface**
  * Two abstract methods: inherited `sprint()` + own `skip()`.
* `Sleep`: **Not a functional interface**
  * Has no abstract methods (private and default methods do **not** count as abstract).
* `Climb`: **Functional interface**
  * One abstract method: `reach()`.
  * Other methods are default, static, or private static → **do not count**.

***

### 2️⃣ Adding Object Methods (Exceptions to the SAM Rule)

#### Important: Methods from `java.lang.Object` Do NOT Count

* Interfaces implicitly inherit methods from `Object` such as:
  * `public String toString()`
  * `public boolean equals(Object o)`
  * `public int hashCode()`
* These **do not count** as abstract methods for the **single abstract method** rule.

***

#### What This Means

* You **can redeclare** `toString()`, `equals(Object)`, or `hashCode()` in your interface **without breaking** the SAM rule.
* The **interface is still functional** if it has exactly one other abstract method (besides these `Object` methods).

***

#### Examples

**Example 1 (Not functional because no abstract methods):**

```java
javaCopyEditpublic interface Soar {
    abstract String toString();
}
```

* `toString()` matches `Object.toString()`.
* Since this is the only abstract method and it matches `Object`’s method, it **does not count**.
* So, the interface has **0 abstract methods** → _not_ functional (because it has no abstract method left to implement).

***

**Example 2 (Functional interface with Object methods redeclared):**

```java
javaCopyEditpublic interface Dive {
    String toString();
    boolean equals(Object o);
    int hashCode();
    void dive();
}
```

* `toString()`, `equals(Object)`, `hashCode()` → ignored for counting.
* Only abstract method is `dive()`.
* This **is** a functional interface.

***

**Example 3 (Not functional because method signature differs):**

```java
javaCopyEditpublic interface Hibernate {
    String toString();
    boolean equals(Hibernate o);
    int hashCode();
    void rest();
}
```

* `equals(Hibernate)` **does not** override `Object.equals(Object)` due to parameter mismatch.
* So `equals(Hibernate)` **counts as an abstract method**.
* Also, `rest()` is an abstract method.
* Total 2 abstract methods → **not functional**.

***

### 📝 Summary Table: Functional Interface Rules

| Rule                                                         | Explanation                              |
| ------------------------------------------------------------ | ---------------------------------------- |
| Exactly 1 abstract method counts                             | Only one method that must be implemented |
| `@FunctionalInterface` annotation                            | Optional; enforces rule at compile time  |
| Default, static, and private methods                         | Do **not** count as abstract methods     |
| Methods matching `Object` methods                            | Do **not** count as abstract methods     |
| Methods with same name but different signature than `Object` | Count as abstract methods                |

***

### ✅ Key Points for the Exam

* A functional interface has **exactly one abstract method**.
* The single abstract method can be **inherited**.
* **Default, static, and private methods** in interfaces do **not** count.
* Redeclaring **`Object` methods** does not affect functional interface status.
* Method signatures must **match exactly** with `Object` methods to be ignored.
* Use `@FunctionalInterface` to get compiler help but it’s not mandatory.
* Beware of methods similar but not matching `Object` methods—they count as abstract.
