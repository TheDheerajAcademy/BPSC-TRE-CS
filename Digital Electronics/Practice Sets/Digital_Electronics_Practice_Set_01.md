
# Digital Electronics
## BPSC TRE 4.0 – PGT Computer Science
### Practice Set 01 | Easy to Moderate | 20 Questions

**Instructions:**
- Each question has six options (A–F).
- Select the most appropriate answer.
- Click **Show Answer & Explanation** to check your answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. What is the binary equivalent of decimal number (25)₁₀?

A. 11001  
B. 10101  
C. 11100  
D. 10011  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 11001**

**Explanation:**

To convert decimal 25 into binary:

25 = 16 + 8 + 1

Therefore:

(25)₁₀ = (11001)₂

</details>

---

### Q2. What is the decimal equivalent of binary number (101101)₂?

A. 43  
B. 45  
C. 47  
D. 49  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 45**

**Explanation:**

(101101)₂

= 1×32 + 0×16 + 1×8 + 1×4 + 0×2 + 1×1

= 32 + 8 + 4 + 1

= 45

</details>

---

### Q3. Which of the following is the hexadecimal equivalent of binary number (11111111)₂?

A. FE  
B. FF  
C. F0  
D. EE  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. FF**

**Explanation:**

Group the binary digits into two groups of four:

1111 1111

1111 = F and 1111 = F

Therefore, (11111111)₂ = (FF)₁₆.

</details>

---

### Q4. What is the 1's complement of binary number 10110010?

A. 01001101  
B. 01001110  
C. 10110011  
D. 11001101  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 01001101**

**Explanation:**

1's complement is obtained by changing every 0 to 1 and every 1 to 0.

10110010 → 01001101

</details>

---

### Q5. Which logic gate produces an output of 1 only when all its inputs are 1?

A. OR gate  
B. XOR gate  
C. AND gate  
D. NOR gate  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. AND gate**

**Explanation:**

An AND gate produces output 1 only when all its inputs are 1.

For two inputs:

| A | B | Y = A AND B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

</details>

---

### Q6. Which of the following gates is known as a universal gate?

A. AND  
B. OR  
C. XOR  
D. NAND  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. NAND**

**Explanation:**

NAND and NOR are universal gates because any Boolean function can be implemented using only NAND gates or only NOR gates.

</details>

---

### Q7. What is the output of an XOR gate when both inputs are the same?

A. 0  
B. 1  
C. Undefined  
D. Depends on the input voltage only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 0**

**Explanation:**

An XOR gate produces 1 when its inputs are different.

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

</details>

---

### Q8. According to De Morgan's theorem, the complement of A AND B is:

A. A' AND B'  
B. A' OR B'  
C. A OR B  
D. A' AND B  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A' OR B'**

**Explanation:**

According to De Morgan's theorem:

(A · B)' = A' + B'

The complement of AND is equivalent to the OR of the individual complements.

</details>

---

### Q9. What is the simplified form of Boolean expression A + A·B?

A. A  
B. B  
C. A + B  
D. A·B  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A**

**Explanation:**

Using the absorption law:

A + A·B = A

This is an important Boolean algebra identity.

</details>

---

### Q10. How many minterms are possible for a Boolean function having 3 variables?

A. 4  
B. 6  
C. 8  
D. 16  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 8**

**Explanation:**

For n variables, the total number of minterms is:

2ⁿ

For 3 variables:

2³ = 8

</details>

---

### Q11. What is the primary purpose of a Karnaugh Map (K-map)?

A. To convert decimal numbers into binary  
B. To simplify Boolean expressions  
C. To store binary data  
D. To perform arithmetic multiplication  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To simplify Boolean expressions**

**Explanation:**

A Karnaugh Map is a graphical method used to minimize Boolean expressions and reduce the number of logic gates required in a digital circuit.

</details>

---

### Q12. A half adder is used to add:

A. Three binary bits  
B. Two binary bits  
C. Four binary bits  
D. Two decimal digits  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Two binary bits**

**Explanation:**

A half adder adds two binary bits and produces two outputs:

- Sum = A XOR B
- Carry = A AND B

</details>

---

### Q13. Which combinational circuit is used to select one input from multiple inputs and forward it to a single output?

A. Decoder  
B. Encoder  
C. Multiplexer  
D. Demultiplexer  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Multiplexer**

**Explanation:**

A Multiplexer (MUX) selects one of several input signals using select lines and forwards the selected input to a single output. It is also known as **Data Selector**.

</details>

---

### Q14. How many select lines are required for a 16:1 multiplexer?

A. 2  
B. 3  
C. 4  
D. 5  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 4**

**Explanation:**

For a multiplexer with 2ⁿ inputs, the number of select lines is n.

16 = 2⁴

Therefore, 4 select lines are required.

</details>

---

### Q15. Which circuit converts binary information from 2ⁿ input lines into n output lines?

A. Multiplexer  
B. Decoder  
C. Encoder  
D. Counter  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Encoder**

**Explanation:**

An encoder converts an active input among 2ⁿ input lines into an n-bit binary output.

</details>

---

### Q16. Which of the following is a sequential circuit?

A. Half Adder  
B. Full Adder  
C. Multiplexer  
D. Flip-Flop  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Flip-Flop**

**Explanation:**

A flip-flop is a sequential circuit because its output depends on the current inputs as well as its previous state.

</details>

---

### Q17. How many bits of information can a basic flip-flop store?

A. 1 bit  
B. 2 bits  
C. 4 bits  
D. 8 bits  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 1 bit**

**Explanation:**

A flip-flop is a bistable circuit capable of storing one binary bit, either 0 or 1.

</details>

---

### Q18. Which flip-flop is commonly known as a delay flip-flop?

A. SR Flip-Flop  
B. JK Flip-Flop  
C. D Flip-Flop  
D. T Flip-Flop  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. D Flip-Flop**

**Explanation:**

The D (Data or Delay) flip-flop transfers the input D to the output Q at the active clock edge.

Its characteristic equation is:

Q(next) = D

</details>

---

### Q19. Which flip-flop changes its output state when both J and K inputs are 1?

A. D Flip-Flop  
B. T Flip-Flop  
C. SR Flip-Flop  
D. JK Flip-Flop  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. JK Flip-Flop**

**Explanation:**

In a JK flip-flop:

- J = 0, K = 0 → No change
- J = 0, K = 1 → Reset
- J = 1, K = 0 → Set
- J = 1, K = 1 → Toggle

</details>

---

### Q20. Which of the following statements about digital electronics is correct?

1. A NAND gate is a universal gate.
2. A flip-flop stores one bit of information.
3. A multiplexer is a combinational circuit.
4. A counter is a sequential circuit.

A. 1 and 2 only  
B. 1, 2 and 3 only  
C. 2, 3 and 4 only  
D. 1, 2, 3 and 4  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. 1, 2, 3 and 4**

**Explanation:**

- Statement 1 is correct: NAND is a universal gate.
- Statement 2 is correct: A flip-flop stores one bit.
- Statement 3 is correct: A multiplexer is a combinational circuit.
- Statement 4 is correct: A counter is a sequential circuit.

</details>

---

## Quick Revision – Important Digital Electronics Concepts

| Topic | Key Point |
|---|---|
| Binary Number System | Base 2 |
| Decimal Number System | Base 10 |
| Octal Number System | Base 8 |
| Hexadecimal Number System | Base 16 |
| 1's Complement | Invert all bits |
| AND Gate | Output 1 when all inputs are 1 |
| XOR Gate | Output 1 when inputs differ |
| Universal Gates | NAND and NOR |
| De Morgan's Theorem | (AB)' = A' + B' |
| Number of Minterms | 2ⁿ for n variables |
| K-map | Simplifies Boolean expressions |
| Half Adder | Adds two binary bits |
| Multiplexer | Many inputs to one output |
| Encoder | 2ⁿ inputs to n outputs |
| Flip-Flop | Stores one bit |
| D Flip-Flop | Q(next) = D |
| JK Flip-Flop | Toggles when J = K = 1 |
| Counter | Sequential circuit |

---

**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
