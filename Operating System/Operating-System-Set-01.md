
# BPSC TRE 4.0 – Operating System
## Practice Set 01 | 20 MCQs
### PGT Computer Science | Easy to Moderate

**The Dheeraj Academy**

---

### Instructions
- Total Questions: 20
- Total Marks: 20
- Difficulty: Easy to Moderate
- Each question carries 1 mark.
- Click on **Show Answer & Explanation** to reveal the correct answer.
- Questions are based on the BPSC TRE examination pattern.
- Both "More than one of the above" and "None of the above" options are included.

> Note: These are PYQ-pattern practice questions, not claimed verbatim previous-year questions.

---

## Question 1

Which of the following best describes an Operating System?

A. A system software that manages computer hardware and software resources.

B. An application software used for documentation.

C. A programming language.

D. A hardware component.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A system software that manages computer hardware and software resources.**

**Explanation:**

An Operating System (OS) is system software that acts as an interface between the user and computer hardware. It manages CPU, memory, files, I/O devices and processes.

</details>

---

## Question 2

A process is defined as:

A. A program stored on a hard disk.

B. A program in execution.

C. A collection of files.

D. A part of the operating system kernel.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A program in execution.**

**Explanation:**

A process is a program currently in execution. It includes program code, data, stack, heap and its current execution state.

</details>

---

## Question 3

Which data structure is used by the Operating System to store information about a process?

A. Page Table

B. File Allocation Table

C. Process Control Block (PCB)

D. Interrupt Vector Table

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Process Control Block (PCB).**

**Explanation:**

The Process Control Block (PCB) stores important process information such as:

- Process ID
- Process State
- Program Counter
- CPU Registers
- Scheduling Information
- Memory Management Information

</details>

---

## Question 4

What is a context switch?

A. Switching from one file to another.

B. Switching the CPU from one process or thread to another.

C. Changing the operating system.

D. Changing the computer's hardware.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Switching the CPU from one process or thread to another.**

**Explanation:**

A context switch occurs when the CPU stops executing one process or thread and starts executing another.

The OS saves the current execution state and restores the next process's state.

</details>

---

## Question 5

Which CPU scheduling algorithm may cause the convoy effect?

A. Round Robin

B. Shortest Job First

C. First Come First Served

D. Priority Scheduling

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. First Come First Served (FCFS).**

**Explanation:**

FCFS can cause the convoy effect when a long process occupies the CPU first, forcing several shorter processes to wait behind it.

</details>

---

## Question 6

Which CPU scheduling algorithm gives the minimum average waiting time when burst times are known?

A. FCFS

B. Shortest Job First (SJF)

C. Round Robin

D. FIFO

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Shortest Job First (SJF).**

**Explanation:**

SJF selects the process with the shortest CPU burst first.

Under standard assumptions and when burst times are known, it gives the minimum average waiting time.

</details>

---

## Question 7

Which scheduling algorithm is commonly used in time-sharing systems?

A. FCFS

B. Shortest Job First

C. Round Robin

D. Non-preemptive Priority

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Round Robin.**

**Explanation:**

Round Robin assigns each process a fixed time slice called a time quantum.

If a process is not completed within that time, it goes to the end of the ready queue.

</details>

---

## Question 8

Which synchronization tool is commonly used to control access to shared resources?

A. Compiler

B. Semaphore

C. Loader

D. Dispatcher

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Semaphore.**

**Explanation:**

A semaphore is a synchronization variable used to control access to shared resources.

Its common operations are:

- Wait (P)
- Signal (V)

</details>

---

## Question 9

Which of the following are necessary conditions for deadlock?

A. Mutual Exclusion

B. Hold and Wait

C. No Preemption and Circular Wait

D. All of the above

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: E. More than one of the above.**

**Explanation:**

All four Coffman conditions are necessary for deadlock:

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

Options A, B and C collectively represent these conditions. Therefore, More than one of the above is correct.

</details>

---

## Question 10

In paging, physical memory is divided into fixed-size blocks called:

A. Pages

B. Segments

C. Frames

D. Partitions

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Frames.**

**Explanation:**

Physical memory is divided into fixed-size blocks called frames, whereas logical (virtual) memory is divided into blocks called pages.

A page is mapped to a frame.

</details>

---

## Question 11

A page fault occurs when:

A. The CPU generates an arithmetic error.

B. A required page is not present in main memory.

C. The hard disk becomes full.

D. The process terminates.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A required page is not present in main memory.**

**Explanation:**

A page fault occurs when a process accesses a virtual memory page that is not currently loaded in physical memory.

The OS handles the fault and may load the page from secondary storage.

</details>

---

## Question 12

Thrashing in an Operating System occurs when:

A. CPU utilization becomes permanently 100%.

B. The system spends excessive time swapping pages.

C. The system executes too many instructions.

D. The hard disk is formatted.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. The system spends excessive time swapping pages.**

**Explanation:**

Thrashing occurs when excessive page faults cause the system to spend more time swapping pages between RAM and secondary storage than executing actual processes.

</details>

---

## Question 13

Virtual memory allows:

A. Execution of processes larger than available physical memory.

B. Elimination of secondary storage.

C. Removal of the CPU.

D. Execution without RAM.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Execution of processes larger than available physical memory.**

**Explanation:**

Virtual memory provides a larger logical address space than the available physical memory.

It allows programs to execute even when their entire contents cannot fit in RAM at once.

</details>

---

## Question 14

Which page replacement algorithm may suffer from Belady's anomaly?

A. LRU

B. Optimal

C. FIFO

D. None of the above.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. FIFO.**

**Explanation:**

FIFO (First In First Out) may exhibit Belady's anomaly, where increasing the number of page frames unexpectedly increases the number of page faults.

**Important:** LRU and Optimal do not suffer from Belady's anomaly.

</details>

---

## Question 15

Which page replacement algorithm replaces the page that has not been used for the longest time in the past?

A. FIFO

B. LRU

C. Optimal

D. Random

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. LRU.**

**Explanation:**

LRU (Least Recently Used) replaces the page that has remained unused for the longest period of time in the past.

It uses past reference history to make the decision.

</details>

---

## Question 16

The critical section problem is related to:

A. Memory allocation

B. Process synchronization

C. Disk formatting

D. File compression

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Process synchronization.**

**Explanation:**

The critical section problem concerns coordinating concurrent processes or threads that access shared resources.

Proper synchronization prevents race conditions.

</details>

---

## Question 17

Which part of an Operating System manages core system operations?

A. Shell

B. Kernel

C. Compiler

D. Text Editor

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Kernel.**

**Explanation:**

The kernel is the core component of an Operating System.

It manages essential functions such as:

- Process Scheduling
- Memory Management
- Device Management
- System Calls

</details>

---

## Question 18

A system call provides an interface between:

A. User programs and the Operating System kernel.

B. Two application programs.

C. CPU and RAM only.

D. Compiler and linker.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. User programs and the Operating System kernel.**

**Explanation:**

System calls allow user-level programs to request services from the OS kernel, such as file operations, process creation and device access.

</details>

---

## Question 19

Starvation in CPU scheduling means:

A. A process waits indefinitely for CPU resources.

B. All processes execute simultaneously.

C. The CPU stops permanently.

D. The system shuts down automatically.

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A process waits indefinitely for CPU resources.**

**Explanation:**

Starvation occurs when a process waits indefinitely because other processes repeatedly receive the required resources.

Priority scheduling can cause starvation of low-priority processes.

</details>

---

## Question 20

Which disk scheduling algorithm selects the request closest to the current disk head position?

A. FCFS

B. SCAN

C. SSTF

D. C-SCAN

E. More than one of the above.

F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. SSTF.**

**Explanation:**

SSTF (Shortest Seek Time First) selects the pending disk request that requires the least movement from the current head position.

It can reduce average seek time but may cause starvation of distant requests.

</details>

---

## Important Topics Covered

1. Introduction to Operating System
2. Process Management and PCB
3. Context Switching
4. CPU Scheduling Algorithms
5. Process Synchronization
6. Deadlock and Coffman Conditions
7. Paging and Virtual Memory
8. Page Fault and Thrashing
9. Page Replacement Algorithms
10. Kernel and System Calls
11. Starvation
12. Disk Scheduling Algorithms

---

**The Dheeraj Academy**

*Learn Computer Science | Prepare for Teaching Exams | Build Your Career*

**Next Practice Sets:**
- Set 02 – Operating System
- Set 03 – Operating System
- Set 04 – Operating System
- Set 05 – Operating System
