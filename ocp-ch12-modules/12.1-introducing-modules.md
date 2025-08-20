# Introducing Modules

## 🧩 Introducing Modules

When you write small programs or exam code, you usually deal with a few classes on one screen. However, real-world Java applications are much larger, with **hundreds or thousands of classes**, grouped into **packages**, and packaged as **JAR files** (Java Archives). JARs are ZIP files containing compiled code and resources, often bundled with external libraries, many from the open-source community.

***

### 🌐 Why Modules?

#### The Problem: JAR Hell

* Real-world projects often depend on many JAR files, which themselves depend on other JARs.
* Managing compatible versions of all these dependencies can become complicated.
* Common problems include:
  * Loading **wrong versions** of classes at runtime
  * Getting runtime errors like **`ClassNotFoundException`**
* This tangled situation is known as **JAR hell**.

#### The Solution: Java Platform Module System (JPMS)

* Introduced in Java 9, **JPMS** groups code at a higher level than packages and JARs.
* Modules:
  * Group related packages into a single unit
  * Explicitly declare which packages are **accessible outside the module**
  * Specify dependencies on other modules
* This leads to clearer code organization, better dependency management, and improved runtime behavior.

***

## 🔎 Exploring a Module

<figure><img src="../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

Imagine expanding a zoo application to manage many aspects like animal care, feeding, staff management, and visitor interactions.

* Instead of one big application, you break it into **modules**, each handling a specific concern.
* Example modules:
  * `zoo.animal.feeding`
  * `zoo.animal.care`
  * `zoo.animal.talks`
  * `zoo.staff`

#### Module Structure

* Each module contains one or more **packages**.
* Every module must contain a **`module-info.java`** file declaring the module and its dependencies.

**Example (Simplified):**

```
javaCopyEditzoo.animal.talks
  ├── package: zoo.animal.talks.lion
  ├── package: zoo.animal.talks.parrot
  └── module-info.java
```

* The `module-info.java` declares what the module exports (makes accessible) and requires (depends on).

#### Module Dependencies

* Modules depend on one another, e.g.,\
  `zoo.staff` depends on `zoo.animal.feeding` because staff need to feed animals.
* These dependencies are explicitly declared in the module descriptor.

***

## 🚀 Benefits of Modules

Modules provide several key advantages over traditional JARs:

#### 1. **Better Access Control**

* Beyond class and package visibility, modules restrict package accessibility.
* Packages can be **private to a module**, accessible only by other packages inside the same module.
* This enhances **encapsulation** and security.

#### 2. **Clearer Dependency Management**

* Modules declare their dependencies explicitly.
* The JVM verifies all dependencies **at startup**, avoiding surprises at runtime.
* Helps prevent `ClassNotFoundException` or version conflicts.

#### 3. **Custom Java Builds**

* You can create a **custom runtime image** that includes only needed modules of the JDK.
* Reduces Java runtime size from over 150 MB to much smaller footprints.
* Ideal for embedded or cloud environments.

#### 4. **Improved Security**

* Excluding unused modules minimizes attack surface.
* Limits exposure to vulnerabilities in unneeded parts of the JDK.

#### 5. **Improved Performance**

* Smaller runtime means faster startup and lower memory usage.

#### 6. **Unique Package Enforcement**

* Each package is guaranteed to come from exactly one module.
* Avoids confusion or conflicts from packages duplicated across multiple JARs.
* Helps prevent subtle runtime bugs and classpath conflicts.

***

## 📝 Exam-Relevant Summary

| Concept                | Key Points                                                          |
| ---------------------- | ------------------------------------------------------------------- |
| **Module**             | Group of related packages + `module-info.java` descriptor           |
| **`module-info.java`** | Declares module name, exported packages, and required modules       |
| **Module Dependency**  | Explicit `requires` statements for dependent modules                |
| **Access Control**     | Modules control which packages are accessible outside themselves    |
| **JPMS Advantages**    | Avoids JAR hell, improves security, performance, and modular design |
| **Custom Runtime**     | Use `jlink` to build smaller JREs with only required modules        |

***

## 💻 Code Example: Basic `module-info.java`

```java
javaCopyEditmodule zoo.animal.talks {
    exports zoo.animal.talks.lion;
    exports zoo.animal.talks.parrot;

    requires zoo.animal.feeding;
}
```

* This declares a module named `zoo.animal.talks`.
* It **exports** two packages, making them accessible to other modules.
* It **requires** the `zoo.animal.feeding` module to compile and run.

***

## 🔍 Summary

* Java Modules are a **higher-level grouping** of packages to organize large applications.
* They solve problems like dependency confusion and security by making **dependencies explicit** and **access controlled**.
* Modules allow for **custom Java runtimes**, better performance, and cleaner architecture.
* Understanding modules and the `module-info.java` descriptor is important for both exam success and modern Java development.
