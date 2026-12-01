
# BPSC TRE 4.0 – Operating System
## Practice Set 03 | 20 MCQs
### PGT Computer Science | Easy to Moderate

**The Dheeraj Academy**

---

### Instructions
- Total Questions: 20
- Total Marks: 20
- Each question carries 1 mark.
- Click on **Show Answer & Explanation** to reveal the solution.
- Every question includes six options.
- Option E: More than one of the above.
- Option F: None of the above.

> Note: These are PYQ-pattern practice questions, not claimed verbatim previous-year questions.

---

## Question 1

Which of the following is responsible for managing input/output devices in an Operating System?

A. Compiler

B. Device Driver

C. Text Editor

D. Linker

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Device Driver.**

**Explanation:**

A device driver is system software that allows the Operating System to communicate with hardware devices such as printers, keyboards, disks and network adapters.

It acts as an interface between the OS and the hardware device.

</details>

---

## Question 2

Which of the following is NOT a process state in the basic five-state process model?

A. New

B. Ready

C. Running

D. Compiling

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Compiling.**

**Explanation:**

The five basic process states are:

1. New
2. Ready
3. Running
4. Waiting/Blocked
5. Terminated

Compiling is not a standard process state.

</details>

---

## Question 3

Which of the following is responsible for temporarily removing processes from main memory and bringing them back later?

A. Long-term Scheduler

B. Short-term Scheduler

C. Medium-term Scheduler

D. Dispatcher

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Medium-term Scheduler.**

**Explanation:**

The medium-term scheduler manages swapping.

It temporarily removes processes from main memory and stores them in secondary storage. Later, these processes can be brought back into memory for execution.

</details>

---

## Question 4

What is the main purpose of multiprogramming?

A. To execute only one program at a time

B. To maximize CPU utilization

C. To eliminate secondary storage

D. To increase monitor resolution

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To maximize CPU utilization.**

**Explanation:**

Multiprogramming keeps multiple programs in main memory simultaneously.

When one process waits for I/O, the CPU can execute another process. This improves CPU utilization.

</details>

---

## Question 5

Which of the following is a characteristic of multitasking?

A. Only one task can exist in the system

B. Multiple tasks can make progress during the same period

C. The CPU is permanently assigned to one process

D. Memory management is not required

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Multiple tasks can make progress during the same period.**

**Explanation:**

Multitasking allows multiple tasks to share CPU resources.

The CPU switches between tasks rapidly, giving the appearance of simultaneous execution.

</details>

---

## Question 6

Which of the following scheduling algorithms may cause starvation?

A. FCFS

B. Round Robin

C. Priority Scheduling

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Priority Scheduling.**

**Explanation:**

In priority scheduling, processes with higher priority are executed before lower-priority processes.

A low-priority process may wait indefinitely if higher-priority processes continuously arrive.

Aging can be used to prevent starvation by gradually increasing the priority of waiting processes.

</details>

---

## Question 7

In CPU scheduling, what is turnaround time?

A. Time spent only in the ready queue

B. Time between process submission and completion

C. Time spent only executing CPU instructions

D. Time spent only performing I/O operations

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Time between process submission and completion.**

**Explanation:**

Turnaround Time is calculated as:

Turnaround Time = Completion Time − Arrival Time

It represents the total time taken by a process from arrival to completion.

</details>

---

## Question 8

Waiting time in CPU scheduling is:

A. Total time spent in the ready queue

B. Total time spent executing on the CPU

C. Total time spent performing I/O

D. Completion time minus arrival time only

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Total time spent in the ready queue.**

**Explanation:**

Waiting Time is the total time a process spends waiting in the ready queue.

A commonly used formula is:

Waiting Time = Turnaround Time − CPU Burst Time

This formula assumes a single CPU burst and excludes I/O waiting from the CPU scheduling waiting time.

</details>

---

## Question 9

Which of the following is a necessary property of a correct solution to the critical section problem?

A. Mutual Exclusion

B. Progress

C. Bounded Waiting

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

A correct solution to the critical section problem must satisfy three conditions:

1. Mutual Exclusion: Only one process can execute in the critical section at a time.
2. Progress: Selection of the next process must not be postponed indefinitely when the critical section is free.
3. Bounded Waiting: A process must not wait indefinitely to enter its critical section.

</details>

---

## Question 10

Which of the following is used to prevent race conditions?

A. Proper Synchronization

B. File Compression

C. Disk Formatting

D. Code Compilation

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Proper Synchronization.**

**Explanation:**

Synchronization mechanisms such as mutex locks, semaphores and monitors coordinate concurrent processes or threads.

They help prevent race conditions when accessing shared resources.

</details>

---

## Question 11

Which of the following is a deadlock prevention technique?

A. Eliminating the Hold and Wait condition

B. Increasing CPU clock speed

C. Increasing monitor resolution

D. Using a faster compiler

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Eliminating the Hold and Wait condition.**

**Explanation:**

Deadlock prevention ensures that at least one of the four necessary Coffman conditions cannot occur.

One approach is to eliminate Hold and Wait by requiring a process to request all needed resources before execution or release its held resources before requesting additional ones.

</details>

---

## Question 12

Which of the following is an example of internal fragmentation?

A. Free memory divided into small holes

B. Unused space inside an allocated memory block

C. Memory allocated to multiple processes

D. A page fault occurring

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Unused space inside an allocated memory block.**

**Explanation:**

Internal fragmentation occurs when the allocated memory block is larger than the memory actually required.

The unused space inside the allocated block is wasted.

Example:

If a process requires 6 KB and receives an 8 KB block, 2 KB is wasted internally.

</details>

---

## Question 13

What is the purpose of a Translation Lookaside Buffer (TLB)?

A. To store frequently used page table entries

B. To store files permanently

C. To increase disk capacity

D. To execute programs directly

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To store frequently used page table entries.**

**Explanation:**

TLB is a high-speed associative memory used to store recently accessed page table entries.

It reduces the time required for virtual-to-physical address translation.

</details>

---

## Question 14

Which of the following is a feature of segmentation?

A. Memory is divided into fixed-size pages

B. Memory is divided into variable-sized logical units

C. Every segment must have the same size

D. It completely eliminates external fragmentation

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Memory is divided into variable-sized logical units.**

**Explanation:**

Segmentation divides a program into logical units such as:

- Code segment
- Data segment
- Stack segment

Segments are variable in size and represent the logical structure of a program.

Segmentation can suffer from external fragmentation.

</details>

---

## Question 15

Which of the following is an example of a volatile memory?

A. ROM

B. Hard Disk

C. RAM

D. SSD

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. RAM.**

**Explanation:**

RAM (Random Access Memory) is volatile memory.

It loses its stored information when power is switched off.

ROM, HDD and SSD are non-volatile storage technologies.

</details>

---

## Question 16

Which of the following is a benefit of virtual memory?

A. It allows execution of programs larger than physical memory

B. It eliminates the need for secondary storage

C. It eliminates all page faults

D. It removes the need for memory management

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It allows execution of programs larger than physical memory.**

**Explanation:**

Virtual memory provides a logical address space that can be larger than available physical RAM.

Only the required portions of a process need to be loaded into main memory at a given time.

</details>

---

## Question 17

Which of the following is an example of a file access method?

A. Sequential Access

B. Direct Access

C. Indexed Access

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

Common file access methods include:

1. Sequential Access
2. Direct or Random Access
3. Indexed Access

Sequential access reads data in order, while direct access allows accessing specific locations.

Indexed access uses an index to locate records or blocks.

</details>

---

## Question 18

Which of the following is a function of a file system?

A. File Creation and Deletion

B. Directory Management

C. File Storage and Retrieval

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

A file system manages how data is stored and organized.

Its functions include:

- Creating and deleting files
- Creating and managing directories
- Storing and retrieving data
- Managing file metadata and permissions

</details>

---

## Question 19

Which of the following disk scheduling algorithms is also known as the Elevator Algorithm?

A. FCFS

B. SSTF

C. SCAN

D. C-SCAN

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. SCAN.**

**Explanation:**

SCAN disk scheduling is known as the Elevator Algorithm.

The disk head moves in one direction and services requests along the way. At the end, it reverses direction.

</details>

---

## Question 20

Which of the following are examples of open-source Operating Systems?

A. Linux

B. FreeBSD

C. Android (based on the open-source AOSP)

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

Linux and FreeBSD are open-source operating systems.

Android is based on the Android Open Source Project (AOSP), which is open source. However, some Google and manufacturer components are proprietary.

</details>

---

## Important Topics Covered

1. Device Drivers
2. Process States
3. Types of Schedulers
4. Multiprogramming and Multitasking
5. CPU Scheduling and Starvation
6. Turnaround Time and Waiting Time
7. Critical Section Problem
8. Race Conditions
9. Deadlock Prevention
10. Internal Fragmentation
11. TLB
12. Segmentation
13. Volatile and Non-Volatile Memory
14. Virtual Memory
15. File Access Methods
16. File System
17. Disk Scheduling
18. Open-Source Operating Systems

---

**The Dheeraj Academy**

*Learn Computer Science | Prepare for Teaching Exams | Build Your Career*
