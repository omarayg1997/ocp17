# Understanding Java Operators

## 🧮 Understanding Java Operators

***

### 📚 Conceptual Introduction: Why Operators Matter

Operators in Java are special symbols acting as _verbs_ in expressions. They perform actions on _operands_ (variables, literals, or values) to produce results. Understanding operators is like knowing the grammar rules of Java: it helps you write correct, predictable code.

* **Operand**: The data the operator works on (e.g., variables or literals).
* **Operator**: The symbol that performs an action (e.g., `+`, `-`, `*`).
* **Result**: The outcome of applying the operator to the operand(s).

#### ⚠️ Why it matters for the exam

* Operator precedence and associativity determine how complex expressions evaluate.
* Mistakes here often cause subtle bugs or compilation errors.

<figure><img src="../.gitbook/assets/image (89).png" alt=""><figcaption></figcaption></figure>

***

### 🔢 Types of Operators

Java operators are categorized by how many operands they take:

| Icon | Operator Type | Description                                   | Examples                      |
| ---- | ------------- | --------------------------------------------- | ----------------------------- |
| ☝️   | **Unary**     | Acts on **one** operand                       | `++a`, `--b`, `!flag`, `-num` |
| ✌️   | **Binary**    | Acts on **two** operands                      | `a + b`, `x * y`, `i == j`    |
| 🤟   | **Ternary**   | Acts on **three** operands (only one in Java) | `condition ? expr1 : expr2`   |

***

#### 📌 Example of a Binary Operation:

```java
int a = 5, b = 3;
int c = a + b;
```

* Operator: `+`
* Operands: `a` and `b`
* Result assigned to `c`

***

### ⚙️ Operator Precedence and Evaluation Order

Operators do **not** always execute from left to right! Some operators take priority, just like multiplication before addition in math.

Consider:

```java
int cookies = 4;
double reward = 3 + 2 * --cookies;
System.out.print("Reward points: " + reward);
```

**Step-by-step evaluation:**

1. `--cookies` decrements `cookies` from 4 to 3.
2. Multiply `2 * 3 = 6`.
3. Add `3 + 6 = 9`.
4. Assign `9` (promoted to `9.0`) to `reward`.

Output:\
`Reward points: 9.0`

***

#### 🔍 Why operator precedence?

It clarifies how expressions are parsed, so the compiler knows the exact order to execute parts of an expression.

***

### 📋 Table: Operator Precedence in Java (High to Low)

| Symbol(s) & Examples                         | Description                              | Associativity |
| -------------------------------------------- | ---------------------------------------- | ------------- |
| `expression++`, `expression--`               | Postfix unary (post-increment/decrement) | Left-to-right |
| `++expression`, `--expression`               | Prefix unary (pre-increment/decrement)   | Left-to-right |
| `-`, `!`, `~`, `+`, `(type)`                 | Other unary operators                    | Right-to-left |
| `(Type) reference`                           | Type cast                                | Right-to-left |
| `*`, `/`, `%`                                | Multiplication, division, modulus        | Left-to-right |
| `+`, `-`                                     | Addition, subtraction                    | Left-to-right |
| `<<`, `>>`, `>>>`                            | Bitwise shifts                           | Left-to-right |
| `<`, `>`, `<=`, `>=`, `instanceof`           | Relational                               | Left-to-right |
| `==`, `!=`                                   | Equality/inequality                      | Left-to-right |
| `&`                                          | Bitwise AND                              | Left-to-right |
| `^`                                          | Bitwise XOR                              | Left-to-right |
| \`                                           | \`                                       | Bitwise OR    |
| `&&`                                         | Logical AND                              | Left-to-right |
| \`                                           |                                          | \`            |
| `? :`                                        | Ternary conditional                      | Right-to-left |
| `=`, `+=`, `-=`, `*=`, `/=`, `%=` and others | Assignment operators                     | Right-to-left |
| `->`                                         | Lambda expression operator (arrow)       | Right-to-left |

***

#### 📝 Notes for the Exam

* **Memorize this table!** The OCP exam expects you to know operator precedence and associativity.
* **Parentheses** override default precedence, so always use them to make your intentions explicit.
* Some operators (like shift operators) are less common but good to recognize.
* The arrow operator (`->`) is used in lambdas and switch expressions — be familiar but it’s not covered in this chapter.

***

### Summary

| Concept                | Key Points                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------- |
| Operators              | Symbols that perform actions on operands, producing a result                                |
| Operand                | The variable, value, or literal operator works on                                           |
| Unary, Binary, Ternary | Operators with 1, 2, or 3 operands respectively                                             |
| Operator Precedence    | Defines which operator executes first in complex expressions                                |
| Associativity          | Defines the direction operators are processed when precedence is the same                   |
| Parentheses            | Used to explicitly dictate evaluation order, overriding precedence                          |
| Exam Focus             | Know operator precedence, associativity, and be able to parse complex expressions correctly |
