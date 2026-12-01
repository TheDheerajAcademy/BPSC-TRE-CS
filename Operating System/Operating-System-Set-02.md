
# BPSC TRE 4.0 – Operating System
## Practice Set 02 | 20 MCQs
### PGT Computer Science | Easy to Moderate

**The Dheeraj Academy**

---

### Instructions
- Total Questions: 20
- Total Marks: 20
- Each question carries 1 mark.
- Select the correct option.
- Click on **Show Answer & Explanation** to reveal the answer.
- Options E and F are More than one of the above and None of the above.

> Note: These are PYQ-pattern practice questions, not claimed verbatim previous-year questions.

---

## Question 1

Which of the following is NOT a function of an Operating System?

A. Memory Management

B. Process Management

C. File Management

D. Compilation of every user program

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Compilation of every user program.**

**Explanation:**

An Operating System manages processes, memory, files and hardware devices. Compilation is generally performed by a compiler, which is system software but not a core OS function.

</details>

---

## Question 2

Which of the following is a non-preemptive CPU scheduling algorithm?

A. Round Robin

B. FCFS

C. Shortest Remaining Time First

D. Preemptive Priority Scheduling

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. FCFS.**

**Explanation:**

FCFS (First Come First Served) is a non-preemptive scheduling algorithm. Once a process gets the CPU, it continues until it terminates or blocks.

Round Robin and Shortest Remaining Time First are preemptive scheduling algorithms.

</details>

---

## Question 3

Which of the following is also known as the long-term scheduler?

A. CPU Scheduler

B. Job Scheduler

C. Short-term Scheduler

D. Dispatcher

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Job Scheduler.**

**Explanation:**

The long-term scheduler is also called the job scheduler.

It selects processes from the job pool and loads them into main memory for execution.

</details>

---

## Question 4

Which scheduler selects a process from the ready queue for CPU execution?

A. Long-term Scheduler

B. Medium-term Scheduler

C. Short-term Scheduler

D. Job Scheduler

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Short-term Scheduler.**

**Explanation:**

The short-term scheduler, also known as the CPU scheduler, selects one process from the ready queue and allocates the CPU to it.

It executes frequently compared with the long-term scheduler.

</details>

---

## Question 5

Which of the following states indicates that a process is waiting for an event or I/O operation?

A. Running

B. Ready

C. Waiting

D. Terminated

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Waiting.**

**Explanation:**

A process enters the waiting or blocked state when it is waiting for an event, such as completion of an I/O operation.

After the event occurs, it can move to the ready state.

</details>

---

## Question 6

Which of the following scheduling algorithms is preemptive?

A. FCFS

B. Non-preemptive SJF

C. Round Robin

D. Non-preemptive Priority Scheduling

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Round Robin.**

**Explanation:**

Round Robin is a preemptive scheduling algorithm.

Each process receives a fixed time quantum. If the process is not completed within that quantum, the CPU is allocated to another process.

</details>

---

## Question 7

What is the main purpose of a dispatcher in an Operating System?

A. Allocate memory to files

B. Give control of the CPU to the process selected by the scheduler

C. Compile programs

D. Manage database records

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Give control of the CPU to the process selected by the scheduler.**

**Explanation:**

The dispatcher transfers CPU control to the process selected by the short-term scheduler.

Its functions include:

- Context switching
- Switching to user mode
- Jumping to the proper location in the user program

</details>

---

## Question 8

Which of the following is NOT a necessary condition for deadlock?

A. Mutual Exclusion

B. Hold and Wait

C. Circular Wait

D. Preemption Allowed

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Preemption Allowed.**

**Explanation:**

The four necessary Coffman conditions for deadlock are:

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

Preemption Allowed is not a necessary deadlock condition.

</details>

---

## Question 9

Which of the following algorithms is used for deadlock avoidance?

A. FCFS

B. Banker's Algorithm

C. Round Robin

D. FIFO Page Replacement

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Banker's Algorithm.**

**Explanation:**

Banker's Algorithm is a deadlock avoidance algorithm.

It checks whether allocating resources will leave the system in a safe state.

If the allocation results in an unsafe state, the request is not granted immediately.

</details>

---

## Question 10

A system is said to be in a safe state if:

A. Every process has terminated

B. At least one safe sequence exists

C. No process requires resources

D. CPU utilization is 100%

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. At least one safe sequence exists.**

**Explanation:**

A system is in a safe state if there exists at least one sequence in which all processes can complete successfully using the currently available and subsequently released resources.

Such a sequence is called a safe sequence.

</details>

---

## Question 11

Which memory allocation technique suffers from external fragmentation?

A. Paging

B. Segmentation

C. Pure fixed-size partitioning

D. None of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Segmentation.**

**Explanation:**

Segmentation uses variable-sized memory blocks. Over time, free memory may become divided into small non-contiguous holes.

This is called external fragmentation.

Paging avoids external fragmentation because it uses fixed-size frames and pages.

</details>

---

## Question 12

Which technique eliminates external fragmentation?

A. Paging

B. Segmentation

C. Variable Partitioning

D. Contiguous Allocation

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Paging.**

**Explanation:**

Paging divides logical memory into fixed-size pages and physical memory into equal-sized frames.

Since any page can be placed in any available frame, external fragmentation is eliminated.

However, paging may cause internal fragmentation.

</details>

---

## Question 13

What is the size of a page table entry generally used to store?

A. Only the process name

B. Frame number and control/status information

C. Only the CPU speed

D. Only the file name

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Frame number and control/status information.**

**Explanation:**

A page table entry generally contains the physical frame number along with status and control bits.

Examples include:

- Valid/Invalid bit
- Protection bit
- Reference bit
- Dirty bit

</details>

---

## Question 14

Which of the following page replacement algorithms uses future page references to decide which page to replace?

A. FIFO

B. LRU

C. Optimal Page Replacement

D. Second Chance

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Optimal Page Replacement.**

**Explanation:**

The Optimal Page Replacement algorithm replaces the page that will not be used for the longest period in the future.

It produces the minimum possible number of page faults for a given reference string and number of frames.

It is mainly theoretical because future references are not normally known in advance.

</details>

---

## Question 15

Which of the following is a condition for the occurrence of a race condition?

A. Multiple processes access shared data concurrently

B. The final result depends on the order of execution

C. Lack of proper synchronization

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: E. More than one of the above.**

**Explanation:**

All three statements describe aspects of a race condition:

- Multiple processes or threads access shared data.
- Execution order affects the result.
- Proper synchronization is missing.

Therefore, A, B and C are correct, making E the appropriate answer.

</details>

---

## Question 16

Which of the following is a binary semaphore?

A. A semaphore that can have only 0 or 1 as its value

B. A semaphore that can have any positive integer value

C. A semaphore used only for memory allocation

D. A semaphore that stores process IDs

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A semaphore that can have only 0 or 1 as its value.**

**Explanation:**

A binary semaphore has two possible values: 0 and 1.

It is commonly used for mutual exclusion and synchronization between processes or threads.

</details>

---

## Question 17

Which of the following file allocation methods uses a linked list of disk blocks?

A. Contiguous Allocation

B. Linked Allocation

C. Indexed Allocation

D. Direct Allocation

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</summary></summary>

**Correct Answer: B. Linked Allocation.**

**Explanation:**

In linked allocation, each file is stored as a linked list of disk blocks.

Each block contains a pointer to the next block.

It avoids external fragmentation but makes random access inefficient.

</details>

---

## Question 18

Which file allocation method stores the addresses of all file blocks in a separate index block?

A. Contiguous Allocation

B. Linked Allocation

C. Indexed Allocation

D. Sequential Allocation

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Indexed Allocation.**

**Explanation:**

In indexed allocation, a separate index block contains pointers to all the data blocks of a file.

It supports direct access to file blocks without requiring traversal of the entire file.

</details>

---

## Question 19

Which disk scheduling algorithm moves the disk head in one direction and then reverses its direction after reaching the end?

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

SCAN is also called the Elevator Algorithm.

The disk head moves in one direction, servicing requests along the way. After reaching the end, it reverses direction and services requests on the return journey.

C-SCAN, in contrast, services requests in one direction and returns to the beginning without servicing requests during the return.

</details>

---

## Question 20

Which of the following is an example of a real-time operating system?

A. VxWorks

B. FreeRTOS

C. QNX

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

VxWorks, FreeRTOS and QNX are examples of real-time operating systems.

An RTOS is designed to provide predictable responses within specified timing constraints.

</details>

---


## Important Topics Covered

1. Functions of Operating System
2. CPU Scheduling Algorithms
3. Long-term, Short-term and Medium-term Scheduling
4. Dispatcher
5. Process States
6. Deadlock and Deadlock Avoidance
7. Banker's Algorithm
8. Safe State and Safe Sequence
9. Memory Management
10. Internal and External Fragmentation
11. Paging and Page Tables
12. Optimal Page Replacement
13. Race Condition
14. Binary Semaphore
15. File Allocation Methods
16. Disk Scheduling
17. Real-Time Operating Systems

---

**The Dheeraj Academy**

*Learn Computer Science | Prepare for Teaching Exams | Build Your Career*
