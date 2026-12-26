
# Digital Electronics – Practice Set 02
## BPSC TRE 4.0 | PGT Computer Science
**Level:** Easy to Moderate  
**Total Questions:** 20  
**Topic:** Digital Electronics

**Instructions:**
- Each question has six options.
- Select the most appropriate answer.
- Click on **Show Answer & Explanation** to check the correct answer.

---

### Q1. What is the 2's complement of the binary number 1010 (using 4 bits)?

A. 0101  
B. 0110  
C. 1011  
D. 0100  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 0110**

**Explanation:** To find the 2's complement:
1. Take the 1's complement: 0101.
2. Add 1: 0101 + 0001 = 0110.

</details>

---

### Q2. Which of the following number systems is also known as the base-8 number system?

A. Binary  
B. Decimal  
C. Octal  
D. Hexadecimal  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Octal**

**Explanation:** The octal number system has base 8 and uses digits from 0 to 7.

</details>

---

### Q3. What is the Gray code equivalent of binary number 1011?

A. 1110  
B. 1101  
C. 1010  
D. 1001  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 1110**

**Explanation:** To convert binary to Gray code:
- First Gray bit = first binary bit = 1.
- Remaining bits are obtained by XORing adjacent binary bits.

Binary: 1 0 1 1  
Gray: 1 1 1 0

Therefore, the answer is 1110.

</details>

---

### Q4. Which of the following codes is commonly used to represent decimal digits in digital systems?

A. ASCII  
B. BCD  
C. EBCDIC  
D. Unicode  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. BCD**

**Explanation:** BCD (Binary Coded Decimal) represents each decimal digit separately using a 4-bit binary code.

Example: Decimal 25 = 0010 0101 in BCD.

</details>

---

### Q5. Which logic gate produces an output of 1 only when all its inputs are 0?

A. AND  
B. OR  
C. NAND  
D. NOR  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. NOR**

**Explanation:** A NOR gate is the complement of an OR gate. Its output is 1 only when all inputs are 0.

</details>

---

### Q6. Which Boolean expression represents the OR operation?

A. A · B  
B. A + B  
C. A ⊕ B  
D. A̅  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A + B**

**Explanation:** In Boolean algebra, the plus (+) symbol represents the OR operation, while the dot (·) represents AND.

</details>

---

### Q7. According to Boolean algebra, what is the value of A + A̅?

A. 0  
B. 1  
C. A  
D. A̅  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 1**

**Explanation:** According to the complement law:

A + A̅ = 1

A variable ORed with its complement always produces 1.

</details>

---

### Q8. In Boolean algebra, which expression represents the POS form?

A. Product of Sums  
B. Sum of Products  
C. Product of Variables  
D. Sum of Variables  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Product of Sums**

**Explanation:** POS stands for Product of Sums. It is formed by taking the AND (product) of OR (sum) terms.

</details>

---

### Q9. In a 4-variable Karnaugh Map, how many cells are present?

A. 4  
B. 8  
C. 16  
D. 32  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 16**

**Explanation:** A K-map with n variables contains 2ⁿ cells.

For 4 variables:

2⁴ = 16 cells.

</details>

---

### Q10. Which of the following is the primary purpose of using don't-care conditions in a K-map?

A. To increase the number of variables  
B. To simplify Boolean expressions  
C. To convert binary into decimal  
D. To generate clock pulses  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To simplify Boolean expressions**

**Explanation:** Don't-care conditions can be treated as either 0 or 1, whichever helps produce larger groups and a simpler Boolean expression.

</details>

---

### Q11. How many input lines and output lines does a full adder have?

A. 2 inputs, 1 output  
B. 2 inputs, 2 outputs  
C. 3 inputs, 2 outputs  
D. 3 inputs, 1 output  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 3 inputs, 2 outputs**

**Explanation:** A full adder has three inputs:
- A
- B
- Carry-in (Cin)

It produces two outputs:
- Sum
- Carry-out (Cout)

</details>

---

### Q12. Which circuit is used to compare two binary numbers?

A. Multiplexer  
B. Decoder  
C. Comparator  
D. Encoder  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Comparator**

**Explanation:** A digital comparator compares two binary numbers and indicates whether one is greater than, less than, or equal to the other.

</details>

---

### Q13. A 3-to-8 decoder has how many output lines?

A. 3  
B. 6  
C. 8  
D. 16  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 8**

**Explanation:** A decoder with n input lines can have 2ⁿ output lines.

For a 3-to-8 decoder:

2³ = 8 outputs.

</details>

---

### Q14. What is the main function of a demultiplexer?

A. To select one input from many inputs  
B. To distribute one input to one of many outputs  
C. To convert analog signals into digital signals  
D. To store binary data  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To distribute one input to one of many outputs**

**Explanation:** A demultiplexer (DEMUX) takes a single input and routes it to one of several output lines based on select lines. It is also known as **Data Distributor**.

</details>

---

### Q15. What is the invalid condition of a basic SR flip-flop implemented using NOR gates?

A. S = 0, R = 0  
B. S = 0, R = 1  
C. S = 1, R = 0  
D. S = 1, R = 1  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. S = 1, R = 1**

**Explanation:** In a NOR-based SR latch, when S = 1 and R = 1, both outputs become 0. This violates the complementary-output condition and is therefore invalid.

</details>

---

### Q16. Which flip-flop has a toggle operation when its input is 1?

A. SR flip-flop  
B. D flip-flop  
C. T flip-flop  
D. None of these  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. T flip-flop**

**Explanation:** A T (Toggle) flip-flop changes its output state when T = 1 at the active clock edge. When T = 0, it retains its previous state.

</details>

---

### Q17. What is the race-around condition associated with?

A. D flip-flop  
B. JK flip-flop  
C. SR flip-flop  
D. T flip-flop only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. JK flip-flop**

**Explanation:** In a level-triggered JK flip-flop, when J = K = 1 and the clock pulse is sufficiently wide, the output may toggle repeatedly during the same clock pulse. This is called the race-around condition.

</details>

---

### Q18. Which of the following is used to store a group of binary bits?

A. Multiplexer  
B. Register  
C. Decoder  
D. Comparator  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Register**

**Explanation:** A register is a group of flip-flops used to store binary data. An n-bit register generally contains n flip-flops.

</details>

---

### Q19. Which counter has all its flip-flops triggered simultaneously by a common clock?

A. Asynchronous counter  
B. Ripple counter  
C. Synchronous counter  
D. Ring counter only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Synchronous counter**

**Explanation:** In a synchronous counter, all flip-flops receive the clock signal simultaneously. This generally reduces the cumulative propagation delay found in ripple counters.

</details>

---

### Q20. How many flip-flops are required to construct a MOD-16 binary counter?

A. 2  
B. 3  
C. 4  
D. 5  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 4**

**Explanation:** The number of flip-flops required for a binary counter with modulus N is determined by:

2ⁿ ≥ N

For MOD-16:

2⁴ = 16

Therefore, 4 flip-flops are required.

</details>

---

## Quick Revision

| Topic | Important Concept |
|---|---|
| 2's Complement | 1's complement + 1 |
| Octal | Base 8 |
| Gray Code | Adjacent binary bits are XORed |
| BCD | 4-bit representation of each decimal digit |
| NOR Gate | Output is 1 when all inputs are 0 |
| Boolean Algebra | A + A̅ = 1 |
| POS | Product of Sums |
| 4-variable K-map | 16 cells |
| Full Adder | 3 inputs, 2 outputs |
| Comparator | Compares binary numbers |
| Decoder | n inputs, 2ⁿ outputs |
| Demultiplexer | One input to multiple possible outputs |
| SR NOR Latch | S = R = 1 is invalid |
| T Flip-Flop | Toggle operation |
| Race-Around | JK flip-flop |
| Register | Stores binary data |
| Synchronous Counter | Common clock |
| MOD-16 Counter | 4 flip-flops |

---

**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
