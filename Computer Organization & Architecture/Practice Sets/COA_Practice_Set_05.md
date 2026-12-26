# Computer Organization & Architecture – Practice Set 05
## BPSC TRE 4.0 | PGT Computer Science

**Level:** Easy to Moderate  
**Total Questions:** 20

---

### Q1. Which of the following is a technique used to improve CPU performance?

A. Pipelining  
B. Increasing memory access time  
C. Reducing the number of registers  
D. Disabling cache memory  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Pipelining**

**Explanation:** Pipelining improves CPU performance by overlapping the execution stages of multiple instructions, increasing instruction throughput.

</details>

---

### Q2. What is CPI in computer architecture?

A. Cycles Per Instruction  
B. Commands Per Input  
C. Cache Performance Index  
D. Central Processing Interface  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Cycles Per Instruction**

**Explanation:** CPI stands for Cycles Per Instruction. It represents the average number of clock cycles required to execute one instruction.

</details>

---

### Q3. Which formula is used to calculate CPU execution time?

A. Instruction Count × CPI × Clock Cycle Time  
B. Instruction Count + CPI + Clock Speed  
C. CPI ÷ Instruction Count  
D. Clock Speed × Memory Size  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Instruction Count × CPI × Clock Cycle Time**

**Explanation:** CPU execution time can be calculated using:

CPU Time = Instruction Count × CPI × Clock Cycle Time

A lower execution time generally indicates better CPU performance for the same workload.

</details>

---

### Q4. If a CPU executes 100 instructions with an average CPI of 2, how many clock cycles are required?

A. 50  
B. 100  
C. 200  
D. 400  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 200**

**Explanation:**

Total Clock Cycles = Instruction Count × CPI

= 100 × 2

= **200 clock cycles**

</details>

---

### Q5. Which of the following is a measure of instruction execution rate?

A. MIPS  
B. DPI  
C. RAM  
D. MAR  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. MIPS**

**Explanation:** MIPS stands for Million Instructions Per Second. It is one measure of instruction execution rate, although it can be misleading when comparing different instruction sets or workloads.

</details>

---

### Q6. What does the term throughput refer to in computer architecture?

A. Time taken to execute a single instruction  
B. Number of tasks completed per unit of time  
C. Amount of secondary storage  
D. Number of registers in the CPU  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Number of tasks completed per unit of time**

**Explanation:** Throughput measures how many instructions, tasks, or operations a system completes per unit of time.

</details>

---

### Q7. Which of the following is a pipeline hazard caused by a branch instruction?

A. Structural Hazard  
B. Data Hazard  
C. Control Hazard  
D. Memory Hazard  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Control Hazard**

**Explanation:** A control hazard occurs when the flow of instruction execution changes due to branch or jump instructions. The processor may not know which instruction to fetch next until the branch decision is resolved.

</details>

---

### Q8. Which technique is commonly used to reduce the impact of branch penalties?

A. Branch Prediction  
B. Increasing RAM size  
C. Disabling registers  
D. Removing the ALU  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Branch Prediction**

**Explanation:** Branch prediction estimates whether a branch will be taken or not taken so that the processor can continue fetching instructions and reduce pipeline delays.

</details>

---

### Q9. What is the main purpose of virtual memory?

A. To increase the physical size of RAM  
B. To provide an illusion of a larger memory space  
C. To replace the CPU  
D. To increase processor clock speed  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To provide an illusion of a larger memory space**

**Explanation:** Virtual memory allows programs to use a virtual address space that can be larger than available physical RAM. It uses secondary storage as backing storage when required.

</details>

---

### Q10. Which unit divides virtual memory into fixed-size blocks?

A. Segments  
B. Pages  
C. Frames  
D. Registers  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Pages**

**Explanation:** Paging divides virtual memory into fixed-size blocks called pages. Physical memory is divided into corresponding fixed-size blocks called frames.

</details>

---

### Q11. What is a page fault?

A. An error in CPU arithmetic  
B. A situation where the required page is not present in main memory  
C. A failure of the keyboard  
D. A condition where cache memory is full  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A situation where the required page is not present in main memory**

**Explanation:** A page fault occurs when a process accesses a virtual memory page that is not currently available in physical memory. The operating system handles the fault and may load the required page from secondary storage.

</details>

---

### Q12. Which data structure is used to maintain the mapping between virtual pages and physical frames?

A. Page Table  
B. Stack  
C. Queue  
D. Instruction Register  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Page Table**

**Explanation:** A page table stores the mapping between virtual page numbers and physical frame numbers. It helps translate virtual addresses into physical addresses.

</details>

---

### Q13. What is the primary purpose of a Translation Lookaside Buffer (TLB)?

A. To store CPU instructions permanently  
B. To cache recent address translations  
C. To perform arithmetic operations  
D. To replace main memory completely  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To cache recent address translations**

**Explanation:** A TLB is a small, fast cache that stores recently used virtual-to-physical address translations, reducing the time required for address translation.

</details>

---

### Q14. Which of the following is a common page replacement algorithm?

A. FIFO  
B. LRU  
C. Optimal Page Replacement  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** FIFO, LRU, and Optimal Page Replacement are commonly studied page replacement algorithms. They decide which page should be removed when a new page needs to be loaded into memory.

</details>

---

### Q15. Which of the following is a feature of the FIFO page replacement algorithm?

A. Replaces the page that entered memory first  
B. Replaces the least recently used page  
C. Replaces the page that will not be used for the longest time in the future  
D. Never replaces any page  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Replaces the page that entered memory first**

**Explanation:** FIFO (First-In, First-Out) replaces the page that has been in memory for the longest time, based on its arrival order.

</details>

---

### Q16. Which of the following is associated with the concept of locality of reference?

A. Temporal Locality  
B. Spatial Locality  
C. Both A and B  
D. Neither A nor B  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Both A and B**

**Explanation:** Temporal locality means recently accessed data is likely to be accessed again. Spatial locality means nearby memory locations are likely to be accessed soon.

</details>

---

### Q17. Which of the following is used to detect errors during data transmission or storage?

A. Parity Bit  
B. Program Counter  
C. Stack Pointer  
D. Accumulator  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Parity Bit**

**Explanation:** A parity bit is an extra bit added to data to help detect certain errors. Even parity and odd parity are two common parity schemes.

</details>

---

### Q18. Which error detection technique uses polynomial division?

A. Parity Check  
B. Checksum  
C. Cyclic Redundancy Check  
D. Hamming Code  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Cyclic Redundancy Check**

**Explanation:** CRC (Cyclic Redundancy Check) uses polynomial division to generate a check value. The receiver uses this value to detect transmission errors.

</details>

---

### Q19. Which technique can detect and correct single-bit errors?

A. Simple Parity Check  
B. Hamming Code  
C. FIFO  
D. Cache Mapping  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Hamming Code**

**Explanation:** Standard Hamming code can detect and correct single-bit errors. Extended Hamming code can additionally detect double-bit errors.

</details>

---

### Q20. Which of the following is a common advantage of multiprocessor systems?

A. Improved parallel processing capability  
B. Elimination of all hardware failures  
C. No requirement for memory  
D. Guaranteed zero execution time  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Improved parallel processing capability**

**Explanation:** Multiprocessor systems contain multiple processors that can execute tasks concurrently, improving performance for workloads that support parallel execution.

</details>

---

## Quick Revision – Important Concepts

| Concept | Key Point |
|---|---|
| CPI | Average clock cycles per instruction |
| CPU Execution Time | Instruction Count × CPI × Clock Cycle Time |
| MIPS | Million Instructions Per Second |
| Throughput | Tasks completed per unit of time |
| Control Hazard | Caused by branches and jumps |
| Branch Prediction | Reduces branch-related delays |
| Virtual Memory | Provides a larger virtual address space |
| Page | Fixed-size block of virtual memory |
| Frame | Fixed-size block of physical memory |
| Page Fault | Required page is not present in RAM |
| Page Table | Maps virtual pages to physical frames |
| TLB | Caches recent address translations |
| FIFO | Replaces the oldest loaded page |
| LRU | Replaces the least recently used page |
| Parity Bit | Detects certain errors |
| CRC | Uses polynomial division |
| Hamming Code | Detects and corrects single-bit errors |
| Multiprocessor | Supports parallel processing |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
