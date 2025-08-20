# Creating a Service

## 🛠️ Creating a Service

<figure><img src="../.gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

In modern Java, **services** provide a powerful way to design loosely coupled, extensible applications. A **service** consists of:

* A **service provider interface (SPI)** — the contract (usually an interface) defining the service.
* One or more **service providers** — implementations of the SPI, often provided independently.
* A **service locator** — a mechanism to discover and load implementations at runtime.
* A **consumer** — code that uses the service via the SPI without knowing the implementation details.

This modular design enables flexibility, extensibility, and runtime substitution of implementations with minimal code changes.

***

### 🧩 Declaring the Service Provider Interface

#### Conceptual Explanation

* The **service provider interface (SPI)** defines _what_ the service does.
* It is an interface or abstract class that clients program against.
* Other modules provide concrete implementations of this interface.
* The SPI module **exports** the package containing the interface to allow other modules to use it.

#### Example

```java
javaCopyEdit// Souvenir.java - a simple record referenced by the interface
package zoo.tours.api;
public record Souvenir(String description) { }

// Tour.java - the service provider interface
package zoo.tours.api;
public interface Tour {
    String name();
    int length();
    Souvenir getSouvenir();
}

// module-info.java for SPI module
module zoo.tours.api {
    exports zoo.tours.api;
}
```

#### Motivations

* Decouples _what_ a service does from _how_ it is implemented.
* Enables multiple implementations (providers) to coexist.
* SPI should be stable and well-defined for providers and consumers.

***

### 🔍 Creating a Service Locator

#### Conceptual Explanation

* The **service locator** finds implementations of the SPI at runtime.
* Java provides the `ServiceLoader` utility class to locate and load service providers.
* The service locator is a module that contains lookup code but **does not implement** the service.

#### Example Lookup Code

```java
javaCopyEditpackage zoo.tours.reservations;
import java.util.*;
import zoo.tours.api.*;

public class TourFinder {
    public static Tour findSingleTour() {
        ServiceLoader<Tour> loader = ServiceLoader.load(Tour.class);
        for (Tour tour : loader)
            return tour;  // Return first found
        return null;
    }

    public static List<Tour> findAllTours() {
        List<Tour> tours = new ArrayList<>();
        ServiceLoader<Tour> loader = ServiceLoader.load(Tour.class);
        for (Tour tour : loader)
            tours.add(tour);
        return tours;
    }
}
```

#### Module Declaration for Locator

```java
javaCopyEditmodule zoo.tours.reservations {
    exports zoo.tours.reservations;
    requires zoo.tours.api;
    uses zoo.tours.api.Tour;   // Declares use of the SPI for lookup
}
```

#### Motivations

* Keeps lookup logic separate from implementation and interface.
* Allows dynamic discovery of available providers.
* Supports multiple or no implementations gracefully.

***

### 🔗 Invoking from a Consumer

#### Conceptual Explanation

* The **consumer** uses the service locator to get service instances.
* It depends on the SPI and the service locator modules.
* It calls the interface methods without knowing implementation details.

#### Example Consumer Code

```java
javaCopyEditpackage zoo.visitor;
import java.util.*;
import zoo.tours.api.*;
import zoo.tours.reservations.*;

public class Tourist {
    public static void main(String[] args) {
        Tour tour = TourFinder.findSingleTour();
        System.out.println("Single tour: " + tour);
        List<Tour> tours = TourFinder.findAllTours();
        System.out.println("# tours: " + tours.size());
    }
}

// module-info.java for consumer module
module zoo.visitor {
    requires zoo.tours.api;
    requires zoo.tours.reservations;
}
```

#### Motivations

* Consumer is isolated from the implementation and relies on the interface.
* Allows interchangeable implementations with no changes to consumer code.

***

### ⚙️ Adding a Service Provider

#### Conceptual Explanation

* The **service provider** implements the SPI.
* It registers its implementation in the module declaration using `provides ... with ...`.
* Typically, providers do **not export their packages** to prevent direct usage.
* The service locator discovers these providers at runtime.

#### Example Service Provider Implementation

```java
javaCopyEditpackage zoo.tours.agency;
import zoo.tours.api.*;

public class TourImpl implements Tour {
    public String name() { return "Behind the Scenes"; }
    public int length() { return 120; }
    public Souvenir getSouvenir() { return new Souvenir("stuffed animal"); }
}
```

#### Module Declaration for Provider

```java
javaCopyEditmodule zoo.tours.agency {
    requires zoo.tours.api;
    provides zoo.tours.api.Tour with zoo.tours.agency.TourImpl;
}
```

#### Motivations

* Registration via `provides ... with ...` makes the implementation discoverable without exporting.
* Supports **loose coupling**: implementations can be added/removed independently.
* Enables modular extensibility and runtime replacement of services.

***

### 📋 Reviewing Directives and Services

| Artifact                          | Part of Service? | Required Directives                       |
| --------------------------------- | ---------------- | ----------------------------------------- |
| Service Provider Interface (SPI)  | Yes              | `exports` (to expose interface)           |
| Service Provider (implementation) | Yes              | `requires` (SPI), `provides` (register)   |
| Service Locator                   | Yes              | `exports`, `requires` (SPI), `uses` (SPI) |
| Consumer                          | No               | `requires` (SPI and Locator)              |

***

### 🔑 Exam-Relevant Directive Summary

| Directive                       | Description                                     |
| ------------------------------- | ----------------------------------------------- |
| `exports package;`              | Makes a package available outside its module    |
| `exports package to module;`    | Exports package only to specific module(s)      |
| `requires module;`              | Declares dependency on another module           |
| `requires transitive module;`   | Makes dependency transitively visible           |
| `opens package;`                | Allows reflective access to a package           |
| `opens package to module;`      | Opens package for reflection to specific module |
| `provides interface with impl;` | Registers a service provider implementation     |
| `uses interface;`               | Declares a service is used for lookup           |

***

## 📝 Summary

* A **service** design in Java modular system separates interface, implementation, lookup, and consumption.
* The **service provider interface (SPI)** defines the contract.
* **Service providers** implement the SPI and register using `provides ... with ...`.
* The **service locator** uses `ServiceLoader` to discover providers.
* The **consumer** obtains services via the locator, calling interface methods only.
* This design enables **loose coupling** and **runtime extensibility**.
* Understand **module declarations** and **service-related directives** for the exam.

***

## 🔍 Key Code Snippets Recap

```java
javaCopyEdit// SPI module-info.java
module zoo.tours.api {
    exports zoo.tours.api;
}

// Service Locator usage of ServiceLoader
ServiceLoader<Tour> loader = ServiceLoader.load(Tour.class);

// Service Provider module-info.java
module zoo.tours.agency {
    requires zoo.tours.api;
    provides zoo.tours.api.Tour with zoo.tours.agency.TourImpl;
}

// Consumer module-info.java
module zoo.visitor {
    requires zoo.tours.api;
    requires zoo.tours.reservations;
}
```
