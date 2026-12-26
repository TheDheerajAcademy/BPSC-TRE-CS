# DBMS – Practice Set 02
## BPSC TRE 4.0 | PGT Computer Science
**Difficulty:** Easy to Moderate  
**Total Questions:** 20 MCQs

**Instructions:**
- Each question has six options (A–F).
- Select the correct option.
- Click on **Show Answer & Explanation** to check your answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. Which of the following is used to uniquely identify a record in a relational table?

A. Foreign Key  
B. Primary Key  
C. Candidate Attribute  
D. Duplicate Key  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Primary Key**

**Explanation:** A primary key uniquely identifies each record in a table. It cannot contain NULL or duplicate values.

</details>

---

### Q2. Which SQL command is used to remove all records from a table while keeping its structure?

A. DROP  
B. DELETE DATABASE  
C. TRUNCATE  
D. ALTER  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. TRUNCATE**

**Explanation:** TRUNCATE removes all rows from a table but retains the table structure. DROP removes the entire table structure.

</details>

---

### Q3. Which of the following is a property of a foreign key?

A. It must always contain unique values.  
B. It establishes a relationship between two tables.  
C. It cannot contain NULL values under any circumstances.  
D. It uniquely identifies every row in its own table.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It establishes a relationship between two tables.**

**Explanation:** A foreign key refers to a candidate key, commonly the primary key, in another or the same table. It helps maintain referential integrity.

</details>

---

### Q4. Which normal form eliminates partial functional dependency?

A. First Normal Form (1NF)  
B. Second Normal Form (2NF)  
C. Third Normal Form (3NF)  
D. Boyce-Codd Normal Form (BCNF)  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Second Normal Form (2NF)**

**Explanation:** A relation is in 2NF if it is in 1NF and every non-prime attribute is fully functionally dependent on every candidate key.

</details>

---

### Q5. Which SQL clause is used to filter groups created by GROUP BY?

A. WHERE  
B. ORDER BY  
C. HAVING  
D. DISTINCT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. HAVING**

**Explanation:** HAVING filters groups after GROUP BY. WHERE filters individual rows before grouping.

</details>

---

### Q6. Which of the following is an aggregate function in SQL?

A. COUNT()  
B. SUM()  
C. AVG()  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** COUNT(), SUM(), and AVG() are aggregate functions used to perform calculations on a set of rows.

</details>

---

### Q7. What does the SQL command COMMIT do?

A. Permanently saves the current transaction  
B. Cancels the current transaction  
C. Deletes a database  
D. Creates a new table  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Permanently saves the current transaction**

**Explanation:** COMMIT makes the changes performed by a transaction permanent in the database.

</details>

---

### Q8. Which ACID property ensures that a transaction is completed entirely or not executed at all?

A. Consistency  
B. Isolation  
C. Atomicity  
D. Durability  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Atomicity**

**Explanation:** Atomicity ensures that a transaction is treated as a single unit. Either all its operations are completed or none are applied.

</details>

---

### Q9. Which of the following is a DDL command?

A. INSERT  
B. UPDATE  
C. CREATE  
D. SELECT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. CREATE**

**Explanation:** CREATE is a Data Definition Language (DDL) command used to create database objects such as tables and databases.

</details>

---

### Q10. Which join returns only the matching rows from both tables?

A. LEFT JOIN  
B. RIGHT JOIN  
C. FULL OUTER JOIN  
D. INNER JOIN  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. INNER JOIN**

**Explanation:** INNER JOIN returns rows where the join condition is satisfied in both tables.

</details>

---

### Q11. Which of the following is used to remove duplicate rows from a SELECT query result?

A. UNIQUE  
B. DISTINCT  
C. DIFFERENT  
D. REMOVE DUPLICATE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. DISTINCT**

**Explanation:** DISTINCT eliminates duplicate rows from the result of a SELECT query.

</details>

---

### Q12. What is a candidate key?

A. An attribute that can contain only NULL values  
B. A minimal set of attributes that uniquely identifies a record  
C. A key used only for sorting records  
D. A key that always contains duplicate values  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A minimal set of attributes that uniquely identifies a record**

**Explanation:** A candidate key uniquely identifies each tuple and contains no unnecessary attribute. One candidate key is selected as the primary key.

</details>

---

### Q13. Which normal form removes transitive functional dependencies?

A. 1NF  
B. 2NF  
C. 3NF  
D. 4NF  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 3NF**

**Explanation:** Third Normal Form eliminates transitive dependencies of non-prime attributes on candidate keys, subject to the formal 3NF condition.

</details>

---

### Q14. Which SQL operator is used to search for a specified pattern?

A. BETWEEN  
B. LIKE  
C. IN  
D. EXISTS  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. LIKE**

**Explanation:** LIKE is used for pattern matching in SQL. The % wildcard represents zero or more characters, while _ represents exactly one character.

</details>

---

### Q15. Which of the following is NOT an aggregate function in SQL?

A. MAX()  
B. MIN()  
C. AVG()  
D. UPPER()  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. UPPER()**

**Explanation:** UPPER() is a string function that converts text into uppercase letters. MAX(), MIN(), and AVG() are aggregate functions.

</details>

---

### Q16. What is the main purpose of an index in a database?

A. To increase data redundancy  
B. To improve data retrieval speed  
C. To delete duplicate records  
D. To reduce the number of tables  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To improve data retrieval speed**

**Explanation:** An index helps the DBMS locate records faster. However, indexes require additional storage and can increase the cost of INSERT, UPDATE, and DELETE operations.

</details>

---

### Q17. Which command is used to undo changes made by a transaction before they are committed?

A. COMMIT  
B. SAVEPOINT  
C. ROLLBACK  
D. GRANT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. ROLLBACK**

**Explanation:** ROLLBACK undoes uncommitted changes made by the current transaction, returning the database to an earlier transaction state.

</details>

---

### Q18. Which of the following is a valid SQL constraint?

A. NOT NULL  
B. UNIQUE  
C. CHECK  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** NOT NULL, UNIQUE, and CHECK are SQL constraints used to enforce rules on table data.

</details>

---

### Q19. In an Entity-Relationship (ER) model, a weak entity is an entity that:

A. Has no attributes  
B. Cannot be uniquely identified by its own attributes alone  
C. Does not participate in any relationship  
D. Always has a primary key of its own  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Cannot be uniquely identified by its own attributes alone**

**Explanation:** A weak entity depends on an owner (strong) entity for identification. It is identified using its partial key along with the owner's key.

</details>

---

### Q20. Which SQL statement is used to modify the structure of an existing table?

A. UPDATE  
B. MODIFY DATABASE  
C. ALTER TABLE  
D. CHANGE TABLE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. ALTER TABLE**

**Explanation:** ALTER TABLE is a DDL command used to add, modify, or drop columns and constraints in an existing table.

</details>

---

## Quick Revision

| Concept | Key Point |
|---|---|
| Primary Key | Uniquely identifies each row |
| Foreign Key | Establishes relationships between tables |
| 2NF | Removes partial dependency |
| 3NF | Removes transitive dependency |
| HAVING | Filters groups |
| COMMIT | Saves transaction changes |
| ROLLBACK | Undoes uncommitted changes |
| Atomicity | All or nothing |
| INNER JOIN | Returns matching rows |
| DISTINCT | Removes duplicate result rows |
| Candidate Key | Minimal unique identifier |
| Index | Improves data retrieval speed |
| Weak Entity | Depends on an owner entity |
| ALTER TABLE | Modifies table structure |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
