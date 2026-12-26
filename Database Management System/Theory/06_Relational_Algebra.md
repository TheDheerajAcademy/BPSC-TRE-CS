**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter 6: Relational Algebra

## 1. Introduction to Relational Algebra

**Relational Algebra** is a procedural query language used to retrieve and manipulate data stored in relational databases.

It consists of a set of operations that take one or more relations (tables) as input and produce a new relation as output.

### Characteristics

1. It is a procedural query language.
2. It operates on relations (tables).
3. It takes one or more relations as input.
4. It produces a relation as output.
5. It forms the theoretical foundation of relational database query processing.
6. It is used to express database queries mathematically.

### Example

Consider the following Student relation:

| Roll_No | Name | City |
|---|---|---|
| 101 | Amit | Patna |
| 102 | Rahul | Delhi |
| 103 | Neha | Ranchi |
| 104 | Ravi | Patna |

Suppose we want to retrieve students who belong to Patna.

Relational Algebra expression:

```text
σ City = 'Patna' (Student)
```

Here:
- σ = Selection operator.
- City = 'Patna' = Condition.
- Student = Relation.

**Result:**

| Roll_No | Name | City |
|---|---|---|
| 101 | Amit | Patna |
| 104 | Ravi | Patna |

---

## 2. Basic Operations of Relational Algebra

There are six fundamental operations:

| Operation | Symbol | Purpose |
|---|---|---|
| Selection | σ | Selects rows |
| Projection | π | Selects columns |
| Union | ∪ | Combines tuples |
| Set Difference | − | Finds tuples in one relation but not another |
| Cartesian Product | × | Combines every tuple of two relations |
| Rename | ρ | Renames a relation or its attributes |

**Important:** Selection, Projection, Union, Set Difference, Cartesian Product and Rename are the six fundamental relational algebra operations.

---

## 3. Selection Operator (σ)

The **Selection Operator** selects rows (tuples) from a relation that satisfy a given condition.

### Symbol

```text
σ
```

### Syntax

```text
σ condition (Relation)
```

### Example

Student Relation:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 65 |
| 103 | Neha | 90 |
| 104 | Ravi | 70 |

Query: Find students who scored more than 80 marks.

Relational Algebra:

```text
σ Marks > 80 (Student)
```

Result:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 103 | Neha | 90 |

### Selection Conditions

Selection can use comparison operators:

- = Equal to
- ≠ Not equal to
- Greater than
- Less than
- ≥ Greater than or equal to
- ≤ Less than or equal to

Logical operators:

- ∧ AND
- ∨ OR
- ¬ NOT

### Example Using AND

Find students who scored more than 70 and belong to Patna.

```text
σ Marks > 70 ∧ City = 'Patna' (Student)
```

### Important Properties

1. Selection operates on rows.
2. It does not change the number of attributes.
3. The result contains only tuples satisfying the condition.
4. The number of resulting tuples cannot exceed the original number.

### Selection Cardinality

If relation R contains n tuples:

```text
0 ≤ |σ condition (R)| ≤ n
```

---

## 4. Projection Operator (π)

The **Projection Operator** selects specific columns (attributes) from a relation.

### Symbol

```text
π
```

### Syntax

```text
π attribute1, attribute2 (Relation)
```

### Example

Student Relation:

| Roll_No | Name | City |
|---|---|---|
| 101 | Amit | Patna |
| 102 | Rahul | Delhi |
| 103 | Neha | Ranchi |
| 104 | Ravi | Patna |

Query: Display only student names.

Relational Algebra:

```text
π Name (Student)
```

Result:

| Name |
|---|
| Amit |
| Rahul |
| Neha |
| Ravi |

### Example: Multiple Attributes

```text
π Name, City (Student)
```

Result:

| Name | City |
|---|---|
| Amit | Patna |
| Rahul | Delhi |
| Neha | Ranchi |
| Ravi | Patna |

### Important Properties

1. Projection operates on columns.
2. It removes unwanted attributes.
3. Duplicate tuples are eliminated under classical relational algebra set semantics.
4. The number of attributes in the result cannot exceed the original number.

### Projection Cardinality

If relation R contains n tuples:

```text
0 ≤ |π attributes (R)| ≤ n
```

**Important Exam Point:** Projection eliminates duplicate tuples in classical relational algebra.

---

## 5. Selection vs Projection

| Basis | Selection | Projection |
|---|---|---|
| Symbol | σ | π |
| Operation | Row selection | Column selection |
| Works on | Tuples | Attributes |
| Condition | Uses a condition | Uses attribute names |
| Duplicate removal | Does not normally remove duplicates independently | Removes duplicate tuples |
| Result | Selected rows | Selected columns |

**Remember:**
- Selection = Horizontal subset (rows).
- Projection = Vertical subset (columns).

---

## 6. Union Operator (∪)

The **Union Operator** combines all distinct tuples from two relations.

### Symbol

```text
∪
```

### Syntax

```text
R ∪ S
```

### Union Compatibility

Two relations must be union-compatible to perform union.

Conditions:

1. Both relations must have the same number of attributes.
2. Corresponding attributes must have compatible domains or data types.
3. Corresponding attributes should represent compatible information.

### Example

Relation R:

| Roll_No |
|---|
| 101 |
| 102 |
| 103 |

Relation S:

| Roll_No |
|---|
| 103 |
| 104 |
| 105 |

Relational Algebra:

```text
R ∪ S
```

Result:

| Roll_No |
|---|
| 101 |
| 102 |
| 103 |
| 104 |
| 105 |

Duplicate value 103 appears only once.

### Important Properties

1. Union is a binary operation.
2. It requires union-compatible relations.
3. It eliminates duplicate tuples.
4. It is commutative.

```text
R ∪ S = S ∪ R
```

5. It is associative.

```text
(R ∪ S) ∪ T = R ∪ (S ∪ T)
```

---

## 7. Set Difference Operator (−)

The **Set Difference Operator** returns tuples that are present in the first relation but not in the second relation.

### Symbol

```text
−
```

### Syntax

```text
R − S
```

### Example

Relation R:

| Roll_No |
|---|
| 101 |
| 102 |
| 103 |
| 104 |

Relation S:

| Roll_No |
|---|
| 103 |
| 104 |
| 105 |

Relational Algebra:

```text
R − S
```

Result:

| Roll_No |
|---|
| 101 |
| 102 |

### Important Properties

1. Both relations must be union-compatible.
2. It is a binary operation.
3. It is not commutative.

```text
R − S ≠ S − R
```

4. It is not associative in general.

### Example of Reverse Difference

```text
S − R
```

Result:

| Roll_No |
|---|
| 105 |

**Exam Point:** R − S and S − R generally produce different results.

---

## 8. Union vs Set Difference

| Basis | Union | Set Difference |
|---|---|---|
| Symbol | ∪ | − |
| Purpose | Combines tuples | Finds tuples present only in first relation |
| Compatibility | Required | Required |
| Commutative | Yes | No |
| Duplicate tuples | Eliminated | Set semantics |
| Example | R ∪ S | R − S |

---

## 9. Cartesian Product (×)

The **Cartesian Product** combines every tuple of one relation with every tuple of another relation.

### Symbol

```text
×
```

### Syntax

```text
R × S
```

### Example

Relation R:

| A |
|---|
| 1 |
| 2 |

Relation S:

| B |
|---|
| X |
| Y |
| Z |

Relational Algebra:

```text
R × S
```

Result:

| A | B |
|---|---|
| 1 | X |
| 1 | Y |
| 1 | Z |
| 2 | X |
| 2 | Y |
| 2 | Z |

Every tuple of R is combined with every tuple of S.

### Cardinality Formula

If:
- R contains m tuples.
- S contains n tuples.

Then:

```text
|R × S| = m × n
```

### Degree Formula

If:
- R contains p attributes.
- S contains q attributes.

Then:

```text
Degree (R × S) = p + q
```

### Important Points

1. Cartesian product is a binary operation.
2. It does not require union compatibility.
3. It combines every tuple of R with every tuple of S.
4. It may produce a large number of tuples.
5. It is used as a foundation for join operations.

---

## 10. Rename Operator (ρ)

The **Rename Operator** is used to rename a relation or its attributes.

### Symbol

```text
ρ
```

### Purpose

1. Renames a relation.
2. Renames attributes.
3. Helps avoid ambiguity.
4. Useful when the same relation is used more than once.

### Example 1: Rename Relation

```text
ρ Employee (Staff)
```

This renames relation Staff as Employee.

### Example 2: Rename Attributes

```text
ρ Employee (E_ID, E_Name, Salary) (Staff)
```

This renames:
- Staff as Employee.
- ID as E_ID.
- Name as E_Name.
- Salary remains Salary.

### Example 3: Rename Relation and Attributes

Suppose we have a relation Student.

```text
ρ S (Roll_No, Student_Name, City) (Student)
```

The resulting relation is named S and its attributes are renamed.

**Important Point:** Rename does not change the actual data; it changes the name of the relation or its attributes.

---

## 11. Additional or Derived Relational Algebra Operators

The following operations are derived from the fundamental operations:

1. Intersection.
2. Join.
3. Natural Join.
4. Theta Join.
5. Equi Join.
6. Division.
7. Assignment.

---

## 12. Intersection Operator (∩)

The **Intersection Operator** returns tuples that are common to both relations.

### Symbol

```text
∩
```

### Syntax

```text
R ∩ S
```

### Example

Relation R:

| Roll_No |
|---|
| 101 |
| 102 |
| 103 |

Relation S:

| Roll_No |
|---|
| 102 |
| 103 |
| 104 |

Result:

| Roll_No |
|---|
| 102 |
| 103 |

### Important Properties

1. Both relations must be union-compatible.
2. It returns only common tuples.
3. It is commutative.

```text
R ∩ S = S ∩ R
```

4. It is associative.

```text
(R ∩ S) ∩ T = R ∩ (S ∩ T)
```

### Derived Operation

Intersection can be expressed using set difference:

```text
R ∩ S = R − (R − S)
```

---

## 13. Join Operator (⋈)

A **Join Operation** combines related tuples from two relations based on a specified condition.

It is one of the most important operations in relational algebra.

### Symbol

```text
⋈
```

### General Syntax

```text
R ⋈ condition S
```

### Example

Student Relation:

| Roll_No | Name |
|---|---|
| 101 | Amit |
| 102 | Rahul |
| 103 | Neha |

Marks Relation:

| Roll_No | Marks |
|---|---|
| 101 | 85 |
| 102 | 90 |
| 104 | 70 |

Join Condition:

```text
Student.Roll_No = Marks.Roll_No
```

Relational Algebra:

```text
Student ⋈ Student.Roll_No = Marks.Roll_No Marks
```

Result:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 90 |

Only matching records are returned.

---

## 14. Types of Join

Important types of joins:

1. Theta Join.
2. Equi Join.
3. Natural Join.
4. Inner Join.
5. Outer Join.
6. Left Outer Join.
7. Right Outer Join.
8. Full Outer Join.
9. Self Join.

### A. Theta Join (⋈θ)

Theta Join combines tuples based on a general comparison condition.

Conditions may include:

- =
- ≠
- Greater than
- Less than
- ≥
- ≤

### Example

```text
Employee ⋈ Employee.Salary > Department.Budget Department
```

It combines tuples satisfying the given comparison condition.

### Formula

```text
R ⋈θ S = σθ (R × S)
```

Theta Join is equivalent to applying selection on the Cartesian product.

### B. Equi Join

Equi Join is a special type of Theta Join that uses only equality (=) as the join condition.

Example:

```text
Employee ⋈ Employee.Dept_ID = Department.Dept_ID Department
```

**Important:** Equi Join retains both join columns in the result unless a separate projection removes one.

### C. Natural Join (⋈)

Natural Join automatically joins two relations using attributes having the same name and compatible domains.

### Example

Employee:

| Emp_ID | Name | Dept_ID |
|---|---|---|
| 1 | Amit | 10 |
| 2 | Rahul | 20 |

Department:

| Dept_ID | Dept_Name |
|---|---|
| 10 | HR |
| 20 | IT |

Relational Algebra:

```text
Employee ⋈ Department
```

Result:

| Emp_ID | Name | Dept_ID | Dept_Name |
|---|---|---|---|
| 1 | Amit | 10 | HR |
| 2 | Rahul | 20 | IT |

### Characteristics of Natural Join

1. Joins using common attribute names.
2. Requires compatible domains for common attributes.
3. Removes duplicate copies of common join attributes.
4. Uses equality matching.
5. Does not require an explicitly written join condition.

**Important Exam Point:** Natural Join is a special type of Equi Join in which duplicate join columns are removed.

---

## 15. Theta Join vs Equi Join vs Natural Join

| Basis | Theta Join | Equi Join | Natural Join |
|---|---|---|---|
| Condition | Any comparison | Equality only | Equality on common attributes |
| Symbol | ⋈θ | ⋈= | ⋈ |
| Common attributes | Not necessary | Not necessary | Required for natural matching |
| Duplicate join columns | Retained | Retained | Removed |
| Condition | Explicit | Explicit | Automatically determined |

---

## 16. Outer Join

An **Outer Join** returns matching tuples along with non-matching tuples from one or both relations.

Missing values are represented by NULL.

There are three main types:

1. Left Outer Join.
2. Right Outer Join.
3. Full Outer Join.

### A. Left Outer Join (⟕)

Returns all tuples from the left relation and matching tuples from the right relation.

Non-matching right-side attributes are filled with NULL.

### Example

Student:

| Roll_No | Name |
|---|---|
| 101 | Amit |
| 102 | Rahul |
| 103 | Neha |

Marks:

| Roll_No | Marks |
|---|---|
| 101 | 85 |
| 102 | 90 |

Result of Left Outer Join:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 90 |
| 103 | Neha | NULL |

### B. Right Outer Join (⟖)

Returns all tuples from the right relation and matching tuples from the left relation.

Example:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 90 |

If Marks contains an additional Roll_No 104:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 90 |
| 104 | NULL | 70 |

### C. Full Outer Join (⟗)

Returns all matching and non-matching tuples from both relations.

Example:

Student:

| Roll_No | Name |
|---|---|
| 101 | Amit |
| 102 | Rahul |
| 103 | Neha |

Marks:

| Roll_No | Marks |
|---|---|
| 101 | 85 |
| 102 | 90 |
| 104 | 70 |

Result:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 90 |
| 103 | Neha | NULL |
| 104 | NULL | 70 |

### Outer Join Summary

| Join Type | Returned Tuples |
|---|---|
| Left Outer Join | All left tuples and matching right tuples |
| Right Outer Join | All right tuples and matching left tuples |
| Full Outer Join | All tuples from both relations |

---

## 17. Division Operator (÷)

The **Division Operator** is used to find tuples in one relation that are associated with all tuples in another relation.

It is especially useful for queries involving the word "ALL".

### Symbol

```text
÷
```

### Example

Consider the Enrolled relation:

| Student | Subject |
|---|---|
| Amit | DBMS |
| Amit | OS |
| Rahul | DBMS |
| Rahul | OS |
| Neha | DBMS |

Consider the Required relation:

| Subject |
|---|
| DBMS |
| OS |

Query: Find students who have enrolled in all required subjects.

Relational Algebra:

```text
Enrolled ÷ Required
```

Result:

| Student |
|---|
| Amit |
| Rahul |

Neha is not included because she has enrolled only in DBMS.

### Important Characteristics

1. Division is a derived relational algebra operation.
2. It is used for "for all" queries.
3. It is useful for finding entities related to every tuple in another relation.

### Degree Formula

If:
- R has n attributes.
- S has m attributes.
- All attributes of S are included in R.

Then:

```text
Degree (R ÷ S) = n − m
```

### Example

If:
- R has 3 attributes.
- S has 2 attributes.

Then:

```text
Degree (R ÷ S) = 3 − 2 = 1
```

The result contains one attribute.

---

## 18. Assignment Operator (←)

The Assignment Operator stores the result of a relational algebra expression in a temporary relation.

### Symbol

```text
←
```

### Example

```text
T ← σ Marks > 80 (Student)
```

Here:
- T is a temporary relation.
- The result of the selection operation is assigned to T.

Another example:

```text
A ← Student ∪ Teacher
```

The result of the union is assigned to relation A.

**Important Point:** Assignment helps in writing complex relational algebra expressions in multiple steps.

---

## 19. Fundamental vs Derived Operations

| Fundamental Operations | Symbol |
|---|---|
| Selection | σ |
| Projection | π |
| Union | ∪ |
| Set Difference | − |
| Cartesian Product | × |
| Rename | ρ |

| Derived Operations | Symbol |
|---|---|
| Intersection | ∩ |
| Join | ⋈ |
| Natural Join | ⋈ |
| Theta Join | ⋈θ |
| Division | ÷ |
| Assignment | ← |

**Note:** Some textbooks classify operations differently. The six fundamental operations listed above are the standard basic set.

---

## 20. Important Laws and Properties of Relational Algebra

### 1. Commutative Laws

Union:

```text
R ∪ S = S ∪ R
```

Intersection:

```text
R ∩ S = S ∩ R
```

Cartesian Product:

```text
R × S ≠ S × R
```

The Cartesian products have corresponding tuple combinations, but their attribute order may differ.

### 2. Associative Laws

Union:

```text
(R ∪ S) ∪ T = R ∪ (S ∪ T)
```

Intersection:

```text
(R ∩ S) ∩ T = R ∩ (S ∩ T)
```

### 3. Idempotent Laws

Union:

```text
R ∪ R = R
```

Intersection:

```text
R ∩ R = R
```

Selection:

```text
σ condition (σ condition (R))
= σ condition (R)
```

Projection:

```text
π attributes (π attributes (R))
= π attributes (R)
```

### 4. Selection Cascading

```text
σ C1 ∧ C2 (R)
=
σ C1 (σ C2 (R))
```

Multiple selection conditions can be applied in separate steps.

### 5. Selection Commutativity

```text
σ C1 (σ C2 (R))
=
σ C2 (σ C1 (R))
```

### 6. Projection Cascading

If attribute set A is a subset of B:

```text
π A (π B (R)) = π A (R)
```

### 7. Selection and Projection

When selection condition C uses only attributes retained by projection:

```text
π A (σ C (R))
=
σ C (π A (R))
```

This is valid when all attributes required by C are included in A.

---

## 21. Relational Algebra vs SQL

| Basis | Relational Algebra | SQL |
|---|---|---|
| Type | Procedural query language | Declarative query language |
| Expression | Mathematical operators | English-like commands |
| Output | Relation | Result set |
| Duplicate handling | Set semantics | Duplicates may be retained unless DISTINCT is used |
| Purpose | Theoretical foundation | Practical database querying |
| Example | σ Marks > 80 (Student) | SELECT * FROM Student WHERE Marks > 80; |

### Important Point

Relational Algebra is procedural because it specifies operations to obtain the result.

SQL is primarily declarative because the user specifies what data is required, not the exact sequence of operations.

---

## 22. Important Formulas for BPSC TRE

### Cartesian Product Cardinality

```text
|R × S| = |R| × |S|
```

### Cartesian Product Degree

```text
Degree (R × S) = Degree (R) + Degree (S)
```

### Selection Cardinality

```text
0 ≤ |σ condition (R)| ≤ |R|
```

### Projection Cardinality

```text
0 ≤ |π attributes (R)| ≤ |R|
```

### Division Degree

```text
Degree (R ÷ S) = Degree (R) − Degree (S)
```

### Join Formula

```text
R ⋈θ S = σθ (R × S)
```

### Intersection Formula

```text
R ∩ S = R − (R − S)
```

---

## 23. Important One-Liners for BPSC TRE 4.0

1. Relational Algebra is a procedural query language.
2. Relational Algebra operates on relations.
3. The output of a relational algebra operation is a relation.
4. Selection is represented by σ.
5. Projection is represented by π.
6. Union is represented by ∪.
7. Set Difference is represented by −.
8. Cartesian Product is represented by ×.
9. Rename is represented by ρ.
10. Selection selects rows.
11. Projection selects columns.
12. Projection eliminates duplicate tuples under set semantics.
13. Selection does not normally eliminate duplicate tuples independently.
14. Union requires union-compatible relations.
15. Set Difference requires union-compatible relations.
16. Union is commutative.
17. Set Difference is not commutative.
18. Cartesian Product combines every tuple of two relations.
19. Cartesian Product cardinality is the product of input cardinalities.
20. Cartesian Product degree is the sum of input degrees.
21. Rename changes the name of a relation or its attributes.
22. Intersection returns common tuples.
23. Intersection is commutative.
24. Theta Join uses a general comparison condition.
25. Equi Join uses equality as its condition.
26. Natural Join uses common attribute names.
27. Natural Join removes duplicate copies of common join attributes.
28. Equi Join generally retains both join columns.
29. Theta Join is equivalent to selection on Cartesian Product.
30. Inner Join returns matching tuples.
31. Left Outer Join preserves all left-side tuples.
32. Right Outer Join preserves all right-side tuples.
33. Full Outer Join preserves tuples from both relations.
34. NULL represents missing attribute values in outer join results.
35. Division is used for "for all" queries.
36. Assignment stores an intermediate result.
37. Relational Algebra is the theoretical foundation of relational query processing.
38. SQL is primarily a declarative language.
39. Relational Algebra uses set semantics.
40. Selection conditions can use AND, OR and NOT.
41. Selection operations can be cascaded.
42. Projection can reduce the number of attributes.
43. A join combines related tuples from two relations.
44. Union and Intersection are associative.
45. Natural Join is a special form of Equi Join.

---

## 24. Quick Revision Table

| Operator | Symbol | Function |
|---|---|---|
| Selection | σ | Select rows |
| Projection | π | Select columns |
| Union | ∪ | Combine tuples |
| Set Difference | − | Tuples in first relation only |
| Cartesian Product | × | Combine every tuple |
| Rename | ρ | Rename relation/attributes |
| Intersection | ∩ | Common tuples |
| Theta Join | ⋈θ | Join using comparison |
| Equi Join | ⋈= | Join using equality |
| Natural Join | ⋈ | Join on common attributes |
| Left Outer Join | ⟕ | Preserve left relation |
| Right Outer Join | ⟖ | Preserve right relation |
| Full Outer Join | ⟗ | Preserve both relations |
| Division | ÷ | Find tuples related to all |
| Assignment | ← | Store intermediate result |

---

**The Dheeraj Academy | Making Complex Concepts Simple**

**Next Chapter: Chapter 7 – SQL**
