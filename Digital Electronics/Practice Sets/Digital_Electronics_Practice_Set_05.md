
# Digital Electronics – Practice Set 05
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Moderate  
**Total Questions:** 20  
**Topic:** Digital Electronics

**Instructions:**
- Each question has six options.
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check the correct answer.

---

### Q1. What is the hexadecimal equivalent of binary number (11101110)₂?

A. EE  
B. DE  
C. ED  
D. EF  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. EE**

**Explanation:**

Divide the binary number into groups of four bits:

1110 1110

1110 = E  
1110 = E

Therefore, the hexadecimal equivalent is EE.

</details>

---

### Q2. What is the decimal equivalent of octal number (57)₈?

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

(57)₈ = 5 × 8¹ + 7 × 8⁰

= 40 + 7 = 47.

</details>

---

### Q3. Which number representation is commonly used to represent signed integers in modern computers?

A. Sign-magnitude only  
B. 1's complement only  
C. 2's complement  
D. Gray code  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 2's complement**

**Explanation:**

2's complement is widely used for signed integer representation because it simplifies binary addition and subtraction and provides a single representation of zero.

</details>

---

### Q4. What is the range of signed integers represented using 8-bit 2's complement?

A. 0 to 255  
B. -127 to +127  
C. -128 to +127  
D. -128 to +128  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. -128 to +127**

**Explanation:**

For an n-bit 2's complement representation, the range is:

-2ⁿ⁻¹ to 2ⁿ⁻¹ − 1

For 8 bits:

-2⁷ to 2⁷ − 1

= -128 to +127.

</details>

---

### Q5. In binary arithmetic, an overflow occurs in signed addition when:

A. Two positive numbers produce a negative result  
B. Two negative numbers produce a positive result  
C. Both A and B  
D. A positive and a negative number produce a negative result  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Both A and B**

**Explanation:**

In signed 2's complement addition, overflow occurs when two numbers having the same sign produce a result with the opposite sign.

Examples:
- Positive + Positive = Negative (overflow)
- Negative + Negative = Positive (overflow)

</details>

---

### Q6. Which gate produces an output of 1 when at least one of its inputs is 1?

A. AND  
B. OR  
C. NAND  
D. NOR  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. OR**

**Explanation:**

An OR gate produces output 1 if at least one input is 1.

Its output is 0 only when all inputs are 0.

</details>

---

### Q7. What is the simplified Boolean expression of A · 1?

A. 0  
B. 1  
C. A  
D. A̅  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. A**

**Explanation:**

According to the identity law of Boolean algebra:

A · 1 = A

ANDing any Boolean variable with 1 leaves the variable unchanged.

</details>

---

### Q8. Which of the following expressions represents the complement of an XOR operation?

A. A ⊕ B  
B. A · B  
C. A XNOR B  
D. A + B  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. A XNOR B**

**Explanation:**

XNOR is the complement of XOR.

- XOR output is 1 when inputs are different.
- XNOR output is 1 when inputs are the same.

</details>

---

### Q9. Which of the following is the correct expression for the XNOR operation?

A. A̅B + AB̅  
B. AB + A̅B̅  
C. A + B  
D. AB̅  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. AB + A̅B̅**

**Explanation:**

XNOR produces 1 when both inputs are equal.

Therefore:

A XNOR B = AB + A̅B̅

</details>

---

### Q10. What is the primary purpose of a logic probe?

A. To measure temperature  
B. To test logic levels in digital circuits  
C. To store binary data  
D. To generate clock signals  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To test logic levels in digital circuits**

**Explanation:**

A logic probe is an electronic test instrument used to identify logic states such as HIGH, LOW and sometimes pulse activity in digital circuits.

</details>

---

### Q11. Which of the following is a common application of a flip-flop?

A. Data storage  
B. Temperature measurement  
C. Analog amplification  
D. Mechanical movement  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Data storage**

**Explanation:**

A flip-flop is a bistable sequential circuit capable of storing one bit of binary information.

</details>

---

### Q12. How many stable states does a basic SR latch have?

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

An SR latch is a bistable circuit with two stable states:

- Set state: Q = 1
- Reset state: Q = 0

</details>

---

### Q13. Which flip-flop is commonly used as a frequency divider when configured to toggle on every active clock edge?

A. D flip-flop  
B. T flip-flop  
C. SR latch  
D. Master-slave SR latch  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. T flip-flop**

**Explanation:**

When T = 1, a T flip-flop toggles its output at every active clock edge.

Its output frequency becomes half of the clock frequency, making it useful as a divide-by-2 circuit.

</details>

---

### Q14. Which of the following is a characteristic of a synchronous sequential circuit?

A. It has no memory elements  
B. Its state changes in relation to a clock signal  
C. Its output depends only on present inputs  
D. It never uses flip-flops  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Its state changes in relation to a clock signal**

**Explanation:**

A synchronous sequential circuit uses a clock signal to control when its state changes. Flip-flops are commonly used as its memory elements.

</details>

---

### Q15. What is the main difference between a latch and a flip-flop?

A. A latch is generally level-sensitive, while a flip-flop is edge-triggered  
B. A latch always stores 8 bits  
C. A flip-flop has no memory  
D. A latch always requires two clocks  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A latch is generally level-sensitive, while a flip-flop is edge-triggered**

**Explanation:**

A latch responds to an enable level, whereas an edge-triggered flip-flop changes state at a specified clock edge.

Both are used to store binary information.

</details>

---

### Q16. Which of the following is a modulus-10 counter commonly used in decimal counting applications?

A. Ring counter  
B. Decade counter  
C. MOD-4 counter  
D. Johnson counter  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Decade counter**

**Explanation:**

A decade counter has 10 distinct states, usually counting from 0 to 9 before returning to 0.

It is also known as a MOD-10 counter.

</details>

---

### Q17. How many distinct states are available in a 4-bit Johnson counter?

A. 4  
B. 8  
C. 16  
D. 32  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 8**

**Explanation:**

A standard n-bit Johnson counter has 2n distinct states.

For 4 flip-flops:

2 × 4 = 8 states.

</details>

---

### Q18. Which of the following is the correct description of a PISO shift register?

A. Parallel-In Serial-Out  
B. Serial-In Parallel-Out  
C. Serial-In Serial-Out  
D. Parallel-In Parallel-Out  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Parallel-In Serial-Out**

**Explanation:**

A PISO register accepts data simultaneously through parallel inputs and shifts it out one bit at a time through a serial output.

</details>

---

### Q19. Which memory is volatile and commonly used as cache memory?

A. ROM  
B. RAM  
C. PROM  
D. EPROM  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. RAM**

**Explanation:**

RAM is volatile memory, meaning it loses stored information when power is removed.

SRAM, a type of RAM, is commonly used to implement cache memory because of its high speed.

</details>

---

### Q20. Which of the following is a programmable logic device (PLD)?

A. PAL  
B. PLA  
C. CPLD  
D. All of the above  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

PAL (Programmable Array Logic), PLA (Programmable Logic Array) and CPLD (Complex Programmable Logic Device) are all programmable logic devices used to implement digital logic functions.

</details>

---

## Quick Revision

| Topic | Important Concept |
|---|---|
| Hexadecimal | Base 16 |
| Octal | Base 8 |
| 2's Complement | Common signed number representation |
| 8-bit Signed Range | -128 to +127 |
| Signed Overflow | Same-sign operands, opposite-sign result |
| OR Gate | Output 1 if any input is 1 |
| Boolean Identity | A · 1 = A |
| XNOR | Complement of XOR |
| Logic Probe | Tests digital logic levels |
| Flip-Flop | Stores one bit |
| SR Latch | Two stable states |
| T Flip-Flop | Divide-by-2 operation when T = 1 |
| Synchronous Circuit | Clock-controlled state changes |
| Latch vs Flip-Flop | Level-sensitive vs edge-triggered |
| Decade Counter | MOD-10 |
| Johnson Counter | 2n states for n flip-flops |
| PISO | Parallel-In Serial-Out |
| RAM | Volatile memory |
| SRAM | Commonly used in cache |
| PLD | PAL, PLA, CPLD |

---

**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
