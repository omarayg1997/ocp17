# Summary

## 📘 Summary: Declaring Methods and Variables in Java

This chapter lays the crucial groundwork for understanding how methods and variables are declared and behave in Java, a foundation that supports advanced topics later in the book.

***

### 1. Method Declaration Fundamentals

*   **Order and Components of a Method Declaration:**

    | Component           | Description                                                                      |
    | ------------------- | -------------------------------------------------------------------------------- |
    | Access Modifiers    | `private`, (default) package-private, `protected`, `public` — control visibility |
    | Optional Specifiers | `static` (covered here), others (e.g., `final`, `abstract`) covered later        |
    | Return Type         | The data type the method returns; use `void` if no return value                  |
    | Method Name         | Follows standard Java identifier naming rules                                    |
    | Parameter List      | Zero or more typed parameters forming the method signature                       |
    | Exception List      | Optional `throws` clause declaring checked exceptions                            |
    | Method Body         | The code block defining behavior (empty for abstract methods)                    |
* **Method Signature:** Consists only of the method name and parameter types (order and count). Return type, access modifiers, and exceptions are **not** part of the signature.

***

### 2. Access Modifiers and Their Scope

| Modifier    | Accessibility                                            |
| ----------- | -------------------------------------------------------- |
| `private`   | Accessible only within the **same class**                |
| (default)   | Package-private — accessible within the **same package** |
| `protected` | Accessible within the same package **and subclasses**    |
| `public`    | Accessible **everywhere**                                |

* Understanding access control is essential to design robust, encapsulated Java applications.

***

### 3. Static Members

* **Static Methods and Variables:**
  * Shared by **all instances** of a class.
  * Called via the **class name** (e.g., `Pigeon.fly()`).
  * **Instance members** can call static members.
  * **Static members** cannot directly call instance members (no implicit `this` reference).
* **Static Imports:** Allow importing static members to avoid class qualification in code.

***

### 4. Final Modifier

* Applies to **local**, **instance**, and **static** variables.
* A variable is **effectively final** if it is assigned once and not modified afterward.
* Testing with the `final` keyword is a quick way to verify if a variable is effectively final (code compiles) or not.

***

### 5. Passing Data to Methods: Pass-by-Value

* Java is a **pass-by-value** language:
  * Method parameters receive **copies** of the values.
  * Assigning new values to parameters inside methods does **not** affect the caller’s variables.
  * However, when passing **object references**, the copy points to the same object, so method calls that mutate the object **affect the caller’s view**.

***

### 6. Autoboxing and Unboxing

* Java automatically converts between **primitive types** and their corresponding **wrapper classes**:
  * **Autoboxing:** Primitive → Wrapper
  * **Unboxing:** Wrapper → Primitive
* These conversions happen transparently in method calls and assignments.
* Use with caution, especially regarding **null values** and **performance**.

***

### 7. Method Overloading

* Multiple methods can share the same name if their **parameter lists differ** (type, number, or order).
* Java resolves which overloaded method to call by selecting the **most specific match**:
  1. **Exact matches**
  2. **Widening primitives** (e.g., `int` to `long`)
  3. **Autoboxing** (e.g., `int` to `Integer`)
  4. **Varargs** (variable-length argument lists)

***

### ✅ Key Takeaways

* This chapter establishes essential **rules and conventions** for method and variable declarations.
* Mastery here enables understanding of more complex method behaviors, including **inheritance**, **exceptions**, and **concurrency**.
* Careful study of method signatures, parameter passing, and overloading order is critical for OCP exam success and Java mastery.
