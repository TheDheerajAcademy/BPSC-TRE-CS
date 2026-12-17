
# Chapter 1: Boolean Algebra & Logic Gates
## Digital Electronics – BPSC TRE 4.0 | PGT Computer Science

---

## Table of Contents

1. Introduction to Digital Electronics
2. Advantages of Digital Systems
3. Boolean Algebra
4. Boolean Algebra Laws and Theorems
5. Basic Boolean Operations
6. NOT Gate
7. OR Gate
8. AND Gate
9. NOR Gate
10. NAND Gate
11. EX-OR (XOR) Gate
12. EX-NOR (XNOR) Gate
13. AND-OR Gate
14. OR-AND Gate
15. Universal Gates
16. Functionally Complete Function
17. Comparison of Logic Gates
18. Important Boolean Formulas
19. BPSC TRE 4.0 Important Facts
20. Quick Revision

---

# 1. Introduction to Digital Electronics

### 1.1 What is Electronics?

Electronics is a branch of science and engineering that deals with electronic devices and circuits used to control the flow of electrical current and process information.

Electronics is broadly classified into two categories:

| Analog Electronics | Digital Electronics |
|---|---|
| Deals with continuous signals. | Deals with discrete signals. |
| Signals can have infinitely many values within a range. | Signals have distinct values. |
| Uses continuously varying voltage or current. | Generally uses binary 0 and 1. |
| More sensitive to noise. | Comparatively less sensitive to noise. |
| Example: Analog thermometer. | Example: Digital calculator. |

### 1.2 What is Digital Electronics?

Digital Electronics is a branch of electronics that deals with digital signals and digital circuits.

A digital system represents and processes information using discrete values, generally represented by two binary digits:

- 0 = LOW / FALSE
- 1 = HIGH / TRUE

Digital electronics is primarily based on the binary number system.

**Example:**

A digital circuit takes binary inputs A and B and produces an output Y based on a logical operation.

### 1.3 Basic Components of Digital Electronics

| Component | Description |
|---|---|
| Logic Gates | Perform basic logical operations. |
| Flip-Flops | Store one bit of binary information. |
| Registers | Store multiple bits of data. |
| Counters | Count pulses or events. |
| Multiplexers | Select one input from multiple inputs. |
| Demultiplexers | Distribute one input to multiple outputs. |
| Adders | Perform binary addition. |
| Decoders | Convert coded inputs into corresponding outputs. |

**Important:** Logic gates are the fundamental building blocks of digital electronic circuits.

### 1.4 Applications of Digital Electronics

1. Computers and laptops.
2. Digital watches and calculators.
3. Mobile phones and smartphones.
4. Digital communication systems.
5. Microprocessors and microcontrollers.
6. Memory devices (RAM and ROM).
7. Embedded systems.
8. Industrial automation.
9. Digital signal processing.
10. Robotics.

---

# 2. Advantages of Digital Systems

A digital system offers several advantages over an analog system.

### 2.1 Major Advantages

| No. | Advantage | Explanation |
|---|---|---|
| 1 | High Accuracy | Digital systems can process information with high accuracy. |
| 2 | Noise Immunity | Less affected by unwanted electrical disturbances. |
| 3 | Reliability | Provides consistent and dependable operation. |
| 4 | Easy Storage | Digital information can be stored easily. |
| 5 | Programmability | Operations can be modified using software. |
| 6 | Easy Processing | Digital data can be processed using logic circuits. |
| 7 | Reproducibility | Data can be copied without gradual quality degradation. |
| 8 | Compact Design | Modern digital circuits can be integrated into small chips. |
| 9 | Security | Digital information can be encrypted and protected. |
| 10 | Flexibility | Digital systems can perform different tasks through programming. |

### 2.2 Limitations of Digital Systems

| Limitation | Explanation |
|---|---|
| Quantization Error | Analog-to-digital conversion may introduce quantization error. |
| Conversion Required | ADC and DAC may be required to interface with analog signals. |
| Power Consumption | Some digital systems consume significant power. |
| Complexity | Complex digital systems require sophisticated design. |
| Sampling Requirement | Analog signals must be sampled before digital processing. |

### 2.3 Important Examination Facts

- Digital systems generally use the binary number system.
- Digital circuits are designed using logic gates.
- ADC = Analog-to-Digital Converter.
- DAC = Digital-to-Analog Converter.
- Digital systems generally provide better noise immunity than analog systems.
- Analog signals are continuous, whereas digital signals are discrete.

---

# 3. Boolean Algebra

### 3.1 Definition

Boolean Algebra is a branch of algebra developed by George Boole that deals with binary variables and logical operations.

It is widely used in the design, analysis and simplification of digital logic circuits.

Boolean algebra uses only two possible values:

- 0 = FALSE
- 1 = TRUE

Unlike ordinary algebra, Boolean algebra primarily deals with logical operations such as AND, OR and NOT.

### 3.2 Boolean Variables

A variable that can take only two possible values, 0 or 1, is called a Boolean variable.

Examples:

- A = 0 or 1
- B = 0 or 1
- C = 0 or 1

### 3.3 Boolean Constants

| Boolean Constant | Meaning |
|---|---|
| 0 | FALSE / LOW |
| 1 | TRUE / HIGH |

### 3.4 Basic Boolean Operators

| Operation | Symbol | Expression | Meaning |
|---|---|---|---|
| AND | . | A.B | Both inputs must be 1. |
| OR | + | A+B | At least one input must be 1. |
| NOT | ' | A' | Complement of A. |

**Important Notation:**

- A.B means A AND B.
- A+B means A OR B.
- A' means NOT A.
- AB is also used to represent A AND B.

### 3.5 Boolean Algebra vs Ordinary Algebra

| Boolean Algebra | Ordinary Algebra |
|---|---|
| Variables have only 0 and 1 values. | Variables can have many numerical values. |
| Uses logical operations. | Uses arithmetic operations. |
| 1 + 1 = 1. | 1 + 1 = 2. |
| A.A = A. | A × A = A². |
| A + A = A. | A + A = 2A. |

**BPSC Important:** In Boolean algebra, 1 + 1 = 1 because OR operation is being performed, not ordinary arithmetic addition.

---

# 4. Boolean Algebra Laws and Theorems

Boolean algebra laws are used to simplify Boolean expressions and reduce the number of logic gates required in a digital circuit.

## 4.1 Identity Law

The Identity Law states that combining a Boolean variable with its identity element does not change its value.

| Operation | Law |
|---|---|
| OR | A + 0 = A |
| AND | A . 1 = A |

## 4.2 Null Law (Dominance Law)

| Operation | Law |
|---|---|
| OR | A + 1 = 1 |
| AND | A . 0 = 0 |

## 4.3 Idempotent Law

Combining a Boolean variable with itself produces the same variable.

| Operation | Law |
|---|---|
| OR | A + A = A |
| AND | A . A = A |

## 4.4 Complement Law

A Boolean variable combined with its complement produces a constant value.

| Operation | Law |
|---|---|
| OR | A + A' = 1 |
| AND | A . A' = 0 |

## 4.5 Involution Law (Double Complement Law)

The complement of a complement gives the original variable.

(A')' = A

## 4.6 Commutative Law

The order of variables does not affect the result.

| Operation | Law |
|---|---|
| OR | A + B = B + A |
| AND | A.B = B.A |

## 4.7 Associative Law

The grouping of variables does not affect the result.

| Operation | Law |
|---|---|
| OR | (A+B)+C = A+(B+C) |
| AND | (A.B).C = A.(B.C) |

## 4.8 Distributive Law

**First Distributive Law:**

A(B+C) = AB+AC

**Second Distributive Law:**

A+BC = (A+B)(A+C)

Both forms are valid Boolean identities.

## 4.9 Absorption Law

| Law | Expression |
|---|---|
| First | A + AB = A |
| Second | A(A+B) = A |

## 4.10 De Morgan's Theorems

De Morgan's theorems are among the most important laws in Boolean algebra.

They are used to simplify expressions and implement logic circuits using NAND and NOR gates.

**First Theorem:**

The complement of an OR operation is equal to the AND operation of the complements.

(A+B)' = A'B'

**Second Theorem:**

The complement of an AND operation is equal to the OR operation of the complements.

(AB)' = A'+B'

### Truth Table Verification

| A | B | (A+B)' | A'B' | (AB)' | A'+B' |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 |

Both theorems are verified because the corresponding columns have identical outputs.

**Memory Trick:**

- OR changes into AND.
- AND changes into OR.
- Every variable gets complemented.

### 4.11 Consensus Theorem

The consensus theorem is used to eliminate redundant terms from Boolean expressions.

AB + A'C + BC = AB + A'C

Here, BC is called the consensus term and can be eliminated.

Another form:

(A+B)(A'+C)(B+C) = (A+B)(A'+C)

### 4.12 Important Boolean Laws – Summary Table

| No. | Law | Boolean Expression |
|---|---|---|
| 1 | Identity | A+0=A; A.1=A |
| 2 | Null | A+1=1; A.0=0 |
| 3 | Idempotent | A+A=A; A.A=A |
| 4 | Complement | A+A'=1; A.A'=0 |
| 5 | Involution | (A')'=A |
| 6 | Commutative | A+B=B+A |
| 7 | Associative | A+(B+C)=(A+B)+C |
| 8 | Distributive | A(B+C)=AB+AC |
| 9 | Absorption | A+AB=A |
| 10 | De Morgan's | (A+B)'=A'B' |
| 11 | De Morgan's | (AB)'=A'+B' |
| 12 | Consensus | AB+A'C+BC=AB+A'C |

---

# 5. Basic Boolean Operations

Boolean algebra consists of three fundamental operations:

1. AND
2. OR
3. NOT

These operations are implemented using logic gates.

## 5.1 AND Operation

The AND operation produces output 1 only when all inputs are 1.

**Boolean Expression:**

Y = A.B

**Truth Table:**

| A | B | Y = A.B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## 5.2 OR Operation

The OR operation produces output 1 when at least one input is 1.

**Boolean Expression:**

Y = A+B

**Truth Table:**

| A | B | Y = A+B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

## 5.3 NOT Operation

The NOT operation produces the complement of the input.

It is also called an inverter.

**Boolean Expression:**

Y = A'

**Truth Table:**

| A | Y = A' |
|---|---|
| 0 | 1 |
| 1 | 0 |

**Important:** NOT gate has only one input and one output.

---

# 6. NOT Gate (Inverter)

### 6.1 Definition

A NOT gate is a basic logic gate that produces the complement of its input.

It has:
- One input.
- One output.

It is also known as an inverter because it reverses the input logic level.

### 6.2 Logic Symbol

```text
       ┌─────┐
 A ────┤ NOT ├○──── Y
       └─────┘
```

The small circle (bubble) at the output represents inversion.

### 6.3 Boolean Expression

Y = A'

### 6.4 Truth Table

| Input A | Output Y |
|---|---|
| 0 | 1 |
| 1 | 0 |

### 6.5 Important Characteristics

- NOT gate is a single-input logic gate.
- It is also called an inverter.
- It produces the complement of the input.
- It is not a universal gate by itself in the standard NAND/NOR universal-gate sense.

---

# 7. OR Gate

### 7.1 Definition

An OR gate is a logic gate that produces output 1 if at least one of its inputs is 1.

The output is 0 only when all inputs are 0.

### 7.2 Logic Symbol

```text
       _____
 A ---\     \
       )     )---- Y
 B ---/_____/
```

### 7.3 Boolean Expression

For two inputs:

Y = A+B

For three inputs:

Y = A+B+C

### 7.4 Truth Table

| A | B | Y = A+B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### 7.5 Important Characteristics

- OR gate is a basic logic gate.
- It can have two or more inputs.
- Output is 0 only when all inputs are 0.
- Boolean symbol: +.

---

# 8. AND Gate

### 8.1 Definition

An AND gate is a logic gate that produces output 1 only when all its inputs are 1.

If any input is 0, the output becomes 0.

### 8.2 Logic Symbol

```text
 A ─────|-----\
        |      )──── Y
 B ─────|-----/
```

### 8.3 Boolean Expression

For two inputs:

Y = A.B

For three inputs:

Y = A.B.C

### 8.4 Truth Table

| A | B | Y = A.B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### 8.5 Important Characteristics

- AND gate is a basic logic gate.
- Output is 1 only when all inputs are 1.
- Boolean symbol: .
- AND gate is also known as a logical multiplication gate.

---

# 9. NOR Gate

### 9.1 Definition

A NOR gate is a combination of an OR gate followed by a NOT gate.

It produces the complement of the OR operation.

NOR stands for NOT-OR.

### 9.2 Logic Symbol

```text
 A ─────\
         )≥1────○──── Y
 B ─────/
```

### 9.3 Boolean Expression

Y = (A+B)'

According to De Morgan's theorem:

Y = A'B'

### 9.4 Truth Table

| A | B | A+B | Y = (A+B)' |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 |

### 9.5 Important Characteristics

- NOR is a universal gate.
- It is a combination of OR and NOT.
- Output is 1 only when all inputs are 0.
- It is used in digital circuit design and memory circuits.

---

# 10. NAND Gate

### 10.1 Definition

A NAND gate is a combination of an AND gate followed by a NOT gate.

It produces the complement of the AND operation.

NAND stands for NOT-AND.

### 10.2 Logic Symbol

```text
 A ─────|\
        | )────○──── Y
 B ─────|/
```

### 10.3 Boolean Expression

Y = (A.B)'

According to De Morgan's theorem:

Y = A'+B'

### 10.4 Truth Table

| A | B | A.B | Y = (A.B)' |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

### 10.5 Important Characteristics

- NAND is a universal gate.
- It is a combination of AND and NOT.
- Output is 0 only when all inputs are 1.
- NAND gates are widely used in digital circuits and memory devices.

---

# 11. EX-OR (XOR) Gate

### 11.1 Definition

An Exclusive-OR gate (XOR) produces output 1 when its inputs are different.

For two inputs:
- If A = 0 and B = 1, output = 1.
- If A = 1 and B = 0, output = 1.
- If both inputs are equal, output = 0.

### 11.2 Logic Symbol

```text
 A ─────\
         ))≥1──── Y
 B ─────/
```

The extra curved line at the input distinguishes an XOR gate from an OR gate.

### 11.3 Boolean Expression

Y = A XOR B

Y = A'B + AB'

### 11.4 Truth Table

| A | B | Y = A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### 11.5 Important Characteristics

- XOR produces 1 when inputs are different.
- XOR produces 0 when inputs are identical.
- It is used in half adders and full adders.
- It is used in parity generation and error detection.
- XOR is also known as the inequality detector.

**Important Identities:**

- A XOR 0 = A
- A XOR 1 = A'
- A XOR A = 0
- A XOR A' = 1

---

# 12. EX-NOR (XNOR) Gate

### 12.1 Definition

An Exclusive-NOR gate (XNOR) produces output 1 when its inputs are equal.

It is the complement of an XOR gate.

It is also called an equivalence gate.

### 12.2 Logic Symbol

```text
 A ─────\
         ))≥1────○──── Y
 B ─────/
```

### 12.3 Boolean Expression

Y = (A XOR B)'

Equivalent expression:

Y = AB + A'B'

### 12.4 Truth Table

| A | B | Y = XNOR |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### 12.5 Important Characteristics

- XNOR produces 1 when both inputs are equal.
- It produces 0 when inputs are different.
- It is the complement of XOR.
- It is used in equality comparators.
- It is also known as an equivalence gate.

Important identity:

A XNOR B = (A XOR B)'

---

# 13. AND-OR Gate

### 13.1 Definition

An AND-OR gate is a combination of multiple AND gates followed by an OR gate.

It performs AND operations first and then combines their outputs using OR.

It is commonly used to implement Sum of Products (SOP) Boolean expressions.

### 13.2 Logic Diagram

```text
 A ───┐
      AND ───┐
 B ───┘      │
             OR ─── Y
 C ───┐      │
      AND ───┘
 D ───┘
```

### 13.3 Boolean Expression

Y = AB + CD

Here:
- AB is the output of the first AND gate.
- CD is the output of the second AND gate.
- Both outputs are connected to an OR gate.

### 13.4 Truth Table

| A | B | C | D | AB | CD | Y = AB+CD |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 | 1 |
| 0 | 0 | 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |

Note: These are selected illustrative rows, not the complete 16-row truth table.

### 13.5 Important Characteristics

- AND-OR circuits implement SOP expressions.
- AND gates are used in the first stage.
- OR gate is used in the final stage.
- It is a combinational logic arrangement.

---

# 14. OR-AND Gate

### 14.1 Definition

An OR-AND gate is a combination of multiple OR gates followed by an AND gate.

It performs OR operations first and then combines their outputs using AND.

It is commonly used to implement Product of Sums (POS) Boolean expressions.

### 14.2 Logic Diagram

```text
 A ───┐
      OR ─────┐
 B ───┘       │
              AND ─── Y
 C ───┐       │
      OR ─────┘
 D ───┘
```

### 14.3 Boolean Expression

Y = (A+B)(C+D)

Here:
- A+B is the output of the first OR gate.
- C+D is the output of the second OR gate.
- Both outputs are connected to an AND gate.

### 14.4 Truth Table

| A | B | C | D | A+B | C+D | Y |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0 | 0 | 1 | 1 | 0 | 1 | 0 |

Note: These are selected illustrative rows, not the complete 16-row truth table.

### 14.5 Important Characteristics

- OR-AND circuits implement POS expressions.
- OR gates are used in the first stage.
- AND gate is used in the final stage.
- It is a combinational logic arrangement.

---

# 15. Universal Gates

### 15.1 Definition

A universal gate is a logic gate that can be used to implement any Boolean function without requiring any other type of logic gate.

The two universal gates are:

1. NAND Gate
2. NOR Gate

Both NAND and NOR gates are called universal gates because all basic logic gates (AND, OR and NOT) can be implemented using only NAND gates or only NOR gates.

### 15.2 Why Are NAND and NOR Called Universal Gates?

A universal gate can perform all basic logical operations.

For example, using only NAND gates, we can implement:

- NOT gate
- AND gate
- OR gate

Similarly, using only NOR gates, we can implement:

- NOT gate
- OR gate
- AND gate

This property makes NAND and NOR gates useful in digital circuit design.

## 15.3 Implementation of NOT Using NAND Gate

Connect both inputs of a NAND gate to the same variable A.

**Diagram:**

```text
       ┌──────┐
 A ────┤      │
       │ NAND ├──── Y
 A ────┤      │
       └──────┘
```

**Boolean Expression:**

Y = (A.A)' = A'

Therefore, a NAND gate can work as a NOT gate.

## 15.4 Implementation of AND Using NAND Gate

Connect two NAND gates in sequence.

**Diagram:**

```text
 A ───┐
      NAND ─── X ───┬── NAND ─── Y
 B ───┘             │
                    └───────────┘
```

**Boolean Expression:**

First NAND:

X = (AB)'

Second NAND:

Y = (X.X)' = X'

Therefore:

Y = AB

## 15.5 Implementation of OR Using NAND Gate

Using De Morgan's theorem:

A+B = (A'B')'

**Diagram:**

```text
 A ───┬── NAND ─── A' ──┐
 A ───┘                 │
                       NAND ─── Y
 B ───┬── NAND ─── B' ──┘
 B ───┘
```

**Boolean Expression:**

Y = (A'B')' = A+B

Thus, NOT, AND and OR can all be implemented using only NAND gates.

## 15.6 Implementation of NOT Using NOR Gate

Connect both inputs of a NOR gate to the same variable A.

**Diagram:**

```text
       ┌─────┐
 A ────┤     │
       │ NOR ├──── Y
 A ────┤     │
       └─────┘
```

**Boolean Expression:**

Y = (A+A)' = A'

## 15.7 Implementation of OR Using NOR Gate

Connect the output of a NOR gate to another NOR gate with both inputs connected together.

**Diagram:**

```text
 A ───┐
      NOR ─── X ───┬── NOR ─── Y
 B ───┘            │
                   └──────────┘
```

**Boolean Expression:**

First NOR:

X = (A+B)'

Second NOR:

Y = (X+X)' = X'

Therefore:

Y = A+B

## 15.8 Implementation of AND Using NOR Gate

Using De Morgan's theorem:

AB = (A'+B')'

**Diagram:**

```text
 A ───┬── NOR ─── A' ──┐
 A ───┘                │
                      NOR ─── Y
 B ───┬── NOR ─── B' ──┘
 B ───┘
```

**Boolean Expression:**

Y = (A'+B')' = AB

Thus, NOT, OR and AND can all be implemented using only NOR gates.

### 15.9 Universal Gate Implementation – Summary

| Required Gate | Using NAND | Using NOR |
|---|---|---|
| NOT | (A.A)' | (A+A)' |
| AND | [(A.B)']' | (A'+B')' |
| OR | (A'.B')' | [(A+B)']' |


### 15.10 Number of Gates Required to Implement Logic Gates Using NAND and NOR

NAND and NOR are universal gates. Therefore, all the basic logic gates can be implemented using only NAND gates or only NOR gates.

**A. Implementation Using NAND Gates Only**

| Required Logic Gate | Boolean Expression | Number of NAND Gates Required |
|---|---|---:|
| NOT | A' | 1 |
| AND | AB | 2 |
| OR | A+B | 3 |
| NAND | (AB)' | 1 |
| NOR | (A+B)' | 4 |
| XOR | A'B+AB' | 4 |
| XNOR | AB+A'B' | 5 |

**B. Implementation Using NOR Gates Only**

| Required Logic Gate | Boolean Expression | Number of NOR Gates Required |
|---|---|---:|
| NOT | A' | 1 |
| AND | AB | 3 |
| OR | A+B | 2 |
| NAND | (AB)' | 4 |
| NOR | (A+B)' | 1 |
| XOR | A'B+AB' | 5 |
| XNOR | AB+A'B' | 4 |

**Important Notes:**

- These counts assume two-input NAND/NOR gates and standard implementations.
- NOT is obtained by connecting both inputs of a NAND or NOR gate to the same variable.
- NAND and NOR each require only one gate to implement themselves.
- XOR can be implemented using 4 NAND gates or 5 NOR gates.
- XNOR can be implemented using 5 NAND gates or 4 NOR gates.
- Different circuit arrangements, gate-input availability and sharing of intermediate signals may change the total gate count.

### 15.11 NAND vs NOR

| Feature | NAND | NOR |
|---|---|---|
| Full Form | NOT-AND | NOT-OR |
| Basic Operation | AND followed by NOT | OR followed by NOT |
| Boolean Expression | (AB)' | (A+B)' |
| Output 0 | Only when all inputs are 1 | When at least one input is 1 |
| Universal Gate | Yes | Yes |
| Used to Implement | All basic gates | All basic gates |

---

# 16. Functionally Complete Function

### 16.1 Definition

A set of Boolean operators is called functionally complete if every possible Boolean function can be expressed using only the operators belonging to that set.

In simple words, a functionally complete set of logic operations can be used to construct any digital logic circuit.

### 16.2 Functionally Complete Sets

The following are examples of functionally complete sets:

| Set of Operators | Functionally Complete? |
|---|---|
| {AND, OR, NOT} | Yes |
| {NAND} | Yes |
| {NOR} | Yes |
| {AND, NOT} | Yes |
| {OR, NOT} | Yes |
| {AND, OR} | No |
| {XOR, NOT} | No |
| {XOR, AND} | Yes |

**Important Clarification:**

- NAND alone is functionally complete.
- NOR alone is functionally complete.
- AND and OR alone are not functionally complete because they cannot generate the complement of a variable.
- XOR and NOT alone cannot generate all Boolean functions.

### 16.3 Why Are NAND and NOR Functionally Complete?

A Boolean function can be constructed using the three fundamental operations:

1. AND
2. OR
3. NOT

Since NAND alone can implement all three operations, NAND is functionally complete.

Similarly, NOR alone can implement all three operations, so NOR is also functionally complete.

### 16.4 Functionally Complete vs Universal Gate

| Functionally Complete Set | Universal Gate |
|---|---|
| A set of operations capable of expressing every Boolean function. | A single gate type capable of implementing every Boolean function. |
| May contain one or more operators. | Refers to an individual gate type. |
| Example: {AND, OR, NOT}. | Example: NAND and NOR. |

**BPSC Important:** Every universal gate is individually functionally complete, but a functionally complete set does not necessarily consist of a single gate.

---

# 17. Comparison of Logic Gates

### 17.1 Complete Truth Table of Two-Input Logic Gates

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

### 17.2 All Logic Gates – Formula and Characteristics

| Gate | Boolean Expression | Output = 1 When |
|---|---|---|
| NOT | A' | Input is 0 |
| AND | AB | Both inputs are 1 |
| OR | A+B | At least one input is 1 |
| NAND | (AB)' | At least one input is 0 |
| NOR | (A+B)' | Both inputs are 0 |
| XOR | A'B+AB' | Inputs are different |
| XNOR | AB+A'B' | Inputs are equal |

### 17.3 Number of Inputs and Outputs

| Logic Gate | Minimum Inputs | Outputs |
|---|---:|---:|
| NOT | 1 | 1 |
| AND | 2 | 1 |
| OR | 2 | 1 |
| NAND | 2 | 1 |
| NOR | 2 | 1 |
| XOR | 2 | 1 |
| XNOR | 2 | 1 |

Note: AND, OR, NAND and NOR gates can also be designed with more than two inputs.

---

# 18. Important Boolean Formulas

| No. | Formula |
|---|---|
| 1 | A + 0 = A |
| 2 | A + 1 = 1 |
| 3 | A . 0 = 0 |
| 4 | A . 1 = A |
| 5 | A + A = A |
| 6 | A . A = A |
| 7 | A + A' = 1 |
| 8 | A . A' = 0 |
| 9 | (A')' = A |
| 10 | (A+B)' = A'B' |
| 11 | (AB)' = A'+B' |
| 12 | A+AB = A |
| 13 | A(A+B) = A |
| 14 | A+BC = (A+B)(A+C) |
| 15 | A(B+C) = AB+AC |
| 16 | A XOR B = A'B+AB' |
| 17 | A XNOR B = AB+A'B' |
| 18 | A XOR A = 0 |
| 19 | A XOR A' = 1 |
| 20 | A XOR 0 = A |

---

# 19. BPSC TRE 4.0 Important Facts

1. George Boole is known as the father of Boolean algebra.
2. Boolean algebra works with binary values 0 and 1.
3. The three fundamental logic operations are AND, OR and NOT.
4. NOT gate is also known as an inverter.
5. NAND stands for NOT-AND.
6. NOR stands for NOT-OR.
7. NAND and NOR are universal gates.
8. XOR is also called an inequality detector.
9. XNOR is also called an equivalence gate.
10. XOR produces 1 when inputs are different.
11. XNOR produces 1 when inputs are equal.
12. AND gate performs logical multiplication.
13. OR gate performs logical addition.
14. De Morgan's theorems are used for Boolean expression transformation.
15. AND-OR implements SOP-type expressions.
16. OR-AND implements POS-type expressions.
17. NAND alone can implement all basic logic gates.
18. NOR alone can implement all basic logic gates.
19. Digital systems generally use binary representation.
20. Logic gates are the fundamental building blocks of digital circuits.

### Important Differences

| Comparison | First | Second |
|---|---|---|
| XOR vs XNOR | Output 1 for different inputs | Output 1 for equal inputs |
| NAND vs NOR | Complement of AND | Complement of OR |
| Analog vs Digital | Continuous signals | Discrete signals |
| AND vs OR | All inputs must be 1 | At least one input must be 1 |
| AND-OR vs OR-AND | SOP implementation | POS implementation |

---

# 20. Quick Revision

## Must-Remember Concepts

- Boolean algebra and its laws.
- De Morgan's theorems.
- Truth tables of all logic gates.
- NAND and NOR implementation.
- Functionally complete sets.
- XOR and XNOR characteristics.
- AND-OR and OR-AND circuits.
- Important Boolean formulas.

## High-Priority Topics for BPSC TRE 4.0

| Priority | Topic | What to Prepare |
|---|---|---|
| Very High | Boolean Laws | Identities and simplification |
| Very High | De Morgan's Theorems | Expressions and truth tables |
| Very High | Universal Gates | NAND/NOR implementation |
| Very High | Logic Gates | Truth tables and expressions |
| High | XOR and XNOR | Characteristics and applications |
| High | Functionally Complete Sets | Operator combinations |
| Medium | AND-OR and OR-AND | Circuit implementation |
| Medium | Digital Electronics | Advantages and applications |

---
**The Dheeraj Academy | Digital Electronics | BPSC TRE 4.0**