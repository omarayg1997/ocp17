# Working with Variables in Lambdas

## ▶️ Working with Variables in Lambdas

Lambdas interact with variables in three main places:

* Parameters in the lambda’s parameter list
* Local variables declared inside the lambda body
* Variables referenced from the lambda body (from the surrounding context)

Understanding these interactions is key for the exam, as they often contain tricky questions.

***

### 📋Listing Parameters

* **Parameter types can be omitted, explicitly stated, or declared with `var`.**
* All parameters in a lambda must use the **same style** of declaration; mixing styles causes compile errors.

**Examples:**

```java
javaCopyEditPredicate<String> p1 = x -> true;               // no type declared
Predicate<String> p2 = (var x) -> true;         // using var
Predicate<String> p3 = (String x) -> true;      // explicit type

// Invalid mixes:
(var x, y) -> "Hello";       // DOES NOT COMPILE (y missing var/type)
(var x, Integer y) -> true;  // DOES NOT COMPILE (mixed var and explicit type)
(String x, var y, Integer z) -> true; // DOES NOT COMPILE (mixed types)
(Integer x, y) -> "goodbye"; // DOES NOT COMPILE (y missing type)
```

* Lambda parameter types are **inferred from context**, e.g., from method signatures or the functional interface type.

***

### 📝Using Local Variables Inside a Lambda Body

* You can declare **local variables inside a lambda body**, just like in a normal method block:

```java
javaCopyEdit(a, b) -> { 
    int c = 0; 
    return 5; 
}
```

* You **cannot redeclare variables with the same name as parameters or variables in the enclosing scope**:

```java
javaCopyEdit(a, b) -> { int a = 0; return 5; }  // DOES NOT COMPILE
```

* Example with multiple errors:

```java
javaCopyEditpublic void variables(int a) {
    int b = 1;
    Predicate<Integer> p1 = a -> {   // Error: 'a' already declared as method parameter
        int b = 0;                  // Error: redeclaring b
        int c = 0;
        return b == c;              // Missing semicolon here for p1 declaration
    }
}
```

***

### 🔗Referencing Variables from the Lambda Body

* Lambdas can **access instance variables**, **static variables**, **method parameters**, and **local variables** from the enclosing scope.
* **Instance and static variables** can always be accessed.
* **Method parameters and local variables** must be **final or effectively final** to be accessed inside lambdas.
* **Effectively final** means the variable is never reassigned after initialization.
* Example of illegal reassignment:

```java
javaCopyEditpublic class Crow {
    private String color;
    public void caw(String name) {
        String volume = "loudly";
        name = "Caty";    // Reassignment means 'name' is not effectively final
        color = "black";

        Consumer<String> consumer = s -> 
            System.out.println(name + " says " + volume + " that she is " + color); 
            // ERROR: 'name' and 'volume' are not effectively final
        
        volume = "softly";  // Reassignment means 'volume' not effectively final
    }
}
```

* The compiler error is triggered **when the lambda attempts to use the non-final variables**, not at the reassignment point.

***

### Summary of Variable Access Rules in Lambdas (Table 8.8)

| Variable Type     | Rule                                          |
| ----------------- | --------------------------------------------- |
| Instance variable | Allowed                                       |
| Static variable   | Allowed                                       |
| Local variable    | Allowed if **final** or **effectively final** |
| Method parameter  | Allowed if **final** or **effectively final** |
| Lambda parameter  | Allowed (declared as part of lambda itself)   |

***

### Additional Notes

* You can add **modifiers** (like `final`) or **annotations** to lambda parameters:

```java
javaCopyEditlist.sort((final var x, @Deprecated var y) -> x.compareTo(y));
```

* Keep lambdas **short and simple**. If you have multiple lines or complex logic, move it into a method and call that method from the lambda, which can be referenced via method reference.
