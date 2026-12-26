**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter 7: Structured Query Language (SQL)

## 1. Introduction to SQL

**SQL (Structured Query Language)** is a standard language used to create, manage, manipulate and retrieve data from relational databases.

SQL is used to communicate with a Relational Database Management System (RDBMS).

Examples of RDBMS:
- MySQL
- Oracle Database
- PostgreSQL
- Microsoft SQL Server
- SQLite

### Features of SQL

1. Used to create database structures.
2. Used to insert, update and delete records.
3. Used to retrieve data from tables.
4. Supports constraints to maintain data integrity.
5. Supports joins to combine data from multiple tables.
6. Supports views, triggers and stored procedures.
7. Supports transaction management.
8. Supports user access control.

### Example

```sql
SELECT * FROM Student;
```

This query retrieves all columns and rows from the Student table.

---

## 2. Classification of SQL Commands

SQL commands are commonly classified into five categories:

1. DDL – Data Definition Language
2. DML – Data Manipulation Language
3. DQL – Data Query Language
4. DCL – Data Control Language
5. TCL – Transaction Control Language

### SQL Command Classification

| Category | Full Form | Purpose | Commands |
|---|---|---|---|
| DDL | Data Definition Language | Defines database structure | CREATE, ALTER, DROP, TRUNCATE |
| DML | Data Manipulation Language | Modifies table data | INSERT, UPDATE, DELETE |
| DQL | Data Query Language | Retrieves data | SELECT |
| DCL | Data Control Language | Controls permissions | GRANT, REVOKE |
| TCL | Transaction Control Language | Manages transactions | COMMIT, ROLLBACK, SAVEPOINT |

**Important Exam Point:** Some textbooks classify SELECT under DML, while many modern teaching materials treat it separately as DQL.

---

## 3. Data Definition Language (DDL)

**DDL** is used to define, modify and remove database structures such as tables, schemas and indexes.

Important DDL commands:

1. CREATE
2. ALTER
3. DROP
4. TRUNCATE
5. RENAME

### A. CREATE Command

CREATE is used to create database objects such as databases and tables.

**Syntax:**

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype
);
```

**Example:**

```sql
CREATE TABLE Student (
    Roll_No INT,
    Name VARCHAR(50),
    City VARCHAR(30),
    Marks INT
);
```

This creates a table named Student.

### B. ALTER Command

ALTER is used to modify the structure of an existing table.

**Add a Column:**

```sql
ALTER TABLE Student
ADD Email VARCHAR(100);
```

**Modify a Column:**

Syntax varies by DBMS.

Example in MySQL:

```sql
ALTER TABLE Student
MODIFY Name VARCHAR(100);
```

**Drop a Column:**

```sql
ALTER TABLE Student
DROP COLUMN Email;
```

### C. DROP Command

DROP permanently removes a database object, such as a table.

```sql
DROP TABLE Student;
```

It removes the table structure and its stored data.

### D. TRUNCATE Command

TRUNCATE removes all rows from a table while retaining the table structure.

```sql
TRUNCATE TABLE Student;
```

### E. RENAME Command

RENAME changes the name of a database object.

Example in MySQL:

```sql
RENAME TABLE Student TO Students;
```

**Note:** Exact syntax for renaming objects differs across DBMS products.

---

## 4. DELETE vs TRUNCATE vs DROP

This is a very important comparison for competitive examinations.

| Basis | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Category | DML | DDL | DDL |
| Purpose | Deletes selected or all rows | Removes all rows | Removes table itself |
| WHERE clause | Supported | Not supported | Not supported |
| Table structure | Retained | Retained | Removed |
| Row-level filtering | Yes | No | No |
| Rollback | Depends on transaction and DBMS | Depends on DBMS | Depends on DBMS |
| Identity reset | Usually not automatically | Often resets, DBMS-dependent | Object removed |

### Examples

**DELETE:**

```sql
DELETE FROM Student
WHERE Roll_No = 101;
```

Deletes only the record whose Roll_No is 101.

**TRUNCATE:**

```sql
TRUNCATE TABLE Student;
```

Removes all records from the table.

**DROP:**

```sql
DROP TABLE Student;
```

Removes the entire table.

**Remember:**
- DELETE = Remove rows.
- TRUNCATE = Remove all rows.
- DROP = Remove table structure and data.

---

## 5. Data Manipulation Language (DML)

DML is used to insert, modify and delete data stored in database tables.

Main DML commands:

1. INSERT
2. UPDATE
3. DELETE

### A. INSERT Command

INSERT is used to add new records to a table.

**Syntax:**

```sql
INSERT INTO table_name
VALUES (value1, value2, value3);
```

**Example:**

```sql
INSERT INTO Student
VALUES (101, 'Amit', 'Patna', 85);
```

### Insert Specific Columns

```sql
INSERT INTO Student (Roll_No, Name, Marks)
VALUES (102, 'Rahul', 90);
```

Columns not specified must allow NULL or have a suitable default value.

### Insert Multiple Rows

```sql
INSERT INTO Student
VALUES
(103, 'Neha', 'Ranchi', 92),
(104, 'Ravi', 'Patna', 75);
```

### B. UPDATE Command

UPDATE modifies existing records.

**Syntax:**

```sql
UPDATE table_name
SET column_name = value
WHERE condition;
```

**Example:**

```sql
UPDATE Student
SET Marks = 95
WHERE Roll_No = 101;
```

This updates the marks of the student with Roll_No 101.

**Important:** If the WHERE clause is omitted, all rows may be updated.

### C. DELETE Command

DELETE removes records from a table.

```sql
DELETE FROM Student
WHERE Roll_No = 102;
```

**Important:** If WHERE is omitted, all rows are deleted, but the table structure remains.

---

## 6. SELECT Statement

SELECT is used to retrieve data from one or more tables.

### Basic Syntax

```sql
SELECT column1, column2
FROM table_name;
```

### Select All Columns

```sql
SELECT *
FROM Student;
```

### Select Specific Columns

```sql
SELECT Name, Marks
FROM Student;
```

### DISTINCT Keyword

DISTINCT eliminates duplicate rows from the query result.

```sql
SELECT DISTINCT City
FROM Student;
```

It returns each distinct city only once.

### SELECT with Arithmetic Expressions

```sql
SELECT Name, Marks + 5 AS Updated_Marks
FROM Student;
```

The AS keyword gives an alias to a result column.

### Important Points

- SELECT retrieves data.
- FROM specifies the source table.
- DISTINCT removes duplicate result rows.
- AS provides an alias.
- `*` represents all columns.

---

## 7. WHERE Clause

WHERE is used to filter records according to a specified condition.

### Syntax

```sql
SELECT *
FROM Student
WHERE condition;
```

### Example

```sql
SELECT *
FROM Student
WHERE Marks > 80;
```

Returns students whose marks are greater than 80.

### Comparison Operators

| Operator | Meaning |
|---|---|
| = | Equal to |
| <> or != | Not equal to |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |

### Logical Operators

| Operator | Meaning |
|---|---|
| AND | All conditions must be true |
| OR | At least one condition must be true |
| NOT | Negates a condition |

### Example: AND

```sql
SELECT *
FROM Student
WHERE Marks > 80 AND City = 'Patna';
```

### Example: OR

```sql
SELECT *
FROM Student
WHERE City = 'Patna' OR City = 'Delhi';
```

### Example: NOT

```sql
SELECT *
FROM Student
WHERE NOT City = 'Patna';
```

---

## 8. Special Operators in SQL

### A. BETWEEN

BETWEEN checks whether a value lies within a specified range.

```sql
SELECT *
FROM Student
WHERE Marks BETWEEN 70 AND 90;
```

BETWEEN includes both boundary values.

It is equivalent to:

```sql
Marks >= 70 AND Marks <= 90
```

### B. IN

IN checks whether a value matches any value in a given list.

```sql
SELECT *
FROM Student
WHERE City IN ('Patna', 'Delhi', 'Ranchi');
```

### C. NOT IN

```sql
SELECT *
FROM Student
WHERE City NOT IN ('Patna', 'Delhi');
```

### D. LIKE

LIKE is used for pattern matching.

Wildcards:

| Wildcard | Meaning |
|---|---|
| % | Zero or more characters |
| _ | Exactly one character |

**Examples:**

Names starting with A:

```sql
SELECT *
FROM Student
WHERE Name LIKE 'A%';
```

Names ending with a:

```sql
SELECT *
FROM Student
WHERE Name LIKE '%a';
```

Names containing `mit`:

```sql
SELECT *
FROM Student
WHERE Name LIKE '%mit%';
```

Names having exactly four characters:

```sql
SELECT *
FROM Student
WHERE Name LIKE '____';
```

### E. IS NULL

IS NULL checks whether a column contains a NULL value.

```sql
SELECT *
FROM Student
WHERE City IS NULL;
```

### F. IS NOT NULL

```sql
SELECT *
FROM Student
WHERE City IS NOT NULL;
```

**Important Exam Point:** Use IS NULL instead of `= NULL`.

---

## 9. ORDER BY Clause

ORDER BY is used to sort query results.

### Ascending Order

```sql
SELECT *
FROM Student
ORDER BY Marks ASC;
```

ASC means ascending order.

### Descending Order

```sql
SELECT *
FROM Student
ORDER BY Marks DESC;
```

DESC means descending order.

### Multiple Column Sorting

```sql
SELECT *
FROM Student
ORDER BY City ASC, Marks DESC;
```

First, records are sorted by City in ascending order. Within each city, they are sorted by Marks in descending order.

**Important Points:**
- ASC is the default sorting order in standard SQL.
- DESC sorts in descending order.
- ORDER BY is generally written at the end of a SELECT query, after HAVING.

---

## 10. Set Operations in SQL

Set operations combine the results of two or more SELECT statements.

Important set operators:

1. UNION
2. UNION ALL
3. INTERSECT
4. EXCEPT / MINUS

### Conditions

For set operations:
1. Each SELECT must return the same number of columns.
2. Corresponding columns must have compatible data types.
3. Columns must appear in corresponding positions.

### A. UNION

UNION combines results and removes duplicate rows.

```sql
SELECT City FROM Student
UNION
SELECT City FROM Teacher;
```

### B. UNION ALL

UNION ALL combines results without removing duplicates.

```sql
SELECT City FROM Student
UNION ALL
SELECT City FROM Teacher;
```

### C. INTERSECT

INTERSECT returns rows common to both query results.

```sql
SELECT City FROM Student
INTERSECT
SELECT City FROM Teacher;
```

### D. EXCEPT / MINUS

Returns rows present in the first query result but absent from the second.

```sql
SELECT City FROM Student
EXCEPT
SELECT City FROM Teacher;
```

Oracle traditionally uses MINUS instead of EXCEPT.

### Set Operators Comparison

| Operator | Function | Duplicate Handling |
|---|---|---|
| UNION | Combines results | Removes duplicates |
| UNION ALL | Combines results | Keeps duplicates |
| INTERSECT | Common rows | Removes duplicates |
| EXCEPT / MINUS | Rows in first result only | Removes duplicates |

**Important:** Availability and exact syntax of set operators depend on the DBMS.

---

## 11. Cartesian Product in SQL

Cartesian Product combines every row of one table with every row of another table.

It can be performed using CROSS JOIN.

### Syntax

```sql
SELECT *
FROM Student
CROSS JOIN Course;
```

### Example

Student:

| Student_ID | Name |
|---|---|
| 1 | Amit |
| 2 | Rahul |

Course:

| Course_ID | Course |
|---|---|
| 101 | DBMS |
| 102 | OS |
| 103 | CN |

Result:

| Student_ID | Name | Course_ID | Course |
|---|---|---|---|
| 1 | Amit | 101 | DBMS |
| 1 | Amit | 102 | OS |
| 1 | Amit | 103 | CN |
| 2 | Rahul | 101 | DBMS |
| 2 | Rahul | 102 | OS |
| 2 | Rahul | 103 | CN |

### Formula

If:
- Table A has m rows.
- Table B has n rows.

Then:

```text
Number of rows = m × n
```

Here:

```text
2 × 3 = 6 rows
```

---

## 12. SQL Joins

A JOIN combines rows from two or more tables using a related column or join condition.

Consider the following tables.

### Employee Table

| Emp_ID | Name | Dept_ID |
|---|---|---|
| 1 | Amit | 10 |
| 2 | Rahul | 20 |
| 3 | Neha | 30 |
| 4 | Ravi | 10 |

### Department Table

| Dept_ID | Dept_Name |
|---|---|
| 10 | HR |
| 20 | IT |
| 40 | Sales |

### A. INNER JOIN

Returns only matching rows from both tables.

```sql
SELECT Employee.Name, Department.Dept_Name
FROM Employee
INNER JOIN Department
ON Employee.Dept_ID = Department.Dept_ID;
```

Result:

| Name | Dept_Name |
|---|---|
| Amit | HR |
| Rahul | IT |
| Ravi | HR |

Neha is excluded because Dept_ID 30 does not exist in Department.

### B. LEFT JOIN

Returns all rows from the left table and matching rows from the right table.

```sql
SELECT Employee.Name, Department.Dept_Name
FROM Employee
LEFT JOIN Department
ON Employee.Dept_ID = Department.Dept_ID;
```

Result:

| Name | Dept_Name |
|---|---|
| Amit | HR |
| Rahul | IT |
| Neha | NULL |
| Ravi | HR |

### C. RIGHT JOIN

Returns all rows from the right table and matching rows from the left table.

```sql
SELECT Employee.Name, Department.Dept_Name
FROM Employee
RIGHT JOIN Department
ON Employee.Dept_ID = Department.Dept_ID;
```

Result:

| Name | Dept_Name |
|---|---|
| Amit | HR |
| Rahul | IT |
| Ravi | HR |
| NULL | Sales |

### D. FULL OUTER JOIN

Returns all matching and non-matching rows from both tables.

```sql
SELECT Employee.Name, Department.Dept_Name
FROM Employee
FULL OUTER JOIN Department
ON Employee.Dept_ID = Department.Dept_ID;
```

Result:

| Name | Dept_Name |
|---|---|
| Amit | HR |
| Rahul | IT |
| Neha | NULL |
| Ravi | HR |
| NULL | Sales |

Some DBMS products do not directly support FULL OUTER JOIN.

### E. CROSS JOIN

Returns the Cartesian Product of both tables.

```sql
SELECT *
FROM Employee
CROSS JOIN Department;
```

### F. SELF JOIN

A Self Join joins a table with itself.

Example: Employee table containing Manager_ID.

| Emp_ID | Name | Manager_ID |
|---|---|---|
| 1 | Amit | NULL |
| 2 | Rahul | 1 |
| 3 | Neha | 1 |

Query:

```sql
SELECT E.Name AS Employee,
       M.Name AS Manager
FROM Employee E
LEFT JOIN Employee M
ON E.Manager_ID = M.Emp_ID;
```

Result:

| Employee | Manager |
|---|---|
| Amit | NULL |
| Rahul | Amit |
| Neha | Amit |

### Join Summary

| Join | Result |
|---|---|
| INNER JOIN | Matching rows |
| LEFT JOIN | All left rows and matching right rows |
| RIGHT JOIN | All right rows and matching left rows |
| FULL OUTER JOIN | All rows from both tables |
| CROSS JOIN | Cartesian Product |
| SELF JOIN | A table joined with itself |

---

## 13. Natural Join

Natural Join automatically joins tables using columns with the same name and compatible data types.

### Syntax

```sql
SELECT *
FROM Employee
NATURAL JOIN Department;
```

If both tables contain a common column named Dept_ID, the DBMS uses that column for matching.

### Characteristics

1. Uses common column names.
2. Performs equality matching.
3. Does not require an explicit ON condition.
4. Displays the common join column only once in the result.
5. Can produce unexpected results if tables have unintended common column names.

**Important:** Natural Join is not supported in exactly the same way by every DBMS.

---

## 14. Alias and Rename in SQL

An alias is a temporary alternative name assigned to a table or column.

The AS keyword is commonly used to define aliases.

### Column Alias

```sql
SELECT Name AS Student_Name
FROM Student;
```

### Table Alias

```sql
SELECT S.Name
FROM Student AS S;
```

### Multiple Table Aliases

```sql
SELECT E.Name, D.Dept_Name
FROM Employee E
JOIN Department D
ON E.Dept_ID = D.Dept_ID;
```

**Important Point:** An alias generally exists only for the duration of the query. It does not permanently rename the table or column.

---

## 15. Aggregate Functions

Aggregate functions perform calculations on a group of rows and return a single result.

Important aggregate functions:

1. COUNT()
2. SUM()
3. AVG()
4. MIN()
5. MAX()

### A. COUNT()

Returns the number of rows or non-NULL values, depending on the argument.

```sql
SELECT COUNT(*)
FROM Student;
```

Counts all rows.

```sql
SELECT COUNT(City)
FROM Student;
```

Counts non-NULL values in City.

```sql
SELECT COUNT(DISTINCT City)
FROM Student;
```

Counts distinct non-NULL city values.

### B. SUM()

Returns the sum of numeric values.

```sql
SELECT SUM(Marks)
FROM Student;
```

### C. AVG()

Returns the average of non-NULL numeric values.

```sql
SELECT AVG(Marks)
FROM Student;
```

### D. MIN()

Returns the minimum value.

```sql
SELECT MIN(Marks)
FROM Student;
```

### E. MAX()

Returns the maximum value.

```sql
SELECT MAX(Marks)
FROM Student;
```

### Aggregate Functions Summary

| Function | Purpose |
|---|---|
| COUNT() | Counts rows or non-NULL values |
| SUM() | Calculates total |
| AVG() | Calculates average |
| MIN() | Finds minimum |
| MAX() | Finds maximum |

**Important Exam Point:** Except COUNT(*), aggregate functions generally ignore NULL values.

---

## 16. String Functions

String functions are used to manipulate character data.

Common SQL string functions:

| Function | Purpose |
|---|---|
| UPPER() | Converts text to uppercase |
| LOWER() | Converts text to lowercase |
| LENGTH() | Returns string length in supported systems |
| CHAR_LENGTH() | Returns number of characters |
| CONCAT() | Joins strings |
| SUBSTRING() | Extracts part of a string |
| TRIM() | Removes leading and trailing spaces |
| LTRIM() | Removes leading spaces |
| RTRIM() | Removes trailing spaces |
| REPLACE() | Replaces part of a string |

### Examples

**UPPER():**

```sql
SELECT UPPER('dheeraj');
```

Output:

```text
DHEERAJ
```

**LOWER():**

```sql
SELECT LOWER('DATABASE');
```

Output:

```text
database
```

**LENGTH():**

```sql
SELECT LENGTH('DATABASE');
```

Output:

```text
8
```

**CONCAT():**

```sql
SELECT CONCAT('The Dheeraj', ' Academy');
```

Output:

```text
The Dheeraj Academy
```

**SUBSTRING():**

```sql
SELECT SUBSTRING('DATABASE', 1, 4);
```

In systems using one-based substring positions, output:

```text
DATA
```

**REPLACE():**

```sql
SELECT REPLACE('DATABASE', 'DATA', 'SQL');
```

Output:

```text
SQLBASE
```

**Note:** String function names, argument order and exact behavior may vary across DBMS products.

---

## 17. GROUP BY Clause

GROUP BY is used to group rows having the same values in one or more columns.

It is commonly used with aggregate functions.

### Syntax

```sql
SELECT column_name, aggregate_function()
FROM table_name
GROUP BY column_name;
```

### Example

Student table:

| Name | City | Marks |
|---|---|---|
| Amit | Patna | 80 |
| Rahul | Delhi | 70 |
| Neha | Patna | 90 |
| Ravi | Delhi | 85 |

Query:

```sql
SELECT City, AVG(Marks)
FROM Student
GROUP BY City;
```

Result:

| City | AVG(Marks) |
|---|---|
| Patna | 85 |
| Delhi | 77.5 |

### GROUP BY with COUNT()

```sql
SELECT City, COUNT(*)
FROM Student
GROUP BY City;
```

Result:

| City | COUNT(*) |
|---|---|
| Patna | 2 |
| Delhi | 2 |

### Important Rules

1. GROUP BY creates groups of rows.
2. Aggregate functions are commonly used with GROUP BY.
3. In standard SQL, selected non-aggregated columns generally must appear in GROUP BY.
4. GROUP BY can contain multiple columns.

### Multiple Column GROUP BY

```sql
SELECT City, Gender, COUNT(*)
FROM Student
GROUP BY City, Gender;
```

---

## 18. HAVING Clause

HAVING is used to filter groups created by GROUP BY.

### Example

Find cities having an average mark greater than 80.

```sql
SELECT City, AVG(Marks)
FROM Student
GROUP BY City
HAVING AVG(Marks) > 80;
```

### WHERE vs HAVING

| Basis | WHERE | HAVING |
|---|---|---|
| Purpose | Filters rows | Filters groups |
| Applied | Before grouping | After grouping |
| Aggregate functions | Generally not used directly in WHERE | Commonly used |
| GROUP BY | Can be used without GROUP BY | Commonly used with GROUP BY |

### Example Using Both

```sql
SELECT City, AVG(Marks)
FROM Student
WHERE Marks >= 70
GROUP BY City
HAVING AVG(Marks) > 80;
```

Working:
1. WHERE filters individual rows.
2. GROUP BY forms groups.
3. AVG calculates the average for each group.
4. HAVING filters the groups.

**Remember:**
- WHERE = Row filtering.
- HAVING = Group filtering.

---

## 19. Logical Order of SQL Query Execution

Although SQL is written using SELECT at the beginning, its logical processing order is different.

A simplified logical order is:

```text
1. FROM
2. JOIN / ON
3. WHERE
4. GROUP BY
5. HAVING
6. SELECT
7. DISTINCT
8. ORDER BY
9. LIMIT / OFFSET
```

### Important Points

1. FROM identifies the source tables.
2. JOIN combines related tables.
3. WHERE filters rows.
4. GROUP BY forms groups.
5. HAVING filters groups.
6. SELECT produces the requested columns and expressions.
7. DISTINCT removes duplicate result rows.
8. ORDER BY sorts the result.
9. LIMIT or OFFSET restricts the returned rows in DBMSs supporting this syntax.

**Exam Note:** This is a simplified logical processing order. Exact SQL processing details and supported clauses vary by DBMS.

---

## 20. Constraints in SQL

Constraints are rules applied to table columns to maintain data accuracy and integrity.

Important SQL constraints:

1. NOT NULL
2. UNIQUE
3. PRIMARY KEY
4. FOREIGN KEY
5. CHECK
6. DEFAULT

### A. NOT NULL

Ensures that a column cannot contain NULL values.

```sql
CREATE TABLE Student (
    Roll_No INT NOT NULL,
    Name VARCHAR(50) NOT NULL
);
```

### B. UNIQUE

Ensures that values in a column or combination of columns are unique.

```sql
CREATE TABLE Student (
    Email VARCHAR(100) UNIQUE
);
```

**Note:** Handling of NULL values in UNIQUE constraints varies across DBMS products.

### C. PRIMARY KEY

Uniquely identifies each row in a table.

```sql
CREATE TABLE Student (
    Roll_No INT PRIMARY KEY,
    Name VARCHAR(50)
);
```

Characteristics:
- Must be unique.
- Cannot contain NULL.
- A table has only one primary key constraint.
- A primary key can contain multiple columns (composite primary key).

### D. FOREIGN KEY

A Foreign Key establishes a relationship between two tables.

```sql
CREATE TABLE Department (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(50)
);
```

```sql
CREATE TABLE Employee (
    Emp_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Dept_ID INT,
    FOREIGN KEY (Dept_ID)
        REFERENCES Department(Dept_ID)
);
```

It maintains referential integrity.

### E. CHECK

Ensures that values satisfy a specified condition.

```sql
CREATE TABLE Student (
    Roll_No INT PRIMARY KEY,
    Marks INT CHECK (Marks BETWEEN 0 AND 100)
);
```

### F. DEFAULT

Assigns a default value when no value is provided for the column.

```sql
CREATE TABLE Student (
    Roll_No INT PRIMARY KEY,
    City VARCHAR(30) DEFAULT 'Patna'
);
```

### Constraints Summary

| Constraint | Purpose |
|---|---|
| NOT NULL | Prevents NULL values |
| UNIQUE | Ensures uniqueness |
| PRIMARY KEY | Uniquely identifies rows |
| FOREIGN KEY | Maintains referential integrity |
| CHECK | Validates a condition |
| DEFAULT | Provides a default value |

---

## 21. Primary Key vs Unique Key vs Foreign Key

| Basis | Primary Key | Unique Key | Foreign Key |
|---|---|---|---|
| Purpose | Identifies a row | Enforces uniqueness | References another key |
| Duplicate values | Not allowed | Not allowed | Allowed unless restricted |
| NULL | Not allowed | DBMS-dependent | May be allowed |
| Number per table | One primary key constraint | Multiple possible | Multiple possible |
| Referential integrity | Can be referenced | Can be referenced in many DBMSs | Enforces a reference |

**Important:** A composite primary key consists of two or more columns that together uniquely identify a row.

---

## 22. Subqueries

A **Subquery** is a query written inside another SQL query.

It is also called an inner query or nested query.

### Example

Find students who scored more than the average marks.

```sql
SELECT *
FROM Student
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Student
);
```

The inner query calculates average marks. The outer query retrieves students whose marks are greater than that average.

### Types of Subqueries

1. Single-row Subquery.
2. Multiple-row Subquery.
3. Multiple-column Subquery.
4. Scalar Subquery.
5. Correlated Subquery.
6. Non-correlated Subquery.

### A. Single-Row Subquery

Returns one row.

```sql
SELECT *
FROM Student
WHERE Marks = (
    SELECT MAX(Marks)
    FROM Student
);
```

### B. Multiple-Row Subquery

Returns multiple rows.

```sql
SELECT *
FROM Student
WHERE City IN (
    SELECT City
    FROM Teacher
);
```

### C. Correlated Subquery

A correlated subquery depends on values from the outer query.

Example: Find employees earning more than the average salary of their own department.

```sql
SELECT E1.*
FROM Employee E1
WHERE E1.Salary > (
    SELECT AVG(E2.Salary)
    FROM Employee E2
    WHERE E2.Dept_ID = E1.Dept_ID
);
```

The inner query refers to E1.Dept_ID from the outer query.

### D. Non-Correlated Subquery

A non-correlated subquery can execute independently of the outer query.

```sql
SELECT *
FROM Student
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Student
);
```

### Correlated vs Non-Correlated Subquery

| Basis | Correlated | Non-Correlated |
|---|---|---|
| Dependency | Depends on outer query | Independent of outer query |
| Execution concept | Evaluated with reference to outer rows | Can be evaluated independently |
| Outer query reference | Present | Not required |
| Complexity | Often more complex | Usually simpler |

---

## 23. Operators Used with Subqueries

### A. IN

Checks whether a value is present in a subquery result.

```sql
SELECT *
FROM Student
WHERE City IN (
    SELECT City FROM Teacher
);
```

### B. EXISTS

EXISTS returns TRUE if the subquery returns at least one row.

```sql
SELECT *
FROM Department D
WHERE EXISTS (
    SELECT 1
    FROM Employee E
    WHERE E.Dept_ID = D.Dept_ID
);
```

### C. NOT EXISTS

Returns TRUE if the subquery returns no rows.

```sql
SELECT *
FROM Department D
WHERE NOT EXISTS (
    SELECT 1
    FROM Employee E
    WHERE E.Dept_ID = D.Dept_ID
);
```

### D. ANY

ANY compares a value with at least one value returned by a subquery.

```sql
SELECT *
FROM Student
WHERE Marks > ANY (
    SELECT Marks
    FROM Student
    WHERE City = 'Patna'
);
```

For the `>` operator, the condition is true if Marks is greater than at least one value returned by the subquery.

### E. ALL

ALL compares a value with every value returned by a subquery.

```sql
SELECT *
FROM Student
WHERE Marks > ALL (
    SELECT Marks
    FROM Student
    WHERE City = 'Patna'
);
```

The condition is true if Marks is greater than every value returned by the subquery.

### ANY vs ALL

| Operator | Meaning |
|---|---|
| ANY | Condition must be true for at least one value |
| ALL | Condition must be true for every value |
| EXISTS | At least one row exists |
| NOT EXISTS | No row exists |

**Important Exam Point:**
- `> ANY` means greater than at least one value.
- `> ALL` means greater than every value.
- `= ANY` is equivalent to IN in the usual comparison context.

---

## 24. Views in SQL

A **View** is a virtual table based on the result of an SQL query.

A view generally stores the query definition rather than storing a separate copy of the underlying data.

### Creating a View

```sql
CREATE VIEW Student_View AS
SELECT Roll_No, Name, Marks
FROM Student;
```

### Using a View

```sql
SELECT *
FROM Student_View;
```

### Creating a View with WHERE

```sql
CREATE VIEW High_Scorers AS
SELECT Roll_No, Name, Marks
FROM Student
WHERE Marks > 80;
```

### Dropping a View

```sql
DROP VIEW Student_View;
```

### Advantages of Views

1. Simplifies complex queries.
2. Provides data abstraction.
3. Can restrict access to selected columns or rows.
4. Improves logical data independence.
5. Provides a customized presentation of data.

### Types of Views

**1. Simple View**

- Generally based on one table.
- Usually does not contain grouping or aggregate functions.
- May be updatable if it satisfies the DBMS rules.

**2. Complex View**

- May be based on multiple tables.
- May contain joins, grouping or aggregate functions.
- Often has restrictions on updates.

**3. Materialized View**

- Stores the result of a query physically.
- Needs refreshing when underlying data changes, depending on the refresh strategy.
- Can improve performance for repeated complex queries.

### View vs Materialized View

| Basis | View | Materialized View |
|---|---|---|
| Storage | Generally stores query definition | Stores query result |
| Data retrieval | Usually executes the defining query | Reads stored result |
| Refresh | Reflects underlying data according to query execution | May require refresh |
| Storage space | Usually minimal additional storage | Requires additional storage |

---

## 25. Triggers in SQL

A **Trigger** is a database object that automatically executes in response to specified database events.

Triggers are commonly associated with INSERT, UPDATE and DELETE operations.

### Types of Triggers

Based on timing:

1. BEFORE Trigger.
2. AFTER Trigger.
3. INSTEAD OF Trigger.

Based on execution level:

1. Row-Level Trigger.
2. Statement-Level Trigger.

### Example: Trigger

The following is a MySQL-style example.

```sql
CREATE TRIGGER before_student_insert
BEFORE INSERT ON Student
FOR EACH ROW
SET NEW.Name = UPPER(NEW.Name);
```

This trigger converts the inserted student name to uppercase before insertion.

### Important Trigger Concepts

| Term | Meaning |
|---|---|
| BEFORE | Executes before the triggering operation |
| AFTER | Executes after the triggering operation |
| INSTEAD OF | Executes in place of the triggering operation, where supported |
| Row-Level | Executes for each affected row |
| Statement-Level | Executes once for the triggering statement |

### Uses of Triggers

1. Auditing database changes.
2. Maintaining additional records.
3. Enforcing complex business rules.
4. Automatically updating related data.
5. Recording changes in log tables.

**Important:** Trigger syntax and supported trigger types differ across DBMS products.

---

## 26. Stored Procedures

A **Stored Procedure** is a named collection of SQL statements stored in the database and executed when called.

### Advantages

1. Code reusability.
2. Reduces repeated SQL code.
3. Centralizes business logic.
4. Can reduce network communication.
5. Helps control access to database operations.

### Example: MySQL Stored Procedure

```sql
DELIMITER //

CREATE PROCEDURE GetStudents()
BEGIN
    SELECT * FROM Student;
END //

DELIMITER ;
```

### Calling a Stored Procedure

```sql
CALL GetStudents();
```

### Procedure with Parameter

```sql
DELIMITER //

CREATE PROCEDURE GetStudentByRoll(IN p_roll INT)
BEGIN
    SELECT *
    FROM Student
    WHERE Roll_No = p_roll;
END //

DELIMITER ;
```

Calling:

```sql
CALL GetStudentByRoll(101);
```

### Types of Parameters

| Parameter | Purpose |
|---|---|
| IN | Passes a value into the procedure |
| OUT | Returns a value from the procedure |
| INOUT | Passes a value in and returns a modified value |

**Note:** Parameter syntax and procedure creation differ across database systems.

---

## 27. Stored Procedure vs Trigger

| Basis | Stored Procedure | Trigger |
|---|---|---|
| Execution | Explicitly called or invoked | Automatically triggered by an event |
| Parameters | Can accept parameters | Generally does not accept ordinary procedure-style parameters |
| Purpose | Performs reusable database operations | Responds automatically to database events |
| Invocation | CALL or DBMS-specific syntax | INSERT, UPDATE, DELETE or other supported event |
| Control | User or application invokes it | Database event invokes it |

---

## 28. Embedded SQL

**Embedded SQL** refers to SQL statements written inside a host programming language such as C, C++ or Java.

The host language controls the application, while SQL interacts with the database.

### Example

```c
EXEC SQL SELECT Name
INTO :student_name
FROM Student
WHERE Roll_No = 101;
```

Here:
- EXEC SQL indicates an embedded SQL statement in an appropriate embedded SQL environment.
- `student_name` is a host-language variable.
- The SQL statement retrieves the student's name.

### Characteristics

1. SQL is embedded within a host language.
2. Host variables are used to exchange values.
3. A precompiler or suitable database interface may process embedded SQL.
4. It allows application programs to interact with databases.

---

## 29. Dynamic SQL

**Dynamic SQL** refers to SQL statements constructed and executed at runtime.

It is useful when the exact query is not known until the program is running.

### Example

```sql
SET @query = 'SELECT * FROM Student';

PREPARE stmt FROM @query;

EXECUTE stmt;

DEALLOCATE PREPARE stmt;
```

This is a MySQL-style example.

### Advantages

1. Flexible query construction.
2. Useful for variable conditions.
3. Supports runtime query execution.
4. Useful in applications with changing query requirements.

### Disadvantages

1. May introduce SQL injection risks if unsafe input is concatenated.
2. Can be harder to debug.
3. May have performance overhead.
4. Requires careful query validation.

**Important Security Point:** Use parameterized queries rather than directly concatenating untrusted user input into SQL statements.

---

## 30. Embedded SQL vs Dynamic SQL

| Basis | Embedded SQL | Dynamic SQL |
|---|---|---|
| Meaning | SQL written inside a host program | SQL constructed or prepared at runtime |
| Query structure | Often known during development | May be decided at runtime |
| Flexibility | Comparatively fixed | More flexible |
| Processing | May use precompiler or database interface | Uses runtime preparation/execution |
| Purpose | Database interaction from applications | Runtime-generated database queries |

---

## 31. NULL Values in SQL

NULL represents missing, unknown or unavailable information.

It is not equivalent to:
- Zero.
- Empty string.
- Blank space.
- False.

### Example

```sql
SELECT *
FROM Student
WHERE City IS NULL;
```

### NULL and Comparisons

A comparison with NULL generally produces UNKNOWN rather than TRUE or FALSE.

Example:

```sql
SELECT *
FROM Student
WHERE City = NULL;
```

This is not the correct way to test NULL values.

Correct query:

```sql
SELECT *
FROM Student
WHERE City IS NULL;
```

### Three-Valued Logic

SQL uses three logical values:

1. TRUE
2. FALSE
3. UNKNOWN

Example:

```text
NULL = 10  → UNKNOWN
NULL <> 10 → UNKNOWN
NULL = NULL → UNKNOWN
```

### Important Point

Use IS NULL and IS NOT NULL to test NULL values.

---

## 32. SQL Comments

Comments are used to explain SQL code.

### Single-Line Comment

```sql
-- This is a single-line comment
SELECT * FROM Student;
```

### Multi-Line Comment

```sql
/*
This is a
multi-line comment
*/
SELECT * FROM Student;
```

Comments are ignored by the SQL execution engine.

---

## 33. Important SQL Clauses and Their Purpose

| Clause | Purpose |
|---|---|
| SELECT | Selects columns or expressions |
| FROM | Specifies source tables |
| WHERE | Filters rows |
| DISTINCT | Removes duplicate result rows |
| GROUP BY | Groups rows |
| HAVING | Filters groups |
| ORDER BY | Sorts results |
| LIMIT | Restricts returned rows in supported DBMSs |
| OFFSET | Skips a specified number of rows in supported DBMSs |
| JOIN | Combines related tables |
| ON | Specifies join condition |

---

## 34. Important Differences for BPSC TRE 4.0

### DDL vs DML

| DDL | DML |
|---|---|
| Defines database structure | Manipulates table data |
| CREATE | INSERT |
| ALTER | UPDATE |
| DROP | DELETE |
| TRUNCATE is commonly classified as DDL | — |

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters rows | Filters groups |
| Applied before grouping | Applied after grouping |
| Generally does not directly use aggregate functions | Commonly uses aggregate functions |

### UNION vs UNION ALL

| UNION | UNION ALL |
|---|---|
| Removes duplicates | Retains duplicates |
| May require duplicate elimination | Does not require duplicate elimination |
| Often more processing | Often less processing |

### DELETE vs TRUNCATE vs DROP

| DELETE | TRUNCATE | DROP |
|---|---|---|
| Removes rows | Removes all rows | Removes table |
| WHERE supported | WHERE not supported | WHERE not supported |
| Structure retained | Structure retained | Structure removed |

### Procedure vs Trigger

| Procedure | Trigger |
|---|---|
| Called explicitly | Executed automatically |
| Can accept parameters | Trigger event controls execution |
| Performs requested operation | Responds to a database event |

---

## 35. Important One-Liners for BPSC TRE 4.0

1. SQL stands for Structured Query Language.
2. SQL is used with relational databases.
3. DDL stands for Data Definition Language.
4. DML stands for Data Manipulation Language.
5. DQL stands for Data Query Language.
6. DCL stands for Data Control Language.
7. TCL stands for Transaction Control Language.
8. CREATE is a DDL command.
9. ALTER modifies database structure.
10. DROP removes a database object.
11. TRUNCATE removes all rows while retaining table structure.
12. INSERT adds new records.
13. UPDATE modifies existing records.
14. DELETE removes records.
15. SELECT retrieves data.
16. DISTINCT removes duplicate result rows.
17. WHERE filters individual rows.
18. BETWEEN checks an inclusive range.
19. IN checks membership in a list or subquery result.
20. LIKE performs pattern matching.
21. `%` represents zero or more characters.
22. `_` represents exactly one character.
23. IS NULL checks for NULL values.
24. ORDER BY sorts query results.
25. ASC represents ascending order.
26. DESC represents descending order.
27. UNION combines results and removes duplicates.
28. UNION ALL retains duplicates.
29. INTERSECT returns common rows.
30. EXCEPT returns rows present in the first result but not the second.
31. Oracle traditionally uses MINUS instead of EXCEPT.
32. CROSS JOIN produces a Cartesian Product.
33. INNER JOIN returns matching rows.
34. LEFT JOIN preserves all rows from the left table.
35. RIGHT JOIN preserves all rows from the right table.
36. FULL OUTER JOIN preserves rows from both tables.
37. SELF JOIN joins a table with itself.
38. NATURAL JOIN uses common column names.
39. COUNT(*) counts all rows.
40. COUNT(column) ignores NULL values in that column.
41. SUM() calculates the total of numeric values.
42. AVG() calculates the average of non-NULL numeric values.
43. MIN() returns the minimum value.
44. MAX() returns the maximum value.
45. GROUP BY creates groups of rows.
46. HAVING filters groups.
47. PRIMARY KEY uniquely identifies each row.
48. FOREIGN KEY maintains referential integrity.
49. UNIQUE enforces uniqueness.
50. NOT NULL prevents NULL values.
51. CHECK validates a condition.
52. DEFAULT provides a default value.
53. A subquery is a query inside another query.
54. A correlated subquery depends on the outer query.
55. A non-correlated subquery can execute independently.
56. EXISTS checks whether a subquery returns at least one row.
57. ANY means at least one comparison is true.
58. ALL means every comparison is true.
59. A view is a virtual table based on a query.
60. A materialized view stores query results.
61. A trigger executes automatically in response to an event.
62. A stored procedure is a named collection of SQL statements.
63. Embedded SQL places SQL inside a host programming language.
64. Dynamic SQL constructs or executes SQL at runtime.
65. SQL NULL represents missing or unknown information.
66. SQL uses TRUE, FALSE and UNKNOWN in three-valued logic.
67. SQL comments are ignored during query execution.
68. A composite key contains multiple attributes.
69. An alias provides a temporary alternative name.
70. SQL injection is a security risk caused by unsafe query construction.

---

## 36. Quick Revision Table

| Topic | Important Point |
|---|---|
| SQL | Structured Query Language |
| DDL | Database structure |
| DML | Data manipulation |
| DQL | Data retrieval |
| DCL | Access control |
| TCL | Transaction management |
| CREATE | Creates database objects |
| ALTER | Modifies structure |
| DROP | Removes database objects |
| TRUNCATE | Removes all rows |
| DELETE | Removes selected or all rows |
| SELECT | Retrieves records |
| WHERE | Filters rows |
| DISTINCT | Removes duplicate rows |
| UNION | Combines results without duplicates |
| UNION ALL | Combines results with duplicates |
| JOIN | Combines related tables |
| COUNT | Counts rows or non-NULL values |
| GROUP BY | Groups rows |
| HAVING | Filters groups |
| PRIMARY KEY | Unique row identification |
| FOREIGN KEY | Referential integrity |
| Subquery | Query inside another query |
| EXISTS | Checks existence of rows |
| View | Virtual table |
| Trigger | Automatic event-based execution |
| Procedure | Stored SQL program |
| Embedded SQL | SQL inside host language |
| Dynamic SQL | Runtime SQL execution |

---

**The Dheeraj Academy | Making Complex Concepts Simple**
