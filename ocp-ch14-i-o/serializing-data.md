# Serializing Data

## 📦 Serializing Data

***

### 🧠 Conceptual Overview: Saving Objects Beyond Life

Imagine writing a diary every day and, instead of starting over, picking up right where you left off by re-reading yesterday's entries. **Serialization** in Java is like storing your objects in a diary file—so you don’t lose state between program executions.

Java applications frequently work with **objects in memory**, but unless we write those objects to disk, they’re lost once the application ends. Serialization solves this by **transforming in-memory Java objects into byte streams** that can be saved to disk or transferred across a network.

Later, **deserialization** can reconstruct those objects back into live Java instances.

<figure><img src="../.gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure>

***

### 🧾 Applying the Serializable Interface

#### 🎯 Why Serializable?

Serialization in Java is built around the `Serializable` interface. This is a **marker interface**, meaning it contains **no methods** but serves as a flag to tell the JVM:

> "This class can be safely converted to and from a byte stream."

#### 🧱 How to Serialize an Object

A class must implement `java.io.Serializable`, like this:

```java
javaCopyEditimport java.io.Serializable;

public class Gorilla implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private int age;
    private Boolean friendly;
    private transient String favoriteFood;
}
```

#### 🔍 Important Details:

* `Serializable` is not in `java.lang`, so it must be imported.
* `serialVersionUID` helps **version** the class. It's optional but **strongly recommended**.
* Without this, deserialization may fail if the class structure has changed.

***

### 🧰 Marking Data `transient`

#### 🎯 Why Use `transient`?

Some object fields shouldn’t be saved (like passwords or temporary states). The `transient` keyword **excludes** a field from serialization.

```java
javaCopyEditprivate transient String password;
```

#### 🧠 What Happens After Deserialization?

Fields marked `transient` revert to **default values**:

* Primitives → `0`, `0.0`, `false`
* Objects → `null`

#### ⚠️ Rules

* Only **instance variables** are serialized.
* **`static` fields** and `transient` fields are **not serialized**.
* Marking a `static` field as `transient` is redundant—it’s already excluded.

***

### ✅ Ensuring That a Class Is Serializable

Serialization checks **every instance field** recursively. If any object graph part isn't serializable, the whole process fails with a `NotSerializableException`.

#### ❌ Example: Broken Serialization

```java
javaCopyEditpublic class Cat implements Serializable {
    private Tail tail = new Tail();
}

public class Tail implements Serializable {
    private Fur fur = new Fur(); // Not serializable
}

public class Fur {} // Not serializable
```

#### ✅ Fix Options:

1. Make `Fur` implement `Serializable`
2. Mark `Fur` as `transient`
3. Set it to `null`

#### 🧪 Serializable Records

```java
javaCopyEditrecord Pet(String name) implements Serializable {}
```

Records are **not** serializable by default. You must **explicitly implement Serializable**.

***

### 💾 Storing Data with `ObjectOutputStream` and `ObjectInputStream`

Java provides high-level classes to **write and read entire objects**:

#### 🔧 Methods to Know

```java
javaCopyEditObjectOutputStream.writeObject(Object obj)         // Serialization
ObjectInputStream.readObject()                     // Deserialization
```

#### 🧪 Saving Objects Example

```java
javaCopyEditvoid saveToFile(List<Gorilla> gorillas, File dataFile) throws IOException {
    try (var out = new ObjectOutputStream(
            new BufferedOutputStream(
            new FileOutputStream(dataFile)))) {
        for (Gorilla g : gorillas)
            out.writeObject(g);
    }
}
```

#### 🧪 Reading Objects Example

```java
javaCopyEditList<Gorilla> readFromFile(File dataFile)
        throws IOException, ClassNotFoundException {
    var gorillas = new ArrayList<Gorilla>();
    try (var in = new ObjectInputStream(
            new BufferedInputStream(
            new FileInputStream(dataFile)))) {
        while (true) {
            Object o = in.readObject();
            if (o instanceof Gorilla g)
                gorillas.add(g);
        }
    } catch (EOFException e) {
        // End of file reached
    }
    return gorillas;
}
```

#### ⚠️ Important Notes:

* `readObject()` returns `Object` → use casting or pattern matching.
* End of file is detected by catching `EOFException` — **no magic `null` or `-1`.**
* `ClassNotFoundException` is thrown if the class doesn’t exist during deserialization.
* You can avoid looping if you know how many objects are in the file.

***

### 🧠 Understanding the Deserialization Creation Process

#### 🎯 What Runs on Deserialization?

When deserializing, Java does **not**:

* Call the class’s constructor
* Run instance initializers
* Set default field values defined in the constructor

Instead, it reconstructs the object from the **byte stream**.

#### 🧪 Example: No Constructors Used

```java
javaCopyEditpublic class Chimpanzee implements Serializable {
    private transient String name;
    private transient int age = 10;
    private static char type = 'C';

    { this.age = 14; }

    public Chimpanzee() {
        this.name = "Unknown";
        this.age = 12;
        this.type = 'Q';
    }

    public Chimpanzee(String name, int age, char type) {
        this.name = name;
        this.age = age;
        this.type = type;
    }
}
```

#### 🧪 Output After Deserialization:

```java
javaCopyEdit[[name=null, age=0, type=B], [name=null, age=0, type=B]]
```

* `name` and `age` are `transient` → deserialized as `null` and `0`
* `type` is `static` → **not serialized**, retains current runtime value

💡 **Exam Trap:** Constructors and initializers **are NOT called** when deserializing a `Serializable` class.

***

### 👶 Subclassing Serializable Classes

If the **parent class is Serializable**, the **child is also serializable**.

```java
javaCopyEditpublic class BabyChimpanzee extends Chimpanzee {
    private static final long serialVersionUID = 3L;
    private String mother = "Mom";
}
```

* The same serialization logic applies.
* You can still reference child objects using the parent type.

***

### 📝 Summary for the Exam

✅ **Serializable interface**

* Marker interface (no methods)
* Required for object serialization

✅ **serialVersionUID**

* Used for version control
* Must match during serialization/deserialization or `InvalidClassException`

✅ **transient**

* Prevents field from being serialized
* Reverts to default value upon deserialization

✅ **Serialization caveats**

* Must check every instance field for serializability
* Only instance members are serialized (not `static`, `transient`, or inherited from non-serializable parents)
* Constructors, initializers, and `static` fields are ignored on deserialization

✅ **I/O classes**

* Use `ObjectOutputStream` and `ObjectInputStream` with file streams
* Catch `EOFException` when reading objects
* `readObject()` returns Object → requires casting or `instanceof`

✅ **Records**

* Not serializable by default
* Must implement `Serializable` explicitly

***

### 📌 Code Reference Snippet

```java
javaCopyEditvar gorillas = List.of(new Gorilla("Grodd", 5, false));
saveToFile(gorillas, new File("gorilla.data"));
var result = readFromFile(new File("gorilla.data"));
System.out.println(result);
```
