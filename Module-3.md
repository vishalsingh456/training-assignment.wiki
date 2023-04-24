

MySQL is a popular open-source relational database management system (RDBMS) that uses Structured Query Language (SQL) to manage and manipulate data. MySQL is widely used in web applications, data warehousing, and other applications where data management is critical. In this wiki, we will explore the various SQL commands used in MySQL.

# Data Definition Language (DDL) in MySQL:

DDL commands are used to define the structure of a database, tables, and indexes.

1. CREATE DATABASE:

This command is used to create a new database in MySQL.

Syntax:

```
CREATE DATABASE database_name;
```

Example:

```
CREATE DATABASE school;
```

2. CREATE TABLE:

This command is used to create a new table in MySQL.

Syntax:

```
CREATE TABLE table_name (
   column1 datatype,
   column2 datatype,
   column3 datatype,
   ....
);
```

Example:

```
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

```
ALTER TABLE table_name
ADD column_name datatype;
```

Example:

```
ALTER TABLE students
ADD address VARCHAR(100);
```

4. DROP TABLE:

This command is used to delete a table in MySQL.

Syntax:

```
DROP TABLE table_name;
```

Example:

```
DROP TABLE students;
```

# Data Manipulation Language (DML) in MySQL:

DML commands are used to manipulate data stored in the database.

1. INSERT INTO:

This command is used to insert data into a table in MySQL.

Syntax:

```
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

Example:

```
INSERT INTO students (id, name, age, email)
VALUES (1, 'John', 22, 'john@example.com');
```

2. UPDATE:

This command is used to modify data in a table in MySQL.

Syntax:

```
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

Example:

```
UPDATE students
SET email = 'john.doe@example.com'
WHERE id = 1;
```

3. DELETE:

This command is used to delete data from a table in MySQL.

Syntax:

```
DELETE FROM table_name
WHERE condition;
```

Example:

```
DELETE FROM students
WHERE id = 1;
```

# Data Control Language (DCL) in MySQL:

DCL commands are used to control the access to the database objects.

1. GRANT:

This command is used to grant privileges to a user or a group of users in MySQL.

Syntax:

```
GRANT privilege_type ON database_name.table_name TO user_name;
```

Example:

```
GRANT SELECT, INSERT ON school.students TO user1;
```

2. REVOKE:

This command is used to revoke privileges from a user or a group of users in MySQL.

Syntax:

```
REVOKE privilege_type ON database_name.table_name FROM user_name;
```

Example:

```
REVOKE SELECT ON school.students FROM user1;
```

# Transaction Control Language (TCL) in MySQL:

TCL commands are used to manage transactions in MySQL.

1. COMMIT:

This command is used to save changes made to the database since the last commit in MySQL.

Syntax:

```
COMMIT;
```

Example:

```
UPDATE students
SET age = 23
WHERE id = 2;
COMMIT;
```

2. ROLLBACK:

This command is used to undo changes made to the database since the last commit in MySQL.

Syntax:
In most database management systems, the syntax for rolling back a transaction is similar. Here's an example of how to use the rollback command in MySQL:

```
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

