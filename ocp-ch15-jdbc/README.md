# OCP CH15 - JDBC

**OCP EXAM OBJECTIVES COVERED IN&#x20;THIS CHAPTER:**

\
**Accessing Databases using JDBC**\
1- Create connections, create and execute basic, prepared and&#x20;callable statements, process query results and control&#x20;transactions using JDBC API.



JDBC stands for Java Database Connectivity. This chapter&#x20;introduces you to the basics of accessing databases from Java.\
We cover the key interfaces for how to connect, perform&#x20;queries, process the results, and work with transactions.\
If you are new to JDBC, note that this chapter covers only the basics of JDBC and&#x20;working with databases. What we cover is enough for the exam. To be ready to use JDBC&#x20;on the job, we recommend that you read books on SQL along with Java and databases. For&#x20;example, you might try SQL for Dummies, 9th edition, by Allen G. Taylor (Wiley, 2018) and&#x20;Practical Database Programming with Java by Ying Bai (Wiley-IEEE Press, 2011).

If you are an experienced developer and know JDBC well, you can skip the “Introducing&#x20;Relational Databases and SQL” section. Read the rest of this chapter carefully, though.&#x20;We found that the exam covers some topics that developers don’t use in practice, in&#x20;particular, these:\
■ You probably set up the URL once for a project for a specific database. Often, developers just copy and paste it from somewhere else. For the exam, you have to understand this rather than rely on looking it up.\
■ You are likely using a DataSource. For the exam, you have to remember or relearn&#x20;how DriverManager works.
