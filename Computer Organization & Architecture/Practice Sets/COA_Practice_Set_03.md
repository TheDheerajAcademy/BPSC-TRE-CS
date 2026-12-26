# Computer Organization & Architecture – Practice Set 03
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Moderate  
**Total Questions:** 20

---

### Q1. Which of the following is a combinational logic circuit?

A. Flip-Flop  
B. Counter  
C. Multiplexer  
D. Register  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Multiplexer**

**Explanation:** A multiplexer is a combinational circuit that selects one of several input signals and forwards it to a single output based on select lines.

</details>

---

### Q2. Which circuit is used to select one input from multiple input lines?

A. Decoder  
B. Multiplexer  
C. Encoder  
D. Flip-Flop  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Multiplexer**

**Explanation:** A Multiplexer (MUX) selects one input from multiple input lines and sends it to a single output line.

</details>

---

### Q3. How many select lines are required for a 4-to-1 multiplexer?

A. 1  
B. 2  
C. 3  
D. 4  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 2**

**Explanation:** The number of select lines required for a multiplexer with N inputs is log₂N.

For a 4-to-1 MUX:

log₂4 = 2 select lines.

</details>

---

### Q4. Which circuit converts binary information into a unique output line?

A. Encoder  
B. Decoder  
C. Multiplexer  
D. Comparator  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Decoder**

**Explanation:** A decoder converts an n-bit binary input into up to 2ⁿ distinct output lines. Generally, one output line is activated for each input combination.

</details>

---

### Q5. Which of the following is a sequential logic circuit?

A. Adder  
B. Subtractor  
C. Multiplexer  
D. Flip-Flop  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Flip-Flop**

**Explanation:** A flip-flop is a sequential circuit because its output depends on the present inputs as well as its previous state.

</details>

---

### Q6. How many stable states does a flip-flop have?

A. One  
B. Two  
C. Three  
D. Four  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Two**

**Explanation:** A flip-flop is a bistable circuit. It has two stable states, representing binary 0 and binary 1.

</details>

---

### Q7. Which flip-flop is commonly used to store one bit of information?

A. SR Flip-Flop  
B. JK Flip-Flop  
C. D Flip-Flop  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** SR, JK, and D flip-flops are all capable of storing one bit of information. They differ in their input configurations and operating characteristics.

</details>

---

### Q8. Which flip-flop eliminates the invalid state problem of the SR flip-flop?

A. D Flip-Flop  
B. JK Flip-Flop  
C. T Flip-Flop  
D. None of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. JK Flip-Flop**

**Explanation:** The JK flip-flop eliminates the invalid input condition of the basic SR flip-flop. When both J and K are 1, the output toggles.

</details>

---

### Q9. Which flip-flop changes its output state when its input is 1 at the active clock edge?

A. D Flip-Flop  
B. T Flip-Flop  
C. SR Flip-Flop  
D. None of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. T Flip-Flop**

**Explanation:** A T (Toggle) flip-flop changes its output state when T = 1 at the active clock edge. When T = 0, it retains its previous state.

</details>

---

### Q10. Which of the following is used to store a group of bits?

A. Register  
B. Multiplexer  
C. Decoder  
D. Logic Gate  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Register**

**Explanation:** A register is a group of flip-flops used to store binary information. An n-bit register generally contains n flip-flops.

</details>

---

### Q11. A counter is generally constructed using:

A. Multiplexers only  
B. Flip-Flops  
C. Decoders only  
D. Encoders only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Flip-Flops**

**Explanation:** Counters are sequential circuits generally constructed using flip-flops. They count clock pulses according to a particular sequence.

</details>

---

### Q12. Which counter has all flip-flops triggered by the same clock signal?

A. Asynchronous Counter  
B. Ripple Counter  
C. Synchronous Counter  
D. Ring Counter  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Synchronous Counter**

**Explanation:** In a synchronous counter, all flip-flops receive the same clock signal simultaneously. This reduces the cumulative propagation delay found in ripple counters.

</details>

---

### Q13. Which of the following is also known as a ripple counter?

A. Synchronous Counter  
B. Asynchronous Counter  
C. Ring Counter  
D. Johnson Counter  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Asynchronous Counter**

**Explanation:** An asynchronous counter is commonly called a ripple counter because the output of one flip-flop triggers the next flip-flop.

</details>

---

### Q14. Which type of memory is generally used in cache memory?

A. DRAM  
B. SRAM  
C. ROM  
D. EEPROM  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. SRAM**

**Explanation:** SRAM is commonly used in cache memory because it provides high-speed access and does not require periodic refreshing.

</details>

---

### Q15. Which of the following is a type of ROM?

A. PROM  
B. EPROM  
C. EEPROM  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** PROM, EPROM, and EEPROM are types of Read Only Memory.

- PROM: Programmable Read Only Memory
- EPROM: Erasable Programmable Read Only Memory
- EEPROM: Electrically Erasable Programmable Read Only Memory

</details>

---

### Q16. Which memory can be erased using ultraviolet light?

A. PROM  
B. EPROM  
C. EEPROM  
D. SRAM  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. EPROM**

**Explanation:** EPROM can be erased by exposing it to ultraviolet light and then reprogrammed.

</details>

---

### Q17. Which of the following is an example of secondary storage?

A. Cache Memory  
B. Register  
C. Hard Disk  
D. RAM  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Hard Disk**

**Explanation:** A hard disk is a secondary storage device used for long-term storage of data and programs. It is non-volatile.

</details>

---

### Q18. Which technique is used to transfer data directly between I/O devices and main memory without continuous CPU involvement?

A. Interrupt-driven I/O  
B. Programmed I/O  
C. Direct Memory Access  
D. Polling  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Direct Memory Access**

**Explanation:** Direct Memory Access (DMA) allows data transfer between an I/O device and main memory without requiring the CPU to manage every individual data transfer.

</details>

---

### Q19. Which of the following is a basic function of an encoder?

A. Converts coded input into multiple output lines  
B. Converts active input information into a binary code  
C. Stores data permanently  
D. Performs arithmetic operations  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Converts active input information into a binary code**

**Explanation:** An encoder converts information from one of several input lines into a coded binary output. A priority encoder also handles situations where multiple inputs are active.

</details>

---

### Q20. How many different states can be represented using a 4-bit binary register?

A. 4  
B. 8  
C. 16  
D. 32  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 16**

**Explanation:** An n-bit register can represent 2ⁿ different binary combinations.

For 4 bits:

2⁴ = 16 states.

</details>

---

## Quick Revision – Important Concepts

| Concept | Key Point |
|---|---|
| Multiplexer | Selects one input from multiple inputs |
| Decoder | Converts binary input into output lines |
| Encoder | Converts input information into binary code |
| Combinational Circuit | Output depends on present inputs |
| Sequential Circuit | Output depends on present inputs and previous state |
| Flip-Flop | Stores one bit |
| D Flip-Flop | Stores input data at the active clock edge |
| JK Flip-Flop | Eliminates the invalid SR condition |
| T Flip-Flop | Toggles when T = 1 |
| Register | Stores a group of bits |
| Counter | Counts clock pulses |
| Synchronous Counter | All flip-flops share a clock |
| Asynchronous Counter | Also called ripple counter |
| EPROM | Erased using ultraviolet light |
| EEPROM | Electrically erasable ROM |
| DMA | Transfers data with reduced CPU involvement |
| 4-bit Register | Represents 16 states |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
