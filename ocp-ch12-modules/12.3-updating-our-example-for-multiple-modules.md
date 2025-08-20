# Updating Our Example  for Multiple Modules

## 🔄 Updating Our Example for Multiple Modules

When your application grows, managing multiple modules and their dependencies becomes essential. This chapter builds on the `zoo.animal.feeding` module and demonstrates how to create and organize multiple interdependent modules in a Java modular system.

<figure><img src="../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

***

### 🐾 Updating the Feeding Module

#### Why Update?

* Initially, `zoo.animal.feeding` had no exported packages.
* To allow other modules to **use code inside this module**, you must explicitly export the relevant packages.
* Without an `exports` directive, packages are **private to the module** and inaccessible from outside.

#### How to Update?

Add the `exports` directive in `module-info.java`:

```java
javaCopyEditmodule zoo.animal.feeding {
    exports zoo.animal.feeding;
}
```

* This lets other modules access the `zoo.animal.feeding` package.

#### Recompile and Repackage

```bash
bashCopyEditjavac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java
jar -cvf mods/zoo.animal.feeding.jar -C feeding/ .
```

***

### 🏥 Creating a Care Module

<figure><img src="../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>

#### Module Design

* **Two packages:**
  * `zoo.animal.care.medical` — _Exported_ for use by other modules.
  * `zoo.animal.care.details` — _Internal_ and **not exported** for privacy.

#### Classes

```java
javaCopyEdit// zoo.animal.care.details.HippoBirthday.java
package zoo.animal.care.details;
import zoo.animal.feeding.*;

public class HippoBirthday {
    private Task task;
}

// zoo.animal.care.medical.Diet.java
package zoo.animal.care.medical;

public class Diet { }
```

#### Module Declaration (`module-info.java`)

```java
javaCopyEditmodule zoo.animal.care {
    exports zoo.animal.care.medical;  // exported package
    requires zoo.animal.feeding;      // dependency on feeding module
}
```

* `exports` exposes packages.
* `requires` declares dependency on another module.

#### Directory Structure

```
cppCopyEditcare/
 ├─ zoo/
 │   └─ animal/
 │       └─ care/
 │           ├─ details/
 │           │   └─ HippoBirthday.java
 │           └─ medical/
 │               └─ Diet.java
 └─ module-info.java
```

#### Compile & Package

```bash
bashCopyEditjavac -p mods -d care care/zoo/animal/care/details/*.java care/zoo/animal/care/medical/*.java care/module-info.java
jar -cvf mods/zoo.animal.care.jar -C care/ .
```

***

### 🎤 Creating the Talks Module

<figure><img src="../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (33).png" alt=""><figcaption></figcaption></figure>

#### Multiple Exports and Requires

* This module exports **three packages**.
* It requires **two other modules**.

#### Module Declaration (`module-info.java`)

```java
javaCopyEditmodule zoo.animal.talks {
    exports zoo.animal.talks.content;
    exports zoo.animal.talks.media;
    exports zoo.animal.talks.schedule;

    requires zoo.animal.feeding;
    requires zoo.animal.care;
}
```

#### Classes Overview

```java
javaCopyEdit// zoo.animal.talks.content.ElephantScript.java
package zoo.animal.talks.content;
public class ElephantScript { }

// zoo.animal.talks.content.SeaLionScript.java
package zoo.animal.talks.content;
public class SeaLionScript { }

// zoo.animal.talks.media.Announcement.java
package zoo.animal.talks.media;
public class Announcement {
    public static void main(String[] args) {
        System.out.println("We will be having talks");
    }
}

// zoo.animal.talks.media.Signage.java
package zoo.animal.talks.media;
public class Signage { }

// zoo.animal.talks.schedule.Weekday.java
package zoo.animal.talks.schedule;
public class Weekday { }

// zoo.animal.talks.schedule.Weekend.java
package zoo.animal.talks.schedule;
public class Weekend { }
```

#### Directory Structure Example

```
swiftCopyEdittalks/
 ├─ zoo/animal/talks/content/
 │   ├─ ElephantScript.java
 │   └─ SeaLionScript.java
 ├─ zoo/animal/talks/media/
 │   ├─ Announcement.java
 │   └─ Signage.java
 ├─ zoo/animal/talks/schedule/
 │   ├─ Weekday.java
 │   └─ Weekend.java
 └─ module-info.java
```

#### Compile & Package

```bash
bashCopyEditjavac -p mods -d talks talks/zoo/animal/talks/content/*.java talks/zoo/animal/talks/media/*.java talks/zoo/animal/talks/schedule/*.java talks/module-info.java
jar -cvf mods/zoo.animal.talks.jar -C talks/ .
```

***

### 👥 Creating the Staff Module

<figure><img src="../.gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>

#### Design

* Contains a single package with no exported packages.
* Depends on three other modules.

#### Module Declaration (`module-info.java`)

```java
javaCopyEditmodule zoo.staff {
    requires zoo.animal.feeding;
    requires zoo.animal.care;
    requires zoo.animal.talks;
}
```

* **No `exports` statement** means the package is internal only.

#### Class Example

```java
javaCopyEditpackage zoo.staff;

public class Jobs { }
```

#### Directory Structure

```
arduinoCopyEditstaff/
 ├─ zoo/staff/
 │   └─ Jobs.java
 └─ module-info.java
```

#### Compile & Package

```bash
bashCopyEditjavac -p mods -d staff staff/zoo/staff/*.java staff/module-info.java
jar -cvf mods/zoo.staff.jar -C staff/ .
```

***

## 📋 Summary Table: Module System Commands

| Task            | Command Example                                                                                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Compile feeding | `javac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java`                                                                            |
| Package feeding | `jar -cvf mods/zoo.animal.feeding.jar -C feeding/ .`                                                                                                             |
| Compile care    | `javac -p mods -d care care/zoo/animal/care/details/*.java care/zoo/animal/care/medical/*.java care/module-info.java`                                            |
| Package care    | `jar -cvf mods/zoo.animal.care.jar -C care/ .`                                                                                                                   |
| Compile talks   | `javac -p mods -d talks talks/zoo/animal/talks/content/*.java talks/zoo/animal/talks/media/*.java talks/zoo/animal/talks/schedule/*.java talks/module-info.java` |
| Package talks   | `jar -cvf mods/zoo.animal.talks.jar -C talks/ .`                                                                                                                 |
| Compile staff   | `javac -p mods -d staff staff/zoo/staff/*.java staff/module-info.java`                                                                                           |
| Package staff   | `jar -cvf mods/zoo.staff.jar -C staff/ .`                                                                                                                        |

***

## 📝 Exam Tips & Key Points

* **`exports` directive**: Makes packages accessible to other modules.
* **`requires` directive**: Declares dependencies on other modules.
* Packages not exported remain **internal and private** to the module.
* Modules can **export multiple packages** and **require multiple modules**.
* Module names often correspond with the base package names to avoid conflicts.
* Compilation commands must include all relevant source files and the module descriptor.
* Packaging modules creates `.jar` files that other modules can depend on.
* Modules can depend on others transitively through `requires`.
* No `exports` means code is **not accessible outside the module**, useful for internal implementation details or privacy (e.g., `zoo.staff`).
