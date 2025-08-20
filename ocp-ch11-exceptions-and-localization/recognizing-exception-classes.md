# Recognizing Exception Classes

## 🧠 **Recognizing Exception Classes**

Java groups its exception types into three main categories. For the **exam**, you must:

* Understand the **differences between RuntimeException, checked exceptions, and Errors**
* Know **whether they are thrown by the JVM or programmer**
* Recognize **common exceptions**, their purpose, and **their class relationships**

***

### ⚠️ RuntimeException Classes

Runtime exceptions are **unchecked**:

* **Do not need to be declared or handled**
* Can be thrown by the **JVM or the programmer**
* Subclasses of `java.lang.RuntimeException`
* Often indicate **programming bugs** (e.g., null references, bad casts)

#### 🔢 1. ArithmeticException

**📌 Thrown By: JVM**

**❗ Cause: Division by zero (for integers)**

```java
javaCopyEditint answer = 11 / 0; // ArithmeticException
```

**Output:**

```
pgsqlCopyEditException in thread "main" java.lang.ArithmeticException: / by zero
```

> 💡 Java reports `/ by zero`, not "divide" — but `/` is the division operator.

***

#### 📦 2. ArrayIndexOutOfBoundsException

**📌 Thrown By: JVM**

**❗ Cause: Accessing an array using an invalid index**

```java
javaCopyEditint[] countsOfMoose = new int[3];
System.out.println(countsOfMoose[-1]); // ArrayIndexOutOfBoundsException
```

**Output:**

```
pgsqlCopyEditException in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index -1 out of bounds for length 3
```

> 💡 Arrays are 0-based — valid indices are from `0` to `array.length - 1`.

***

#### 🔄 3. ClassCastException

**📌 Thrown By: JVM**

**❗ Cause: Invalid object cast at runtime**

```java
javaCopyEditString type = "moose";
Object obj = type;
Integer number = (Integer) obj; // ClassCastException
```

**Output:**

```
vbnetCopyEditException in thread "main" java.lang.ClassCastException:
java.lang.String cannot be cast to java.lang.Integer
```

> 💡 Compiler thinks it's casting `Object → Integer`, which is legal. But at runtime, the object is actually a `String`.

***

#### 🧊 4. NullPointerException

**📌 Thrown By: JVM**

**❗ Cause: Invoking method or accessing member on `null`**

```java
javaCopyEditpublic void hop(String name, Integer jump) {
  System.out.print(name.toLowerCase() + " " + jump.intValue());
}

new Frog().hop(null, 1); // NullPointerException
```

**Output (Java 17+):**

```
csharpCopyEditException in thread "main" java.lang.NullPointerException:
Cannot invoke "String.toLowerCase()" because "<parameter1>" is null
```

> 🆕 **Helpful NullPointerExceptions** in Java 14+ give you the variable or parameter that was null!

**🛠 Enabling/Disabling Helpful NPEs**

* Enabled by default since Java 15
* Can enable/disable via command line:

```bash
bashCopyEditjava -XX:+ShowCodeDetailsInExceptionMessages Frog
java -XX:-ShowCodeDetailsInExceptionMessages Frog
```

***

#### 🚫 5. IllegalArgumentException

**📌 Thrown By: Programmer**

**❗ Cause: Method received illegal or invalid argument**

```java
javaCopyEditpublic void setNumberEggs(int numberEggs) {
  if (numberEggs < 0)
    throw new IllegalArgumentException("# eggs must not be negative");
  this.numberEggs = numberEggs;
}
```

**Output:**

```
phpCopyEditException in thread "main"
java.lang.IllegalArgumentException: # eggs must not be negative
```

> 💡 Used when method parameters are invalid **but not null**.

***

#### 🔢 6. NumberFormatException

**📌 Thrown By: Programmer**

**❗ Cause: Attempting to convert an improperly formatted `String` to a number**

**🧬 Subclass of: `IllegalArgumentException`**

```java
javaCopyEditInteger.parseInt("abc"); // NumberFormatException
```

**Output:**

```
luaCopyEditException in thread "main"
java.lang.NumberFormatException: For input string: "abc"
```

> 💡 You must know that `NumberFormatException` **is a subclass** of `IllegalArgumentException`.

***

### ✅ Checked Exception Classes

Checked exceptions:

* Subclasses of `Exception` (but **not** `RuntimeException`)
* Must be **handled or declared**
* Usually related to external conditions (I/O, database, serialization)

#### 📋 Examples for the Exam:

| Checked Exception          | Description             | Subclass Of   |
| -------------------------- | ----------------------- | ------------- |
| `IOException`              | General I/O failure     | `Exception`   |
| `FileNotFoundException`    | File doesn’t exist      | `IOException` |
| `NotSerializableException` | Object not serializable | `IOException` |
| `SQLException`             | JDBC operation failure  | `Exception`   |

> 💡 You must **memorize** that:

* `FileNotFoundException` ⬅️ is a subclass of `IOException`
* `NotSerializableException` ⬅️ is a subclass of `IOException`
* All of them must be handled or declared!

***

### 💥 Error Classes

Errors are:

* **Unchecked** (don’t need to be declared or handled)
* Subclasses of `java.lang.Error`
* **Thrown only by the JVM**
* Indicate **serious system-level problems** you **shouldn’t try to handle**

#### 🔥 Common Errors

| Error Class                   | Description                                                                            |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| `ExceptionInInitializerError` | Thrown when static initializer fails and isn’t handled                                 |
| `StackOverflowError`          | Thrown when infinite recursion causes call stack to overflow                           |
| `NoClassDefFoundError`        | Thrown when class used at runtime is not found (though it was present at compile time) |

> ⚠️ For the exam: **Know that Errors are unchecked**, and usually your program **can’t recover from them.**

***

### 📚 Exam Summary Table

| Type               | Is Checked? | Must Be Handled/Declared? | Thrown By         | Examples                                     |
| ------------------ | ----------- | ------------------------- | ----------------- | -------------------------------------------- |
| `RuntimeException` | ❌ No        | ❌ No                      | JVM or programmer | `NullPointerException`, `ClassCastException` |
| Checked Exception  | ✅ Yes       | ✅ Yes                     | Programmer        | `IOException`, `SQLException`                |
| `Error`            | ❌ No        | ❌ No                      | JVM only          | `StackOverflowError`, `NoClassDefFoundError` |

***

### 📝 Final Tips

* ✅ You **must recognize exception types by name and hierarchy**.
* ✅ Know if they’re thrown by **JVM vs. programmer**.
* ❌ Do **not** attempt to catch or declare `Error` subclasses.
* ✅ Always check if an exception **extends RuntimeException** (unchecked) or not (checked).
* 🆕 Java 17 exam may include **Helpful NullPointerException** output – be familiar with it!
