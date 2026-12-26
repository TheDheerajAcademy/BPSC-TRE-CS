**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter-3: RDBMS & Functional Dependency

## 1. Introduction to RDBMS

RDBMS stands for Relational Database Management System.

It is a type of DBMS that stores data in the form of tables (relations).

A table consists of:
- Rows (Tuples)
- Columns (Attributes)

### Example

**STUDENT Table**

| Student_ID | Name | Age | Department |
|---|---|---:|---|
| 101 | Rahul | 21 | CSE |
| 102 | Amit | 22 | IT |
| 103 | Priya | 20 | CSE |

Here:
- Table name = STUDENT
- Rows = 3
- Columns = 4
- Student_ID, Name, Age, Department = Attributes

### Features of RDBMS

1. Stores data in tables.
2. Uses rows and columns.
3. Supports primary keys and foreign keys.
4. Maintains data integrity.
5. Supports SQL.
6. Reduces data redundancy through normalization.
7. Supports relationships among tables.
8. Provides security and access control.
9. Supports transaction management.
10. Supports data consistency.

### Examples of RDBMS

- MySQL
- Oracle Database
- PostgreSQL
- Microsoft SQL Server
- SQLite
- IBM Db2

---

## 2. Properties of Relational Database

A relation (table) has the following properties in the classical relational model:

1. Every relation has a unique name.
2. Each cell contains a single atomic value.
3. Values in a column belong to the same domain.
4. Each attribute has a unique name within a relation.
5. Duplicate tuples are not allowed in a mathematical relation.
6. The order of rows is not important.
7. The order of columns is not important.
8. Each relation has a set of attributes.

**Important:** In practical SQL tables, duplicate rows may exist unless constraints such as PRIMARY KEY or UNIQUE prevent them.

### Important Terminology

| Term | Meaning |
|---|---|
| Relation | Table |
| Tuple | Row |
| Attribute | Column |
| Domain | Set of allowed values |
| Degree | Number of attributes |
| Cardinality | Number of tuples |
| Relation Schema | Structure of a relation |
| Relation Instance | Current data in a relation |

### Example

STUDENT(Student_ID, Name, Age, Department)

If the table has 4 columns and 10 rows:

- Degree = 4
- Cardinality = 10

**Exam Point:** Degree refers to columns, whereas cardinality refers to rows.

---

## 3. Integrity Constraints in RDBMS

Integrity constraints ensure correctness and consistency of data.

### 3.1 Domain Constraint

Each attribute must contain values from its specified domain.

Example:

Age must contain valid integer values.

### 3.2 Key Constraint

A candidate key must uniquely identify each tuple.

Example:

Student_ID uniquely identifies a student.

### 3.3 Entity Integrity Constraint

A primary key cannot contain NULL values.

### 3.4 Referential Integrity Constraint

A foreign key value must either:
- Match an existing referenced key value, or
- Be NULL, if NULL is permitted.

Example:

Every Dept_ID in EMPLOYEE must refer to an existing Dept_ID in DEPARTMENT.

### 3.5 NOT NULL Constraint

Prevents an attribute from storing NULL values.

### 3.6 UNIQUE Constraint

Ensures that values in a column or combination of columns are unique.

**Note:** Exact NULL handling for UNIQUE constraints may vary across DBMS implementations.

---

## 4. Update Anomalies

Update anomalies occur when the same information is unnecessarily repeated in a table.

They are caused by poor database design and data redundancy.

There are three major types.

### 4.1 Insertion Anomaly

An insertion anomaly occurs when certain information cannot be inserted without inserting some unrelated information.

Example:

Consider the following table:

| Student_ID | Student_Name | Course_ID | Course_Name |
|---|---|---|---|
| 101 | Rahul | C01 | DBMS |
| 102 | Amit | C02 | OS |
| 103 | Priya | C01 | DBMS |

Suppose a new course, Computer Networks, is introduced, but no student has enrolled in it.

If the table requires Student_ID, we cannot insert the course information independently.

This is an insertion anomaly.

### 4.2 Update Anomaly

An update anomaly occurs when the same information is stored in multiple rows and must be updated everywhere.

Example:

If the course name DBMS changes to Database Management System, multiple rows may need updating.

If one row is not updated, inconsistent data occurs.

### 4.3 Deletion Anomaly

A deletion anomaly occurs when deleting one record unintentionally removes other useful information.

Example:

If the only student enrolled in a particular course is deleted, the course information may also be lost.

### Summary

| Anomaly | Meaning |
|---|---|
| Insertion | Difficulty inserting information |
| Update | Same information must be updated in multiple places |
| Deletion | Unwanted loss of information |

**Solution:** Normalization reduces redundancy and helps prevent these anomalies.

---

## 5. Normalization

Normalization is the process of organizing data in a database to reduce redundancy and improve data integrity.

### Objectives of Normalization

1. Reduce data redundancy.
2. Eliminate insertion anomalies.
3. Eliminate update anomalies.
4. Eliminate deletion anomalies.
5. Improve data consistency.
6. Organize relations efficiently.
7. Establish meaningful dependencies.

### Normal Forms

| Normal Form | Main Requirement |
|---|---|
| 1NF | Atomic values |
| 2NF | 1NF + No partial dependency of non-prime attributes on candidate keys |
| 3NF | 2NF + No disallowed transitive dependency |
| BCNF | Every non-trivial determinant is a superkey |
| 4NF | 3NF/BCNF-level relation + No non-trivial MVD unless determinant is a superkey |
| 5NF | No non-trivial join dependency except those implied by candidate keys |

Detailed normalization is covered in Chapter 4.

---

# 6. Functional Dependency (FD)

Functional Dependency is a relationship between attributes in a relational database.

It describes how one attribute or a set of attributes determines another attribute or set of attributes.

### Definition

In a relation R, X functionally determines Y if each value of X is associated with exactly one value of Y.

It is represented as:

**X → Y**

Read as:

X determines Y.

Where:
- X = Determinant
- Y = Dependent attribute

### Example

Consider:

STUDENT(Student_ID, Name, Department)

| Student_ID | Name | Department |
|---|---|---|
| 101 | Rahul | CSE |
| 102 | Amit | IT |
| 103 | Priya | CSE |

Here:

Student_ID → Name

Student_ID → Department

Because one Student_ID determines exactly one Name and Department.

### Important Terms

**Determinant:** The attribute or set of attributes on the left-hand side of an FD.

**Dependent:** The attribute or set of attributes on the right-hand side of an FD.

**Functional Dependency Set:** A collection of functional dependencies is represented by F.

Example:

F = {A → B, B → C, A → D}

---

## 7. Types of Functional Dependencies

### 7.1 Trivial Functional Dependency

A functional dependency X → Y is trivial if Y is a subset of X.

Example:

AB → A

AB → B

ABC → AB

### 7.2 Non-Trivial Functional Dependency

A functional dependency X → Y is non-trivial if Y is not a subset of X.

Example:

A → B

AB → C

### 7.3 Completely Non-Trivial Functional Dependency

A functional dependency X → Y is completely non-trivial if X and Y have no common attributes.

Example:

AB → CD

Here:

X ∩ Y = ∅

### 7.4 Full Functional Dependency

Y is fully functionally dependent on X if:
- X → Y, and
- No proper subset of X can determine Y.

Example:

(Student_ID, Course_ID) → Grade

Suppose neither Student_ID alone nor Course_ID alone determines Grade.

Then Grade is fully functionally dependent on the combination.

### 7.5 Partial Functional Dependency

A partial dependency occurs when a non-prime attribute depends on a proper subset of a candidate key.

Example:

Consider:

STUDENT_COURSE(Student_ID, Course_ID, Student_Name, Course_Name, Grade)

Functional Dependencies:

- Student_ID → Student_Name
- Course_ID → Course_Name
- (Student_ID, Course_ID) → Grade

The candidate key is:

(Student_ID, Course_ID)

Here:
- Student_Name depends only on Student_ID.
- Course_Name depends only on Course_ID.

Therefore, partial dependencies exist.

### 7.6 Transitive Functional Dependency

A transitive dependency occurs when X determines Y and Y determines Z, so X indirectly determines Z.

Example:

Student_ID → Dept_ID

Dept_ID → Dept_Name

Therefore:

Student_ID → Dept_Name

This is a transitive dependency.

### Comparison

| Type | Meaning | Example |
|---|---|---|
| Trivial | RHS is subset of LHS | AB → A |
| Non-Trivial | RHS is not subset of LHS | A → B |
| Completely Non-Trivial | LHS and RHS are disjoint | AB → CD |
| Full | No proper subset of determinant determines RHS | AB → C |
| Partial | Proper subset of candidate key determines non-prime attribute | AB → C and A → C |
| Transitive | Indirect dependency through another attribute | A → B, B → C |

**Important:** Partial dependency is relevant to 2NF, while transitive dependency is relevant to 3NF.

---

# 8. Attribute Closure

Attribute Closure is the set of all attributes that can be functionally determined by a given set of attributes using a given set of functional dependencies.

It is represented as:

**X⁺**

Read as X closure.

### Uses of Attribute Closure

1. Finding candidate keys.
2. Checking whether an FD is implied by a set of FDs.
3. Finding superkeys.
4. Testing equivalence of FD sets.
5. Finding functional dependencies.

### Algorithm to Find Attribute Closure

Given:
- Relation R
- Functional dependency set F
- Attribute set X

Steps:

1. Start with X⁺ = X.
2. Check each functional dependency A → B in F.
3. If A is a subset of X⁺, add B to X⁺.
4. Repeat until no new attributes can be added.
5. The final set is the closure of X.

### Example 1

Given:

R(A, B, C, D)

F = {A → B, B → C, C → D}

Find A⁺.

**Step 1: Initialize**

A⁺ = {A}

**Step 2: Apply A → B**

A⁺ = {A, B}

**Step 3: Apply B → C**

A⁺ = {A, B, C}

**Step 4: Apply C → D**

A⁺ = {A, B, C, D}

**Final Answer:**

A⁺ = {A, B, C, D}

Therefore, A is a candidate key if A is minimal and the relation contains exactly these attributes.

### Example 2

Given:

R(A, B, C, D, E)

F = {A → B, B → C, CD → E}

Find A⁺.

**Step 1:**

A⁺ = {A}

**Step 2: Apply A → B**

A⁺ = {A, B}

**Step 3: Apply B → C**

A⁺ = {A, B, C}

**Step 4: Check CD → E**

Cannot apply because D is not present.

Final:

A⁺ = {A, B, C}

### Example 3

Given:

R(A, B, C, D)

F = {A → B, B → A, BC → D}

Find (AC)⁺.

**Step 1:**

(AC)⁺ = {A, C}

**Step 2: Apply A → B**

(AC)⁺ = {A, B, C}

**Step 3: Apply BC → D**

(AC)⁺ = {A, B, C, D}

Final:

(AC)⁺ = {A, B, C, D}

Therefore, AC is a superkey.

However, it is not a candidate key because A alone determines B, but A alone does not determine C or D. In this example, AC is minimal and therefore is also a candidate key.

---

# 9. Armstrong's Axioms

Armstrong's Axioms are a set of inference rules used to derive functional dependencies.

They were introduced by William W. Armstrong.

There are three basic axioms:

1. Reflexivity
2. Augmentation
3. Transitivity

These rules are sound and complete for functional dependency inference.

## 9.1 Reflexivity Rule

If Y is a subset of X, then X → Y.

Example:

AB → A

ABC → BC

A → A

## 9.2 Augmentation Rule

If X → Y, then XZ → YZ.

Example:

Given:

A → B

Add C to both sides:

AC → BC

## 9.3 Transitivity Rule

If X → Y and Y → Z, then X → Z.

Example:

A → B

B → C

Therefore:

A → C

### Summary of Armstrong's Axioms

| Rule | Formula |
|---|---|
| Reflexivity | If Y ⊆ X, then X → Y |
| Augmentation | If X → Y, then XZ → YZ |
| Transitivity | If X → Y and Y → Z, then X → Z |

---

## 10. Derived Rules of Armstrong's Axioms

The following rules can be derived from the three basic axioms.

### 10.1 Union Rule

If:

X → Y

X → Z

Then:

X → YZ

Example:

A → B

A → C

Therefore:

A → BC

### 10.2 Decomposition Rule

If:

X → YZ

Then:

X → Y

X → Z

Example:

A → BC

Therefore:

A → B

A → C

### 10.3 Pseudotransitivity Rule

If:

X → Y

WY → Z

Then:

WX → Z

Example:

A → B

BC → D

Therefore:

AC → D

### 10.4 Composition Rule

If:

X → Y

Z → W

Then:

XZ → YW

Example:

A → B

C → D

Therefore:

AC → BD

### 10.5 Self-Determination Rule

Every attribute determines itself.

A → A

### Important Formula Table

| Rule | Functional Dependency |
|---|---|
| Reflexivity | X → Y, if Y ⊆ X |
| Augmentation | XZ → YZ |
| Transitivity | X → Z, if X → Y and Y → Z |
| Union | X → YZ |
| Decomposition | X → Y and X → Z |
| Pseudotransitivity | WX → Z |
| Composition | XZ → YW |

**Exam Point:** Union, Decomposition and Pseudotransitivity are derived rules, not the three basic Armstrong axioms.

---

# 11. Equivalence of Two Functional Dependency Sets

Two sets of functional dependencies F and G are equivalent if they imply exactly the same functional dependencies.

It is represented as:

**F⁺ = G⁺**

Where:
- F⁺ = Closure of F
- G⁺ = Closure of G

### Conditions for Equivalence

F and G are equivalent if:

1. Every FD in F can be derived from G.
2. Every FD in G can be derived from F.

In other words:

F⁺ = G⁺

### Example

Given:

F = {A → B, B → C}

G = {A → B, B → C, A → C}

Are F and G equivalent?

**Step 1:**

From F:

A → B

B → C

By transitivity:

A → C

Therefore, all dependencies in G can be derived from F.

**Step 2:**

All dependencies in F are already present in G.

Therefore:

F⁺ = G⁺

Hence, F and G are equivalent.

### Important Point

Adding a functional dependency that is already implied by the existing dependencies does not change the closure of the FD set.

---

# 12. Super Key

A Super Key is a set of one or more attributes that uniquely identifies every tuple in a relation.

### Example

Consider:

R(A, B, C)

F = {A → B, B → C}

A⁺ = {A, B, C}

Therefore, A is a superkey.

Other superkeys include:

- AB
- AC
- ABC

Because each contains A, which determines all attributes.

### Properties of Super Key

1. A superkey uniquely identifies tuples.
2. It may contain unnecessary attributes.
3. Every candidate key is a superkey.
4. Every superkey contains at least one candidate key.
5. A relation can have multiple superkeys.

---

# 13. Candidate Key

A Candidate Key is a minimal superkey.

It uniquely identifies every tuple, and no proper subset of it can uniquely identify every tuple.

### Example

R(A, B, C)

F = {A → B, B → C}

A⁺ = {A, B, C}

Therefore, A is a candidate key.

AB is not a candidate key because A alone is sufficient.

### Properties

1. Every candidate key is a superkey.
2. Every candidate key is minimal.
3. A relation can have multiple candidate keys.
4. A candidate key cannot contain unnecessary attributes.
5. A candidate key may contain multiple attributes.

---

# 14. Primary Key

A Primary Key is the candidate key selected to uniquely identify tuples in a relation.

### Example

STUDENT(Student_ID, Name, Age)

Student_ID is selected as the primary key.

### Properties

1. Must be unique.
2. Cannot contain NULL values.
3. Only one primary key constraint is selected per table.
4. It can contain one or multiple attributes.
5. It provides entity integrity.

**Important:** A table can have multiple candidate keys but only one selected primary key.

---

# 15. Alternate Key

Candidate keys that are not selected as the primary key are called Alternate Keys.

Example:

STUDENT(Student_ID, Email, Name)

Suppose both Student_ID and Email uniquely identify each student.

Candidate Keys:
- Student_ID
- Email

If Student_ID is selected as the Primary Key, Email becomes an Alternate Key.

---

# 16. Foreign Key

A Foreign Key is an attribute or set of attributes in one relation that references a candidate key (commonly the primary key) of another or the same relation.

### Example

DEPARTMENT:

| Dept_ID | Dept_Name |
|---|---|
| 10 | CSE |
| 20 | IT |

EMPLOYEE:

| Emp_ID | Name | Dept_ID |
|---|---|---|
| 101 | Rahul | 10 |
| 102 | Amit | 20 |

Here:
- Dept_ID in DEPARTMENT is the Primary Key.
- Dept_ID in EMPLOYEE is the Foreign Key.

### Properties

1. Maintains referential integrity.
2. Can contain duplicate values.
3. May contain NULL if permitted.
4. Can reference a candidate key in another or the same table.
5. A table may contain multiple foreign keys.

---

# 17. Prime and Non-Prime Attributes

### Prime Attribute

An attribute that is part of at least one candidate key is called a Prime Attribute.

### Non-Prime Attribute

An attribute that is not part of any candidate key is called a Non-Prime Attribute.

### Example

Consider:

R(A, B, C, D)

Candidate Keys:

AB and AC

Prime Attributes:
- A
- B
- C

Non-Prime Attribute:
- D

Because D is not part of any candidate key.

### Important Difference

| Prime Attribute | Non-Prime Attribute |
|---|---|
| Part of at least one candidate key. | Not part of any candidate key. |
| Can belong to multiple candidate keys. | Does not belong to any candidate key. |
| Example: A, B, C. | Example: D. |

**Exam Point:** Prime attribute is defined using all candidate keys, not only the primary key.

---

# 18. Finding Candidate Keys Using Attribute Closure

This is one of the most important numerical topics for competitive examinations.

### General Method

1. Identify all attributes present on the left-hand side of FDs.
2. Identify attributes present on the right-hand side.
3. Find attributes that never appear on the right-hand side.
4. Such attributes must be included in every candidate key.
5. Calculate closures of possible attribute combinations.
6. Select minimal sets whose closure contains all relation attributes.

**Important:** Attributes absent from the RHS must be present in every candidate key, but they may not be sufficient alone.

### Example 1

Given:

R(A, B, C, D)

F = {A → B, B → C, C → D}

Find candidate key.

**Step 1: Identify RHS attributes**

RHS = {B, C, D}

Attributes not appearing on RHS = {A}

Therefore, A must be present in every candidate key.

**Step 2: Calculate A closure**

A⁺ = {A}

A → B

A⁺ = {A, B}

B → C

A⁺ = {A, B, C}

C → D

A⁺ = {A, B, C, D}

Therefore:

**Candidate Key = A**

### Example 2

Given:

R(A, B, C, D)

F = {A → B, B → A, C → D}

Find candidate keys.

**Step 1: RHS attributes**

RHS = {A, B, D}

Attributes not appearing on RHS = {C}

C must be included in every candidate key.

**Step 2: Check AC**

(AC)⁺ = {A, C}

A → B

(AC)⁺ = {A, B, C}

C → D

(AC)⁺ = {A, B, C, D}

Therefore, AC is a candidate key.

**Step 3: Check BC**

(BC)⁺ = {B, C}

B → A

(BC)⁺ = {A, B, C}

C → D

(BC)⁺ = {A, B, C, D}

Therefore, BC is also a candidate key.

Final Answer:

Candidate Keys = {AC, BC}

### Example 3

Given:

R(A, B, C, D, E)

F = {A → BC, CD → E, B → D, E → A}

Find candidate keys.

**Step 1: Identify RHS attributes**

RHS = {A, B, C, D, E}

No attribute is missing from the RHS.

Therefore, we must test combinations.

**Step 2: Calculate A closure**

A⁺ = {A}

A → BC

A⁺ = {A, B, C}

B → D

A⁺ = {A, B, C, D}

CD → E

A⁺ = {A, B, C, D, E}

Therefore, A is a candidate key.

**Step 3: Calculate E closure**

E⁺ = {E}

E → A

E⁺ = {A, E}

A → BC

E⁺ = {A, B, C, E}

B → D

E⁺ = {A, B, C, D, E}

Therefore, E is also a candidate key.

**Step 4: Calculate BC closure**

(BC)⁺ = {B, C}

B → D

(BC)⁺ = {B, C, D}

CD → E

(BC)⁺ = {B, C, D, E}

E → A

(BC)⁺ = {A, B, C, D, E}

Therefore, BC is a candidate key.

**Step 5: Calculate CD closure**

(CD)⁺ = {C, D}

CD → E

(CD)⁺ = {C, D, E}

E → A

(CD)⁺ = {A, C, D, E}

A → BC

(CD)⁺ = {A, B, C, D, E}

Therefore, CD is a candidate key.

Final Answer:

Candidate Keys = {A, E, BC, CD}

---

# 19. Minimal Cover

A Minimal Cover is an equivalent set of functional dependencies that has no redundant attributes or redundant functional dependencies.

It is also called a Minimal Basis.

### Properties of Minimal Cover

1. Every functional dependency has a single attribute on the RHS.
2. No extraneous attribute exists on the LHS.
3. No redundant functional dependency exists.
4. It is equivalent to the original FD set.

### Steps to Find Minimal Cover

**Step 1: Split RHS attributes**

Convert every FD into a single-attribute RHS.

Example:

A → BC

Becomes:

A → B

A → C

**Step 2: Remove extraneous attributes from LHS**

Check whether an attribute on the LHS can be removed without changing the closure.

**Step 3: Remove redundant functional dependencies**

Remove an FD if it can be derived from the remaining FDs.

### Example

Given:

F = {A → BC, B → C, A → B}

Find minimal cover.

**Step 1: Split RHS**

F = {
A → B,
A → C,
B → C,
A → B
}

**Step 2: Remove duplicate FD**

Remove duplicate A → B.

F = {
A → B,
A → C,
B → C
}

**Step 3: Check redundant dependencies**

A → C is redundant because:

A → B

B → C

By transitivity:

A → C

Remove A → C.

Final Minimal Cover:

**Fc = {A → B, B → C}**

---

# 20. Extraneous Attributes

An attribute is extraneous if it can be removed from a functional dependency without changing the closure of the FD set.

There are two cases.

### 20.1 Extraneous Attribute on LHS

Given:

AB → C

If A alone determines C, then B is extraneous.

Example:

F = {A → C, AB → C}

AB → C is redundant because A → C already exists.

Therefore, B is extraneous in AB → C.

### 20.2 Extraneous Attribute on RHS

Given:

A → BC

If A → B and A → C are separately implied, the RHS can be split.

In minimal-cover form, each FD must have only one attribute on the RHS.

**Important:** An extraneous attribute is not always obvious. It must be tested using functional dependency closure.

---

# 21. Canonical Cover

A Canonical Cover is a simplified set of functional dependencies equivalent to the original FD set.

It is commonly obtained by:
1. Splitting RHS attributes.
2. Removing extraneous attributes.
3. Removing redundant dependencies.
4. Combining dependencies having the same LHS, if desired.

### Example

Given:

F = {A → B, A → C, B → C}

Since A → C can be derived from:

A → B

B → C

Remove A → C.

The resulting minimal set is:

{A → B, B → C}

Alternatively, FDs with the same LHS can be combined:

{A → B, B → C}

No combination is needed in this example.

### Minimal Cover vs Canonical Cover

Terminology can vary slightly across textbooks.

| Minimal Cover | Canonical Cover |
|---|---|
| Equivalent simplified FD set. | Equivalent simplified FD set. |
| Usually has a single attribute on RHS. | Often presented with combined RHS attributes for common LHS. |
| No extraneous attributes. | No extraneous attributes. |
| No redundant FDs. | No redundant FDs. |

**Exam Note:** Many textbooks use Minimal Cover and Canonical Cover interchangeably. Follow the convention used in the question.

---

# 22. Minimal Cover Numerical Example

Given:

R(A, B, C, D)

F = {A → BC, B → C, A → B, AB → D}

Find the minimal cover.

### Step 1: Split RHS

F = {
A → B,
A → C,
B → C,
A → B,
AB → D
}

### Step 2: Remove Duplicate FD

Remove duplicate A → B.

F = {
A → B,
A → C,
B → C,
AB → D
}

### Step 3: Remove Redundant FD

A → C is redundant because:

A → B

B → C

Therefore:

A → C

Remove A → C.

F = {
A → B,
B → C,
AB → D
}

### Step 4: Remove Extraneous LHS Attributes

Check AB → D.

Since A → B, the closure of A includes B.

Calculate A⁺ using the current F:

A⁺ = {A}

A → B

A⁺ = {A, B}

B → C

A⁺ = {A, B, C}

AB → D

A⁺ = {A, B, C, D}

Therefore, A alone determines D.

So B is extraneous in AB → D.

Replace AB → D with A → D.

Final Minimal Cover:

**Fc = {A → B, B → C, A → D}**

---

# 23. Important Key Concepts: Super Key, Candidate Key and Primary Key

| Basis | Super Key | Candidate Key | Primary Key |
|---|---|---|---|
| Uniquely identifies tuples | Yes | Yes | Yes |
| Minimal | Not necessary | Yes | Yes |
| Can contain extra attributes | Yes | No | No |
| Number | Multiple possible | Multiple possible | One selected key |
| NULL allowed | Depends on constraints | No for a valid candidate key | No |
| Selected by DBA | No | No | Yes |

### Example

R(A, B, C)

F = {A → B, B → C}

A is a candidate key.

Superkeys:
- A
- AB
- AC
- ABC

Candidate Key:
- A

If A is selected as the primary key:

Primary Key:
- A

---

# 24. Important Formulas and Rules

| Concept | Formula / Rule |
|---|---|
| Functional Dependency | X → Y |
| Attribute Closure | X⁺ |
| Trivial FD | Y ⊆ X |
| Completely Non-Trivial FD | X ∩ Y = ∅ |
| Reflexivity | If Y ⊆ X, then X → Y |
| Augmentation | If X → Y, then XZ → YZ |
| Transitivity | If X → Y and Y → Z, then X → Z |
| Union | X → Y and X → Z implies X → YZ |
| Decomposition | X → YZ implies X → Y and X → Z |
| Candidate Key | Minimal Super Key |
| Super Key | X⁺ = All Attributes |
| Equivalent FD Sets | F⁺ = G⁺ |
| Degree | Number of Attributes |
| Cardinality | Number of Tuples |

---

# 25. Important One-Liners for BPSC TRE 4.0

1. RDBMS stands for Relational Database Management System.
2. RDBMS stores data in tables.
3. A row is called a tuple.
4. A column is called an attribute.
5. A relation is represented as a table.
6. Degree represents the number of attributes.
7. Cardinality represents the number of tuples.
8. Domain represents the set of allowed values.
9. Primary key cannot contain NULL.
10. Foreign key maintains referential integrity.
11. Entity integrity applies to primary keys.
12. Referential integrity applies to foreign keys.
13. Update anomalies are caused by redundancy.
14. The three anomalies are insertion, update and deletion.
15. Normalization reduces data redundancy.
16. Functional dependency is represented by X → Y.
17. The left-hand side of an FD is called the determinant.
18. The right-hand side is called the dependent.
19. A trivial FD has RHS as a subset of LHS.
20. A non-trivial FD has RHS not contained in LHS.
21. A completely non-trivial FD has no common attributes on both sides.
22. Full dependency means no proper subset of determinant can determine the dependent attribute.
23. Partial dependency is related to 2NF.
24. Transitive dependency is related to 3NF.
25. Attribute closure is represented by X⁺.
26. Attribute closure helps identify candidate keys.
27. Attribute closure is also used to test implied FDs.
28. Armstrong's Axioms were introduced by William W. Armstrong.
29. Reflexivity is a basic Armstrong axiom.
30. Augmentation is a basic Armstrong axiom.
31. Transitivity is a basic Armstrong axiom.
32. Union is a derived inference rule.
33. Decomposition is a derived inference rule.
34. Pseudotransitivity is a derived inference rule.
35. Two FD sets are equivalent if their closures are equal.
36. A superkey uniquely identifies tuples.
37. A candidate key is a minimal superkey.
38. Every candidate key is a superkey.
39. Every superkey contains at least one candidate key.
40. A primary key is a selected candidate key.
41. A table can have multiple candidate keys.
42. A table has only one selected primary key constraint.
43. Candidate keys can contain multiple attributes.
44. Alternate keys are candidate keys not selected as primary key.
45. Foreign keys can contain duplicate values.
46. A foreign key can reference a key in the same table.
47. Prime attributes belong to at least one candidate key.
48. Non-prime attributes do not belong to any candidate key.
49. A minimal cover is an equivalent simplified FD set.
50. A minimal cover has single-attribute RHS dependencies.
51. Extraneous attributes can be removed without changing the FD closure.
52. Redundant FDs can be derived from other FDs.
53. Canonical cover and minimal cover are often used interchangeably.
54. Candidate key finding is based on attribute closure.
55. Attributes not appearing on the RHS must be included in every candidate key.

---

# 26. Quick Revision Table

| Topic | Key Point |
|---|---|
| RDBMS | Data stored in tables |
| Tuple | Row |
| Attribute | Column |
| Degree | Number of columns |
| Cardinality | Number of rows |
| Functional Dependency | X → Y |
| Determinant | LHS of FD |
| Dependent | RHS of FD |
| Trivial FD | RHS ⊆ LHS |
| Full Dependency | No proper subset determines RHS |
| Partial Dependency | Proper subset of candidate key determines non-prime attribute |
| Transitive Dependency | Indirect dependency |
| Attribute Closure | X⁺ |
| Armstrong's Axioms | Reflexivity, Augmentation, Transitivity |
| Union | X → YZ |
| Decomposition | X → Y and X → Z |
| Super Key | Unique identification |
| Candidate Key | Minimal superkey |
| Primary Key | Selected candidate key |
| Foreign Key | References another or same relation's candidate key |
| Prime Attribute | Part of any candidate key |
| Non-Prime Attribute | Not part of any candidate key |
| Minimal Cover | Equivalent simplified FD set |
| Canonical Cover | Equivalent simplified FD set |

---

**The Dheeraj Academy | Learn • Practice • Succeed**
