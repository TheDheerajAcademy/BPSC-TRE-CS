# Database Management System (DBMS) – Practice Set 01
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Moderate  
**Total Questions:** 20

---

### Q1. What is the full form of DBMS?

A. Data Backup Management System  
B. Database Management System  
C. Database Monitoring Software  
D. Data Building Management System  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Database Management System**

**Explanation:** DBMS stands for Database Management System. It is software used to create, store, organize, retrieve, and manage data in a database.

</details>

---

### Q2. Which of the following is a primary objective of a DBMS?

A. Data redundancy  
B. Data inconsistency  
C. Efficient data management  
D. Increasing data duplication  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Efficient data management**

**Explanation:** A DBMS provides an organized way to store, retrieve, update, and manage data efficiently. It also helps reduce unnecessary data redundancy and inconsistency.

</details>

---

### Q3. Which of the following is an example of a DBMS?

A. MySQL  
B. Oracle Database  
C. Microsoft SQL Server  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** MySQL, Oracle Database, and Microsoft SQL Server are popular database management systems used to manage structured data.

</details>

---

### Q4. Which data model represents data in the form of tables?

A. Hierarchical Model  
B. Network Model  
C. Relational Model  
D. Object-Oriented Model  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Relational Model**

**Explanation:** The relational data model represents data in the form of relations (tables), consisting of rows and columns.

</details>

---

### Q5. In a relational database, a row is also known as:

A. Attribute  
B. Tuple  
C. Domain  
D. Relation  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Tuple**

**Explanation:** A row in a relational table is called a tuple or record. It represents a single data entry.

</details>

---

### Q6. In a relational database, a column is known as:

A. Tuple  
B. Record  
C. Attribute  
D. Instance  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Attribute**

**Explanation:** A column in a relational table is called an attribute. It represents a particular property of an entity, such as Name, Age, or Roll_Number.

</details>

---

### Q7. Which key uniquely identifies each record in a table?

A. Foreign Key  
B. Primary Key  
C. Secondary Key  
D. Duplicate Key  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Primary Key**

**Explanation:** A primary key uniquely identifies every record in a table. It must contain unique values and cannot contain NULL values.

</details>

---

### Q8. Which key is used to establish a relationship between two tables?

A. Candidate Key  
B. Primary Key  
C. Foreign Key  
D. Alternate Key  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Foreign Key**

**Explanation:** A foreign key is an attribute or set of attributes in one table that references a candidate key, usually the primary key, of another or the same table. It helps maintain referential integrity.

</details>

---

### Q9. Which of the following is a property of a primary key?

A. It can contain duplicate values  
B. It can contain NULL values  
C. It uniquely identifies records  
D. It must always be a character field  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. It uniquely identifies records**

**Explanation:** A primary key must uniquely identify each row in a table. Duplicate and NULL values are not allowed in a primary key.

</details>

---

### Q10. What is a candidate key?

A. A key that can contain duplicate values  
B. A minimal superkey  
C. A key that always contains NULL values  
D. A key used only for sorting records  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A minimal superkey**

**Explanation:** A candidate key is a minimal set of attributes that uniquely identifies each tuple in a relation. A table may have multiple candidate keys, from which one is selected as the primary key.

</details>

---

### Q11. Which of the following is used to remove duplicate records from SQL query results?

A. UNIQUE  
B. DISTINCT  
C. ORDER BY  
D. GROUP BY  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. DISTINCT**

**Explanation:** The DISTINCT keyword is used with SELECT to return only distinct rows by eliminating duplicate result rows.

Example:

`SELECT DISTINCT department FROM Employee;`

</details>

---

### Q12. Which SQL command is used to retrieve data from a database?

A. INSERT  
B. UPDATE  
C. SELECT  
D. DELETE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. SELECT**

**Explanation:** The SELECT statement is used to retrieve data from one or more database tables.

Example:

`SELECT * FROM Student;`

</details>

---

### Q13. Which SQL command is used to add new records to a table?

A. INSERT  
B. ALTER  
C. DROP  
D. DELETE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. INSERT**

**Explanation:** The INSERT statement adds new rows to a table.

Example:

`INSERT INTO Student (Roll_No, Name) VALUES (101, 'Amit');`

</details>

---

### Q14. Which SQL command is used to modify existing records in a table?

A. CREATE  
B. UPDATE  
C. SELECT  
D. DROP  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. UPDATE**

**Explanation:** The UPDATE statement modifies existing records in a table. The WHERE clause is generally used to specify which records should be updated.

</details>

---

### Q15. Which SQL command is used to remove records from a table?

A. DELETE  
B. CREATE  
C. ALTER  
D. RENAME  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. DELETE**

**Explanation:** DELETE removes rows from a table. A WHERE clause can be used to delete selected rows. Without a WHERE clause, all rows may be deleted.

</details>

---

### Q16. Which SQL command belongs to Data Definition Language (DDL)?

A. INSERT  
B. UPDATE  
C. CREATE  
D. SELECT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. CREATE**

**Explanation:** CREATE is a DDL command used to create database objects such as tables, views, and databases.

</details>

---

### Q17. Which of the following SQL commands belongs to Data Manipulation Language (DML)?

A. INSERT  
B. UPDATE  
C. DELETE  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** INSERT, UPDATE, and DELETE are DML commands used to add, modify, and remove data from database tables.

</details>

---

### Q18. Which SQL clause is used to filter rows based on a condition?

A. ORDER BY  
B. WHERE  
C. GROUP BY  
D. DISTINCT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. WHERE**

**Explanation:** The WHERE clause filters records based on a specified condition.

Example:

`SELECT * FROM Student WHERE Marks > 60;`

</details>

---

### Q19. Which SQL clause is used to sort the result of a query?

A. GROUP BY  
B. WHERE  
C. ORDER BY  
D. HAVING  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. ORDER BY**

**Explanation:** ORDER BY is used to sort query results in ascending (ASC) or descending (DESC) order.

Example:

`SELECT * FROM Student ORDER BY Marks DESC;`

</details>

---

### Q20. Which of the following is NOT a type of database relationship?

A. One-to-One  
B. One-to-Many  
C. Many-to-Many  
D. One-to-None  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. One-to-None**

**Explanation:** Common relationship types in database design include One-to-One, One-to-Many, and Many-to-Many. One-to-None is not a standard relationship cardinality type.

</details>

---

## Quick Revision – Important Concepts

| Concept | Key Point |
|---|---|
| DBMS | Database Management System |
| Relational Model | Represents data in tables |
| Tuple | Row of a relation |
| Attribute | Column of a relation |
| Primary Key | Uniquely identifies records |
| Foreign Key | Establishes relationships between tables |
| Candidate Key | Minimal superkey |
| DISTINCT | Removes duplicate result rows |
| SELECT | Retrieves data |
| INSERT | Adds new records |
| UPDATE | Modifies existing records |
| DELETE | Removes records |
| CREATE | DDL command |
| INSERT, UPDATE, DELETE | DML commands |
| WHERE | Filters rows |
| ORDER BY | Sorts query results |
| One-to-One | One record relates to one record |
| One-to-Many | One record relates to multiple records |
| Many-to-Many | Multiple records relate to multiple records |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
