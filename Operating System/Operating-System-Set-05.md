
# BPSC TRE 4.0 – Operating System
## Practice Set 05 | 20 MCQs
### PGT Computer Science | Easy to Moderate

**The Dheeraj Academy**

---

### Instructions

- Total Questions: 20
- Total Marks: 20
- Each question carries 1 mark.
- Click on **Show Answer & Explanation** to reveal the correct answer.
- Option E: More than one of the above.
- Option F: None of the above.


---

## Question 1

Which of the following is the primary purpose of an Operating System?

A. To manage computer resources

B. To design computer hardware

C. To manufacture processors

D. To develop only application software

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To manage computer resources.**

**Explanation:**

The primary purpose of an Operating System is to manage computer hardware and software resources efficiently.

Its major responsibilities include process management, memory management, file management, device management and security.

</details>

---

## Question 2

Which of the following is an example of a microkernel-based Operating System?

A. MINIX 3

B. Traditional Linux kernel

C. MS-DOS

D. None of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. MINIX 3.**

**Explanation:**

MINIX 3 is an example of a microkernel-based Operating System.

A microkernel keeps only essential services in kernel mode, while many other services run in user mode.

This design aims to improve modularity, reliability and fault isolation.

</details>

---

## Question 3

Which of the following is a characteristic of a monolithic kernel?

A. Most OS services execute in kernel space.

B. All services execute only in user space.

C. It does not support device drivers.

D. It contains no process management functionality.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Most OS services execute in kernel space.**

**Explanation:**

In a monolithic kernel, major OS services such as process management, memory management, file systems and device drivers operate within kernel space.

Linux is commonly described as a monolithic kernel with modular capabilities.

</details>

---

## Question 4

Which of the following is a key difference between a process and a thread?

A. A process has its own address space, while threads of the same process share the process address space.

B. Threads cannot execute concurrently.

C. A process cannot contain multiple threads.

D. Threads always require separate physical memory spaces.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A process has its own address space, while threads of the same process share the process address space.**

**Explanation:**

A process is an independent unit of resource allocation.

Threads are lightweight execution units within a process.

Threads belonging to the same process generally share:

- Code section
- Data section
- Heap
- Address space

Each thread has its own stack, registers and program counter.

</details>

---

## Question 5

Which of the following is known as a lightweight process?

A. Thread

B. File

C. Directory

D. Compiler

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Thread.**

**Explanation:**

A thread is commonly known as a lightweight process because it has less overhead than creating and managing a separate process.

Threads within the same process share resources but have their own execution state.

</details>

---

## Question 6

Which of the following is a benefit of multithreading?

A. Improved responsiveness

B. Better resource sharing

C. Improved concurrency

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

Multithreading provides several advantages:

1. Responsiveness: An application can remain responsive while another thread performs a task.
2. Resource Sharing: Threads share resources of the same process.
3. Economy: Thread creation and context switching can be less expensive than processes.
4. Concurrency: Multiple threads can make progress concurrently.

</details>

---

## Question 7

Which of the following is NOT a valid thread state in a commonly used thread life-cycle model?

A. New

B. Runnable

C. Blocked

D. Compiled

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Compiled.**

**Explanation:**

Common thread life-cycle states include:

- New
- Runnable
- Running
- Blocked/Waiting
- Terminated

Compiled is not a standard thread execution state.

</details>

---

## Question 8

Which of the following is used to provide mutual exclusion?

A. Mutex Lock

B. Compiler

C. Linker

D. Loader

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Mutex Lock.**

**Explanation:**

A mutex (Mutual Exclusion) lock ensures that only one thread or process at a time enters a protected critical section.

A thread must acquire the lock before entering and release it after leaving the critical section.

</details>

---

## Question 9

Which of the following is the main difference between a mutex and a counting semaphore?

A. A mutex is primarily used for mutual exclusion, while a counting semaphore can manage multiple instances of a resource.

B. A mutex always has unlimited values.

C. A counting semaphore can only have values 0 and 1.

D. Both are programming languages.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A mutex is primarily used for mutual exclusion, while a counting semaphore can manage multiple instances of a resource.**

**Explanation:**

A mutex generally provides exclusive access to a shared resource.

A counting semaphore maintains a count representing the number of available resource instances.

For example, if a system has five identical printers, a counting semaphore can be initialized to 5.

</details>

---

## Question 10

Which of the following is NOT a method of handling deadlocks?

A. Deadlock Prevention

B. Deadlock Avoidance

C. Deadlock Detection and Recovery

D. Increasing Monitor Resolution

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Increasing Monitor Resolution.**

**Explanation:**

Common approaches to deadlock handling include:

1. Deadlock Prevention
2. Deadlock Avoidance
3. Deadlock Detection and Recovery
4. Ignoring the problem (Ostrich approach)

Increasing monitor resolution has no relationship with deadlock handling.

</details>

---

## Question 11

What is the purpose of swapping in an Operating System?

A. To transfer processes between main memory and secondary storage.

B. To increase CPU clock speed.

C. To compile programs.

D. To delete files permanently.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To transfer processes between main memory and secondary storage.**

**Explanation:**

Swapping is a memory management technique in which processes are temporarily moved from RAM to secondary storage and later brought back into memory.

It helps manage memory availability and the degree of multiprogramming.

</details>

---

## Question 12

Which of the following is used to reduce the overhead of address translation in paging?

A. TLB

B. ALU

C. Control Unit

D. Cache Replacement Queue

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. TLB.**

**Explanation:**

Translation Lookaside Buffer (TLB) is a high-speed associative memory that stores recently used page table entries.

It reduces the need to access the page table in main memory for every address translation.

</details>

---

## Question 13

Which of the following page replacement algorithms can suffer from Belady's anomaly?

A. FIFO

B. LRU

C. Optimal

D. Both LRU and Optimal

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. FIFO.**

**Explanation:**

Belady's anomaly occurs when increasing the number of page frames results in an increase in page faults.

FIFO may suffer from this anomaly.

LRU and Optimal are stack algorithms and do not suffer from Belady's anomaly.

</details>

---

## Question 14

Which of the following is the main purpose of demand paging?

A. Load pages into memory only when they are required.

B. Load the entire process into RAM before execution.

C. Eliminate the need for page tables.

D. Prevent all page faults.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Load pages into memory only when they are required.**

**Explanation:**

Demand paging is a virtual memory technique.

A page is loaded into main memory only when the process actually accesses it.

This reduces unnecessary memory usage and allows larger programs to execute with limited physical memory.

</details>

---

## Question 15

Which of the following is an example of a file system used in Linux?

A. ext4

B. NTFS

C. FAT32

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

All three are file systems that can be used with Linux.

- ext4: A widely used Linux native file system.
- NTFS: Commonly associated with Windows, but supported by Linux.
- FAT32: A file system supported by many operating systems and commonly used in removable storage.

</details>

---

## Question 16

Which Linux command is used to terminate a process using its process ID?

A. kill

B. mkdir

C. pwd

D. chmod

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. kill.**

**Explanation:**

The `kill` command sends a signal to a process using its process ID (PID).

Example:

`kill 1234`

By default, it sends the SIGTERM signal, requesting the process to terminate gracefully.

</details>

---

## Question 17

Which of the following is the main purpose of RAID?

A. To provide data redundancy and/or improve storage performance.

B. To increase CPU clock speed.

C. To replace the Operating System kernel.

D. To manage process scheduling.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To provide data redundancy and/or improve storage performance.**

**Explanation:**

RAID stands for Redundant Array of Independent Disks.

It combines multiple physical disks to improve performance, reliability or both, depending on the RAID level.

Examples:

- RAID 0: Striping, improves performance but provides no redundancy.
- RAID 1: Mirroring.
- RAID 5: Striping with distributed parity.
- RAID 6: Striping with double distributed parity.

</details>

---

## Question 18

Which of the following disk scheduling algorithms provides circular scanning?

A. FCFS

B. SSTF

C. SCAN

D. C-SCAN

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. C-SCAN.**

**Explanation:**

C-SCAN stands for Circular SCAN.

The disk head services requests in one direction only.

After reaching the end, it returns to the beginning without servicing requests during the return movement.

It provides more uniform waiting time compared with SCAN in many situations.

</details>

---

## Question 19

Which of the following is an example of a real-time operating system used in embedded systems?

A. FreeRTOS

B. VxWorks

C. QNX

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

FreeRTOS, VxWorks and QNX are used in real-time and embedded computing environments.

Real-time operating systems are designed to meet timing constraints and provide predictable responses to events.

</details>

---

## Question 20

Which of the following statements about an Operating System is correct?

A. It acts as an interface between users and computer hardware.

B. It manages system resources.

C. It provides an environment for application execution.

D. All of the above.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

An Operating System acts as an interface between users and hardware.

It manages resources such as CPU, memory, storage and I/O devices.

It also provides services and an execution environment for application programs.

</details>

---

## Important Topics Covered

1. Operating System Fundamentals
2. Microkernel and Monolithic Kernel
3. Process vs Thread
4. Multithreading
5. Thread States
6. Mutex and Semaphore
7. Deadlock Handling
8. Swapping
9. TLB and Address Translation
10. Belady's Anomaly
11. Demand Paging
12. Linux File Systems
13. Linux Process Management
14. RAID Levels
15. Disk Scheduling
16. Real-Time Operating Systems

---

**The Dheeraj Academy**

*Learn Computer Science | Prepare for Teaching Exams | Build Your Career*
