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

### Q1. Which of the following is a characteristic of a relational database?

A. Data is stored in tables.
B. Data is stored only in hierarchical form.
C. Data cannot be related between tables.
D. Each table must contain duplicate records.
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Data is stored in tables.**

**Explanation:** A relational database organizes data into tables consisting of rows and columns. Relationships can be established using keys.

</details>

---

### Q2. Which of the following is the correct order of SQL query execution in a typical SELECT statement?

A. SELECT → FROM → WHERE → GROUP BY
B. FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
C. WHERE → SELECT → FROM → ORDER BY
D. GROUP BY → FROM → SELECT → WHERE
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY**

**Explanation:** This is the typical logical processing order of a SELECT query. It differs from the written order of SQL clauses.

</details>

---

### Q3. Which SQL operator checks whether a value matches any value in a specified list?

A. BETWEEN
B. LIKE
C. IN
D. IS NULL
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. IN**

**Explanation:** The IN operator checks whether a value matches any value in a specified list or subquery result.

</details>

---

### Q4. Which SQL operator is used to check whether a value lies within a specified range?

A. IN
B. BETWEEN
C. LIKE
D. EXISTS
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. BETWEEN**

**Explanation:** BETWEEN checks whether a value falls within a specified range. It includes both boundary values.

</details>

---

### Q5. Which of the following is true about a superkey?

A. It uniquely identifies each row in a relation.
B. It may contain additional attributes that are not necessary for uniqueness.
C. Every candidate key is a superkey.
D. All of the above.
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:** A superkey uniquely identifies tuples. It may contain extra attributes, whereas a candidate key is a minimal superkey.

</details>

---

### Q6. Which of the following is a minimal superkey?

A. Foreign Key
B. Candidate Key
C. Secondary Attribute
D. Non-key Attribute
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Candidate Key**

**Explanation:** A candidate key is a minimal set of attributes that uniquely identifies each tuple in a relation.

</details>

---

### Q7. Which normal form requires that every attribute contain atomic values?

A. First Normal Form (1NF)
B. Second Normal Form (2NF)
C. Third Normal Form (3NF)
D. Fourth Normal Form (4NF)
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. First Normal Form (1NF)**

**Explanation:** 1NF requires each attribute value to be atomic, meaning that each cell contains a single value rather than a repeating group or list.

</details>

---

### Q8. Which of the following is a correct statement about a database transaction?

A. It is a logical unit of work.
B. It may contain multiple database operations.
C. It should preserve database consistency.
D. All of the above.
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:** A transaction is a logical unit of work that may contain several operations and should maintain database consistency.

</details>

---

### Q9. Which concurrency control protocol follows the rule that a transaction cannot acquire new locks after releasing any lock?

A. Two-Phase Locking (2PL)
B. Timestamp Ordering
C. Validation-Based Protocol
D. Deadlock Detection
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Two-Phase Locking (2PL)**

**Explanation:** In 2PL, a transaction has a growing phase (acquiring locks) and a shrinking phase (releasing locks). It cannot acquire new locks after releasing its first lock.

</details>

---

### Q10. Which of the following is a shared lock also known as?

A. Exclusive Lock
B. Read Lock
C. Write Lock
D. Update Lock
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Read Lock**

**Explanation:** A shared lock allows multiple transactions to read the same data item simultaneously, but prevents conflicting exclusive access.

</details>

---

### Q11. Which of the following is a common cause of deadlock in DBMS?

A. Transactions waiting for each other's locks
B. Sorting records
C. Creating an index
D. Executing a SELECT query without locks
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Transactions waiting for each other's locks**

**Explanation:** Deadlock occurs when transactions wait indefinitely for resources held by one another, creating a circular wait.

</details>

---

### Q12. Which data structure is commonly used to implement database indexes?

A. Stack
B. Queue
C. B-tree or B+ tree
D. Linked list only
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. B-tree or B+ tree**

**Explanation:** B-trees and B+ trees are commonly used for database indexing because they support efficient searching, insertion, and deletion.

</details>

---

### Q13. In a B+ tree, where are the actual data records or record pointers typically stored?

A. Only in the root node
B. Only in internal nodes
C. In the leaf nodes
D. In every node in the same way
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. In the leaf nodes**

**Explanation:** In a typical B+ tree, leaf nodes contain data entries or record pointers, while internal nodes mainly guide the search.

</details>

---

### Q14. Which of the following is a disadvantage of maintaining indexes in a database?

A. They require additional storage.
B. They can slow down INSERT operations.
C. They can increase UPDATE and DELETE overhead.
D. All of the above.
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:** Indexes improve data retrieval but require extra storage and must be maintained when table data changes.

</details>

---

### Q15. Which SQL command is used to add a new record to a table?

A. UPDATE
B. INSERT
C. ALTER
D. SELECT
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. INSERT**

**Explanation:** INSERT INTO is used to add new rows to an existing table.

</details>

---

### Q16. Which SQL command is used to modify existing records in a table?

A. UPDATE
B. INSERT
C. CREATE
D. DROP
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. UPDATE**

**Explanation:** UPDATE modifies existing records. The WHERE clause can be used to specify which rows should be updated.

</details>

---

### Q17. Which of the following statements about DELETE and TRUNCATE is correct?

A. DELETE can remove selected rows using a WHERE clause.
B. TRUNCATE removes all rows from a table.
C. TRUNCATE normally retains the table structure.
D. All of the above.
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:** DELETE can remove selected rows, while TRUNCATE removes all rows but keeps the table definition. Exact transaction and identity-reset behavior can vary by DBMS.

</details>

---

### Q18. Which type of join returns all rows from the left table and matching rows from the right table?

A. INNER JOIN
B. RIGHT JOIN
C. LEFT OUTER JOIN
D. CROSS JOIN
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. LEFT OUTER JOIN**

**Explanation:** LEFT OUTER JOIN returns every row from the left table. If no matching row exists in the right table, NULL values are returned for right-table columns.

</details>

---

### Q19. Which of the following is a primary purpose of database recovery?

A. To restore the database to a consistent state after failure
B. To increase duplicate records
C. To remove all database constraints
D. To convert tables into files
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To restore the database to a consistent state after failure**

**Explanation:** Database recovery uses techniques such as logging and checkpoints to restore the database to a consistent state after a crash or failure.

</details>

---

### Q20. Which of the following is commonly used to maintain a record of database changes for recovery?

A. Transaction Log
B. View
C. Schema
D. Query Result
E. More than one of the above.
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Transaction Log**

**Explanation:** A transaction log records database changes and helps the DBMS perform undo and redo operations during recovery.

</details>

---

## Quick Revision

| Concept | Key Point |
|---|---|
| Relational Database | Stores data in tables |
| SQL Execution Order | FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY |
| IN | Matches values in a list |
| BETWEEN | Checks a range |
| Superkey | Uniquely identifies a tuple |
| Candidate Key | Minimal superkey |
| 1NF | Requires atomic values |
| Transaction | Logical unit of work |
| 2PL | Growing and shrinking phases |
| Shared Lock | Read lock |
| Deadlock | Transactions wait for each other's resources |
| B+ Tree | Common database indexing structure |
| B+ Tree Leaf | Stores data entries or record pointers |
| INSERT | Adds records |
| UPDATE | Modifies records |
| DELETE | Removes selected records |
| TRUNCATE | Removes all rows |
| LEFT JOIN | Returns all left-table rows |
| Recovery | Restores database consistency |
| Transaction Log | Records database changes |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
