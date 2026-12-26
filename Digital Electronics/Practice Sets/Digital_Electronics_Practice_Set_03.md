
# Digital Electronics – Practice Set 03
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Moderate  
**Total Questions:** 20  
**Topic:** Digital Electronics

**Instructions:**
- Each question has six options.
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check the correct answer.

---

### Q1. What is the decimal equivalent of hexadecimal number (2F)₁₆?

A. 45  
B. 46  
C. 47  
D. 48  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 47**

**Explanation:**

(2F)₁₆ = 2 × 16¹ + 15 × 16⁰

= 32 + 15 = 47.

</details>

---

### Q2. What is the binary equivalent of decimal number 25?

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

25 = 16 + 8 + 1

Therefore, its binary representation is 11001.

</details>

---

### Q3. What is the range of unsigned integers that can be represented using 8 bits?

A. 0 to 127  
B. -128 to 127  
C. 0 to 255  
D. -255 to 255  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 0 to 255**

**Explanation:**

For n bits, the unsigned range is:

0 to (2ⁿ − 1)

For 8 bits:

0 to (2⁸ − 1) = 0 to 255.

</details>

---

### Q4. What is the result of binary addition 1011 + 0101?

A. 1110  
B. 10000  
C. 10100  
D. 11000  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 10000**

**Explanation:**

1011₂ = 11₁₀  
0101₂ = 5₁₀

11 + 5 = 16

16 in binary is 10000.

</details>

---

### Q5. Which of the following gates is known as an inverter?

A. AND  
B. OR  
C. NOT  
D. XOR  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. NOT**

**Explanation:**

A NOT gate produces the complement of its input.

If input = 0, output = 1.  
If input = 1, output = 0.

</details>

---

### Q6. What is the output of an XOR gate when both inputs are the same?

A. 0  
B. 1  
C. Undefined  
D. Depends on the clock  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 0**

**Explanation:**

An XOR gate produces 1 when its inputs are different and 0 when they are the same.

| A | B | A ⊕ B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

</details>

---

### Q7. According to De Morgan's theorem, the complement of (A · B) is:

A. A̅ · B̅  
B. A̅ + B̅  
C. A + B  
D. A · B̅  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A̅ + B̅**

**Explanation:**

De Morgan's theorem states:

(A · B)̅ = A̅ + B̅

The complement of AND is equivalent to OR of the individual complements.

</details>

---

### Q8. Which of the following is the canonical SOP representation of a Boolean function?

A. Sum of minterms  
B. Product of maxterms  
C. Product of variables only  
D. Sum of literals only  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Sum of minterms**

**Explanation:**

Canonical SOP (Sum of Products) is expressed as a sum (OR) of minterms. Each minterm contains every variable exactly once, either complemented or uncomplemented.

</details>

---

### Q9. How many minterms are possible for a Boolean function with 3 variables?

A. 3  
B. 6  
C. 8  
D. 9  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 8**

**Explanation:**

For n variables, the number of possible minterms is 2ⁿ.

For 3 variables:

2³ = 8.

</details>

---

### Q10. In a 3-variable K-map, how many cells can be included in a valid group?

A. 3  
B. 5  
C. 6  
D. 4  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. 4**

**Explanation:**

K-map groups must contain a power-of-two number of cells:

1, 2, 4 or 8.

A group of 4 cells is valid in a 3-variable K-map.

</details>

---

### Q11. Which circuit is used to generate the difference and borrow outputs during binary subtraction?

A. Half adder  
B. Half subtractor  
C. Multiplexer  
D. Encoder  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Half subtractor**

**Explanation:**

A half subtractor subtracts one binary bit from another and produces two outputs:

- Difference = A ⊕ B
- Borrow = A̅ · B

</details>

---

### Q12. How many select lines are required for a 16-to-1 multiplexer?

A. 2  
B. 3  
C. 4  
D. 8  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 4**

**Explanation:**

For a multiplexer with 2ⁿ input lines, n select lines are required.

16 = 2⁴

Therefore, 4 select lines are required.

</details>

---

### Q13. Which device converts an active input line into a coded binary output?

A. Decoder  
B. Encoder  
C. Multiplexer  
D. Demultiplexer  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Encoder**

**Explanation:**

An encoder converts an active input among multiple input lines into a coded binary output.

For example, an 8-to-3 encoder converts 8 input lines into a 3-bit binary code, assuming one input is active at a time.

</details>

---

### Q14. What is the main purpose of a parity bit?

A. To increase processing speed  
B. To detect errors in data transmission  
C. To store additional instructions  
D. To convert analog signals into digital signals  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To detect errors in data transmission**

**Explanation:**

A parity bit is added to data to help detect errors during transmission or storage.

- Even parity: Total number of 1s is even.
- Odd parity: Total number of 1s is odd.

</details>

---

### Q15. Which flip-flop transfers the input value to the output at the active clock edge?

A. SR flip-flop  
B. JK flip-flop  
C. D flip-flop  
D. T flip-flop  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. D flip-flop**

**Explanation:**

A D (Data) flip-flop stores the value present at its D input at the active clock edge.

Its next-state equation is:

Q(next) = D

</details>

---

### Q16. Which type of flip-flop is commonly used to eliminate the race-around problem in a JK flip-flop?

A. Master-slave JK flip-flop  
B. Basic SR latch  
C. D latch  
D. Ring counter  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Master-slave JK flip-flop**

**Explanation:**

A master-slave JK flip-flop uses two stages controlled by opposite clock phases. This arrangement prevents repeated output toggling during the same clock pulse.

</details>

---

### Q17. Which of the following is a characteristic of a ring counter?

A. It uses a feedback connection from the last flip-flop to the first  
B. It has no flip-flops  
C. It performs only arithmetic addition  
D. It converts decimal into hexadecimal  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It uses a feedback connection from the last flip-flop to the first**

**Explanation:**

A ring counter is a shift-register counter in which the output of the last flip-flop is fed back to the input of the first flip-flop.

A basic n-bit ring counter normally has n states when initialized with a single 1.

</details>

---

### Q18. Which register shifts data in both left and right directions?

A. SISO  
B. SIPO  
C. PISO  
D. Bidirectional shift register  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Bidirectional shift register**

**Explanation:**

A bidirectional shift register can shift stored data either to the left or to the right, depending on the control signal.

</details>

---

### Q19. What is the maximum number of states in a 4-bit binary counter?

A. 4  
B. 8  
C. 16  
D. 32  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 16**

**Explanation:**

The maximum number of states in an n-bit binary counter is 2ⁿ.

For 4 bits:

2⁴ = 16 states.

</details>

---

### Q20. Which of the following statements about combinational circuits is correct?

A. Their output depends only on present inputs  
B. They always require memory elements  
C. Their output depends on previous states  
D. They must always use a clock signal  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Their output depends only on present inputs**

**Explanation:**

A combinational circuit produces outputs based only on its current inputs. It does not require memory to store previous states.

Examples: Adders, subtractors, multiplexers and decoders.

</details>

---

## Quick Revision

| Topic | Important Concept |
|---|---|
| Hexadecimal | Base 16 |
| Unsigned 8-bit range | 0 to 255 |
| Binary Addition | Carry-based addition |
| NOT Gate | Inverter |
| XOR Gate | Output 1 for different inputs |
| De Morgan's Theorem | (A·B)̅ = A̅ + B̅ |
| Canonical SOP | Sum of minterms |
| 3-variable function | 8 minterms |
| K-map Grouping | Groups of powers of 2 |
| Half Subtractor | Difference and Borrow |
| 16:1 MUX | 4 select lines |
| Encoder | Converts active input into binary code |
| Parity Bit | Error detection |
| D Flip-Flop | Q(next) = D |
| Master-Slave JK | Prevents race-around |
| Ring Counter | Feedback shift-register counter |
| Bidirectional Register | Shifts left and right |
| 4-bit Counter | 16 states |
| Combinational Circuit | Depends on present inputs |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
