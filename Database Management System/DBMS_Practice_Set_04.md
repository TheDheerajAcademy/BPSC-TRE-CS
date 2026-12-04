# DBMS – Practice Set 04
## BPSC TRE 4.0 | PGT Computer Science

**Difficulty:** Easy to Moderate  
**Total Questions:** 20 MCQs

**Instructions:**
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check your answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. Which of the following is a collection of logically related data?

A. Database  
B. Attribute  
C. Tuple  
D. Field  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Database**

**Explanation:** A database is an organized collection of logically related data that can be stored, accessed, and managed efficiently.

</details>

---

### Q2. Which level of database architecture describes how data is physically stored?

A. External Level  
B. Conceptual Level  
C. Internal Level  
D. View Level  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Internal Level**

**Explanation:** The internal level describes the physical storage structure of data, including files, indexes, and storage locations.

</details>

---

### Q3. Which database architecture level describes the entire logical structure of the database?

A. Internal Level  
B. Conceptual Level  
C. External Level  
D. Physical Level  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Conceptual Level**

**Explanation:** The conceptual level describes the overall logical structure of the database, including entities, relationships, and constraints.

</details>

---

### Q4. What is data independence in DBMS?

A. Ability to delete all database records  
B. Ability to modify the database schema without affecting higher levels  
C. Ability to create duplicate records  
D. Ability to execute queries without a database  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Ability to modify the database schema without affecting higher levels**

**Explanation:** Data independence allows changes at one schema level without requiring changes at the next higher level. It includes physical and logical data independence.

</details>

---

### Q5. Which type of data independence allows changes in the internal schema without affecting the conceptual schema?

A. Logical Data Independence  
B. Physical Data Independence  
C. Structural Independence  
D. Functional Independence  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Physical Data Independence**

**Explanation:** Physical data independence allows changes in physical storage details without changing the conceptual schema.

</details>

---

### Q6. Which of the following is a valid aggregate function in SQL?

A. COUNT()  
B. SUM()  
C. MIN()  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** COUNT(), SUM(), and MIN() are aggregate functions used to calculate values over a group of rows.

</details>

---

### Q7. Which SQL clause is used to group rows having the same values in specified columns?

A. ORDER BY  
B. GROUP BY  
C. WHERE  
D. DISTINCT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. GROUP BY**

**Explanation:** GROUP BY combines rows with the same values in specified columns into groups, often used with aggregate functions.

</details>

---

### Q8. Which SQL command removes a table along with its structure?

A. DELETE  
B. TRUNCATE  
C. DROP  
D. UPDATE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. DROP**

**Explanation:** DROP TABLE removes the table definition and its data from the database.

</details>

---

### Q9. Which of the following commands belongs to Data Control Language (DCL)?

A. CREATE  
B. INSERT  
C. GRANT  
D. SELECT  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. GRANT**

**Explanation:** GRANT is a DCL command used to provide permissions or privileges to database users.

</details>

---

### Q10. Which relational algebra operation combines rows from two relations based on a related attribute or condition?

A. Projection  
B. Selection  
C. Join  
D. Rename  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Join**

**Explanation:** Join combines related tuples from two relations based on a specified condition.

</details>

---

### Q11. Which of the following is a unary relational algebra operation?

A. Union  
B. Cartesian Product  
C. Join  
D. Selection  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Selection**

**Explanation:** Selection operates on a single relation and retrieves tuples satisfying a condition. Projection and rename are also unary operations.

</details>

---

### Q12. Which condition must be satisfied for two relations to be union-compatible?

A. They must have the same number of attributes with compatible corresponding domains.  
B. They must have identical relation names.  
C. They must contain the same number of tuples.  
D. They must have identical primary keys.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. They must have the same number of attributes with compatible corresponding domains.**

**Explanation:** For union, two relations must have the same degree, and their corresponding attributes must have compatible domains.

</details>

---

### Q13. Which of the following is a non-relational database model?

A. Hierarchical Model  
B. Network Model  
C. Relational Model  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A and B are non-relational models.**

**Explanation:** Hierarchical and network models are traditional non-relational database models. The relational model organizes data into tables.

</details>

---

### Q14. Which normal form requires every determinant to be a candidate key?

A. 1NF  
B. 2NF  
C. 3NF  
D. BCNF  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. BCNF**

**Explanation:** Boyce-Codd Normal Form (BCNF) requires every non-trivial functional dependency X → Y to have X as a superkey.

</details>

---

### Q15. Which of the following anomalies can occur due to poor database design?

A. Insertion Anomaly  
B. Deletion Anomaly  
C. Update Anomaly  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** Poor database design can cause insertion, deletion, and update anomalies due to unnecessary data redundancy.

</details>

---

### Q16. Which of the following is used to ensure that a transaction satisfies database rules and constraints?

A. Atomicity  
B. Consistency  
C. Isolation  
D. Durability  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Consistency**

**Explanation:** Consistency ensures that a transaction takes the database from one valid state to another valid state while maintaining defined constraints.

</details>

---

### Q17. Which problem occurs when two transactions update the same data item and one update overwrites the other?

A. Dirty Read  
B. Lost Update  
C. Phantom Read  
D. Deadlock  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Lost Update**

**Explanation:** A lost update occurs when one transaction's update is overwritten by another transaction, causing the first update to be lost.

</details>

---

### Q18. Which of the following is a common technique for controlling concurrent database transactions?

A. Locking  
B. Indexing  
C. Sorting  
D. Compression  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Locking**

**Explanation:** Locking controls simultaneous access to data items and helps maintain transaction isolation and consistency.

</details>

---

### Q19. In a B-tree, data keys are maintained in:

A. Random order  
B. Sorted order  
C. Reverse insertion order only  
D. No particular order  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Sorted order**

**Explanation:** B-trees maintain keys in sorted order and support efficient searching, insertion, and deletion.

</details>

---

### Q20. Which of the following is a major advantage of using a DBMS over a traditional file system?

A. Better data sharing  
B. Reduced data redundancy  
C. Improved data security  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** A DBMS provides better data sharing, controls redundancy, improves security, and supports data integrity.

</details>

---

## Quick Revision

| Concept | Key Point |
|---|---|
| Internal Level | Physical storage structure |
| Conceptual Level | Overall logical database structure |
| External Level | User-specific views |
| Data Independence | Changes at one level without affecting higher levels |
| Physical Data Independence | Internal schema changes without affecting conceptual schema |
| GROUP BY | Groups rows |
| DROP | Removes table structure and data |
| GRANT | Provides privileges |
| Join | Combines related tuples |
| Union Compatibility | Same degree and compatible domains |
| BCNF | Every determinant is a superkey |
| Anomalies | Insertion, deletion, and update |
| Consistency | Maintains database rules |
| Lost Update | One transaction overwrites another update |
| Locking | Controls concurrent access |
| B-tree | Maintains sorted keys |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
