

MySQL is a popular open-source relational database management system (RDBMS) that uses Structured Query Language (SQL) to manage and manipulate data. MySQL is widely used in web applications, data warehousing, and other applications where data management is critical. In this wiki, we will explore the various SQL commands used in MySQL.

![image](https://user-images.githubusercontent.com/62072174/236385287-ff2bbfee-c86d-466f-bbf8-44b02b3b1b74.png)

# Data Definition Language (DDL) in MySQL:

DDL commands are used to define the structure of a database, tables, and indexes.

1. CREATE DATABASE:

This command is used to create a new database in MySQL.

Syntax:

```sql
 CREATE DATABASE database_name;
```

Example:

```sql
CREATE DATABASE school;
```

2. CREATE TABLE:

This command is used to create a new table in MySQL.

Syntax:

```sql
CREATE TABLE table_name (
   column1 datatype,
   column2 datatype,
   column3 datatype,
   ....
);
```

Example:

```sql
CREATE TABLE students (
   id INT PRIMARY KEY,
   name VARCHAR(50),
   age INT,
   email VARCHAR(50)
);
```

3. ALTER TABLE:

This command is used to modify the structure of a table in MySQL.

Syntax:

```sql
ALTER TABLE table_name
ADD column_name datatype;
```

Example:

```sql
ALTER TABLE students
ADD address VARCHAR(100);
```

4. DROP TABLE:

This command is used to delete a table in MySQL.

Syntax:

```sql
DROP TABLE table_name;
```

Example:

```sql
DROP TABLE students;
```

# Data Manipulation Language (DML) in MySQL:

DML commands are used to manipulate data stored in the database.

1. INSERT INTO:

This command is used to insert data into a table in MySQL.

Syntax:

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

Example:

```sql
INSERT INTO students (id, name, age, email)
VALUES (1, 'John', 22, 'john@example.com');
```

2. UPDATE:

This command is used to modify data in a table in MySQL.

Syntax:

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

Example:

```sql
UPDATE students
SET email = 'john.doe@example.com'
WHERE id = 1;
```

3. DELETE:

This command is used to delete data from a table in MySQL.

Syntax:

```sql
DELETE FROM table_name
WHERE condition;
```

Example:

```sql
DELETE FROM students
WHERE id = 1;
```

# Data Control Language (DCL) in MySQL:

DCL commands are used to control the access to the database objects.

1. GRANT:

This command is used to grant privileges to a user or a group of users in MySQL.

Syntax:

```sql
GRANT privilege_type ON database_name.table_name TO user_name;
```

Example:

```sql
GRANT SELECT, INSERT ON school.students TO user1;
```

2. REVOKE:

This command is used to revoke privileges from a user or a group of users in MySQL.

Syntax:

```sql
REVOKE privilege_type ON database_name.table_name FROM user_name;
```

Example:

```sql
REVOKE SELECT ON school.students FROM user1;
```

# Transaction Control Language (TCL) in MySQL:

TCL commands are used to manage transactions in MySQL.

1. COMMIT:

This command is used to save changes made to the database since the last commit in MySQL.

Syntax:

```sql
COMMIT;
```

Example:

```sql
UPDATE students
SET age = 23
WHERE id = 2;
COMMIT;
```

2. ROLLBACK:

This command is used to undo changes made to the database since the last commit in MySQL.

Syntax:
In most database management systems, the syntax for rolling back a transaction is similar. Here's an example of how to use the rollback command in MySQL:

```sql
ROLLBACK;
```

This statement will undo all the changes made by the current transaction and restore the database to the state it was in before the transaction began.

### Transaction Management

To ensure that transactions are executed properly and that rollbacks can be performed when necessary, it's important to properly manage transactions in your database system. Here are some best practices for managing transactions:

1. Begin a transaction as soon as you're ready to perform a series of related database operations.

2. Commit the transaction as soon as all the operations have been successfully completed.

3. Use savepoints to create restore points within a transaction in case you need to roll back to a previous point.

4. Roll back a transaction as soon as an error or other issue is encountered.

5. Use the appropriate level of isolation to ensure that transactions don't interfere with each other.


# Normalization
Normalization is the process of organizing data in a database to eliminate redundancy and improve data integrity.
It involves dividing large tables into smaller ones and defining relationships between them.
It is a technique used to eliminate data anomalies and improve database efficiency.
Most commonly used levels of normalization are:

# 1NF (First Normal Form)
A table is said to be in 1NF if it contains only atomic values and has no repeating groups.
This means that each column in the table contains only one value, and there are no duplicate rows.

# 2NF (Second Normal Form)
A table is said to be in 2NF if it is in 1NF and all non-key columns are fully dependent on the primary key.
This means that each non-key column should depend on the entire primary key, not just a part of it.

# 3NF (Third Normal Form)
A table is said to be in 3NF if it is in 2NF and all non-key columns are independent of each other.
This means that each non-key column should depend only on the primary key, not on any other non-key columns.

# BCNF (Boyce-Codd Normal Form)
A table is in BCNF if and only if every determinant in the table is a candidate key and it is already in 3NF.
In other words, every non-trivial functional dependency in the table is a dependency on a candidate key.
