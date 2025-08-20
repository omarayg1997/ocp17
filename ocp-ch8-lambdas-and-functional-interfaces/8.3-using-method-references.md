# USING METHOD REFERENCES

## 🔷 USING METHOD REFERENCES

* **Method references** provide a **concise way to refer to methods** by name.
* They serve as **shorter, clearer alternatives** to lambdas when the lambda simply calls a method.
* Syntax uses the `::` operator.
* Method references, like lambdas, support **deferred execution** (the method is called later).
* At runtime, method references behave the same as equivalent lambdas.
* There are **4 types** of method references.

***

## 1️⃣ Calling Static Methods

#### Functional Interface Example

```java
javaCopyEditinterface Converter {
    long round(double num);
}
```

#### Usage

```java
javaCopyEditConverter methodRef = Math::round;
Converter lambda = x -> Math.round(x);

System.out.println(methodRef.round(100.1)); // prints 100
```

* `Math::round` refers to the static method `round(double)` in `Math`.
* Java uses **context** (the functional interface method signature) to infer which overloaded method to use.
* If ambiguous (multiple matches), compiler error occurs.

***

## 2️⃣ Calling Instance Methods on a Particular Object

#### Functional Interface Example

```java
javaCopyEditinterface StringStart {
    boolean beginningCheck(String prefix);
}
```

#### Usage

```java
javaCopyEditvar str = "Zoo";

StringStart methodRef = str::startsWith;
StringStart lambda = s -> str.startsWith(s);

System.out.println(methodRef.beginningCheck("A")); // false
```

* The method reference `str::startsWith` calls `startsWith` on the specific instance `str`.
* Method takes parameter(s) at runtime.

***

#### Zero-Parameter Instance Method Example

```java
javaCopyEditinterface StringChecker {
    boolean check();
}

var str = "";

StringChecker methodRef = str::isEmpty;
StringChecker lambda = () -> str.isEmpty();

System.out.println(methodRef.check()); // true
```

* The instance method `isEmpty()` is called on the `str` instance.
* Note: This works only when no parameters are needed.

***

#### Important Limitation

* Lambdas with **hardcoded parameters** cannot always be replaced with method references.

Example:

```java
javaCopyEditStringChecker lambda = () -> str.startsWith("Zoo");
```

* There is no method reference to pass the `"Zoo"` parameter inline.
* `str::startsWith` alone is invalid here.
* Method references cannot embed arguments.

***

## 3️⃣ Calling Instance Methods on a Parameter (Receiver)

#### Functional Interface Example

```java
javaCopyEditinterface StringParameterChecker {
    boolean check(String text);
}
```

#### Usage

```java
javaCopyEditStringParameterChecker methodRef = String::isEmpty;
StringParameterChecker lambda = s -> s.isEmpty();

System.out.println(methodRef.check("Zoo")); // false
```

* Here, `String::isEmpty` refers to an **instance method**, but the **instance is supplied at runtime** as the method parameter.
* The parameter acts as the object on which the method is called.
* Similar for methods with multiple parameters:

```java
javaCopyEditinterface StringTwoParameterChecker {
    boolean check(String text, String prefix);
}

StringTwoParameterChecker methodRef = String::startsWith;
StringTwoParameterChecker lambda = (s, p) -> s.startsWith(p);

System.out.println(methodRef.check("Zoo", "A")); // false
```

* The **first parameter** is the instance.
* The **remaining parameters** are passed to the instance method.

***

## 4️⃣ Calling Constructors

#### Functional Interface Examples

No-arg constructor:

```java
javaCopyEditinterface EmptyStringCreator {
    String create();
}

EmptyStringCreator methodRef = String::new;
EmptyStringCreator lambda = () -> new String();

var myString = methodRef.create();
System.out.println(myString.equals("Snake")); // false
```

Single-arg constructor:

```java
javaCopyEditinterface StringCopier {
    String copy(String value);
}

StringCopier methodRef = String::new;
StringCopier lambda = x -> new String(x);

var myString = methodRef.copy("Zebra");
System.out.println(myString.equals("Zebra")); // true
```

* The **constructor reference** `ClassName::new` works like a method reference.
* The **constructor chosen depends on context** (parameters & return type).
* Same method reference syntax can map to different constructors.

***

## 🔄 Reviewing Method References (Summary Table)

| Type                                       | Syntax              | Example           |
| ------------------------------------------ | ------------------- | ----------------- |
| Static methods                             | `ClassName::method` | `Math::random`    |
| Instance methods on particular object      | `instance::method`  | `str::startsWith` |
| Instance methods on a parameter (receiver) | `ClassName::method` | `String::isEmpty` |
| Constructor                                | `ClassName::new`    | `String::new`     |

***

## 📝 Key Points for Exam

* Method references are **shorthand for lambdas** calling one method.
* Use `::` syntax.
* Context (functional interface signature) **determines method selection and types**.
* Method references can refer to:
  * **Static methods**
  * **Instance methods on specific objects**
  * **Instance methods on parameters** (receiver is a parameter)
  * **Constructors**
* You **cannot** use method references to embed parameters (arguments) inline.
* Overloaded methods resolved by context.
* Constructor references are also resolved by the target functional interface’s parameter and return types.
