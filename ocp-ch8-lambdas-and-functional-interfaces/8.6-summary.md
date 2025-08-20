# Summary

## 📝Summary: Working with Lambda Expressions and Functional Interfaces

#### Importance of Lambdas

* Lambda expressions allow passing blocks of code as data.
* The next chapters heavily rely on understanding lambdas.
* Strong grasp of lambdas is essential before moving forward.

#### ⚙️ Lambda Syntax

* **Full syntax:**\
  `(String a, String b) -> { return a.equals(b); }`
* **Omitting parameter types:**\
  `(a, b) -> a.equals(b)`
* **Single parameter without type:**\
  `a -> a.equals(b)`
* **Single statement body:**\
  Braces `{}` and `return` keyword can be omitted.

#### Usage

* Lambdas are passed to methods expecting **functional interfaces**.
* A lambda can declare parameters and local variables inside its body.
* Lambda variables **cannot** shadow existing local variables (names must be unique in scope).
* Lambda bodies **can access**:
  * Instance variables
  * Static variables
  * Local variables and method parameters — only if they are **final** or **effectively final**
  * Lambda parameters themselves

#### 🔒 Rules for Accessing Variables from Lambda Body (Table 8.8)

| Variable Type     | Access Rule                               |
| ----------------- | ----------------------------------------- |
| Instance variable | Allowed                                   |
| Static variable   | Allowed                                   |
| Local variable    | Allowed **if final or effectively final** |
| Method parameter  | Allowed **if final or effectively final** |
| Lambda parameter  | Allowed                                   |

* _Effectively final_ means the variable is never modified after initialization.

#### Method References

* A concise syntax alternative to lambdas.
* Four types:
  * Static methods: `ClassName::staticMethod`
  * Instance methods on a particular object: `instance::instanceMethod`
  * Instance methods on a parameter: `ClassName::instanceMethod`
  * Constructor references: `ClassName::new`

#### 🧩 Functional Interfaces

* Have exactly one abstract method.
* Any functional interface can be implemented with a lambda.
* You **must** know the **built-in functional interfaces**, especially those listed in **Table 8.4** (common functional interfaces like Supplier, Consumer, Predicate, Function, etc.).

#### Memorization Advice

* Review all tables in the chapter.
* Recognize common patterns to ease memorization.
* Memorize **Table 8.4** carefully—it is essential for the exam.
