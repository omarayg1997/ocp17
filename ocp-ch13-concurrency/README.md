# OCP CH13 - Concurrency

**OCP EXAM OBJECTIVES COVERED IN&#x20;THIS CHAPTER:**

\
**Managing concurrent code execution:**\
1- Create worker threads using Runnable and Callable, manage&#x20;the thread lifecycle, including automations provided by different Executor services and concurrent API.\
2- Develop thread-safe code, using different locking mechanisms&#x20;and concurrent API.\
3- Process Java collections concurrently including the use of&#x20;parallel streams.

\
**Working with Streams and Lambda expressions:**\
1- Perform decomposition, concatenation and reduction, and&#x20;grouping and partitioning on sequential and parallel streams.



As you will learn in Chapter 14, “I/O,” and Chapter 15,&#x20;“JDBC,” computers are capable of reading and writing data to&#x20;external resources. Unfortunately, as compared to CPU operations, these disk/network operations tend to be extremely slow—so slow, in fact, that if your&#x20;computer’s operating system were to stop and wait for every disk or network operation to&#x20;finish, your computer would appear to freeze constantly.\
Luckily, all operating systems support what is known as multithreaded processing. The&#x20;idea behind multithreaded processing is to allow an application or group of applications to&#x20;execute multiple tasks at the same time. This allows tasks waiting for other resources to give&#x20;way to other processing requests.\
In this chapter, we introduce you to the concept of threads and provide numerous ways&#x20;to manage threads using the Concurrency API. Threads and concurrency are challenging&#x20;topics for many programmers to grasp, as problems with threads can be frustrating even for&#x20;veteran developers. In practice, concurrency issues are among the most difficult problems to&#x20;diagnose and resolve.
