# Exam Essentials

**Be able to write code using a main() method.** A main() method is usually written as\
`public static void main(String[] args)`. Arguments are referenced starting with\
`args[0]`. Accessing an argument that wasn’t passed in will cause the code to throw an&#x20;exception.

**Understand the effect of using packages and imports.** Packages contain Java classes.&#x20;Classes can be imported by class name or wildcard. Wildcards do not look at subdirectories. In the event of a conflict, class name imports take precedence. Package and import&#x20;statements are optional. If they are present, they both go before the class declaration in&#x20;that order.

**Be able to recognize a constructor.** A constructor has the same name as the class. It looks&#x20;like a method without a return type.

**Be able to identify legal and illegal declarations and initialization.** Multiple variables can&#x20;be declared and initialized in the same statement when they share a type. Local variables&#x20;require an explicit initialization; others use the default value for that type. Identifiers may&#x20;contain letters, numbers, currency symbols, or \_, although they may not begin with numbers.\
Also, you cannot define an identifier that is just a single underscore character _. Numeric&#x20;literals may contain underscores between two digits, such as 1\_000, but not in other places,&#x20;such as 100.0_.

**Understand how to create text blocks.** A text block begins with """ on the first line. On&#x20;the next line begins the content. The last line ends with """. If """ is on its own line, a&#x20;trailing line break is included.

**Be able to use var correctly.** A var is used for a local variable. A var is initialized on the&#x20;same line where it is declared, and while it can change value, it cannot change type. A var&#x20;cannot be initialized with a null value without a type, nor can it be used in multiple variable declarations.

**Be able to determine where variables go into and out of scope.** All variables go into scope&#x20;when they are declared. Local variables go out of scope when the block they are declared&#x20;in ends. Instance variables go out of scope when the object is eligible for garbage collection.&#x20;Class variables remain in scope as long as the program is running.

**Know how to identify when an object is eligible for garbage collection.** Draw a diagram to&#x20;keep track of references and objects as you trace the code. When no arrows point to a box&#x20;(object), it is eligible for garbage collection.

