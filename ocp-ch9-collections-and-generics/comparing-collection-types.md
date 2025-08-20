# Comparing Collection Types

### 🧮 Comparing Collection Types

***

#### 🧾 Table 9.8 – Core Collection Types Overview

| Type  | Can contain duplicates? | Elements always ordered? | Has keys and values? | Must add/remove in specific order? |
| ----- | ----------------------- | ------------------------ | -------------------- | ---------------------------------- |
| List  | ✅ Yes                   | ✅ Yes (by index)         | ❌ No                 | ❌ No                               |
| Map   | ✅ Yes (for values)      | ❌ No                     | ✅ Yes                | ❌ No                               |
| Queue | ✅ Yes                   | ✅ Yes (FIFO or other)    | ❌ No                 | ✅ Yes                              |
| Set   | ❌ No                    | ❌ No                     | ❌ No                 | ❌ No                               |

> 🔍 Use this table when solving questions about collection behavior.

***

#### 🧾 Table 9.9 – Collection Implementation Attributes

| Type       | Implements      | Sorted? | Calls `hashCode()`? | Calls `compareTo()`? |
| ---------- | --------------- | ------- | ------------------- | -------------------- |
| ArrayDeque | `Deque`         | ❌ No    | ❌ No                | ❌ No                 |
| ArrayList  | `List`          | ❌ No    | ❌ No                | ❌ No                 |
| HashMap    | `Map`           | ❌ No    | ✅ Yes               | ❌ No                 |
| HashSet    | `Set`           | ❌ No    | ✅ Yes               | ❌ No                 |
| LinkedList | `List`, `Deque` | ❌ No    | ❌ No                | ❌ No                 |
| TreeMap    | `Map`           | ✅ Yes   | ❌ No                | ✅ Yes                |
| TreeSet    | `Set`           | ✅ Yes   | ❌ No                | ✅ Yes                |

> ✅ TreeMap and TreeSet are the only **sorted** ones and thus require `compareTo()`.

***

### ⚠️ Null Handling (Common Exam Pitfall)

| Type       | Allows `null` keys?                        | Allows `null` values?  | Notes                              |
| ---------- | ------------------------------------------ | ---------------------- | ---------------------------------- |
| HashMap    | ✅ One null key                             | ✅ Many null values     | ✅ Both allowed                     |
| TreeMap    | ❌ (unless custom Comparator handles nulls) | ✅ if value type allows | ❌ No null keys if sorted naturally |
| HashSet    | ✅ (via HashMap keys)                       | —                      | ❌ Only one null                    |
| TreeSet    | ❌ (natural order can't handle null)        | —                      | ❌ Null throws NPE                  |
| ArrayList  | ✅                                          | ✅                      | ✅ Fully allows                     |
| LinkedList | ✅                                          | ✅                      | ✅ Fully allows                     |

> 🔥 **Sorting-based collections do NOT allow `null` elements** (e.g., `TreeSet`, `TreeMap`).

***

### 📌 Exam Tip: Choosing the Right Collection

#### Step-by-Step:

1. **Identify the collection type** the problem describes:
   * Want to retrieve by position? → `List`
   * Want unique values? → `Set`
   * Want key-value? → `Map`
   * Want order of access or first-in, first-out? → `Queue`
2. **Narrow it down** by:
   * Do you need **ordering**?
   * Do you allow **nulls**?
   * Do you need **sorting**?
   * Is **performance** a concern?

***

### 🗃️ Older Collections (Not on Exam, but Common in Legacy Code)

| Legacy Type | Interface | Replaced By | Notes                                    |
| ----------- | --------- | ----------- | ---------------------------------------- |
| `Vector`    | `List`    | `ArrayList` | Thread-safe, but outdated                |
| `Stack`     | `Queue`   | `Deque`     | Avoid; use `ArrayDeque`                  |
| `Hashtable` | `Map`     | `HashMap`   | Legacy, thread-safe version of `HashMap` |

> ❌ These are **NOT on the exam**, but may appear in older codebases.
