# 🚀 Class Loader SubSystem

### **1. Class Loading (by JVM at Runtime)**

#### 📌 **What gets loaded?**

* Reads the `.class` file into memory
* Not the **full application**. Only the class containing `public static void main(String[] args)` is loaded first.
*   This loading includes:

    * The **class structure** (method, field definitions).
    * Static fields and blocks in the class will be initialized.

    However, **this initial class loading does not automatically load the parent classes or any other referenced classes** unless they are used (i.e., invoked or referenced) within the `main()` method or other methods.
* The another classes like system.out.print parent classes will not loaded now they will loaded later during resolution, If the `System` class is not already loaded, the JVM **loads** it during the linking phase (resolution).
*   Only **class structure** is loaded:

    * Names of methods, fields, interfaces implemented, parent class of the main class (which contain the main() method).
    * But **no method code is executed** yet
    * Static variables are **declared**, but **not initialized** yet

    **only the Loading phase is controlled by the Class Loaders.**\
    **Linking and Initialization are always handled by the JVM itself.**
* **Types of class Loader:**

1. **Bootstrap Class Loader**

* [ ] &#x20;**Loads**: Core Java classes (e.g., `java.lang.*`, `java.util.*`) from `$JAVA_HOME/jre/lib/rt.jar`
* [ ] **Path**: Bootstrap classpath
* [ ] **Implementation**: Native code (C/C++)
* [ ] **Parent of all** other class loaders
* [ ] **Not directly accessible** from Java code

2. **Extension (Platform) Class Loader**

* [ ] **Loads**: Classes from the `ext` directory or as specified in `java.ext.dirs`
  * E.g., security, crypto libraries
* [ ] **Path**: `$JAVA_HOME/jre/lib/ext`
* [ ] **Implementation**: `sun.misc.Launcher$ExtClassLoader`
* [ ] Delegates to: Bootstrap

3. &#x20;**System/Application Class Loader**

* [ ] **Loads**: User-defined classes from the **classpath** (set using `-cp` or `-classpath`)
* [ ] **Implementation**: `sun.misc.Launcher$AppClassLoader`
* [ ] Delegates to: Extension class loader.



* **Class Loader Design Principles**

Java class loading follows **four principles** that define how classes are found, loaded, and reused.

***

1. **Visibility Principle**

* A **child class loader can access** classes loaded by its **parent**.
* But a **parent class loader cannot access** classes loaded by its **child**.
* Ensures **encapsulation** and **dependency control**.

***

2. **Uniqueness Principle**

* Prevents a class from being loaded multiple times by different class loaders.
* A class is loaded **once** by the parent, and reused by all children.
* Avoids **duplicate class definitions**.

***

3. **Delegation Principle (Parent Delegation Model)**

* Class loaders **delegate the class loading request upward** in the hierarchy.
* **Steps**:
  1. **Application Class Loader** receives a request.
  2. Delegates to **Extension Class Loader**.
  3. Further delegates to **Bootstrap Class Loader**.
  4. If the class is not found, the search **bubbles back down** to the original loader.
* If none can find the class → `java.lang.ClassNotFoundException` is thrown.

***

4. **Class Loaders Use the Decorator Pattern**

* Class loaders follow the **Decorator Design Pattern** to allow **custom class loading behavior** by **wrapping and extending functionality** of parent loaders.



### **2. Linking Phase**

Linking has **3 sub-phases**:

***

#### 🔍 2.1. **Verification**

* Ensures the class file (bytecode) is:
  * **Structurally correct** (e.g. matching method signatures, stack operations match types)
  * **Secure** (e.g. no memory corruption, illegal access)
* **Examples**:
  * ✅ OK: method returns int and actually does `return 42;`
  * ❌ Fail: method says it returns int but does `return "abc";`
  * ✅ OK: load constant, call a method with right parameter count and type
  * ❌ Fail: try to pop more values from stack than were pushed

***

#### ⚙️ 2.2. **Preparation**

* Allocate **memory for static variables**.
* Assign **default values** (not final values!):
  * `int → 0`
  * `boolean → false`
  * `reference → null`

📌 At this point, if your class has:

```
static int x = 10;
static String name = "John";
```

Then during **preparation**, JVM only does:

```
x = 0; // default
name = null; // default
```

#### 🧭 2.3. **Resolution**

* Converts **symbolic references** in the constant pool to **direct memory references**.
* 🔍 **Symbolic reference** = textual references like `"java/lang/String"` or `"Person.age"` in bytecode.
* JVM maps those to **actual memory addresses or objects**. (The JVM **resolves** them to actual **runtime pointers or metadata structures** in the JVM.)
* These are **textual strings**, not real memory addresses yet.
* For example:
  * `"Person.age"` is resolved to a reference to the field `age`'s memory **layout in the class metadata**, not an instance value.
* Think of it like converting a **contact name** in your phone to the actual **phone number and contact object**.

🧠 Important:

* This happens **at the class level**, before any `new` object is created.
* It resolves what "Person" means and where its fields and methods **exist in the class metadata**, not for a specific object.These are **textual strings**, not real memory addresses yet.

✅ **Example**:

```
Person p = new Person();
System.out.println(p.age);
```

* Bytecode holds `"Person"`, `"println"`, `"age"` as strings in the constant pool.
* Resolution turns those into:
  * The actual `Person` class object
  * `println()` method pointer
  * `age` field offset



### **3. Initialization Phase**

Now the actual static block and static variable **initializations run**.

#### 🔥 Example:

```
class Demo {
    static int x = 10;
    static {
        System.out.println("Initializing Demo");
        x = 20;
    }
}
```

* During **preparation**: `x = 0`
* During **initialization**:
  * Static block runs → prints message
  * Assigns `x = 20`



#### Notes:

* **Only the referenced (used) classes are loaded**, and only _when first needed_ (this is what makes Java’s class loading _lazy_ and _dynamic_), This saves memory and speeds up startup.
* Each class is loaded **once per ClassLoader** (enforced by **Uniqueness Principle**).
* Only static fields are processed during _loading/linking/initialization_ phases.\
  Instance fields are initialized when an object is created (`new`) (which means during runtime not class loading).\
  primitive types and non static variables will not touched at all in the class loading process.
