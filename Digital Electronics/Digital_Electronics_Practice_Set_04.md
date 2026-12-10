
# Digital Electronics – Practice Set 04
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Moderate  
**Total Questions:** 20  
**Topic:** Digital Electronics

**Instructions:**
- Each question has six options.
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check the correct answer.

---

### Q1. What is the decimal equivalent of binary number (110101)₂?

A. 51  
B. 52  
C. 53  
D. 54  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 53**

**Explanation:**

(110101)₂ = 1×32 + 1×16 + 0×8 + 1×4 + 0×2 + 1×1

= 32 + 16 + 4 + 1 = 53.

</details>

---

### Q2. Which of the following is the 1's complement of binary number 110010?

A. 001101  
B. 001110  
C. 110011  
D. 101101  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 001101**

**Explanation:**

1's complement is obtained by changing every 0 to 1 and every 1 to 0.

110010 → 001101.

</details>

---

### Q3. What is the main advantage of Gray code over ordinary binary code in certain applications?

A. It uses fewer bits in every case  
B. Only one bit changes between consecutive code values  
C. It supports direct arithmetic operations more efficiently  
D. It eliminates the need for digital circuits  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Only one bit changes between consecutive code values**

**Explanation:**

In Gray code, two consecutive code values differ in exactly one bit. This reduces the possibility of reading errors during transitions, particularly in rotary encoders.

</details>

---

### Q4. Which of the following is an invalid BCD digit?

A. 0001  
B. 0101  
C. 1001  
D. 1010  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. 1010**

**Explanation:**

BCD represents decimal digits from 0 to 9 using 4 bits.

Valid BCD combinations range from 0000 to 1001. Therefore, 1010 is invalid.

</details>

---

### Q5. Which logic gate is called a universal gate?

A. AND  
B. OR  
C. NAND  
D. XOR  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. NAND**

**Explanation:**

A NAND gate is a universal gate because any Boolean function can be implemented using only NAND gates.

NOR is also a universal gate.

</details>

---

### Q6. What is the output of a NAND gate when both inputs are 1?

A. 0  
B. 1  
C. Undefined  
D. High impedance  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 0**

**Explanation:**

NAND is the complement of AND.

1 AND 1 = 1

Therefore, NAND output = 0.

</details>

---

### Q7. Which Boolean identity is represented by A + AB = A?

A. Complement law  
B. Absorption law  
C. Associative law  
D. Distributive law  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Absorption law**

**Explanation:**

According to the absorption law:

A + AB = A

The term AB is absorbed by A.

</details>

---

### Q8. What is the maximum number of cells in a 5-variable Karnaugh Map?

A. 16  
B. 24  
C. 32  
D. 64  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 32**

**Explanation:**

A K-map with n variables contains 2ⁿ cells.

For 5 variables:

2⁵ = 32 cells.

</details>

---

### Q9. In a Karnaugh Map, which of the following group sizes is not valid?

A. 1  
B. 2  
C. 4  
D. 6  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. 6**

**Explanation:**

Valid K-map groups contain a power-of-two number of cells, such as 1, 2, 4, 8 or 16.

A group of 6 cells is not valid.

</details>

---

### Q10. What is the carry output expression of a full adder?

A. A ⊕ B ⊕ Cin  
B. AB + ACin + BCin  
C. A + B + Cin  
D. A · B · Cin  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. AB + ACin + BCin**

**Explanation:**

The carry output of a full adder is:

Cout = AB + ACin + BCin

The carry is 1 when at least two of the three inputs are 1.

</details>

---

### Q11. Which circuit performs subtraction of two multi-bit binary numbers by cascading full subtractors?

A. Binary adder  
B. Parallel subtractor  
C. Multiplexer  
D. Encoder  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Parallel subtractor**

**Explanation:**

A parallel subtractor uses multiple full subtractor stages to subtract multi-bit binary numbers. The borrow output of one stage is connected to the next stage.

</details>

---

### Q12. A 4-to-1 multiplexer requires how many select lines?

A. 1  
B. 2  
C. 3  
D. 4  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 2**

**Explanation:**

The number of select lines required is:

n = log₂(N)

For 4 input lines:

log₂4 = 2 select lines.

</details>

---

### Q13. Which device is commonly used to convert a binary number into a one-of-many output selection?

A. Decoder  
B. Encoder  
C. Full adder  
D. Comparator  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Decoder**

**Explanation:**

A decoder converts an n-bit binary input into one of up to 2ⁿ output lines. In a basic active-high decoder, the selected output becomes 1.

</details>

---

### Q14. Which of the following is a common application of a multiplexer?

A. Data selection  
B. Data storage  
C. Frequency generation only  
D. Error correction only  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Data selection**

**Explanation:**

A multiplexer selects one input from multiple input lines and forwards it to a single output based on the select lines.

</details>

---

### Q15. In a JK flip-flop, what happens when J = 0 and K = 0 at the active clock edge?

A. Set  
B. Reset  
C. Toggle  
D. No change  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. No change**

**Explanation:**

The JK flip-flop operation is:

| J | K | Operation |
|---|---|---|
| 0 | 0 | No change |
| 0 | 1 | Reset |
| 1 | 0 | Set |
| 1 | 1 | Toggle |

</details>

---

### Q16. What is the characteristic equation of a T flip-flop?

A. Q(next) = TQ + T̅Q̅  
B. Q(next) = T ⊕ Q  
C. Q(next) = T + Q  
D. Q(next) = TQ  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Q(next) = T ⊕ Q**

**Explanation:**

The characteristic equation of a T flip-flop is:

Q(next) = T ⊕ Q

When T = 0, the output remains unchanged. When T = 1, the output toggles.

</details>

---

### Q17. Which of the following is a sequential circuit?

A. Half adder  
B. Full adder  
C. Multiplexer  
D. Counter  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Counter**

**Explanation:**

A counter is a sequential circuit because its output depends on its previous state and the clock signal.

</details>

---

### Q18. What is the modulus of a 5-bit binary ripple counter?

A. 8  
B. 16  
C. 32  
D. 64  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 32**

**Explanation:**

For an n-bit binary counter:

Modulus = 2ⁿ

For 5 bits:

2⁵ = 32.

</details>

---

### Q19. Which of the following is a type of shift register?

A. SISO  
B. SIPO  
C. PISO  
D. PIPO  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: E. More than one of the above**

**Explanation:**

All four options are types of shift-register data transfer arrangements:

- SISO: Serial-In Serial-Out
- SIPO: Serial-In Parallel-Out
- PISO: Parallel-In Serial-Out
- PIPO: Parallel-In Parallel-Out

</details>

---

### Q20. Which of the following statements about an asynchronous counter is correct?

A. All flip-flops receive the clock simultaneously  
B. The output of one flip-flop triggers the next flip-flop  
C. It does not use flip-flops  
D. It always has zero propagation delay  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. The output of one flip-flop triggers the next flip-flop**

**Explanation:**

In an asynchronous (ripple) counter, the external clock is applied to the first flip-flop. The output of one stage acts as the clock input for the next stage.

This causes propagation delay to accumulate across stages.

</details>

---

## Quick Revision

| Topic | Important Concept |
|---|---|
| Binary to Decimal | Positional weights |
| 1's Complement | Invert every bit |
| Gray Code | One-bit change between consecutive values |
| BCD | Valid codes: 0000 to 1001 |
| Universal Gates | NAND and NOR |
| NAND Gate | Complement of AND |
| Absorption Law | A + AB = A |
| 5-variable K-map | 32 cells |
| K-map Grouping | Powers of 2 |
| Full Adder Carry | AB + ACin + BCin |
| Parallel Subtractor | Multiple full subtractor stages |
| 4:1 MUX | 2 select lines |
| Decoder | Binary input to output selection |
| Multiplexer | Data selection |
| JK Flip-Flop | J = K = 0 means no change |
| T Flip-Flop | Q(next) = T ⊕ Q |
| Counter | Sequential circuit |
| 5-bit Binary Counter | MOD-32 |
| Shift Registers | SISO, SIPO, PISO, PIPO |
| Asynchronous Counter | Ripple operation |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
