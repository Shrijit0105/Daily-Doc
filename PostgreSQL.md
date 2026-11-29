# PostgreSQL: Understanding Relational Databases

## 1. Introduction

When building an application, we usually need a way to store information permanently. This could include user accounts, product details, payments, orders, or even game progress.

A database helps us store, organize, retrieve, and manage this information.

**PostgreSQL** is an open-source relational database management system (RDBMS). It uses SQL (Structured Query Language) to work with structured data.

PostgreSQL is known for its reliability, data integrity, advanced querying capabilities, and support for complex applications.

## 2. What makes PostgreSQL a relational database?

A relational database organizes information into tables.

A table consists of:

- Rows: Individual records.
- Columns: Attributes of those records.
- Primary keys: Values that uniquely identify records.
- Foreign keys: References connecting related tables.

For example, consider a student management system.

### Students table

| student_id | name | department |
|---|---|---|
| 1 | Arjun | BCA |
| 2 | Rahul | BBA |
| 3 | Priya | BCA |

Each row represents a student, while each column describes a particular property.

## 3. Installing and accessing PostgreSQL

PostgreSQL can be installed from its official website:

https://www.postgresql.org/download/

Common tools include:

- PostgreSQL Server: Stores and processes database information.
- `psql`: Command-line interface for interacting with PostgreSQL.
- pgAdmin: Graphical interface for managing databases.

## 4. Creating a database

To create a database:

```sql
CREATE DATABASE college;
```

To connect using the PostgreSQL command-line interface:

```sql
\c college
```

The `\c` command is a psql command, not standard SQL.

## 5. Creating tables

Let's create a student table.

```sql
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT,
    department VARCHAR(50),
    email VARCHAR(150) UNIQUE
);
```

Understanding the data types and constraints:

- `SERIAL`: Automatically generates integer values using a sequence.
- `PRIMARY KEY`: Uniquely identifies each record.
- `VARCHAR(100)`: Stores variable-length text.
- `INT`: Stores integer values.
- `NOT NULL`: Prevents a column from containing NULL.
- `UNIQUE`: Prevents duplicate values in that column.

PostgreSQL also supports `GENERATED ... AS IDENTITY` as a modern alternative to `SERIAL`.

## 6. Inserting records

We can insert data using the `INSERT` statement.

```sql
INSERT INTO students (name, age, department, email)
VALUES
('Arjun', 21, 'BCA', 'arjun@example.com'),
('Rahul', 22, 'BBA', 'rahul@example.com'),
('Priya', 20, 'BCA', 'priya@example.com');
```

## 7. Retrieving data

The `SELECT` statement retrieves information from a table.

```sql
SELECT * FROM students;
```

To retrieve only specific columns:

```sql
SELECT name, department
FROM students;
```

To filter records:

```sql
SELECT *
FROM students
WHERE department = 'BCA';
```

To sort records:

```sql
SELECT *
FROM students
ORDER BY age DESC;
```

To limit the number of results:

```sql
SELECT *
FROM students
LIMIT 2;
```

## 8. Updating and deleting records

Updating a student's department:

```sql
UPDATE students
SET department = 'Computer Science'
WHERE student_id = 1;
```

Deleting a record:

```sql
DELETE FROM students
WHERE student_id = 2;
```

Always use a suitable `WHERE` condition when updating or deleting individual records. Without it, the operation can affect every row.

## 9. Understanding relationships

Relational databases become especially useful when different tables are connected.

Consider two tables:

**Students**

| student_id | name |
|---|---|
| 1 | Arjun |
| 2 | Rahul |

**Courses**

| course_id | student_id | course_name |
|---|---|---|
| 101 | 1 | Python |
| 102 | 1 | Database Systems |
| 103 | 2 | Networking |

Here, `student_id` in the Courses table is a foreign key referencing the Students table.

```sql
CREATE TABLE courses (
    course_id SERIAL PRIMARY KEY,
    student_id INT REFERENCES students(student_id),
    course_name VARCHAR(100) NOT NULL
);
```

This relationship helps us connect students with their courses without repeating all student information in every course record.

## 10. SQL JOIN operations

JOIN operations combine related information from multiple tables.

### INNER JOIN

Returns records with matching values in both tables.

```sql
SELECT students.name, courses.course_name
FROM students
INNER JOIN courses
ON students.student_id = courses.student_id;
```

### LEFT JOIN

Returns every record from the left table, including records without a matching row in the right table.

```sql
SELECT students.name, courses.course_name
FROM students
LEFT JOIN courses
ON students.student_id = courses.student_id;
```

Other useful JOIN types include RIGHT JOIN and FULL OUTER JOIN.

## 11. Understanding indexes

An index helps PostgreSQL locate records without necessarily scanning every row in a table.

For example:

```sql
CREATE INDEX idx_student_email
ON students(email);
```

This can improve queries that frequently search by email:

```sql
SELECT *
FROM students
WHERE email = 'arjun@example.com';
```

However, indexes also consume storage and introduce additional work during inserts, updates, and deletes.

Indexes should be created based on actual query patterns rather than on every column.

## 12. Transactions and ACID properties

A transaction is a group of database operations treated as a single logical unit.

Consider a bank transfer:

1. Money is deducted from one account.
2. Money is added to another account.

Both operations should succeed together. If one fails, the transaction should be rolled back.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
```

If something goes wrong before committing:

```sql
ROLLBACK;
```

Transactions are associated with four important ACID properties:

- Atomicity: All operations succeed or none do.
- Consistency: Transactions preserve database rules and constraints.
- Isolation: Concurrent transactions are controlled to prevent unwanted interference.
- Durability: Committed changes survive failures under the database's durability guarantees.

## 13. PostgreSQL vs MySQL

Both PostgreSQL and MySQL are popular relational databases.

| Feature | PostgreSQL | MySQL |
|---|---|---|
| Type | Relational database | Relational database |
| SQL support | Advanced SQL features | Broad SQL support |
| Extensibility | Highly extensible | Extensible |
| JSON support | JSON and JSONB | JSON |
| Transactions | Supported | Supported with transactional engines such as InnoDB |
| Common use | Complex applications and data-intensive systems | Web applications and general-purpose databases |

Neither is automatically the best choice for every project. The application's requirements matter more than popularity.

## 14. Where is PostgreSQL used?

PostgreSQL can be used in:

- Banking and financial applications.
- E-commerce platforms.
- University management systems.
- Backend services and REST APIs.
- SaaS applications.
- Data-intensive applications.
- Geospatial applications through PostGIS.

## 15. Practical experiment

Build a small college database.

Your tasks:

1. Create a database named `college`.
2. Create a `students` table.
3. Create a `courses` table.
4. Insert at least five students.
5. Insert multiple courses for different students.
6. Use SELECT, WHERE, ORDER BY, and LIMIT.
7. Perform an INNER JOIN.
8. Create an index on the email column.
9. Test a transaction using BEGIN, COMMIT, and ROLLBACK.

Try to understand what each query does instead of blindly copying it.

## 16. Questions to test your understanding

1. What makes PostgreSQL a relational database?
2. What is the difference between a primary key and a foreign key?
3. Why do we use constraints?
4. What is the difference between INNER JOIN and LEFT JOIN?
5. How does an index improve query performance?
6. Why are transactions important in banking applications?
7. What are the four ACID properties?
8. Why should we avoid creating unnecessary indexes?

## 17. Final thoughts

PostgreSQL is more than a place to store information. It provides mechanisms to maintain data integrity, handle concurrent operations, and retrieve information efficiently.

Understanding databases is an important part of backend engineering because almost every serious application needs reliable data management.

Learning SQL is useful, but understanding how databases organize, protect, and retrieve information is what makes that knowledge valuable.
