# DBMS – Practice Set 03
## BPSC TRE 4.0 | PGT Computer Science

**Difficulty:** Easy to Moderate  
**Total Questions:** 20 MCQs

**Instructions:**
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check your answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. Which of the following is the smallest unit of data in a relational database table?

A. Database  
B. Table  
C. Attribute  
D. Record  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Attribute**

**Explanation:** An attribute represents a column in a relational table. It stores a particular property of an entity.

</details>

---

### Q2. A row in a relational database table is also known as:

A. Attribute  
B. Tuple  
C. Domain  
D. Schema  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Tuple**

**Explanation:** A tuple represents a single row or record in a relational database table.

</details>

---

### Q3. Which of the following represents the logical structure of a database?

A. Database Schema  
B. Database Instance  
C. Database Backup  
D. Database Transaction  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Database Schema**

**Explanation:** A database schema defines the overall logical design of a database, including tables, attributes, relationships, and constraints.

</details>

---

### Q4. Which key can contain NULL values in a relational table?

A. Primary Key  
B. Candidate Key  
C. Foreign Key  
D. All keys must contain unique values and cannot be NULL  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Foreign Key**

**Explanation:** A foreign key may contain NULL values if the column allows NULLs and no NOT NULL constraint is applied. A primary key cannot contain NULL values.

</details>

---

### Q5. Which SQL command is used to retrieve data from a database?

A. INSERT  
B. UPDATE  
C. SELECT  
D. DELETE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. SELECT**

**Explanation:** SELECT is used to retrieve records from one or more database tables.

</details>

---

### Q6. Which SQL clause is used to sort the result of a query?

A. GROUP BY  
B. ORDER BY  
C. WHERE  
D. HAVING  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. ORDER BY**

**Explanation:** ORDER BY sorts query results in ascending (ASC) or descending (DESC) order.

</details>

---

### Q7. What is the default sorting order of the ORDER BY clause in SQL?

A. Descending  
B. Random  
C. Ascending  
D. No sorting is performed  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Ascending**

**Explanation:** If ASC or DESC is not specified, ORDER BY sorts the result in ascending order by default.

</details>

---

### Q8. Which of the following is a valid relationship cardinality in an ER model?

A. One-to-One  
B. One-to-Many  
C. Many-to-Many  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** One-to-One, One-to-Many, and Many-to-Many are common relationship cardinalities in an Entity-Relationship model.

</details>

---

### Q9. Which operation of relational algebra selects rows satisfying a given condition?

A. Projection  
B. Selection  
C. Union  
D. Cartesian Product  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Selection**

**Explanation:** Selection, represented by the symbol σ (sigma), retrieves rows that satisfy a specified condition.

</details>

---

### Q10. Which relational algebra operation is used to select specific columns from a relation?

A. Selection  
B. Projection  
C. Join  
D. Difference  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Projection**

**Explanation:** Projection, represented by π (pi), selects specific attributes or columns from a relation.

</details>

---

### Q11. Which of the following is a TCL command in SQL?

A. CREATE  
B. INSERT  
C. COMMIT  
D. SELECT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. COMMIT**

**Explanation:** COMMIT is a Transaction Control Language (TCL) command used to permanently save transaction changes.

</details>

---

### Q12. Which SQL command is used to provide privileges to users?

A. GRANT  
B. REVOKE  
C. COMMIT  
D. ROLLBACK  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. GRANT**

**Explanation:** GRANT is a Data Control Language (DCL) command used to provide permissions or privileges to database users.

</details>

---

### Q13. Which SQL command is used to withdraw privileges from users?

A. GRANT  
B. REVOKE  
C. DELETE  
D. DROP  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. REVOKE**

**Explanation:** REVOKE is used to remove privileges previously granted to a database user.

</details>

---

### Q14. Which of the following is NOT a property of the ACID transaction model?

A. Atomicity  
B. Consistency  
C. Isolation  
D. Redundancy  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Redundancy**

**Explanation:** ACID stands for Atomicity, Consistency, Isolation, and Durability. Redundancy is not an ACID property.

</details>

---

### Q15. Which ACID property ensures that committed changes remain permanent even after a system failure?

A. Atomicity  
B. Consistency  
C. Isolation  
D. Durability  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Durability**

**Explanation:** Durability ensures that once a transaction is committed, its changes are preserved even if a system failure occurs.

</details>

---

### Q16. Which of the following is used to uniquely identify an entity in an ER diagram?

A. Attribute  
B. Key Attribute  
C. Relationship  
D. Weak Entity  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Key Attribute**

**Explanation:** A key attribute uniquely identifies an entity instance in an entity set.

</details>

---

### Q17. Which normal form is mainly concerned with eliminating multivalued dependencies?

A. 1NF  
B. 2NF  
C. 3NF  
D. 4NF  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. 4NF**

**Explanation:** Fourth Normal Form (4NF) eliminates non-trivial multivalued dependencies that are not based on a superkey.

</details>

---

### Q18. Which of the following SQL conditions is used to check for NULL values?

A. = NULL  
B. IS NULL  
C. == NULL  
D. EQUAL NULL  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. IS NULL**

**Explanation:** SQL uses IS NULL to check whether a column contains a NULL value. The equality operator (=) should not be used for this purpose.

</details>

---

### Q19. What is the main purpose of database normalization?

A. To increase data redundancy  
B. To reduce data redundancy and avoid anomalies  
C. To increase duplicate records  
D. To remove all relationships between tables  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To reduce data redundancy and avoid anomalies**

**Explanation:** Normalization organizes data into well-structured tables to reduce unnecessary duplication and prevent insertion, deletion, and update anomalies.

</details>

---

### Q20. Which of the following is an example of a database management system?

A. MySQL  
B. Oracle Database  
C. PostgreSQL  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** MySQL, Oracle Database, and PostgreSQL are popular relational database management systems (RDBMS).

</details>

---

## Quick Revision

| Concept | Key Point |
|---|---|
| Tuple | A row in a relational table |
| Attribute | A column in a relational table |
| Schema | Logical structure of a database |
| SELECT | Retrieves data |
| ORDER BY | Sorts query results |
| Selection (σ) | Selects rows |
| Projection (π) | Selects columns |
| TCL | Controls transactions |
| GRANT | Provides privileges |
| REVOKE | Withdraws privileges |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Durability | Preserves committed changes |
| 4NF | Eliminates non-trivial multivalued dependencies |
| IS NULL | Checks NULL values |
| Normalization | Reduces redundancy and anomalies |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
