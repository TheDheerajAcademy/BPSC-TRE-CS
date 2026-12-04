# BPSC TRE 4.0 – Computer Organisation and Architecture

## Practice Set 01 | 20 Multiple Choice Questions

**Difficulty:** Easy to Moderate
**Total Questions:** 20
**Maximum Marks:** 20
**Subject:** Computer Science

---

### Instructions

1. Each question carries 1 mark.
2. Select an option to attempt the question.
3. Click **Show Answer & Explanation** to reveal the correct answer and explanation.
4. Each question contains four options.
5. Both "More than one of the above" and "None of the above" are included in the practice set.

---

## Q1. Which of the following is responsible for controlling the overall operations of a computer?

A. Arithmetic Logic Unit (ALU)
B. Control Unit (CU)
C. Main Memory
D. Secondary Storage

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. Control Unit (CU)**

**Explanation:** The Control Unit coordinates and controls the activities of different components of a computer. It directs the execution of instructions and manages data flow between the CPU, memory, and input/output devices.

\</details>

---

## Q2. Which of the following is the smallest unit of data storage in a computer?

A. Byte
B. Nibble
C. Bit
D. Word

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: C. Bit**

**Explanation:** A bit (binary digit) is the smallest unit of data in a computer. It can have either 0 or 1 as its value. One byte consists of 8 bits.

\</details>

---

## Q3. Which register is used to temporarily store data being transferred to or from memory?

A. MAR
B. MDR
C. PC
D. IR

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. MDR**

**Explanation:** Memory Data Register (MDR), also known as Memory Buffer Register (MBR), temporarily holds data being transferred between the CPU and main memory.

\</details>

---

## Q4. Which of the following is the correct order of memory hierarchy, from fastest to slowest?

A. RAM → Cache → Register → Hard Disk
B. Register → Cache → RAM → Secondary Storage
C. Cache → Register → RAM → Hard Disk
D. Hard Disk → RAM → Cache → Register

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. Register → Cache → RAM → Secondary Storage**

**Explanation:** The general memory hierarchy from fastest to slowest is:

1. CPU Registers
2. Cache Memory
3. Main Memory (RAM)
4. Secondary Storage

Registers provide the fastest access, whereas secondary storage is comparatively slower.

\</details>

---

## Q5. What is the main purpose of the Program Counter (PC)?

A. To store the current instruction
B. To store the address of the next instruction
C. To perform arithmetic operations
D. To store the result of multiplication

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. To store the address of the next instruction**

**Explanation:** The Program Counter is a CPU register that holds the address of the next instruction to be fetched from memory.

\</details>

---

## Q6. Which of the following is a characteristic of SRAM?

A. It requires periodic refreshing
B. It is slower than DRAM
C. It does not require periodic refreshing
D. It is used only as secondary storage

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: C. It does not require periodic refreshing**

**Explanation:** Static RAM (SRAM) stores data using flip-flop circuits and does not require periodic refreshing as long as power is supplied. It is generally faster and more expensive than DRAM and is commonly used in cache memory.

\</details>

---

## Q7. Which of the following is used to determine whether an arithmetic operation produces a zero result?

A. Carry Flag
B. Zero Flag
C. Sign Flag
D. Overflow Flag

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. Zero Flag**

**Explanation:** The Zero Flag is a status flag in the processor. It is set when the result of an operation is zero and cleared when the result is non-zero.

\</details>

---

## Q8. What is the main advantage of using cache memory?

A. It increases permanent storage capacity
B. It reduces average memory access time
C. It replaces the CPU
D. It eliminates the need for RAM

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. It reduces average memory access time**

**Explanation:** Cache memory stores frequently accessed instructions and data close to the CPU. This reduces the time required to access information from slower main memory.

\</details>

---

## Q9. Which of the following is an example of an input/output device?

A. ALU
B. Register
C. Keyboard
D. Control Unit

\<details> \<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: C. Keyboard**

**Explanation:** A keyboard is an input device used to enter data and instructions into a computer. ALU, registers, and the Control Unit are internal CPU components.

\</details>

---

## Q10. What is the result of adding binary numbers 1010 and 0101?

A. 1111
B. 1011
C. 1100
D. 1001

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: A. 1111**

**Explanation:**

Binary addition:

```text
   1010
 + 0101
 -------
   1111
```

Therefore, (1010)₂ + (0101)₂ = (1111)₂.

\</details>

---

## Q11. Which addressing mode uses the operand directly in the instruction?

A. Direct Addressing
B. Indirect Addressing
C. Immediate Addressing
D. Indexed Addressing

\<details> \<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: C. Immediate Addressing**

**Explanation:** In immediate addressing mode, the actual operand value is included directly in the instruction.

Example:

```text
MOV R1, #25
```

Here, 25 is the immediate operand.

\</details>

---

## Q12. Which of the following is true about DMA (Direct Memory Access)?

A. It transfers data only through the ALU
B. It allows I/O devices to transfer data directly to or from memory with limited CPU intervention
C. It permanently stores data in ROM
D. It increases the size of cache memory

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. It allows I/O devices to transfer data directly to or from memory with limited CPU intervention**

**Explanation:** Direct Memory Access allows devices to transfer blocks of data directly between an I/O device and main memory without requiring the CPU to manage every individual data transfer.

\</details>

---

## Q13. Which of the following architectures is based on the concept of storing instructions and data in the same memory?

A. Harvard Architecture
B. Von Neumann Architecture
C. Distributed Architecture
D. Parallel Architecture

\<details> \<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. Von Neumann Architecture**

**Explanation:** Von Neumann Architecture uses a common memory to store both instructions and data. The same communication pathway is generally used for transferring instructions and data, resulting in the Von Neumann bottleneck.

\</details>

---

## Q14. Which of the following is NOT a valid logic gate?

A. NAND
B. NOR
C. XOR
D. NXR

\<details> \<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: D. NXR**

**Explanation:** NAND, NOR, and XOR are standard digital logic gates. NXR is not a standard logic gate name.

\</details>

---

## Q15. How many bits are required to represent 256 different values?

A. 6 bits
B. 7 bits
C. 8 bits
D. 9 bits

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: C. 8 bits**

**Explanation:**

The number of different values represented by n bits is:

2ⁿ

For 256 values:

2ⁿ = 256 = 2⁸

Therefore, 8 bits are required.

\</details>

---

## Q16. Which of the following are examples of secondary storage devices?

A. Hard Disk
B. SSD
C. Optical Disk
D. More than one of the above

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Hard disks, Solid State Drives (SSDs), and optical disks such as CDs and DVDs are all examples of secondary storage devices. They are used for long-term data storage.

\</details>

---

## Q17. Which of the following statements about a stack is correct?

A. It follows FIFO principle
B. It follows LIFO principle
C. It follows random access principle
D. None of the above

\<details> \<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: B. It follows LIFO principle**

**Explanation:** A stack follows Last In, First Out (LIFO). The element inserted last is removed first. PUSH and POP are the basic stack operations.

\</details>

---

## Q18. Which of the following techniques is used to improve CPU performance by overlapping instruction execution stages?

A. Pipelining
B. Spooling
C. Paging
D. Fragmentation

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: A. Pipelining**

**Explanation:** Pipelining improves CPU throughput by overlapping different stages of multiple instructions. For example, while one instruction is being executed, another can be decoded and a third can be fetched.

\</details>

---

## Q19. Which of the following statements about an Interrupt is correct?

A. It is a signal that requests CPU attention
B. It can be generated by hardware devices
C. It can be generated by software
D. More than one of the above

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** An interrupt is a signal or event that requests the CPU to suspend its current execution temporarily and handle a specific event.

Interrupts can be:

- Hardware interrupts: Generated by hardware devices.
- Software interrupts: Generated through software instructions or events.

\</details>

---

## Q20. Which of the following is NOT a number system commonly used in computer organisation?

A. Binary
B. Octal
C. Decimal
D. None of the above

\<details>
\<summary>🔍 Show Answer & Explanation\</summary>

**Correct Answer: D. None of the above**

**Explanation:** Binary (base 2), Octal (base 8), and Decimal (base 10) are all number systems used in computer organisation and digital systems. Therefore, none of options A, B, or C is incorrect.

\</details>

---

## Topics Covered

1. CPU and Control Unit
2. Memory Hierarchy
3. CPU Registers
4. SRAM and DRAM
5. Status Flags
6. Cache Memory
7. Binary Arithmetic
8. Addressing Modes
9. Direct Memory Access (DMA)
10. Von Neumann Architecture
11. Logic Gates
12. Number Systems
13. Stack Organisation
14. Instruction Pipelining
15. Interrupts
16. Secondary Storage

*Keep practising. Consistency is the key to success in BPSC TRE 4.0!*
