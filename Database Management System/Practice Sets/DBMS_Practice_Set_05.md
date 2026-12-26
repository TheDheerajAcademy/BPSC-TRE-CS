# DBMS – Practice Set 05
## BPSC TRE 4.0 | PGT Computer Science

**Difficulty:** Easy to Moderate  
**Total Questions:** 20 MCQs

**Instructions:**
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check your answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. Which of the following is responsible for managing database operations?

A. Operating System  
B. Database Management System  
C. Compiler  
D. Text Editor  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Database Management System**

**Explanation:** A DBMS is software that helps users create, store, retrieve, update, and manage data efficiently.

</details>

---

### Q2. Which of the following is an example of a relational database?

A. MySQL  
B. Oracle Database  
C. PostgreSQL  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** MySQL, Oracle Database, and PostgreSQL are widely used relational database management systems.

</details>

---

### Q3. Which key is selected from a set of candidate keys to uniquely identify records in a table?

A. Foreign Key  
B. Primary Key  
C. Alternate Key  
D. Composite Attribute  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Primary Key**

**Explanation:** A primary key is one of the candidate keys selected to uniquely identify each record in a table.

</details>

---

### Q4. A key consisting of two or more attributes is called:

A. Simple Key  
B. Foreign Key  
C. Composite Key  
D. Alternate Key  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Composite Key**

**Explanation:** A composite key consists of two or more attributes that together uniquely identify a record.

</details>

---

### Q5. Which of the following SQL commands is used to add a new record to a table?

A. UPDATE  
B. INSERT  
C. ALTER  
D. DELETE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. INSERT**

**Explanation:** INSERT INTO is used to add new rows or records to an existing table.

</details>

---

### Q6. Which SQL command is used to change existing records in a table?

A. CREATE  
B. UPDATE  
C. SELECT  
D. DROP  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. UPDATE**

**Explanation:** UPDATE modifies existing records in a table. The WHERE clause can be used to specify which records should be modified.

</details>

---

### Q7. Which SQL command removes selected records from a table?

A. DROP  
B. DELETE  
C. ALTER  
D. CREATE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. DELETE**

**Explanation:** DELETE removes rows from a table. A WHERE clause can be used to delete only selected records.

</details>

---

### Q8. Which operator is used to check whether a value belongs to a specified list of values?

A. LIKE  
B. BETWEEN  
C. IN  
D. IS NULL  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. IN**

**Explanation:** The IN operator checks whether a value matches any value in a specified list or subquery result.

</details>

---

### Q9. Which SQL operator is used to check whether a value falls within a specified range?

A. IN  
B. BETWEEN  
C. LIKE  
D. EXISTS  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. BETWEEN**

**Explanation:** BETWEEN checks whether a value lies within a specified range. The range boundaries are included.

</details>

---

### Q10. Which of the following is a logical operator in SQL?

A. AND  
B. OR  
C. NOT  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** AND, OR, and NOT are logical operators used to combine or negate conditions in SQL queries.

</details>

---

### Q11. Which join returns all rows from the left table and matching rows from the right table?

A. INNER JOIN  
B. RIGHT JOIN  
C. LEFT JOIN  
D. CROSS JOIN  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. LEFT JOIN**

**Explanation:** LEFT JOIN returns all rows from the left table. If no matching row exists in the right table, NULL values are returned for the right-side columns.

</details>

---

### Q12. Which join produces the Cartesian product of two tables?

A. INNER JOIN  
B. CROSS JOIN  
C. LEFT JOIN  
D. NATURAL JOIN  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. CROSS JOIN**

**Explanation:** CROSS JOIN combines every row of the first table with every row of the second table.

</details>

---

### Q13. Which of the following is true about a view in DBMS?

A. A view is a virtual table based on a query.  
B. A view always stores a separate physical copy of all its data.  
C. A view cannot be created using a SELECT statement.  
D. A view is always a primary key.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A view is a virtual table based on a query.**

**Explanation:** A view presents data through a stored query. A conventional view generally does not store a separate copy of the underlying data.

</details>

---

### Q14. Which of the following is a type of database backup?

A. Full Backup  
B. Incremental Backup  
C. Differential Backup  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** Full, incremental, and differential backups are common database backup methods.

</details>

---

### Q15. Which technique is commonly used by DBMS to recover data after a system failure?

A. Logging  
B. Sorting  
C. Indexing  
D. Formatting  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Logging**

**Explanation:** Database logging records transaction activities. The DBMS uses logs during recovery to restore database consistency after failures.

</details>

---

### Q16. What is a deadlock in DBMS?

A. A situation where a transaction executes successfully  
B. A situation where transactions wait indefinitely for resources held by one another  
C. A process of deleting duplicate records  
D. A method of database backup  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A situation where transactions wait indefinitely for resources held by one another**

**Explanation:** Deadlock occurs when two or more transactions wait for resources held by each other, preventing them from proceeding.

</details>

---

### Q17. Which of the following is used to represent the logical design of a database?

A. Schema  
B. Instance  
C. Transaction  
D. Query Result  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Schema**

**Explanation:** A schema defines the logical structure of a database, including tables, attributes, relationships, and constraints.

</details>

---

### Q18. Which of the following is true about a database transaction?

A. It is a logical unit of work.  
B. It may contain one or more database operations.  
C. It should preserve database consistency.  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** A transaction is a logical unit of work consisting of one or more operations. It should maintain database consistency according to the defined rules.

</details>

---

### Q19. Which of the following is a common isolation level in SQL databases?

A. Read Uncommitted  
B. Read Committed  
C. Serializable  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** Read Uncommitted, Read Committed, Repeatable Read, and Serializable are standard SQL transaction isolation levels.

</details>

---

### Q20. Which of the following best describes referential integrity?

A. Ensuring that every table has at least ten records  
B. Ensuring that foreign key values correctly reference existing rows or are NULL where permitted  
C. Ensuring that all columns contain unique values  
D. Ensuring that every table has the same number of columns  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Ensuring that foreign key values correctly reference existing rows or are NULL where permitted**

**Explanation:** Referential integrity maintains valid relationships between tables by ensuring that foreign key values reference valid candidate-key values in the referenced table, subject to the database constraints.

</details>

---

## Quick Revision

| Concept | Key Point |
|---|---|
| Composite Key | Consists of two or more attributes |
| INSERT | Adds new records |
| UPDATE | Modifies existing records |
| DELETE | Removes selected records |
| IN | Checks membership in a list |
| BETWEEN | Checks a range |
| AND, OR, NOT | Logical operators |
| LEFT JOIN | Returns all left-table rows |
| CROSS JOIN | Produces Cartesian product |
| View | Virtual table based on a query |
| Backup | Full, Incremental, Differential |
| Logging | Helps in database recovery |
| Deadlock | Transactions wait for one another's resources |
| Schema | Logical database structure |
| Transaction | Logical unit of work |
| Isolation Levels | Read Uncommitted, Read Committed, Repeatable Read, Serializable |
| Referential Integrity | Maintains valid foreign-key relationships |

---

**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
