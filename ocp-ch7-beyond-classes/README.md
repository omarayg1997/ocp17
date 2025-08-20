# OCP CH7 - Beyond Classes

**OCP EXAM OBJECTIVES COVERED IN&#x20;THIS CHAPTER:**

\
**Utilizing Java Object-Oriented Approach**\
1- Declare and instantiate Java objects including nested class&#x20;objects, and explain the object life-cycle including creation,&#x20;reassigning references, and garbage collection.\
2- Create classes and records, and define and use instance and&#x20;static fields and methods, constructors, and instance and&#x20;static initializers.\
3- Understand variable scopes, use local variable type inference,&#x20;apply encapsulation, and make objects immutable\
4- Implement polymorphism and differentiate object type versus&#x20;reference type. Perform type casting, identify object types&#x20;using instanceof operator and pattern matching.\
5- Create and use interfaces, identify functional interfaces, and&#x20;utilize private, static, and default interface methods.\
6- Create and use enumerations with fields, methods and&#x20;constructors.



In Chapter 6, “Class Design,” we showed you how to create,&#x20;initialize, and extend both abstract and concrete classes. In this&#x20;chapter, we move beyond classes to other types available in&#x20;Java, including interfaces, enums, sealed classes, and records. Many of the same basic rules&#x20;you learned about in Chapter 5, “Methods,” still apply, such as access modifiers and static&#x20;members, although there are additional rules for each type. We also cover encapsulation and&#x20;how to properly protect instance members. Finally, we conclude this chapter by discussing&#x20;nested types and polymorphic inheritance.\
For this chapter, remember that a Java file may have at most one public top-level type,&#x20;and it must match the name of the file. This applies to classes, enums, records, and so on.&#x20;Also, remember that a top-level type can only be declared with public or package access.



Another top-level type available in Java is annotations. Knowing how to&#x20;create a custom annotation can be a useful skill in practice, although it is&#x20;not required for the exam. You should still know how to use certain annotations for the exam, such as @Override.
