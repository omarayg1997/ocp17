# Migrating an Application

## 📦 Migrating an Application

Migrating a legacy Java application to use the **Java Platform Module System (JPMS)** can be challenging but beneficial for improved modularity, encapsulation, and maintainability. Many existing applications were written before modules were introduced or chose not to use modules, leading to challenges when adopting JPMS.

***

### 🔍 Pre-topic Conceptual Explanation and Analogy

Imagine your application is a **large, messy warehouse** with different boxes (packages) stacked everywhere without labels or clear boundaries. Modules are like **clearly labeled rooms**, where each room stores specific items, and the doors control who can enter or borrow things.

Migrating is the process of **turning that messy warehouse into organized rooms**:

* **Bottom-up migration** is like starting from the basement (foundation) and organizing each floor above it.
* **Top-down migration** is like starting from the penthouse and working downward.

Both strategies aim to ensure **clear access rules and dependencies** between rooms (modules).

***

## 🗂️ Determining the Order

<figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (40).png" alt=""><figcaption></figcaption></figure>

Before migrating, you must understand your application's **dependency graph**.

* Projects (JAR files) can depend on each other forming a graph of requires-to-exports.
* Arrows point from a dependent (requiring) project to the dependency (exporting) project.

#### Important:

* Projects with **no dependencies** are considered **bottom-level**.
* Projects depending on others are **higher-level**.
* Migration order must respect these dependencies to avoid breaking the build.

#### Example Dependency Graph

```
luaCopyEditegg <---- nest <---- chicken
```

* **egg** has no dependencies (bottom).
* **nest** depends on **egg**.
* **chicken** depends on **nest**.

Multiple valid orders can exist if projects don’t depend on each other directly.

***

## 🛠️ Exploring a Bottom-Up Migration Strategy

<figure><img src="../.gitbook/assets/image (41).png" alt=""><figcaption></figcaption></figure>

**Bottom-up migration** is ideal when you can modify all components.

#### Steps:

1. Start with the **lowest-level project** (no dependencies or dependencies already migrated).
2. Add a `module-info.java` file:
   * Declare `exports` for packages used by other modules.
   * Declare `requires` for dependencies.
3. Move the project from the **classpath to the module path**.
4. Leave **unmigrated projects on the classpath** (unnamed modules).
5. Repeat for the next-lowest project until all are migrated.

#### Advantages:

* Converts foundational modules first, making upper modules easier to migrate.
* Encourages exposing only necessary packages.
* During migration, you have a mix of **named modules** (migrated, on module path) and **unnamed modules** (unmigrated, on classpath).

#### Visual Example

```
mathematicaCopyEditBefore:
chicken (unnamed)
nest (unnamed)
egg (unnamed)

After migrating egg:
chicken (unnamed)
nest (unnamed)
egg (named)

Continue migrating nest and chicken...
```

***

## 🚀 Exploring a Top-Down Migration Strategy

<figure><img src="../.gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure>

**Top-down migration** fits scenarios where you **do not control all dependencies** (e.g., third-party libraries).

#### Steps:

1. Place **all projects on the module path**.
2. Start with the **highest-level project**.
3. Add a `module-info.java` file to convert it from an **automatic module** to a **named module**.
4. Use automatic module names for dependencies that aren’t migrated yet.
5. Repeat for the next highest project.

#### Advantages:

* Allows migrating your application **without waiting for all dependencies to be modularized**.
* During migration, you have a mix of **named modules** (migrated) and **automatic modules** (unmigrated, on module path).

#### Visual Example

```
mathematicaCopyEditBefore:
chicken (automatic)
nest (automatic)
egg (automatic)

After migrating chicken:
chicken (named)
nest (automatic)
egg (automatic)

Continue migrating nest and egg...
```

***

## 🔀 Splitting a Big Project into Modules

<figure><img src="../.gitbook/assets/image (43).png" alt=""><figcaption></figcaption></figure>

Large projects with many packages should be split into logical modules:

#### Steps:

1. **Group related packages** into potential modules.
2. Draw **dependency graphs** between modules.
3. Avoid **cyclic dependencies** between modules:
   * Cyclic dependency: Two or more modules depend on each other directly or indirectly.
   * Not allowed in JPMS; modules with cyclic dependencies **will fail to compile**.
4. To fix cycles, **extract common code** into a new module that both original modules can depend on.

#### Important:

* Cyclic dependencies are allowed **within packages inside a module**, but **not between modules**.

#### Example

```
mathematicaCopyEditBefore:
Module A requires Module B
Module B requires Module A  <-- cyclic dependency (not allowed)

After:
Extract common module C
Module A requires Module C
Module B requires Module C
No cyclic dependency
```

***

## ❌ Failing to Compile with a Cyclic Dependency

<figure><img src="../.gitbook/assets/image (44).png" alt=""><figcaption></figcaption></figure>

#### Example:

```java
javaCopyEdit// zoo.butterfly module
module zoo.butterfly {
    exports zoo.butterfly;
    requires zoo.caterpillar;
}

// zoo.caterpillar module
module zoo.caterpillar {
    exports zoo.caterpillar;
    requires zoo.butterfly;
}
```

* `zoo.butterfly` requires `zoo.caterpillar`.
* `zoo.caterpillar` requires `zoo.butterfly`.
* This cycle **prevents compilation** due to unresolved dependencies.

#### Takeaway:

* JPMS **enforces no cyclic dependencies between modules**.
* You must refactor to break cycles before compiling.

***

## 📋 Summary Table: Migration Strategies

| Category                            | Bottom-Up Migration            | Top-Down Migration                                    |
| ----------------------------------- | ------------------------------ | ----------------------------------------------------- |
| Where is the lowest-level project?  | On classpath (unnamed module)  | On module path (automatic module)                     |
| Where is the highest-level project? | Migrated last to module path   | Migrated first to named module                        |
| Migration order                     | From bottom (dependencies) up  | From top (dependents) down                            |
| Mix of module types during process  | Named + unnamed modules        | Named + automatic modules                             |
| Control over dependencies           | Full control over all projects | Limited control; some projects stay automatic modules |

***

## 🔑 Exam Key Points

* Understand **bottom-up** vs **top-down migration**.
* Know **how to order projects** for migration.
* Recognize **named, automatic, and unnamed modules** during migration.
* Know **cyclic dependencies between modules are illegal**.
* Understand **how to split a large project** and avoid cycles.
* Migration is **not mandatory** for using Java 17 features outside of modules.

***

## 🧑‍💻 Code Examples & Snippets

**Example `module-info.java` for a migrated module:**

```java
javaCopyEditmodule com.example.nest {
    exports com.example.nest.feeding;
    requires com.example.egg;
}
```
