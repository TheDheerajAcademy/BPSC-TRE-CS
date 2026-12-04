# Computer Organization & Architecture – Practice Set 04
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Moderate  
**Total Questions:** 20

---

### Q1. Which of the following is a characteristic of CISC architecture?

A. Small instruction set  
B. Complex instructions  
C. Fixed-length instructions only  
D. Load/store architecture only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Complex instructions**

**Explanation:** CISC (Complex Instruction Set Computer) architecture supports a relatively large set of instructions, including complex instructions that may perform multiple operations.

</details>

---

### Q2. Which of the following architectures generally uses a load/store design?

A. CISC  
B. RISC  
C. Von Neumann  
D. Harvard  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. RISC**

**Explanation:** RISC architecture generally uses a load/store design. Only load and store instructions access memory, while arithmetic and logical operations are performed on registers.

</details>

---

### Q3. What is the main purpose of an instruction format?

A. To define the structure of an instruction  
B. To increase RAM capacity  
C. To control the monitor  
D. To store permanent files  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To define the structure of an instruction**

**Explanation:** An instruction format specifies how the bits of an instruction are organized. It may contain fields such as opcode, operand addresses, and addressing mode information.

</details>

---

### Q4. Which field of an instruction specifies the operation to be performed?

A. Operand Field  
B. Opcode Field  
C. Address Field  
D. Register Field  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Opcode Field**

**Explanation:** The opcode (operation code) specifies the operation that the CPU must perform, such as ADD, SUB, LOAD, or STORE.

</details>

---

### Q5. In a three-address instruction, how many operand address fields are generally present?

A. One  
B. Two  
C. Three  
D. Four  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Three**

**Explanation:** A three-address instruction generally contains three address fields: two source operands and one destination operand.

Example: `ADD R1, R2, R3`

Here, R2 and R3 are added, and the result is stored in R1.

</details>

---

### Q6. Which addressing mode uses the contents of a register as the operand?

A. Immediate Addressing  
B. Register Addressing  
C. Direct Addressing  
D. Implied Addressing  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Register Addressing**

**Explanation:** In register addressing mode, the operand is stored in a CPU register specified by the instruction.

</details>

---

### Q7. Which addressing mode uses a register to hold the memory address of the operand?

A. Immediate Addressing  
B. Direct Addressing  
C. Register Indirect Addressing  
D. Implied Addressing  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Register Indirect Addressing**

**Explanation:** In register indirect addressing, the specified register contains the memory address of the actual operand.

</details>

---

### Q8. What is the effective address in direct addressing mode?

A. Contents of the accumulator  
B. Address field of the instruction  
C. Program Counter value  
D. Contents of the opcode field  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Address field of the instruction**

**Explanation:** In direct addressing mode, the address field of the instruction directly specifies the effective memory address of the operand.

</details>

---

### Q9. Which of the following is used to store the return address during a subroutine call?

A. Program Counter only  
B. Stack  
C. ALU  
D. Data Bus  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Stack**

**Explanation:** The return address is commonly pushed onto the stack during a subroutine call. It is retrieved when the subroutine returns to the calling program.

</details>

---

### Q10. Which register points to the top of the stack?

A. Program Counter  
B. Stack Pointer  
C. Instruction Register  
D. Memory Data Register  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Stack Pointer**

**Explanation:** The Stack Pointer (SP) holds the address or position of the top element of the stack.

</details>

---

### Q11. Which of the following describes the operation PUSH?

A. Removes an element from the stack  
B. Inserts an element onto the stack  
C. Clears the CPU  
D. Performs subtraction  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Inserts an element onto the stack**

**Explanation:** PUSH inserts an element onto the stack, while POP removes an element from the stack.

</details>

---

### Q12. Which of the following is a common characteristic of an I/O interface?

A. It connects the CPU or system bus with an I/O device  
B. It permanently stores operating system files  
C. It performs only arithmetic operations  
D. It replaces main memory  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It connects the CPU or system bus with an I/O device**

**Explanation:** An I/O interface provides communication between the computer system and peripheral devices. It helps manage data transfer and control signals.

</details>

---

### Q13. In programmed I/O, the CPU generally:

A. Transfers data without checking device status  
B. Continuously checks the device status  
C. Never communicates with I/O devices  
D. Uses only cache memory for transfer  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Continuously checks the device status**

**Explanation:** In programmed I/O, the CPU repeatedly checks the status of an I/O device and manages the data transfer itself. This approach is also called polling.

</details>

---

### Q14. Which I/O technique allows the CPU to perform other work while waiting for an I/O operation to complete?

A. Programmed I/O with polling  
B. Interrupt-driven I/O  
C. Manual data transfer  
D. Immediate addressing  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Interrupt-driven I/O**

**Explanation:** In interrupt-driven I/O, the CPU can continue executing other instructions while the device performs its operation. The device generates an interrupt when it requires CPU attention.

</details>

---

### Q15. Which of the following is the main advantage of DMA?

A. It eliminates the need for main memory  
B. It reduces CPU involvement in data transfer  
C. It increases instruction size  
D. It replaces the ALU  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It reduces CPU involvement in data transfer**

**Explanation:** DMA allows data to be transferred between an I/O device and main memory with limited CPU intervention, improving overall system efficiency.

</details>

---

### Q16. Which of the following is a common cache mapping technique?

A. Direct Mapping  
B. Associative Mapping  
C. Set-Associative Mapping  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** The three commonly studied cache mapping techniques are direct mapping, fully associative mapping, and set-associative mapping.

</details>

---

### Q17. In direct cache mapping, a particular main memory block can be mapped to:

A. Any cache line  
B. Exactly one specific cache line  
C. Any two cache lines  
D. No cache line  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Exactly one specific cache line**

**Explanation:** In direct mapping, each main memory block maps to one particular cache line, determined by the mapping function.

</details>

---

### Q18. What is a cache hit?

A. Requested data is found in cache memory  
B. Requested data is missing from cache memory  
C. Cache memory is completely full  
D. CPU is switched off  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Requested data is found in cache memory**

**Explanation:** A cache hit occurs when the CPU finds the required data or instruction in cache memory. A cache miss occurs when the required item is not present.

</details>

---

### Q19. Which of the following is a principle of locality used in cache memory?

A. Temporal Locality  
B. Spatial Locality  
C. Both A and B  
D. Neither A nor B  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Both A and B**

**Explanation:** Temporal locality means recently accessed data is likely to be accessed again. Spatial locality means locations near a recently accessed location are likely to be accessed soon.

</details>

---

### Q20. Which of the following is a common method of handling cache replacement in an associative cache?

A. FIFO  
B. LRU  
C. Random Replacement  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** FIFO (First-In, First-Out), LRU (Least Recently Used), and random replacement are commonly used cache replacement policies.

</details>

---

## Quick Revision – Important Concepts

| Concept | Key Point |
|---|---|
| CISC | Supports complex instructions |
| RISC | Uses a load/store design |
| Instruction Format | Defines instruction structure |
| Opcode | Specifies the operation |
| Three-address Instruction | Contains three operand address fields |
| Register Addressing | Operand is in a register |
| Register Indirect | Register contains operand address |
| Stack | Stores return addresses and temporary data |
| Stack Pointer | Points to the top of the stack |
| PUSH | Inserts an element into the stack |
| POP | Removes an element from the stack |
| Programmed I/O | CPU checks device status |
| Interrupt-driven I/O | Device notifies CPU through interrupt |
| DMA | Reduces CPU involvement in data transfer |
| Cache Mapping | Direct, associative, set-associative |
| Cache Hit | Requested data found in cache |
| Temporal Locality | Recently accessed data may be accessed again |
| Spatial Locality | Nearby memory locations may be accessed soon |
| LRU | Least Recently Used replacement policy |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
