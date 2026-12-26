**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter-4: Normalization

## 1. Introduction to Normalization

Normalization is the process of organizing data in a relational database to reduce data redundancy and eliminate insertion, update and deletion anomalies.

It divides large relations into smaller relations while maintaining meaningful relationships between them.

### Objectives of Normalization

1. Reduce data redundancy.
2. Eliminate insertion anomalies.
3. Eliminate update anomalies.
4. Eliminate deletion anomalies.
5. Improve data consistency.
6. Maintain data integrity.
7. Organize database tables efficiently.
8. Reduce unnecessary duplication of data.

### Why is Normalization Required?

Consider the following table:

| Student_ID | Student_Name | Course_ID | Course_Name |
|---|---|---|---|
| 101 | Rahul | C01 | DBMS |
| 102 | Amit | C02 | OS |
| 103 | Priya | C01 | DBMS |
| 104 | Mohan | C03 | CN |

Here, the course name DBMS is repeated.

This causes data redundancy.

If the course name changes, multiple rows may need updating.

Normalization helps solve this problem by dividing the table into smaller related tables.

---

## 2. Normal Forms

A Normal Form is a set of rules that a relation must satisfy to achieve a particular level of database organization.

### Types of Normal Forms

| Normal Form | Main Condition |
|---|---|
| 1NF | Atomic values; no repeating groups |
| 2NF | 1NF + No partial dependency of non-prime attributes on candidate keys |
| 3NF | 2NF + For every non-trivial FD X → A, X is a superkey or A is prime |
| BCNF | For every non-trivial FD X → Y, X must be a superkey |
| 4NF | For every non-trivial MVD X →→ Y, X must be a superkey |
| 5NF | Every non-trivial join dependency is implied by candidate keys |

**Important:** Each higher normal form generally satisfies the requirements of the preceding normal forms.

---

# 3. First Normal Form (1NF)

A relation is in First Normal Form (1NF) if every attribute contains atomic (indivisible) values and there are no repeating groups.

### Conditions of 1NF

1. Every cell contains a single value.
2. No multi-valued attribute is stored in a single cell.
3. No repeating groups.
4. Each row should be distinguishable.

### Example: Not in 1NF

| Student_ID | Name | Phone_Number |
|---|---|---|
| 101 | Rahul | 9876, 8765 |
| 102 | Amit | 7654 |

Here, Rahul has two phone numbers in a single cell.

This violates 1NF.

### Conversion into 1NF

| Student_ID | Name | Phone_Number |
|---|---|---|
| 101 | Rahul | 9876 |
| 101 | Rahul | 8765 |
| 102 | Amit | 7654 |

Now every cell contains a single value.

Therefore, the relation satisfies 1NF.

### Important Points

- 1NF requires atomic values.
- Multi-valued attributes should be separated into individual values or separate relations.
- 1NF does not eliminate all redundancy.
- A relation in 1NF may still have partial and transitive dependencies.

**Exam Point:** Atomicity is the most important condition of 1NF.

---

# 4. Second Normal Form (2NF)

A relation is in Second Normal Form (2NF) if:

1. It is already in 1NF.
2. Every non-prime attribute is fully functionally dependent on every candidate key.

In simple words, a relation should not have partial dependency of non-prime attributes on a candidate key.

### What is Partial Dependency?

A partial dependency occurs when a non-prime attribute depends on a proper subset of a candidate key.

### Example: Not in 2NF

Consider:

STUDENT_COURSE(Student_ID, Course_ID, Student_Name, Course_Name, Grade)

| Student_ID | Course_ID | Student_Name | Course_Name | Grade |
|---|---|---|---|---|
| 101 | C01 | Rahul | DBMS | A |
| 101 | C02 | Rahul | OS | B |
| 102 | C01 | Amit | DBMS | A |

Functional Dependencies:

- Student_ID → Student_Name
- Course_ID → Course_Name
- (Student_ID, Course_ID) → Grade

Candidate Key:

(Student_ID, Course_ID)

Here:

Student_ID → Student_Name

Course_ID → Course_Name

These are partial dependencies because Student_Name and Course_Name depend on parts of the composite candidate key.

Therefore, the relation is not in 2NF.

### Conversion into 2NF

Decompose the relation into three tables.

**STUDENT**

| Student_ID | Student_Name |
|---|---|
| 101 | Rahul |
| 102 | Amit |

**COURSE**

| Course_ID | Course_Name |
|---|---|
| C01 | DBMS |
| C02 | OS |

**STUDENT_COURSE**

| Student_ID | Course_ID | Grade |
|---|---|---|
| 101 | C01 | A |
| 101 | C02 | B |
| 102 | C01 | A |

Now non-prime attributes are fully dependent on their candidate keys.

Therefore, the relations satisfy 2NF.

### Important Points

1. 2NF requires 1NF.
2. 2NF eliminates partial dependency of non-prime attributes on candidate keys.
3. Partial dependency generally occurs when a candidate key contains multiple attributes.
4. A relation with only single-attribute candidate keys cannot have partial dependency on those keys.

**Exam Trick:** 2NF = 1NF + No partial dependency of non-prime attributes.

---

# 5. Third Normal Form (3NF)

A relation is in Third Normal Form (3NF) if:

1. It is already in 2NF.
2. For every non-trivial functional dependency X → A, at least one of the following is true:
   - X is a superkey.
   - A is a prime attribute.

A prime attribute is an attribute that belongs to at least one candidate key.

### Simple Explanation

3NF removes certain undesirable transitive dependencies involving non-prime attributes.

### Example: Not in 3NF

Consider:

STUDENT(Student_ID, Student_Name, Dept_ID, Dept_Name)

| Student_ID | Student_Name | Dept_ID | Dept_Name |
|---|---|---|---|
| 101 | Rahul | D01 | CSE |
| 102 | Amit | D02 | IT |
| 103 | Priya | D01 | CSE |

Functional Dependencies:

- Student_ID → Student_Name
- Student_ID → Dept_ID
- Dept_ID → Dept_Name

Therefore:

Student_ID → Dept_ID → Dept_Name

Here, Dept_Name is transitively dependent on Student_ID through Dept_ID.

Candidate Key:

Student_ID

The relation is in 2NF but not in 3NF because Dept_ID is not a superkey and Dept_Name is a non-prime attribute.

### Conversion into 3NF

Create two relations.

**STUDENT**

| Student_ID | Student_Name | Dept_ID |
|---|---|---|
| 101 | Rahul | D01 |
| 102 | Amit | D02 |
| 103 | Priya | D01 |

**DEPARTMENT**

| Dept_ID | Dept_Name |
|---|---|
| D01 | CSE |
| D02 | IT |

Now:

- Student_ID → Student_Name, Dept_ID
- Dept_ID → Dept_Name

The transitive dependency has been removed from the STUDENT relation.

### Important Points

1. 3NF requires 2NF.
2. 3NF removes certain transitive dependencies.
3. Every non-trivial FD must have a superkey determinant or prime attribute on the RHS.
4. 3NF is less restrictive than BCNF.

**Exam Trick:** 3NF allows a non-superkey determinant when the RHS attribute is prime.

---

# 6. Boyce-Codd Normal Form (BCNF)

BCNF is a stronger version of 3NF.

A relation is in BCNF if, for every non-trivial functional dependency:

X → Y

X must be a Super Key.

### Condition

For every non-trivial FD, the determinant must be a superkey.

### Example: 3NF but Not BCNF

Consider:

R(Student, Course, Instructor)

Functional Dependencies:

1. (Student, Course) → Instructor
2. Instructor → Course

Assume:
- A student may study multiple courses.
- Each instructor teaches only one course.
- A course may have multiple instructors.

Candidate Keys:

- (Student, Course)
- (Student, Instructor)

Prime Attributes:
- Student
- Course
- Instructor

Check the FD:

Instructor → Course

Here:
- Instructor is not a superkey.
- Course is a prime attribute.

Therefore, the relation satisfies 3NF.

However, it violates BCNF because Instructor is not a superkey.

### Conversion into BCNF

Decompose into:

**INSTRUCTOR_COURSE**

| Instructor | Course |
|---|---|
| I1 | DBMS |
| I2 | OS |

**STUDENT_INSTRUCTOR**

| Student | Instructor |
|---|---|
| S1 | I1 |
| S2 | I2 |

Now the problematic dependency is represented in a separate relation where Instructor is a key.

### 3NF vs BCNF

| 3NF | BCNF |
|---|---|
| Less restrictive. | More restrictive. |
| X must be a superkey OR RHS must be prime. | X must be a superkey. |
| May allow certain redundancy. | Removes more FD-based redundancy. |
| May not eliminate all anomalies. | Stronger protection against FD-based anomalies. |

**Important:** Every BCNF relation is in 3NF, but every 3NF relation is not necessarily in BCNF.

---

# 7. Relationship Between Normal Forms

The normal forms follow this general hierarchy:

```text
        1NF
         |
         v
        2NF
         |
         v
        3NF
         |
         v
        BCNF
         |
         v
        4NF
         |
         v
        5NF
```

### Important Facts

- 2NF is stronger than 1NF.
- 3NF is stronger than 2NF.
- BCNF is stronger than 3NF.
- 4NF is stronger than BCNF.
- 5NF is stronger than 4NF.

---

# 8. Multivalued Dependency (MVD)

A Multivalued Dependency exists when one attribute determines multiple independent values of another attribute.

It is represented as:

**X →→ Y**

Read as:

X multidetermines Y.

### Example

Consider a STUDENT relation:

STUDENT(Student, Hobby, Language)

| Student | Hobby | Language |
|---|---|---|
| Rahul | Cricket | English |
| Rahul | Cricket | Hindi |
| Rahul | Music | English |
| Rahul | Music | Hindi |

Suppose:
- A student can have multiple hobbies.
- A student can know multiple languages.
- Hobbies and languages are independent of each other.

Then:

Student →→ Hobby

Student →→ Language

These are multivalued dependencies.

### Difference Between FD and MVD

| Functional Dependency | Multivalued Dependency |
|---|---|
| X → Y | X →→ Y |
| One X determines exactly one Y value. | One X can determine multiple independent Y values. |
| Used in 2NF, 3NF and BCNF. | Important in 4NF. |
| Example: Student_ID → Student_Name | Student →→ Hobby |

### Important Points

1. MVD is represented using a double arrow.
2. MVD is important in 4NF.
3. A non-trivial MVD can cause redundancy.
4. MVD represents independent multi-valued facts.

### Trivial MVD

An MVD X →→ Y is trivial if:

- Y ⊆ X, or
- X ∪ Y = R

Otherwise, it is non-trivial.

**Important:** Every functional dependency X → Y implies the multivalued dependency X →→ Y.

---

# 9. Fourth Normal Form (4NF)

A relation is in Fourth Normal Form (4NF) if:

1. It is in BCNF.
2. For every non-trivial multivalued dependency X →→ Y, X must be a superkey.

### Example: Not in 4NF

Consider:

STUDENT(Student, Hobby, Language)

| Student | Hobby | Language |
|---|---|---|
| Rahul | Cricket | English |
| Rahul | Cricket | Hindi |
| Rahul | Music | English |
| Rahul | Music | Hindi |

Functional dependencies may not explain the independent combinations.

Multivalued Dependencies:

Student →→ Hobby

Student →→ Language

Student is not a superkey because one student can have multiple hobbies and languages.

Therefore, the relation violates 4NF.

### Conversion into 4NF

Decompose into two relations.

**STUDENT_HOBBY**

| Student | Hobby |
|---|---|
| Rahul | Cricket |
| Rahul | Music |

**STUDENT_LANGUAGE**

| Student | Language |
|---|---|
| Rahul | English |
| Rahul | Hindi |

Now the independent multi-valued facts are stored separately.

### Important Points

- 4NF handles non-trivial multivalued dependencies.
- The determinant of every non-trivial MVD must be a superkey.
- 4NF is stronger than BCNF.

**Exam Trick:** 4NF = BCNF + No non-trivial MVD with a non-superkey determinant.

---

# 10. Join Dependency (JD)

A Join Dependency exists when a relation can be reconstructed by joining multiple projections of that relation.

It is represented as:

JD(R1, R2, R3, ...)

A relation satisfies a join dependency if it is equal to the join of its projections.

### Example

Suppose a relation R(Student, Course, Teacher) can be reconstructed by joining:

- STUDENT_COURSE
- STUDENT_TEACHER
- COURSE_TEACHER

If the original relation can be reconstructed exactly from these projections, the corresponding join dependency holds.

### Important Points

1. Join dependency is important in 5NF.
2. It deals with decomposition into multiple relations.
3. It helps avoid unnecessary redundancy caused by complex join relationships.

---

# 11. Fifth Normal Form (5NF)

Fifth Normal Form is also called Project-Join Normal Form (PJNF).

A relation is in 5NF if every non-trivial join dependency is implied by its candidate keys.

In simple words, a relation cannot be further decomposed into smaller relations without losing information, except when the decomposition is implied by candidate keys.

### Example

Consider a relation:

SUPPLY(Supplier, Part, Project)

Suppose the relationship among Supplier, Part and Project can be represented through three binary relations:

- SUPPLIER_PART
- SUPPLIER_PROJECT
- PART_PROJECT

If the original relation can be reconstructed exactly by joining these three relations, the decomposition may be valid under the relevant join dependency.

### Important Points

1. 5NF is also called PJNF.
2. 5NF handles join dependencies.
3. It is stronger than 4NF.
4. It prevents redundancy caused by complex join dependencies.
5. Decomposition must preserve the original relation through lossless joins.

**Exam Trick:** 5NF = Project-Join Normal Form.

---

# 12. Lossless Decomposition

Decomposition is the process of dividing a relation into two or more smaller relations.

A decomposition is lossless if joining the decomposed relations produces exactly the original relation without generating spurious tuples or losing information.

It is also called Lossless-Join Decomposition.

### Example

Consider:

R(A, B, C)

Functional Dependency:

A → B

Decompose R into:

R1(A, B)

R2(A, C)

The common attribute is A.

Since:

A → B

The common attribute A determines all attributes of R1.

Therefore, the decomposition is lossless.

### Binary Lossless Decomposition Condition

For a decomposition of R into R1 and R2, the decomposition is lossless with respect to F if at least one of the following holds:

(R1 ∩ R2) → R1

or

(R1 ∩ R2) → R2

The dependency must be implied by F.

### Example 2

R(A, B, C)

F = {A → B}

Decompose into:

R1(A, B)

R2(B, C)

Common attribute = B.

Check:

B → AB? No.

B → BC? No.

Therefore, the decomposition is not guaranteed to be lossless.

### Lossless vs Lossy Decomposition

| Lossless Decomposition | Lossy Decomposition |
|---|---|
| No information is lost. | Original information cannot be reconstructed exactly. |
| No spurious tuples. | Spurious tuples may be generated. |
| Natural join gives the original relation. | Natural join does not give exactly the original relation. |
| Preferred in normalization. | Should generally be avoided. |

---

# 13. Lossy Decomposition

A decomposition is lossy if joining the decomposed relations produces extra tuples or fails to reproduce the original relation exactly.

These extra tuples are called Spurious Tuples.

### Example

Consider the original relation:

R(A, B, C)

| A | B | C |
|---|---|---|
| 1 | X | P |
| 2 | X | Q |

Decompose into:

R1(A, B)

| A | B |
|---|---|
| 1 | X |
| 2 | X |

R2(B, C)

| B | C |
|---|---|
| X | P |
| X | Q |

Join R1 and R2 on B:

| A | B | C |
|---|---|---|
| 1 | X | P |
| 1 | X | Q |
| 2 | X | P |
| 2 | X | Q |

The original relation contained only two tuples, but the join produces four tuples.

Two additional tuples are spurious.

Therefore, the decomposition is lossy.

---

# 14. Dependency Preservation

A decomposition is dependency preserving if all original functional dependencies can be enforced by checking the decomposed relations individually, without joining them.

### Definition

Let F be the original set of functional dependencies.

Let F1, F2, ..., Fn be the projections of F onto the decomposed relations.

The decomposition is dependency preserving if:

(F1 ∪ F2 ∪ ... ∪ Fn)⁺ = F⁺

### Example

Consider:

R(A, B, C)

F = {A → B, B → C}

Decompose into:

R1(A, B)

R2(B, C)

The dependencies are:

- A → B in R1.
- B → C in R2.

Both original dependencies can be checked independently.

Therefore, the decomposition is dependency preserving.

### Important Points

1. Dependency preservation avoids joining tables to check constraints.
2. It helps maintain database integrity.
3. It is an important property of 3NF decomposition.
4. BCNF decomposition may not always preserve dependencies.

---

# 15. Lossless vs Dependency Preserving Decomposition

| Lossless Decomposition | Dependency Preserving Decomposition |
|---|---|
| Focuses on data reconstruction. | Focuses on dependency enforcement. |
| Prevents information loss and spurious tuples. | Preserves functional dependencies. |
| Uses join-based condition. | Uses closure of projected dependencies. |
| Ensures original relation can be reconstructed. | Ensures dependencies can be checked locally. |

**Important:** A good decomposition should ideally be both lossless and dependency preserving.

However, BCNF decomposition may sacrifice dependency preservation, while 3NF synthesis can achieve both losslessness and dependency preservation.

---

# 16. Properties of Decomposition

A good decomposition should satisfy important properties.

### 16.1 Lossless Join Property

The original relation should be reconstructed exactly by joining decomposed relations.

### 16.2 Dependency Preservation

Functional dependencies should be enforceable without joining relations.

### 16.3 Attribute Preservation

All original attributes must appear in the decomposed relations.

### 16.4 Reduced Redundancy

Decomposition should reduce unnecessary data duplication.

### Important Comparison

| Property | Purpose |
|---|---|
| Lossless Join | Prevents loss of information and spurious tuples |
| Dependency Preservation | Allows constraints to be checked locally |
| Attribute Preservation | Ensures no original attribute is lost |
| Reduced Redundancy | Minimizes duplicate data |

---

# 17. 3NF vs BCNF Decomposition

### 3NF Decomposition

A 3NF decomposition can be constructed so that it is:

1. Lossless.
2. Dependency preserving.

### BCNF Decomposition

BCNF decomposition is lossless when performed using the standard decomposition algorithm.

However, it may not preserve all functional dependencies.

### Comparison

| 3NF | BCNF |
|---|---|
| Less restrictive. | More restrictive. |
| Allows certain dependencies with prime RHS attributes. | Every non-trivial determinant must be a superkey. |
| Can preserve dependencies. | May not preserve dependencies. |
| Can be lossless and dependency preserving. | Can be lossless but may lose dependency preservation. |

---

# 18. Normalization Summary with Examples

| Normal Form | Removes / Handles | Main Condition |
|---|---|---|
| 1NF | Repeating groups | Atomic values |
| 2NF | Partial dependency | No partial dependency of non-prime attributes on candidate keys |
| 3NF | Certain transitive dependencies | Superkey determinant or prime RHS |
| BCNF | FD-based anomalies | Every non-trivial determinant is a superkey |
| 4NF | Multivalued dependency | Every non-trivial MVD determinant is a superkey |
| 5NF | Join dependency | Every non-trivial JD is implied by candidate keys |

---

# 19. Important Differences for BPSC TRE 4.0

### 1NF vs 2NF

| 1NF | 2NF |
|---|---|
| Requires atomic values. | Requires 1NF and no partial dependency of non-prime attributes. |
| Handles repeating groups. | Handles partial dependency. |

### 2NF vs 3NF

| 2NF | 3NF |
|---|---|
| Removes partial dependency of non-prime attributes. | Removes certain transitive dependencies. |
| Based on candidate keys and full dependency. | Based on superkeys and prime attributes. |

### 3NF vs BCNF

| 3NF | BCNF |
|---|---|
| X is a superkey OR RHS is prime. | X must be a superkey. |
| Less restrictive. | More restrictive. |
| May contain certain FD-based redundancy. | Stronger protection against FD-based redundancy. |

### BCNF vs 4NF

| BCNF | 4NF |
|---|---|
| Handles functional dependencies. | Handles multivalued dependencies. |
| Determinant of every non-trivial FD must be a superkey. | Determinant of every non-trivial MVD must be a superkey. |

### 4NF vs 5NF

| 4NF | 5NF |
|---|---|
| Handles multivalued dependencies. | Handles join dependencies. |
| Focuses on independent multi-valued facts. | Focuses on lossless decomposition into multiple relations. |

---

# 20. Important One-Liners for BPSC TRE 4.0

1. Normalization reduces data redundancy.
2. Normalization improves data integrity.
3. Normalization helps eliminate insertion anomalies.
4. Normalization helps eliminate update anomalies.
5. Normalization helps eliminate deletion anomalies.
6. 1NF requires atomic values.
7. 1NF does not allow repeating groups.
8. 2NF requires 1NF.
9. 2NF removes partial dependency of non-prime attributes on candidate keys.
10. Partial dependency is relevant to 2NF.
11. 3NF requires 2NF.
12. 3NF removes certain transitive dependencies.
13. A prime attribute belongs to at least one candidate key.
14. A non-prime attribute belongs to no candidate key.
15. 3NF allows a non-superkey determinant when the RHS is prime.
16. BCNF is stronger than 3NF.
17. In BCNF, every non-trivial FD determinant must be a superkey.
18. Every BCNF relation is in 3NF.
19. Every 3NF relation is not necessarily in BCNF.
20. 4NF handles multivalued dependencies.
21. MVD is represented by X →→ Y.
22. Every FD implies the corresponding MVD.
23. In 4NF, every non-trivial MVD determinant must be a superkey.
24. 5NF is also called Project-Join Normal Form.
25. 5NF handles join dependencies.
26. Join dependency is related to lossless reconstruction.
27. Lossless decomposition prevents spurious tuples.
28. Lossless decomposition preserves the original relation.
29. Lossless join is also called non-additive join.
30. Lossy decomposition may generate spurious tuples.
31. Dependency preservation allows constraints to be checked locally.
32. Dependency preservation is based on projected functional dependencies.
33. BCNF decomposition may not preserve all functional dependencies.
34. 3NF synthesis can achieve losslessness and dependency preservation.
35. A good decomposition should be lossless.
36. A good decomposition should ideally preserve dependencies.
37. 1NF, 2NF, 3NF and BCNF are mainly based on functional dependencies.
38. 4NF is based on multivalued dependencies.
39. 5NF is based on join dependencies.
40. BCNF is more restrictive than 3NF.
41. 4NF is stronger than BCNF.
42. 5NF is stronger than 4NF.
43. A trivial MVD is one where Y is a subset of X or X and Y together cover all attributes.
44. A relation in 1NF may still contain redundancy.
45. A relation with only single-attribute candidate keys cannot have partial dependency on those keys.

---

# 21. Important Formulas and Conditions

| Concept | Condition |
|---|---|
| 1NF | Atomic values |
| 2NF | 1NF + No partial dependency of non-prime attributes |
| 3NF | For every non-trivial X → A, X is superkey OR A is prime |
| BCNF | For every non-trivial X → Y, X is superkey |
| 4NF | For every non-trivial X →→ Y, X is superkey |
| 5NF | Every non-trivial JD is implied by candidate keys |
| MVD | X →→ Y |
| Lossless Binary Decomposition | (R1 ∩ R2) → R1 OR (R1 ∩ R2) → R2 |
| Dependency Preservation | (F1 ∪ F2 ∪ ... ∪ Fn)⁺ = F⁺ |

---

# 22. Quick Revision Table

| Topic | Remember |
|---|---|
| Normalization | Reduces redundancy |
| 1NF | Atomicity |
| 2NF | No partial dependency of non-prime attributes |
| 3NF | Superkey determinant or prime RHS |
| BCNF | Every determinant is a superkey |
| 4NF | Multivalued dependency |
| 5NF | Join dependency |
| MVD | Double arrow |
| JD | Join dependency |
| Lossless | No spurious tuples |
| Lossy | Spurious tuples possible |
| Dependency Preservation | Local checking of dependencies |
| PJNF | 5NF |
| Stronger Normal Form | More restrictive conditions |

---

**The Dheeraj Academy | Learn • Practice • Succeed**
