**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter 8: Relational Calculus

## 1. Introduction to Relational Calculus

**Relational Calculus** is a non-procedural query language used to retrieve data from relational databases.

It describes **what data is required**, rather than specifying how to retrieve it.

Relational Calculus is based on mathematical predicate logic.

### Characteristics

1. It is a non-procedural query language.
2. It is based on predicate logic.
3. It specifies the conditions that retrieved data must satisfy.
4. It does not specify the sequence of operations.
5. It is a theoretical foundation of relational database query languages.
6. It is closely related to first-order logic.

### Example

Consider the following Student relation:

| Roll_No | Name | City | Marks |
|---|---|---|---|
| 101 | Amit | Patna | 85 |
| 102 | Rahul | Delhi | 65 |
| 103 | Neha | Ranchi | 90 |
| 104 | Ravi | Patna | 70 |

Suppose we want to retrieve students who scored more than 80 marks.

In relational calculus, we specify the condition:

```text
Student(s) AND s.Marks > 80
```

The system retrieves tuples satisfying this condition.

---

## 2. Types of Relational Calculus

Relational Calculus is mainly divided into two types:

1. Tuple Relational Calculus (TRC).
2. Domain Relational Calculus (DRC).

| Basis | TRC | DRC |
|---|---|---|
| Full Form | Tuple Relational Calculus | Domain Relational Calculus |
| Variables | Tuple variables | Domain variables |
| Variables represent | Entire tuples | Individual attribute values |
| Focus | Rows | Individual column values |
| Based on | Tuple variables | Domain variables |
| General form | {t \| P(t)} | {<x1, x2, ... xn> \| P(x1, x2, ... xn)} |

**Remember:**
- TRC = Tuple variables.
- DRC = Domain variables.

---

## 3. Predicate Logic

Relational Calculus uses predicate logic to specify conditions.

A predicate is a logical expression that can be TRUE or FALSE for a given set of values.

### Example

```text
Marks > 80
```

This predicate is TRUE for marks greater than 80 and FALSE otherwise.

### Common Logical Operators

| Operator | Meaning |
|---|---|
| ∧ | AND |
| ∨ | OR |
| ¬ | NOT |
| → | Implication |
| ↔ | Equivalence |

### Quantifiers

Relational Calculus uses two important quantifiers:

1. Existential Quantifier (∃).
2. Universal Quantifier (∀).

### A. Existential Quantifier (∃)

It means **there exists at least one** value satisfying a condition.

Example:

```text
∃x (x > 10)
```

Meaning: There exists at least one value of x greater than 10.

### B. Universal Quantifier (∀)

It means **for all** values, the specified condition must be true.

Example:

```text
∀x (x > 0)
```

Meaning: For every value of x, x must be greater than zero.

### Existential vs Universal Quantifier

| Basis | Existential (∃) | Universal (∀) |
|---|---|---|
| Meaning | There exists | For all |
| Condition | At least one value | Every value |
| Logical interpretation | OR-like | AND-like |
| Example | ∃x P(x) | ∀x P(x) |

**Important Exam Point:**
- ∃ represents existence.
- ∀ represents universality.

---

## 4. Tuple Relational Calculus (TRC)

**Tuple Relational Calculus (TRC)** is a non-procedural query language in which variables represent complete tuples (rows) of a relation.

It specifies the conditions that a tuple must satisfy to be included in the result.

### General Syntax

```text
{ t | P(t) }
```

Where:

- t = Tuple variable.
- P(t) = Predicate or condition.
- | = Such that.

The expression means:

"Find all tuples t such that predicate P(t) is TRUE."

### Example

Consider Student:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 65 |
| 103 | Neha | 90 |
| 104 | Ravi | 70 |

Query: Find all students whose marks are greater than 80.

TRC Expression:

```text
{ t | Student(t) AND t.Marks > 80 }
```

Result:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 103 | Neha | 90 |

### Explanation

- Student(t) means t is a tuple of the Student relation.
- t.Marks > 80 specifies the selection condition.
- The result contains tuples satisfying both conditions.

### Example 2: Find Students from Patna

```text
{ t | Student(t) AND t.City = 'Patna' }
```

### Example 3: Find Students Whose Marks Are Greater Than 70

```text
{ t | Student(t) AND t.Marks > 70 }
```

### Important Characteristics of TRC

1. Variables represent entire tuples.
2. It is non-procedural.
3. It uses predicates to specify conditions.
4. It uses logical operators and quantifiers.
5. It can express selection and projection-like queries.

---

## 5. Existential Quantifier in TRC

The existential quantifier (∃) is used when at least one tuple must satisfy a condition.

### Example

Consider the following relations:

**Student**

| Roll_No | Name |
|---|---|
| 101 | Amit |
| 102 | Rahul |
| 103 | Neha |

**Enrollment**

| Roll_No | Course |
|---|---|
| 101 | DBMS |
| 102 | OS |
| 103 | DBMS |

Query: Find students enrolled in DBMS.

TRC Expression:

```text
{ t |
    Student(t) AND
    ∃e (Enrollment(e) AND
        e.Roll_No = t.Roll_No AND
        e.Course = 'DBMS')
}
```

Result:

| Roll_No | Name |
|---|---|
| 101 | Amit |
| 103 | Neha |

### Explanation

- t represents a student tuple.
- e represents an enrollment tuple.
- ∃e means at least one matching enrollment tuple exists.
- The Roll_No values must match.
- The course must be DBMS.

**Important:** Existential quantification is commonly used to express queries involving existence or matching records.

---

## 6. Universal Quantifier in TRC

The universal quantifier (∀) is used when a condition must be satisfied by every tuple in a specified set.

### Example

Consider the following relation:

**Enrollment**

| Student | Subject |
|---|---|
| Amit | DBMS |
| Amit | OS |
| Rahul | DBMS |
| Rahul | OS |
| Neha | DBMS |

**Required_Subject**

| Subject |
|---|
| DBMS |
| OS |

Query: Find students enrolled in all required subjects.

TRC Expression:

```text
{ t |
    Student(t) AND
    ∀r (
        Required_Subject(r)
        →
        ∃e (
            Enrollment(e) AND
            e.Student = t.Name AND
            e.Subject = r.Subject
        )
    )
}
```

Result:

| Student |
|---|
| Amit |
| Rahul |

### Explanation

- t represents a student.
- r represents a required subject.
- ∀r means every required subject must be considered.
- ∃e checks whether the student is enrolled in that subject.
- A student is selected only if every required subject has a matching enrollment.

**Important Exam Point:** Universal quantification is useful for queries involving the phrase "all".

---

## 7. Domain Relational Calculus (DRC)

**Domain Relational Calculus (DRC)** is a non-procedural query language in which variables represent individual attribute values rather than complete tuples.

### General Syntax

```text
{ <x1, x2, ..., xn> | P(x1, x2, ..., xn) }
```

Where:

- x1, x2, ..., xn = Domain variables.
- P = Predicate or condition.
- The expression returns attribute-value combinations satisfying the predicate.

### Example

Consider the Student relation:

| Roll_No | Name | Marks |
|---|---|---|
| 101 | Amit | 85 |
| 102 | Rahul | 65 |
| 103 | Neha | 90 |
| 104 | Ravi | 70 |

Query: Find the names of students who scored more than 80 marks.

DRC Expression:

```text
{ <n> |
    ∃r ∃m (
        Student(r, n, m) AND m > 80
    )
}
```

Result:

| Name |
|---|
| Amit |
| Neha |

### Explanation

- r represents Roll_No.
- n represents Name.
- m represents Marks.
- Student(r, n, m) represents a tuple in the Student relation.
- m > 80 specifies the required condition.
- ∃r and ∃m mean that suitable values of Roll_No and Marks must exist.

### Important Characteristics

1. Variables represent individual attribute values.
2. It is non-procedural.
3. It is based on predicate logic.
4. It uses logical operators and quantifiers.
5. It specifies conditions on attribute values.

---

## 8. DRC Examples

Consider the relation:

```text
Student(Roll_No, Name, City, Marks)
```

### Example 1: Find All Student Names

```text
{ <n> |
    ∃r ∃c ∃m (
        Student(r, n, c, m)
    )
}
```

### Example 2: Find Names of Students from Patna

```text
{ <n> |
    ∃r ∃m (
        Student(r, n, 'Patna', m)
    )
}
```

### Example 3: Find Names of Students Scoring More Than 80

```text
{ <n> |
    ∃r ∃c ∃m (
        Student(r, n, c, m) AND
        m > 80
    )
}
```

### Example 4: Find Roll Numbers of Students Scoring Less Than 70

```text
{ <r> |
    ∃n ∃c ∃m (
        Student(r, n, c, m) AND
        m < 70
    )
}
```

### Example 5: Find Names of Students from Delhi or Patna

```text
{ <n> |
    ∃r ∃m (
        Student(r, n, 'Delhi', m)
        OR
        Student(r, n, 'Patna', m)
    )
}
```

**Note:** These examples assume the relation attributes appear in the stated order and that the variables have compatible domains.

---

## 9. Free Variables and Bound Variables

Free and bound variables are important concepts in relational calculus.

### A. Free Variable

A variable is called a **Free Variable** if it is not within the scope of a quantifier.

It contributes to the output of the expression.

Example:

```text
{ t | Student(t) AND t.Marks > 80 }
```

Here, t is a free variable.

### B. Bound Variable

A variable is called a **Bound Variable** if it is within the scope of a quantifier such as ∃ or ∀.

Example:

```text
{ t |
    Student(t) AND
    ∃e (Enrollment(e) AND e.Roll_No = t.Roll_No)
}
```

Here:
- t is a free variable.
- e is a bound variable.

### Comparison

| Basis | Free Variable | Bound Variable |
|---|---|---|
| Meaning | Not quantified within its scope | Quantified using ∃ or ∀ |
| Role | Helps determine output | Used to express logical conditions |
| Example | t in {t \| Student(t)} | e in ∃e Enrollment(e) |

**Important Exam Point:** The free variables of a safe relational calculus expression determine the values returned by the query.

---

## 10. Safe and Unsafe Expressions

Relational Calculus expressions should be safe to ensure that query results are finite and based on the database domain.

### Safe Expression

A **Safe Expression** produces a finite result based on values present in the database or constants appearing in the expression.

Example:

```text
{ t | Student(t) AND t.Marks > 80 }
```

This expression returns only tuples from the Student relation that satisfy the condition.

### Unsafe Expression

An **Unsafe Expression** may produce an infinite result or values not restricted to the database.

Example:

```text
{ t | NOT Student(t) }
```

If the domain is unlimited, this expression may describe all possible tuples that are not in Student.

### Important Points

1. Safe expressions produce finite results.
2. Unsafe expressions may produce infinite results.
3. Safety is important for practical query evaluation.
4. Relational Calculus used for relational databases is generally restricted to safe expressions.

### Safe vs Unsafe Expressions

| Basis | Safe Expression | Unsafe Expression |
|---|---|---|
| Result | Finite | May be infinite |
| Domain | Restricted to relevant database values | May include unrestricted values |
| Practical use | Suitable for database queries | Not suitable for unrestricted evaluation |
| Main concern | Finite result | Infinite or unbounded result |

---

## 11. Tuple Relational Calculus vs Domain Relational Calculus

| Basis | TRC | DRC |
|---|---|---|
| Full Form | Tuple Relational Calculus | Domain Relational Calculus |
| Variables | Tuple variables | Domain variables |
| Represents | Entire tuple | Individual attribute value |
| Focus | Rows | Attribute values |
| General Syntax | {t \| P(t)} | {<x1, x2, ... xn> \| P(x1, x2, ... xn)} |
| Output | Tuples | Attribute-value combinations |
| Nature | Non-procedural | Non-procedural |
| Foundation | Predicate logic | Predicate logic |

### Remember

- TRC works with complete tuples.
- DRC works with individual attribute values.
- Both are non-procedural.
- Both are based on predicate logic.

---

## 12. Relational Algebra vs Relational Calculus

This is one of the most important comparisons for BPSC TRE.

| Basis | Relational Algebra | Relational Calculus |
|---|---|---|
| Nature | Procedural | Non-procedural |
| Approach | Specifies how to retrieve data | Specifies what data is required |
| Foundation | Relational operations | Predicate logic |
| Main elements | Operators | Predicates and quantifiers |
| Examples | Selection, Projection, Join | TRC and DRC |
| Query description | Operation-oriented | Condition-oriented |
| Types | Fundamental and derived operations | TRC and DRC |

### Example

**Relational Algebra:**

```text
σ Marks > 80 (Student)
```

It specifies the selection operation.

**Relational Calculus:**

```text
{ t | Student(t) AND t.Marks > 80 }
```

It specifies the condition that the returned tuple must satisfy.

**Important Exam Point:**

- Relational Algebra = How.
- Relational Calculus = What.

---

## 13. Expressive Power of Relational Algebra and Relational Calculus

Relational Algebra and safe Relational Calculus have equivalent expressive power for relational queries.

This means that every query expressible in Relational Algebra can be expressed in safe Relational Calculus, and vice versa.

This equivalence is known as **Codd's Theorem** in the relational database context.

### Important Points

1. Relational Algebra is procedural.
2. Relational Calculus is non-procedural.
3. Both have equivalent expressive power under the standard relational model.
4. Safe TRC and safe DRC are equivalent in expressive power to Relational Algebra.
5. Both form the theoretical foundation of relational query languages.

---

## 14. Codd's Theorem

**Codd's Theorem** establishes the equivalence in expressive power between relational algebra and relational calculus under the relational model.

In simple words:

Any query that can be expressed using relational algebra can also be expressed using an equivalent safe relational calculus expression, and vice versa.

### Exam Importance

- Relational Algebra and Relational Calculus have equivalent expressive power.
- TRC and DRC are two forms of Relational Calculus.
- Safe expressions are important for finite query results.

---

## 15. Relational Calculus and SQL

SQL is primarily a declarative query language.

It has a close conceptual relationship with Relational Calculus because users specify the required data and conditions rather than the exact sequence of retrieval operations.

### Example

SQL:

```sql
SELECT *
FROM Student
WHERE Marks > 80;
```

Equivalent TRC-style expression:

```text
{ t | Student(t) AND t.Marks > 80 }
```

Equivalent DRC-style expression:

```text
{ <r, n, c, m> |
    Student(r, n, c, m) AND
    m > 80
}
```

**Important:** SQL is not exactly identical to classical Relational Calculus because practical SQL supports features such as NULL values, duplicate rows and additional data manipulation capabilities.

---

## 16. Important Symbols Used in Relational Calculus

| Symbol | Name | Meaning |
|---|---|---|
| ∃ | Existential Quantifier | There exists |
| ∀ | Universal Quantifier | For all |
| ∧ | Logical AND | Both conditions are true |
| ∨ | Logical OR | At least one condition is true |
| ¬ | Logical NOT | Negation |
| → | Implication | If...then |
| ↔ | Equivalence | If and only if |
| = | Equality | Equal to |
| ≠ | Inequality | Not equal to |
| > | Greater than | Greater than |
| < | Less than | Less than |
| \| | Such that | Separates result and condition |

---

## 17. Important Laws of Predicate Logic

### 1. Negation of Existential Quantifier

```text
¬∃x P(x) ≡ ∀x ¬P(x)
```

Meaning: There does not exist any x satisfying P is equivalent to saying that every x does not satisfy P.

### 2. Negation of Universal Quantifier

```text
¬∀x P(x) ≡ ∃x ¬P(x)
```

Meaning: It is not true that every x satisfies P is equivalent to saying that at least one x does not satisfy P.

### 3. Implication

```text
P → Q ≡ ¬P ∨ Q
```

### 4. De Morgan's Law

```text
¬(P ∧ Q) ≡ ¬P ∨ ¬Q
```

```text
¬(P ∨ Q) ≡ ¬P ∧ ¬Q
```

### Important Exam Point

These logical laws help simplify relational calculus expressions.

---

## 18. Important One-Liners for BPSC TRE 4.0

1. Relational Calculus is a non-procedural query language.
2. Relational Calculus is based on predicate logic.
3. Relational Calculus specifies what data is required.
4. Relational Algebra specifies how to retrieve data.
5. Relational Calculus has two main types.
6. TRC stands for Tuple Relational Calculus.
7. DRC stands for Domain Relational Calculus.
8. TRC uses tuple variables.
9. DRC uses domain variables.
10. Tuple variables represent complete rows.
11. Domain variables represent individual attribute values.
12. TRC focuses on tuples.
13. DRC focuses on attribute values.
14. Both TRC and DRC are non-procedural.
15. Both are based on predicate logic.
16. ∃ represents the existential quantifier.
17. ∀ represents the universal quantifier.
18. Existential quantifier means there exists at least one.
19. Universal quantifier means for all.
20. The symbol ∧ represents logical AND.
21. The symbol ∨ represents logical OR.
22. The symbol ¬ represents logical NOT.
23. A predicate is a logical condition.
24. A free variable is not quantified within its scope.
25. A bound variable is quantified using ∃ or ∀.
26. Free variables determine the output of a safe expression.
27. A safe expression produces a finite result.
28. An unsafe expression may produce an infinite result.
29. Relational Calculus uses logical operators and quantifiers.
30. TRC general form is {t \| P(t)}.
31. DRC general form is {<x1, x2, ... xn> \| P(x1, x2, ... xn)}.
32. Existential quantification is useful for existence queries.
33. Universal quantification is useful for "all" queries.
34. Relational Algebra and safe Relational Calculus have equivalent expressive power.
35. Codd's Theorem establishes this equivalence.
36. SQL is primarily declarative.
37. SQL has a conceptual relationship with Relational Calculus.
38. ¬∃x P(x) is equivalent to ∀x ¬P(x).
39. ¬∀x P(x) is equivalent to ∃x ¬P(x).
40. P → Q is equivalent to ¬P ∨ Q.

---

## 19. Quick Revision Table

| Topic | Important Point |
|---|---|
| Relational Calculus | Non-procedural query language |
| TRC | Uses tuple variables |
| DRC | Uses domain variables |
| Predicate | Logical condition |
| Existential Quantifier | There exists (∃) |
| Universal Quantifier | For all (∀) |
| Free Variable | Not quantified within its scope |
| Bound Variable | Quantified variable |
| Safe Expression | Produces finite results |
| Unsafe Expression | May produce infinite results |
| Relational Algebra | Procedural |
| Relational Calculus | Non-procedural |
| Codd's Theorem | Equivalent expressive power |
| SQL | Primarily declarative |

---

**The Dheeraj Academy | Making Complex Concepts Simple**
