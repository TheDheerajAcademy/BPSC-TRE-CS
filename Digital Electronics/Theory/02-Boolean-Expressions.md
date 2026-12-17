
# Chapter 2: Boolean Expressions
## Digital Electronics – BPSC TRE 4.0 | PGT Computer Science

---

## Table of Contents

1. Introduction to Boolean Expressions
2. Boolean Functions
3. Number of Boolean Functions Possible
4. Literals, Terms and Variables
5. Sum of Products (SOP)
6. Canonical SOP Form
7. Product of Sums (POS)
8. Canonical POS Form
9. Minterms and Maxterms
10. Complementation of Boolean Expressions
11. Duality Principle
12. Simplification of Boolean Expressions
13. Karnaugh Map (K-Map)
14. K-Map for Two Variables
15. K-Map for Three Variables
16. K-Map for Four Variables
17. K-Map Simplification Rules
18. Don't Care Conditions
19. Quine-McCluskey Method
20. K-Map vs Quine-McCluskey Method
21. Important Formulas and Facts
22. BPSC TRE 4.0 Quick Revision

---

# 1. Introduction to Boolean Expressions

### 1.1 Definition

A Boolean expression is a mathematical expression consisting of Boolean variables, Boolean constants and logical operators such as AND, OR and NOT.

Boolean expressions are used to represent the behavior of digital logic circuits.

A Boolean variable can have only two possible values:

- 0 = FALSE
- 1 = TRUE

### 1.2 Examples of Boolean Expressions

| Expression | Meaning |
|---|---|
| A+B | A OR B |
| AB | A AND B |
| A' | NOT A |
| AB+C | AND operation followed by OR |
| (A+B)C | OR operation followed by AND |
| A'B+AB' | Exclusive-OR operation |
| AB+A'B' | Exclusive-NOR operation |

### 1.3 Basic Boolean Operators

| Operator | Symbol | Description |
|---|---|---|
| AND | . | Logical multiplication |
| OR | + | Logical addition |
| NOT | ' | Complement operation |

### 1.4 Order of Operations

The standard order of precedence in Boolean algebra is:

1. NOT (Complement)
2. AND
3. OR

Example:

F = A + BC'

First calculate C', then BC', and finally perform OR with A.

---

# 2. Boolean Functions

### 2.1 Definition

A Boolean function is a function that takes one or more binary inputs and produces a single binary output.

Mathematically:

F: {0,1}^n → {0,1}

Where:
- n = Number of input variables.
- F = Boolean function.
- Output can be either 0 or 1.

### 2.2 Example

Consider:

F(A,B) = A+B

Truth Table:

| A | B | F(A,B) |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

This is a Boolean function with two input variables.

### 2.3 Characteristics

- Boolean functions have binary inputs and outputs.
- A Boolean function can be represented using an algebraic expression.
- It can also be represented using a truth table.
- It can be implemented using logic gates.
- It can be simplified using Boolean algebra, K-Map or Quine-McCluskey methods.

---

# 3. Number of Boolean Functions Possible

The number of possible Boolean functions depends on the number of input variables.

### 3.1 Formula

For n Boolean variables:

Number of possible Boolean functions = 2^(2^n)

Where n represents the number of input variables.

### 3.2 Explanation

For n variables:

Number of input combinations = 2^n

For every input combination, the output can independently be either 0 or 1.

Therefore:

Number of functions = 2 × 2 × ... × 2 (2^n times)

= 2^(2^n)

### 3.3 Important Table

| Number of Variables (n) | Input Combinations (2^n) | Boolean Functions (2^(2^n)) |
|---|---:|---:|
| 0 | 1 | 2 |
| 1 | 2 | 4 |
| 2 | 4 | 16 |
| 3 | 8 | 256 |
| 4 | 16 | 65,536 |
| 5 | 32 | 4,294,967,296 |

### 3.4 Important Examples

**For one variable:**

Number of Boolean functions = 2^(2^1)

= 2^2 = 4

The four functions are:

1. F = 0
2. F = 1
3. F = A
4. F = A'

**For two variables:**

Number of Boolean functions = 2^(2^2)

= 2^4 = 16

**For three variables:**

Number of Boolean functions = 2^(2^3)

= 2^8 = 256

**BPSC Important:** The number of Boolean functions possible with four variables is 65,536.

---

# 4. Literals, Terms and Variables

### 4.1 Boolean Variable

A variable that can have only two values, 0 and 1.

Example: A, B, C.

### 4.2 Literal

A literal is either a Boolean variable or its complement.

Examples:

- A
- A'
- B
- B'

### 4.3 Product Term

A product term is formed by applying AND operations to one or more literals.

Examples:

- AB
- A'B
- ABC
- AB'C

### 4.4 Sum Term

A sum term is formed by applying OR operations to one or more literals.

Examples:

- A+B
- A'+B
- A+B+C
- A'+B+C'

### 4.5 Important Differences

| Product Term | Sum Term |
|---|---|
| Uses AND operation. | Uses OR operation. |
| Example: AB. | Example: A+B. |
| Also called an AND term. | Also called an OR term. |

---

# 5. Sum of Products (SOP)

### 5.1 Definition

Sum of Products (SOP) is a Boolean expression in which two or more product terms are combined using OR operations.

In simple words:

- First, perform AND operations.
- Then, perform OR operations.

### 5.2 General Form

F = AB + BC + AC

Here:
- AB is the first product term.
- BC is the second product term.
- AC is the third product term.
- All product terms are combined using OR.

### 5.3 SOP Diagram

```text
 A ───┐
      AND ───┐
 B ───┘      │
             │
 B ───┐      │
      AND ───┼── OR ─── F
 C ───┘      │
             │
 A ───┐      │
      AND ───┘
 C ───┘
```

### 5.4 Example

F(A,B,C) = AB + A'C + BC

This is an SOP expression because all product terms are combined using OR.

### 5.5 Types of SOP

1. Standard SOP (Non-Canonical SOP)
2. Canonical SOP

### 5.6 Standard SOP

A standard SOP expression contains product terms, but every term does not necessarily contain all input variables.

Example:

F(A,B,C) = AB + AC

Here:
- AB does not contain C.
- AC does not contain B.

Therefore, it is a standard SOP expression, not canonical SOP.

---

# 6. Canonical SOP Form

### 6.1 Definition

Canonical SOP is a Boolean expression in which every product term contains all the input variables, either in complemented or uncomplemented form.

Each product term in canonical SOP is called a MINTERM.

### 6.2 Example

Consider three variables A, B and C.

F = A'B'C + A'BC + ABC

Every product term contains all three variables.

Therefore, it is a canonical SOP expression.

### 6.3 Minterm

A minterm is a product term in which every input variable appears exactly once, either complemented or uncomplemented.

For n variables, the number of possible minterms is:

2^n

### 6.4 Minterm Table for Two Variables

| A | B | Minterm | Decimal Index |
|---|---|---|---:|
| 0 | 0 | A'B' | m0 |
| 0 | 1 | A'B | m1 |
| 1 | 0 | AB' | m2 |
| 1 | 1 | AB | m3 |

### 6.5 Minterm Table for Three Variables

| A | B | C | Minterm | Index |
|---|---|---|---|---:|
| 0 | 0 | 0 | A'B'C' | m0 |
| 0 | 0 | 1 | A'B'C | m1 |
| 0 | 1 | 0 | A'BC' | m2 |
| 0 | 1 | 1 | A'BC | m3 |
| 1 | 0 | 0 | AB'C' | m4 |
| 1 | 0 | 1 | AB'C | m5 |
| 1 | 1 | 0 | ABC' | m6 |
| 1 | 1 | 1 | ABC | m7 |

### 6.6 How to Write Minterms

Rules:

- Binary 0 represents a complemented variable.
- Binary 1 represents an uncomplemented variable.
- AND operation is used between all variables.

Example:

Binary input = 101

A = 1, B = 0, C = 1

Therefore:

Minterm = AB'C

Index = 5

### 6.7 Canonical SOP Notation

F(A,B,C) = Σm(1,3,5,7)

The symbol Σ represents the sum of minterms.

This means the function produces output 1 for minterms 1, 3, 5 and 7.

### 6.8 Example of Canonical SOP from Truth Table

| A | B | C | F |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

Output is 1 at minterms 1, 3, 5 and 7.

Therefore:

F(A,B,C) = Σm(1,3,5,7)

Expanded form:

F = A'B'C + A'BC + AB'C + ABC

Simplified form:

F = C

---

# 7. Product of Sums (POS)

### 7.1 Definition

Product of Sums (POS) is a Boolean expression in which two or more sum terms are combined using AND operations.

In simple words:

- First, perform OR operations.
- Then, perform AND operations.

### 7.2 General Form

F = (A+B)(B+C)(A+C)

Here:
- A+B is the first sum term.
- B+C is the second sum term.
- A+C is the third sum term.
- All sum terms are combined using AND.

### 7.3 POS Diagram

```text
 A ───┐
      OR ───┐
 B ───┘     │
            │
 B ───┐     │
      OR ───┼── AND ─── F
 C ───┘     │
            │
 A ───┐     │
      OR ───┘
 C ───┘
```

### 7.4 Example

F(A,B,C) = (A+B)(A'+C)(B+C)

This is a POS expression because all sum terms are combined using AND.

### 7.5 Types of POS

1. Standard POS (Non-Canonical POS)
2. Canonical POS

### 7.6 Standard POS

A standard POS expression contains sum terms, but every term does not necessarily contain all input variables.

Example:

F = (A+B)(A+C)

Here, each sum term does not contain all three variables A, B and C.

Therefore, it is standard POS, not canonical POS.

---

# 8. Canonical POS Form

### 8.1 Definition

Canonical POS is a Boolean expression in which every sum term contains all the input variables, either complemented or uncomplemented.

Each sum term in canonical POS is called a MAXTERM.

### 8.2 Maxterm

A maxterm is a sum term in which every input variable appears exactly once.

For n variables, the number of possible maxterms is:

2^n

### 8.3 Maxterm Table for Two Variables

| A | B | Maxterm | Decimal Index |
|---|---|---|---:|
| 0 | 0 | A+B | M0 |
| 0 | 1 | A+B' | M1 |
| 1 | 0 | A'+B | M2 |
| 1 | 1 | A'+B' | M3 |

### 8.4 Maxterm Table for Three Variables

| A | B | C | Maxterm | Index |
|---|---|---|---|---:|
| 0 | 0 | 0 | A+B+C | M0 |
| 0 | 0 | 1 | A+B+C' | M1 |
| 0 | 1 | 0 | A+B'+C | M2 |
| 0 | 1 | 1 | A+B'+C' | M3 |
| 1 | 0 | 0 | A'+B+C | M4 |
| 1 | 0 | 1 | A'+B+C' | M5 |
| 1 | 1 | 0 | A'+B'+C | M6 |
| 1 | 1 | 1 | A'+B'+C' | M7 |

### 8.5 How to Write Maxterms

Rules:

- Binary 0 represents an uncomplemented variable.
- Binary 1 represents a complemented variable.
- OR operation is used between all variables.

Example:

Binary input = 101

A = 1, B = 0, C = 1

Therefore:

Maxterm = A' + B + C'

Index = 5

### 8.6 Canonical POS Notation

F(A,B,C) = ΠM(0,2,4,6)

The symbol Π represents the product of maxterms.

This means the function produces output 0 for maxterms 0, 2, 4 and 6.

### 8.7 Example of Canonical POS from Truth Table

| A | B | C | F |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

Output is 0 at maxterms 0, 2, 4 and 6.

Therefore:

F(A,B,C) = ΠM(0,2,4,6)

Expanded form:

F = (A+B+C)(A+B'+C)(A'+B+C)(A'+B'+C)

Simplified form:

F = C

---

# 9. Minterms and Maxterms

### 9.1 Important Differences

| Minterm | Maxterm |
|---|---|
| Product term. | Sum term. |
| Uses AND operation. | Uses OR operation. |
| Each variable appears once. | Each variable appears once. |
| Corresponds to output 1 in a truth table. | Corresponds to output 0 in a truth table. |
| Used in canonical SOP. | Used in canonical POS. |
| Represented by lowercase m. | Represented by uppercase M. |
| Written using Σ notation. | Written using Π notation. |

### 9.2 Important Relationship

For n variables:

Number of minterms = 2^n

Number of maxterms = 2^n

Every minterm is the complement of its corresponding maxterm.

m_i = (M_i)'

M_i = (m_i)'

### 9.3 SOP and POS Relationship

F = Σm(1,3,5,7)

If the function has three variables, all possible indices are 0 to 7.

The remaining indices are:

0,2,4,6

Therefore:

F = ΠM(0,2,4,6)

**Important Formula:**

F = Σm(indices where F=1)

F = ΠM(indices where F=0)

---

# 10. Complementation of Boolean Expressions

### 10.1 Definition

Complementation is the process of obtaining the opposite logical value of a Boolean variable or function.

If F is a Boolean function, its complement is F'.

| F | F' |
|---|---|
| 0 | 1 |
| 1 | 0 |

### 10.2 Complementation Rules

1. Complement of 0 is 1.
2. Complement of 1 is 0.
3. Complement of A is A'.
4. Complement of A' is A.

### 10.3 De Morgan's Theorems in Complementation

First theorem:

(A+B)' = A'B'

Second theorem:

(AB)' = A'+B'

### 10.4 Example

Given:

F = AB + C

Find F'.

Step 1: Apply complement.

F' = (AB+C)'

Step 2: Apply De Morgan's theorem.

F' = (AB)' . C'

Step 3: Apply De Morgan's theorem again.

F' = (A'+B')C'

Final Answer:

F' = (A'+B')C'

### 10.5 Complement of SOP and POS

- Complement of a SOP expression becomes a POS expression.
- Complement of a POS expression becomes a SOP expression.

This follows from De Morgan's theorems.

---

# 11. Duality Principle

### 11.1 Definition

The principle of duality states that the dual of a valid Boolean expression is obtained by interchanging:

- AND (.) with OR (+).
- OR (+) with AND (.).
- 0 with 1.
- 1 with 0.

Variables and their complements remain unchanged.

### 11.2 Examples

| Original Expression | Dual Expression |
|---|---|
| A+0=A | A.1=A |
| A+1=1 | A.0=0 |
| A+A'=1 | A.A'=0 |
| A+A=A | A.A=A |
| A(B+C)=AB+AC | A+BC=(A+B)(A+C) |

### 11.3 Example

Original identity:

A+0=A

Dual:

A.1=A

Both are valid Boolean identities.

### 11.4 Important Characteristics

- Duality exchanges AND and OR.
- Duality exchanges 0 and 1.
- Variables are not complemented during duality.
- The dual of a valid Boolean identity is also valid.

**BPSC Important:** Do not confuse complementation with duality.

| Complementation | Duality |
|---|---|
| Changes variables to their complements and complements the function. | Interchanges AND with OR and 0 with 1. |
| Uses De Morgan's theorem. | Uses the principle of duality. |
| Example: (A+B)' = A'B'. | Dual of A+B=1 is A.B=0. |

---

# 12. Simplification of Boolean Expressions

### 12.1 Definition

Boolean simplification is the process of reducing a Boolean expression to an equivalent expression containing fewer literals, terms or logic gates.

The main objectives are:

1. Reduce the number of logic gates.
2. Reduce hardware complexity.
3. Reduce power consumption.
4. Reduce propagation delay in many implementations.
5. Reduce circuit cost.

### 12.2 Methods of Simplification

| Method | Description |
|---|---|
| Boolean Algebra | Uses Boolean laws and identities. |
| Karnaugh Map | Graphical method of simplification. |
| Quine-McCluskey | Tabular method of simplification. |

### 12.3 Simplification Using Boolean Laws

**Example 1:**

F = A + AB

Using absorption law:

F = A

**Example 2:**

F = AB + AB'

Taking A common:

F = A(B+B')

F = A(1)

F = A

**Example 3:**

F = AB + A'B

Taking B common:

F = B(A+A')

F = B(1)

F = B

**Example 4:**

F = (A+B)(A+B')

Using distributive law:

F = A + BB'

F = A + 0

F = A

**Example 5:**

F = AB + A'C + BC

Using consensus theorem:

F = AB + A'C

### 12.4 Important Simplification Identities

| No. | Expression | Simplified Result |
|---|---|---|
| 1 | A+AB | A |
| 2 | A(A+B) | A |
| 3 | AB+AB' | A |
| 4 | AB+A'B | B |
| 5 | (A+B)(A+B') | A |
| 6 | (A+B)(A'+B) | B |
| 7 | AB+AB'C | A(B+C) |
| 8 | AB+A'C+BC | AB+A'C |
| 9 | A+ A'B | A+B |
| 10 | A(A'+B) | AB |

---

# 13. Karnaugh Map (K-Map)

### 13.1 Definition

A Karnaugh Map (K-Map) is a graphical technique used to simplify Boolean expressions.

It was developed by Maurice Karnaugh in 1953.

K-Maps are used to obtain simplified SOP and POS expressions.

### 13.2 Purpose of K-Map

- Simplify Boolean functions.
- Minimize the number of literals.
- Reduce logic gates.
- Reduce circuit complexity.
- Obtain minimal SOP and POS expressions.

### 13.3 Number of Cells in K-Map

For n variables:

Number of cells = 2^n

| Number of Variables | Number of Cells |
|---|---:|
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |
| 6 | 64 |

### 13.4 Gray Code Arrangement

K-Map cells are arranged in Gray code order.

Gray code sequence:

00 → 01 → 11 → 10

Only one bit changes between adjacent Gray code combinations.

**Important:** Binary order 00, 01, 10, 11 is not used for adjacent K-Map columns because 01 and 10 differ in two bits.

### 13.5 K-Map Grouping Rules

1. Groups must contain 1, 2, 4, 8, 16 or other powers of 2 cells.
2. Groups must be rectangular.
3. Only adjacent cells can be grouped.
4. Diagonal grouping is not allowed.
5. Groups should be as large as possible.
6. Every required 1 must be covered for SOP simplification.
7. Every required 0 must be covered for POS simplification.
8. Overlapping groups are allowed.
9. Wrap-around adjacency is allowed.
10. Groups may overlap when it helps simplify the expression.

### 13.6 Important K-Map Group Sizes

| Group Size | Number of Variables Eliminated |
|---|---:|
| 1 cell | 0 |
| 2 cells | 1 |
| 4 cells | 2 |
| 8 cells | 3 |
| 16 cells | 4 |

Formula:

Number of eliminated variables = log2(Group Size)

For n variables:

Number of remaining literals = n - log2(Group Size)

---

# 14. K-Map for Two Variables

### 14.1 Structure

A two-variable K-Map contains 4 cells.

Variables: A and B.

| A \ B | 0 | 1 |
|---|---|---|
| 0 | m0 | m1 |
| 1 | m2 | m3 |

### 14.2 Cell Representation

| A | B | Minterm |
|---|---|---|
| 0 | 0 | m0 |
| 0 | 1 | m1 |
| 1 | 0 | m2 |
| 1 | 1 | m3 |

### 14.3 Example

Simplify:

F(A,B) = Σm(1,3)

K-Map:

| A \ B | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 0 | 1 |

Group m1 and m3.

A changes from 0 to 1, so A is eliminated.

B remains 1.

Final Answer:

F = B

---

# 15. K-Map for Three Variables

### 15.1 Structure

A three-variable K-Map contains 8 cells.

Variables: A, B and C.

The rows represent A and the columns represent BC in Gray code order.

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | m0 | m1 | m3 | m2 |
| 1 | m4 | m5 | m7 | m6 |

### 15.2 Important Observation

Column order:

00 → 01 → 11 → 10

This is Gray code order.

### 15.3 Example 1

Simplify:

F(A,B,C) = Σm(1,3,5,7)

K-Map:

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 |

Group four adjacent 1s in columns 01 and 11.

In this group:

- A changes.
- B changes.
- C remains 1.

Therefore:

F = C

### 15.4 Example 2

Simplify:

F(A,B,C) = Σm(0,2,4,6)

K-Map:

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |

Group the four corner cells.

Remember that the first and last columns are adjacent.

In this group:

- A changes.
- B changes.
- C remains 0.

Therefore:

F = C'

### 15.5 Example 3

Simplify:

F(A,B,C) = Σm(0,1,2,3)

K-Map:

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 |

Group all four cells in the first row.

A remains 0.

B and C change.

Therefore:

F = A'

---

# 16. K-Map for Four Variables

### 16.1 Structure

A four-variable K-Map contains 16 cells.

Variables: A, B, C and D.

Rows represent AB and columns represent CD.

Both are arranged in Gray code order.

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | m0 | m1 | m3 | m2 |
| 01 | m4 | m5 | m7 | m6 |
| 11 | m12 | m13 | m15 | m14 |
| 10 | m8 | m9 | m11 | m10 |

### 16.2 Example 1

Simplify:

F(A,B,C,D) = Σm(0,1,2,3,8,9,10,11)

K-Map:

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 1 | 1 | 1 |
| 01 | 0 | 0 | 0 | 0 |
| 11 | 0 | 0 | 0 | 0 |
| 10 | 1 | 1 | 1 | 1 |

Group eight 1s in rows 00 and 10.

In this group:

- A changes.
- B remains 0.
- C changes.
- D changes.

Therefore:

F = B'

### 16.3 Example 2

Simplify:

F(A,B,C,D) = Σm(0,2,8,10)

K-Map:

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 00 | 1 | 0 | 0 | 1 |
| 01 | 0 | 0 | 0 | 0 |
| 11 | 0 | 0 | 0 | 0 |
| 10 | 1 | 0 | 0 | 1 |

Group the four corner cells.

In this group:

- A changes.
- B remains 0.
- C remains 0.
- D changes.

Therefore:

F = B'C'

### 16.4 Example 3

Simplify:

F(A,B,C,D) = Σm(12,13,14,15)

These minterms occupy the entire row AB = 11.

Therefore:

F = AB

---

# 17. K-Map Simplification Rules

### 17.1 SOP Simplification

For SOP simplification:

- Enter 1 in the cells corresponding to the given minterms.
- Enter 0 in the remaining cells.
- Group adjacent 1s.
- Select the largest possible groups.
- Write the simplified product terms.

### 17.2 POS Simplification

For POS simplification:

- Enter 0 in the cells corresponding to the given maxterms.
- Enter 1 in the remaining cells.
- Group adjacent 0s.
- Select the largest possible groups.
- Write the simplified sum terms.

### 17.3 SOP vs POS K-Map

| SOP | POS |
|---|---|
| Group 1s. | Group 0s. |
| Uses minterms. | Uses maxterms. |
| Produces product terms. | Produces sum terms. |
| Terms are combined using OR. | Terms are combined using AND. |
| Result is an AND-OR implementation. | Result is an OR-AND implementation. |

### 17.4 How to Write a Term from a Group

For SOP:

- Variable fixed at 1 → Write uncomplemented.
- Variable fixed at 0 → Write complemented.
- Variable that changes → Eliminate.

For POS:

- Variable fixed at 0 → Write uncomplemented.
- Variable fixed at 1 → Write complemented.
- Variable that changes → Eliminate.

### 17.5 Wrap-Around Adjacency

In a K-Map:

- First and last columns are adjacent.
- First and last rows are adjacent.
- Corner cells can be grouped.
- Diagonal cells are not adjacent.

### 17.6 Essential Prime Implicant

A prime implicant is an implicant that cannot be combined into a larger valid group.

An essential prime implicant is a prime implicant that covers at least one minterm not covered by any other prime implicant.

**Important:** Every essential prime implicant must be included in a minimum SOP cover.

---

# 18. Don't Care Conditions

### 18.1 Definition

Don't Care conditions are input combinations for which the output of a Boolean function is not specified or does not matter for the intended application.

They are represented by:

- X
- d
- φ

### 18.2 Purpose

Don't Care conditions are used to simplify Boolean expressions.

In K-Maps, don't care cells can be treated as either 0 or 1 depending on which choice produces a simpler expression.

### 18.3 Example

F(A,B,C) = Σm(1,3,7) + d(5)

Here:

- Required 1s: 1, 3, 7
- Don't care: 5

Since minterms 1, 3, 5 and 7 can be grouped together, the simplified expression is:

F = C

### 18.4 Important Characteristics

1. Don't Care conditions are optional.
2. They may be treated as either 0 or 1.
3. They should be used only when they help simplify the expression.
4. They need not be covered in a K-Map.
5. They are especially useful in BCD and other coded-input circuit designs.

**BPSC Important:** Don't Care conditions are not compulsory 1s or compulsory 0s.

---

# 19. Quine-McCluskey Method

### 19.1 Definition

The Quine-McCluskey method is a systematic tabular method used to minimize Boolean functions.

It is also known as the tabulation method.

It was developed by Willard V. Quine and later improved by Edward J. McCluskey.

### 19.2 Purpose

- Simplify Boolean functions systematically.
- Minimize logic expressions.
- Handle functions with many variables.
- Identify prime implicants.
- Identify essential prime implicants.

### 19.3 Steps of Quine-McCluskey Method

1. Write all minterms in binary form.
2. Group minterms according to the number of 1s.
3. Compare adjacent groups.
4. Combine terms that differ in exactly one bit.
5. Replace the differing bit with a dash (-).
6. Repeat the combination process.
7. Identify prime implicants.
8. Construct the prime implicant chart.
9. Select essential prime implicants.
10. Obtain the minimized Boolean expression.

### 19.4 Important Rule

Two binary terms can be combined only if they differ in exactly one bit.

Example:

000 and 001

They differ in one bit.

Combined form:

00-

But:

000 and 011

They differ in two bits.

Therefore, they cannot be combined directly.

### 19.5 Example

Simplify:

F(A,B,C) = Σm(1,3,5,7)

**Step 1: Convert Minterms into Binary**

| Minterm | Binary | Number of 1s |
|---|---|---:|
| m1 | 001 | 1 |
| m3 | 011 | 2 |
| m5 | 101 | 2 |
| m7 | 111 | 3 |

**Step 2: Group According to Number of 1s**

| Group | Minterms |
|---|---|
| Group 0 | None |
| Group 1 | 001 |
| Group 2 | 011, 101 |
| Group 3 | 111 |

**Step 3: Combine Terms**

| First Term | Second Term | Combined Term |
|---|---|---|
| 001 | 011 | 0-1 |
| 001 | 101 | -01 |
| 011 | 111 | -11 |
| 101 | 111 | 1-1 |

**Step 4: Combine Again**

| First Term | Second Term | Combined Term |
|---|---|---|
| 0-1 | 1-1 | --1 |
| -01 | -11 | --1 |

Final combined term:

--1

**Step 5: Write the Boolean Expression**

A dash indicates that the corresponding variable is eliminated.

The remaining fixed bit is C = 1.

Therefore:

F = C

### 19.6 Prime Implicants

A prime implicant is a product term that cannot be combined further to eliminate another literal.

In the example:

--1 is the final prime implicant.

### 19.7 Prime Implicant Chart

A prime implicant chart shows which prime implicants cover which minterms.

Example:

| Prime Implicant | m1 | m3 | m5 | m7 |
|---|---|---|---|---|
| --1 | ✓ | ✓ | ✓ | ✓ |

Since this prime implicant covers all minterms, it is also an essential prime implicant.

### 19.8 Advantages

1. Systematic simplification method.
2. Suitable for computer implementation.
3. Can handle more variables than ordinary K-Maps.
4. Provides a systematic way to identify prime implicants.
5. Can be used for exact Boolean minimization.

### 19.9 Disadvantages

1. Computation becomes complex for large functions.
2. The number of combinations can increase rapidly.
3. Requires more calculation than K-Maps for small functions.

---

# 20. K-Map vs Quine-McCluskey Method

| K-Map | Quine-McCluskey |
|---|---|
| Graphical method. | Tabular method. |
| Uses cells and grouping. | Uses binary minterms and combinations. |
| Easy for a small number of variables. | Suitable for systematic computer-based minimization. |
| Manual visual simplification. | Step-by-step tabulation. |
| Difficult to scale for many variables. | More systematic for larger functions, although computational complexity grows rapidly. |
| Prime implicants are identified graphically. | Prime implicants are identified through tabular combinations. |

---

# 21. Important Formulas and Facts

### 21.1 Important Formulas

| Concept | Formula |
|---|---|
| Number of input combinations | 2^n |
| Number of Boolean functions | 2^(2^n) |
| Number of minterms | 2^n |
| Number of maxterms | 2^n |
| Number of K-Map cells | 2^n |
| Minterm representation | F = Σm(...) |
| Maxterm representation | F = ΠM(...) |
| Complement of OR | (A+B)' = A'B' |
| Complement of AND | (AB)' = A'+B' |
| Number of eliminated variables | log2(Group Size) |
| Remaining literals | n - log2(Group Size) |

### 21.2 Important One-Liners

1. SOP stands for Sum of Products.
2. POS stands for Product of Sums.
3. Canonical SOP uses minterms.
4. Canonical POS uses maxterms.
5. Minterms correspond to output 1.
6. Maxterms correspond to output 0.
7. Σ represents sum of minterms.
8. Π represents product of maxterms.
9. The number of Boolean functions for n variables is 2^(2^n).
10. A three-variable K-Map contains 8 cells.
11. A four-variable K-Map contains 16 cells.
12. K-Map uses Gray code ordering.
13. Gray code changes only one bit between adjacent combinations.
14. Diagonal grouping is not allowed in K-Maps.
15. Wrap-around grouping is allowed.
16. Don't Care conditions are represented by X or d.
17. Quine-McCluskey is also called the tabulation method.
18. An essential prime implicant covers at least one minterm not covered by another prime implicant.
19. K-Map is a graphical simplification technique.
20. Quine-McCluskey is a systematic tabular simplification technique.

---

# 22. BPSC TRE 4.0 Quick Revision

## High-Priority Topics

| Priority | Topic | Important Preparation Area |
|---|---|---|
| Very High | SOP and POS | Expressions and implementation |
| Very High | Canonical SOP/POS | Minterms and maxterms |
| Very High | Number of Boolean Functions | Formula and calculations |
| Very High | K-Map | 2, 3 and 4 variable simplification |
| Very High | Quine-McCluskey | Steps and binary combinations |
| High | Complementation | De Morgan's theorems |
| High | Duality | Interchanging operations |
| High | Don't Care | Simplification |
| High | Prime Implicants | Essential prime implicants |
| Medium | Boolean Terms | Literals, product and sum terms |

## Must-Remember Concepts

- Difference between SOP and POS.
- Difference between standard and canonical expressions.
- Minterm and maxterm formation.
- Conversion of truth tables into SOP and POS.
- Number of possible Boolean functions.
- Complementation and duality.
- Simplification using Boolean laws.
- K-Map grouping rules.
- Gray code ordering.
- Don't Care conditions.
- Quine-McCluskey tabulation.

---

**The Dheeraj Academy | Digital Electronics | BPSC TRE 4.0**
