# Exam Essentials

**Pick the correct type collection from a description.** A List allows duplicates and orders&#x20;the elements. A Set does not allow duplicates. A Deque orders its elements to facilitate&#x20;retrievals from the front or back. A Map maps keys to values. Be familiar with the differences&#x20;in implementations of these interfaces.

**Work with convenience methods.** The Collections Framework contains many methods&#x20;such as contains(), forEach(), and removeIf() that you need to know for the exam.&#x20;There are too many to list in this paragraph for review, so please do review the tables in&#x20;this chapter.

**Differentiate between Comparable and Comparator.** Classes that implement Comparable&#x20;are said to have a natural ordering and implement the compareTo() method. A class is&#x20;allowed to have only one natural ordering. A Comparator takes two objects in the compare()&#x20;method. Different ones can have different sort orders. A Comparator is often implemented&#x20;using a lambda such as (a, b) -> a.num - b.num.

**Identify valid and invalid uses of generics and wildcards.** represents a type parameter.&#x20;Any name can be used, but a single uppercase letter is the convention. \<?> is an unbounded&#x20;wildcard. \<? extends X> is an upper-bounded wildcard. \<? super X> is a lowerbounded wildcard
