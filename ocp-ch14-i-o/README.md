# OCP CH14 - I/O

**OCP EXAM OBJECTIVES COVERED IN&#x20;THIS CHAPTER:**

\
**Using Java I/O API:**\
1- Read and write console and file data using I/O Stream\
2- Serialize and de-serialize Java objects\
3- Create, traverse, read, and write Path objects and their properties using java.nio.file API





What can Java applications do outside the scope of managing&#x20;objects and attributes in memory? How can they save data&#x20;so that information is not lost every time the program is terminated? They use files, of course! You can design code that writes the current state of an&#x20;application to a file every time the application is closed and then reloads the data when&#x20;the application is executed the next time. In this manner, information is preserved between&#x20;program executions.\
This chapter focuses on using I/O (input/output) and NIO.2 (non-blocking I/O) APIs to&#x20;interact with files and I/O streams. The preferred approach for working with files and directories with newer software applications is to use NIO.2 rather than I/O where possible.\
However, you’ll see that the two relate, and both are in wide use.&#x20;We start by describing how files and directories are organized within a file system and&#x20;show how to access them with the File class and Path interface. Then we show how to&#x20;work with files and directories. We conclude this chapter with advanced topics like serializing data, discussing ways of reading user input at runtime using the Console class, and&#x20;interacting with file attributes.

NIO stands for non-blocking input/output API and is sometimes referred&#x20;to as new I/O. The exam covers NIO version 2. There was a version 1 that&#x20;covered channels, but it is not on the exam.
