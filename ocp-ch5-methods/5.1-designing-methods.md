# Designing Methods

## 📘 Designing Methods

#### 💡 Conceptual Overview: Why Do We Design Methods?

In Java, methods are the building blocks of reusable logic. Just as a recipe defines how to cook a dish, a method defines how to perform a task. The clearer and more precise your methods are, the easier your code becomes to read, maintain, test, and reuse. Java enforces structure and clarity through the method declaration syntax, which allows you to specify access, behavior, parameters, and outcomes.

Creating well-designed methods is not just good practice—it’s essential for passing the OCP Java 17 exam and writing professional-grade code.

***

### 🛡️ Access Modifiers

#### ✅ Purpose:

Determine where a method can be called from — like setting up security access levels in a building.

| Modifier    | Accessible From                       | Typical Use Case            |
| ----------- | ------------------------------------- | --------------------------- |
| `private`   | Same class only                       | Hide implementation details |
| _(package)_ | Same package only _(no keyword used)_ | Internal package-level APIs |
| `protected` | Same package and subclasses           | For subclass extensibility  |
| `public`    | Any class anywhere                    | Expose public API           |

#### ⚠️ Common Pitfalls:

* ❌ `default void method()` – `default` is not an access modifier (used only in interfaces).
* ❌ `void public method()` – Modifier order must be correct.

#### ✅ Valid Example:

```java
public class ParkTrip {
    public void skip1() {}   // ✅ Valid public
    void skip4() {}          // ✅ Valid package-private
}
```

***

### 🧩 Optional Specifiers

#### ✅ Purpose:

Control additional behavior like whether a method can be overridden, accessed via the class name, or must be implemented.

| Specifier      | Meaning & Usage                                    | When to Use                                       |
| -------------- | -------------------------------------------------- | ------------------------------------------------- |
| `static`       | Belongs to class, not instance                     | Utility methods, constants                        |
| `final`        | Cannot be overridden                               | Immutable APIs, security                          |
| `abstract`     | No body; must be implemented in subclass/interface | Defining contracts in abstract classes/interfaces |
| `default`      | Interface method with a body                       | Shared interface behavior                         |
| `synchronized` | Only one thread at a time                          | Multithreading                                    |
| `native`       | Implemented in another language                    | JNI – out of scope for exam                       |
| `strictfp`     | Predictable floating-point arithmetic              | Rare – out of scope for exam                      |

#### ⚠️ Pitfalls:

* ❌ `public void final bike6()` – `final` must go before return type.
* ❌ Mixing `final` and `abstract` – Contradictory (final = not overrideable, abstract = must override).

#### ✅ Valid Example:

```java
public static final void log() {}       // ✅ Legal
final public void trace() {}            // ✅ Legal but unusual order
```

***

### 🔄 Return Type

#### ✅ Purpose:

Specifies the type of data returned from the method. If nothing is returned, use `void`.

#### ✅ Rules:

* `void` → no return value.
* Any type (e.g., `int`, `String`) → must include a return statement returning that type.
* Return type appears immediately before method name.

#### ⚠️ Pitfalls:

* ❌ Omitted return type → compile-time error.
* ❌ Mismatched return types → type conversion issues.

#### ✅ Valid/Invalid Examples:

```java
public String greet() { return "Hi"; } // ✅
public void exit() { return; }         // ✅
public int getNumber() { return "Hi"; } // ❌ String not assignable to int
```

***

### 🆔 Method Name

#### ✅ Rules:

* Must be a valid Java identifier.
* Cannot start with a digit.
* Cannot be a reserved word.
* Cannot be just `_` (since Java 9).

#### ✅ Naming Conventions (from Core Java):

* Start with a lowercase letter.
* Use camelCase (e.g., `calculateSalary`).
* Descriptive verbs for actions (e.g., `run`, `printDetails()`).

#### ⚠️ Pitfalls:

* ❌ `2run()` – starts with a digit.
* ❌ `void()` – missing name.
* ✅ `Jog_$()` – legal but bad style.

***

### 🧮 Parameter List

#### ✅ Purpose:

Accept input values when calling a method.

#### ✅ Rules:

* Zero or more parameters allowed.
* Multiple parameters separated by commas.
* Types must be specified.
* Use semicolon (`;`) only for statements, not between parameters.

#### ✅ Valid Example:

```java
public void greet(String name, int age) {}
```

#### ⚠️ Pitfalls:

* ❌ `void greet(int x; int y)` – use commas, not semicolons.
* ❌ Missing parentheses around parameter list → compile error.

***

### 🧬 Method Signature

#### ✅ Definition:

Combination of method name and parameter types (order matters). Return type and parameter names are _not_ part of the signature.

```java
void eat(int food, String type) // ✅
void eat(String type, int food) // ✅ Different signature
```

#### ⚠️ Pitfalls:

* Methods with same name and parameter types, even with different names, do NOT compile.

```java
void visitZoo(String name, int time) {}
void visitZoo(String animal, int hour) {} // ❌ Duplicate signature
```

***

### ❗ Exception List

#### ✅ Purpose:

Indicates which checked exceptions a method may throw. Use `throws` keyword before method body.

```java
public void read() throws IOException, SQLException {}
```

#### ✅ Rules:

* Optional, but required if method body contains code that throws checked exceptions.
* Separate multiple exceptions with commas.

#### 🔗 Related Concepts:

* Runtime (unchecked) exceptions don’t need to be declared.
* Covered in-depth in Chapter 11.

***

### 🧱 Method Body

#### ✅ Purpose:

Encloses the actual implementation code inside `{}`.

```java
public void greet() {
    System.out.println("Hello!");
}
```

#### ✅ Rules:

* Must be enclosed in curly braces `{}`.
* Can be empty.
* Can use `return` (with or without value depending on return type).

#### ⚠️ Pitfalls:

* ❌ Missing braces = syntax error.
* ❌ No body unless method is `abstract`.

***

### 📝 Full Example: All Parts Together

```java
public class AlarmClock {

    // ✅ Access Modifier: public
    // ✅ Optional Specifier: static
    // ✅ Return Type: void
    // ✅ Method Name: ring
    // ✅ Parameter List: (int volume)
    // ✅ Throws Clause: throws IllegalArgumentException
    // ✅ Method Body: {...}
    public static void ring(int volume) throws IllegalArgumentException {
        if (volume < 0) throw new IllegalArgumentException("Volume must be positive");
        System.out.println("Ringing at volume: " + volume);
    }
}
```

***

### 🧠 Summary & Exam Tips

* ✅ Method **signature** = method name + parameter types (names don’t matter).
* ✅ Valid method declaration = modifiers (optional) → return type → name → parameters → throws clause → body.
* ✅ Use `void` when no return is needed.
* ✅ All methods must have a body unless declared `abstract`.
* ✅ Order matters after return type; do not mix keywords incorrectly.
* ✅ Know the difference between access modifiers and specifiers.
* ✅ Always match return type with return value (or void with nothing).
* ✅ Understand what constitutes a method signature and how overloading works.
* ✅ Read all code examples carefully — many exam questions are designed to trick based on small syntax or rule violations.
