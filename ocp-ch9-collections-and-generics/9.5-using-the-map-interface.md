# Using the Map Interface

## ✅ Using the Map Interface

### 🔑 What is a Map?

* A **Map** is a data structure that stores **key-value pairs**.
* Unlike Lists/Sets, it does **not extend the Collection interface**.
* Each **key is unique**, and maps to a **single value**.
* Keys and values can be **null**, but some implementations (e.g., `TreeMap`) may restrict this.

#### When to Use a Map?

* When you need to **associate data**, like a phonebook: `"George" → "555-1234"`.

***

### 🔁 Comparing Map Implementations

| Implementation  | Characteristics                                                 | Key Order             | Performance               |
| --------------- | --------------------------------------------------------------- | --------------------- | ------------------------- |
| `HashMap`       | Most common, fast lookup using `hashCode()`                     | ❌ No order guaranteed | Fast (`O(1)` for put/get) |
| `TreeMap`       | Keys stored in **sorted** (natural or Comparator-defined) order | ✅ Sorted              | Slower (`O(log n)`)       |
| `LinkedHashMap` | Maintains insertion order _(not on exam)_                       | ✅ Insertion order     | Medium                    |

> 📝 **Exam Tip**: Know `HashMap` and `TreeMap` behaviors clearly. `LinkedHashMap` is not required.

***

### 🧱 Working with Map Methods

```java
javaCopyEditMap<K, V> map = new HashMap<>();
```

| Method                                | Description                                 |
| ------------------------------------- | ------------------------------------------- |
| `put(K, V)`                           | Adds/replaces value for key                 |
| `get(K)`                              | Retrieves value or null                     |
| `remove(K)`                           | Removes key and returns value or null       |
| `containsKey(K)` / `containsValue(V)` | Checks existence                            |
| `isEmpty()` / `size()`                | Check status                                |
| `keySet()`                            | Returns a `Set<K>` of all keys              |
| `values()`                            | Returns a `Collection<V>` of values         |
| `entrySet()`                          | Returns a `Set<Map.Entry<K,V>>` for looping |
| `clear()`                             | Removes all entries                         |

***

### 🧪 Calling Basic Methods

#### HashMap Example:

```java
javaCopyEditMap<String, String> map = new HashMap<>();
map.put("koala", "bamboo");
map.put("lion", "meat");
map.get("koala"); // bamboo
```

* `map.keySet()` → unordered, based on `hashCode`
* `map.contains("lion")` → ❌ Does not compile (use `containsKey`)

#### TreeMap Example:

```java
javaCopyEditMap<String, String> map = new TreeMap<>();
map.put("koala", "bamboo");
// keys sorted: giraffe, koala, lion
```

> ⚠️ Don't rely on insertion order unless using TreeMap or LinkedHashMap

***

### 🔁 Iterating through a Map

#### 1. Using `forEach()` with lambda:

```java
javaCopyEditmap.forEach((k, v) -> System.out.println(k + ":" + v));
```

#### 2. Looping over keys:

```java
javaCopyEditfor (String key : map.keySet())
  System.out.println(map.get(key));
```

#### 3. Looping using `entrySet()`:

```java
javaCopyEditfor (Map.Entry<K,V> entry : map.entrySet())
  System.out.println(entry.getKey() + " " + entry.getValue());
```

***

### ✅ Getting Values Safely

#### `get()` vs `getOrDefault()`

```java
javaCopyEditmap.get("x");           // returns value or null
map.getOrDefault("x", "default"); // returns default if not found
```

#### Example:

```java
javaCopyEditmap.put('x', "spot");
map.get('y');               // null
map.getOrDefault('y', "");  // ""
```

***

### 🔁 Replacing Values

```java
javaCopyEditmap.replace(K key, V newValue);
map.replaceAll((k, v) -> newValue);
```

#### Example:

```java
javaCopyEditmap.put(1, 2);
map.replace(1, 10); // replaces value for key 1
map.replaceAll((k, v) -> k + v); // adds key and value
```

***

### 🚫 Putting If Absent

```java
javaCopyEditmap.putIfAbsent(K, V);
```

* Adds value only if key is **not already present or has null value**.

#### Example:

```java
javaCopyEditmap.put("Tom", null);
map.putIfAbsent("Tom", "Tram"); // sets value since it was null
```

***

### 🔀 Merging Data

#### `merge(K key, V value, BiFunction<V, V, V>)`

* If key is **absent or value is null**, it inserts directly.
* If key exists, function runs to resolve value.

#### Example:

```java
javaCopyEditBiFunction<String, String, String> longer = 
  (v1, v2) -> v1.length() > v2.length() ? v1 : v2;

map.merge("Tom", "Skyride", longer);  // replaces if "Skyride" is longer
```

#### Null Handling with `merge()`:

| Case                                     | Behavior                              |
| ---------------------------------------- | ------------------------------------- |
| Key not present                          | Value is inserted                     |
| Key present, value is null               | Value is inserted                     |
| Key present, merge function returns null | Entry is removed                      |
| Merge function throws exception on null  | `NullPointerException` if not handled |

#### Example:

```java
javaCopyEditBiFunction<String, String, String> nullFunc = (v1, v2) -> null;
map.merge("Jenny", "Skyride", nullFunc); // removes "Jenny" from map
```

***

### 🧠 Factory Methods: `Map.of()` and `Map.copyOf()`

#### `Map.of(...)`

```java
javaCopyEditMap<String, String> map = Map.of("key1", "value1", "key2", "value2");
```

* Immutable (throws exception if modified)
* Max 10 entries allowed
* Use even number of args: key1, val1, key2, val2...

#### `Map.ofEntries(...)`

```java
javaCopyEditMap.ofEntries(Map.entry("k1", "v1"), Map.entry("k2", "v2"));
```

#### `Map.copyOf(Map)`

* Creates **immutable copy** of existing map.

***

### 📌 Behavior of `merge()` (Table Summary)

| If key...                  | And function returns... | Then...                      |
| -------------------------- | ----------------------- | ---------------------------- |
| Not present                | N/A                     | Inserts new value            |
| Present, value is null     | N/A                     | Inserts new value            |
| Present, value is non-null | Non-null                | Updates with function result |
| Present, value is non-null | `null`                  | Removes key                  |

***

### 🏁 Summary Table: Comparing Collection Types

| Interface | Key Feature        | Allows Duplicates | Maintains Order       | Sorted    |
| --------- | ------------------ | ----------------- | --------------------- | --------- |
| `List`    | Ordered collection | ✅ Yes             | ✅ Yes (insertion)     | ❌ No      |
| `Set`     | Unique elements    | ❌ No              | ❌ No                  | TreeSet ✅ |
| `Queue`   | FIFO behavior      | ✅ Yes             | ✅ Yes                 | ❌ No      |
| `Map`     | Key-value pairs    | Keys ❌ / Values ✅ | HashMap ❌ / TreeMap ✅ | TreeMap ✅ |
