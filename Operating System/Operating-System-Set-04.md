
# BPSC TRE 4.0 – Operating System
## Practice Set 04 | 20 MCQs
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

Which of the following CPU scheduling algorithms uses a time quantum?

A. FCFS

B. SJF

C. Round Robin

D. Priority Scheduling

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Round Robin.**

**Explanation:**

Round Robin is a preemptive CPU scheduling algorithm.

Each process is allocated a fixed amount of CPU time called a time quantum. If the process is not completed within that time, it is moved to the end of the ready queue.

</details>

---

## Question 2

If the time quantum in Round Robin scheduling is very large, the algorithm behaves like:

A. SJF

B. FCFS

C. Priority Scheduling

D. SRTF

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. FCFS.**

**Explanation:**

When the time quantum is very large, each process can complete its CPU burst before being preempted.

Therefore, Round Robin behaves similarly to FCFS scheduling.

</details>

---

## Question 3

Which of the following scheduling algorithms is based on the remaining CPU burst time?

A. FCFS

B. Shortest Remaining Time First

C. Round Robin

D. Non-preemptive Priority

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Shortest Remaining Time First.**

**Explanation:**

Shortest Remaining Time First (SRTF) is the preemptive version of SJF.

The process with the smallest remaining CPU burst time is selected for execution.

If a new process arrives with a shorter remaining burst time, the currently running process can be preempted.

</details>

---

## Question 4

What is the main purpose of aging in CPU scheduling?

A. To increase CPU clock speed

B. To prevent starvation

C. To increase page faults

D. To terminate low-priority processes

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To prevent starvation.**

**Explanation:**

Aging is a technique used in priority scheduling.

The priority of a process is gradually increased as it waits for a longer time. This helps low-priority processes eventually receive CPU time.

</details>

---

## Question 5

Which of the following is the formula for CPU utilization?

A. CPU Idle Time / Total Time × 100

B. CPU Busy Time / Total Time × 100

C. Waiting Time / Turnaround Time × 100

D. Completion Time − Arrival Time

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. CPU Busy Time / Total Time × 100.**

**Explanation:**

CPU Utilization measures the percentage of time the CPU is busy executing processes.

Formula:

CPU Utilization = (CPU Busy Time / Total Time) × 100

Higher CPU utilization generally indicates better CPU usage, although it does not alone measure overall system performance.

</details>

---

## Question 6

Which of the following is NOT a Coffman condition for deadlock?

A. Mutual Exclusion

B. Hold and Wait

C. No Preemption

D. Resource Sharing

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Resource Sharing.**

**Explanation:**

The four necessary conditions for deadlock are:

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

Resource Sharing is not one of the four Coffman conditions.

</details>

---

## Question 7

In a Resource Allocation Graph, a cycle indicates deadlock:

A. Always, regardless of resource instances

B. Only when every resource type has a single instance

C. Never

D. Only when CPU utilization is zero

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Only when every resource type has a single instance.**

**Explanation:**

For a Resource Allocation Graph:

- If every resource type has only one instance, a cycle is both necessary and sufficient for deadlock.
- If resource types have multiple instances, a cycle is necessary but not sufficient for deadlock.

This is an important examination concept.

</details>

---

## Question 8

Which of the following techniques is used for deadlock detection?

A. Wait-for Graph

B. Round Robin

C. FIFO Page Replacement

D. LRU Scheduling

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Wait-for Graph.**

**Explanation:**

A Wait-for Graph is used for deadlock detection in systems where each resource type has a single instance.

A directed edge from process P1 to P2 indicates that P1 is waiting for a resource held by P2.

A cycle in the Wait-for Graph indicates deadlock.

</details>

---

## Question 9

Which of the following is a condition that must be satisfied by a safe sequence?

A. Every process must be able to complete using currently available resources and resources released by previously completed processes.

B. Every process must execute simultaneously.

C. No process should request any resource.

D. CPU utilization must be 100%.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Every process must be able to complete using currently available resources and resources released by previously completed processes.**

**Explanation:**

A safe sequence is an order of process execution in which every process can finish successfully.

The resources released by one completed process become available for subsequent processes.

The existence of at least one safe sequence indicates that the system is in a safe state.

</details>

---

## Question 10

Which of the following is a disadvantage of paging?

A. External fragmentation

B. Internal fragmentation

C. It does not support virtual memory

D. It requires contiguous allocation of every process

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Internal fragmentation.**

**Explanation:**

Paging divides memory into fixed-size pages and frames.

The last page of a process may not be completely filled, resulting in unused space inside the allocated frame.

This is called internal fragmentation.

Paging eliminates external fragmentation.

</details>

---

## Question 11

Which register stores the starting address of the page table of the current process?

A. Program Counter

B. Page Table Base Register

C. Instruction Register

D. Accumulator

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Page Table Base Register.**

**Explanation:**

The Page Table Base Register (PTBR) stores the starting physical address of the page table.

It helps the memory management unit locate the page table during address translation.

</details>

---

## Question 12

Which of the following page replacement algorithms is a stack algorithm?

A. FIFO

B. LRU

C. Both FIFO and LRU

D. Neither FIFO nor LRU

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. LRU.**

**Explanation:**

LRU is a stack algorithm.

Stack algorithms satisfy the inclusion property: the set of pages held with n frames is always a subset of the pages held with n+1 frames.

Therefore, LRU does not suffer from Belady's anomaly.

FIFO is not a stack algorithm and may suffer from Belady's anomaly.

</details>

---

## Question 13

Which of the following is the main function of a Memory Management Unit (MMU)?

A. Translate logical addresses into physical addresses

B. Compile source code

C. Manage file permissions only

D. Schedule CPU processes

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Translate logical addresses into physical addresses.**

**Explanation:**

The Memory Management Unit (MMU) is hardware responsible for memory address translation.

It translates logical or virtual addresses generated by the CPU into physical addresses.

It also supports memory protection and other memory management functions.

</details>

---

## Question 14

Which of the following is NOT a file attribute?

A. File Name

B. File Type

C. File Size

D. CPU Clock Speed

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. CPU Clock Speed.**

**Explanation:**

Common file attributes include:

- Name
- Identifier
- Type
- Location
- Size
- Protection
- Time and Date
- User Identification

CPU clock speed is a processor attribute, not a file attribute.

</details>

---

## Question 15

Which Linux command is used to display the current working directory?

A. ls

B. pwd

C. cd

D. mkdir

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. pwd.**

**Explanation:**

The `pwd` command stands for Print Working Directory.

It displays the absolute path of the current working directory.

Examples:

- `pwd` – Displays the current directory.
- `ls` – Lists directory contents.
- `cd` – Changes the directory.
- `mkdir` – Creates a directory.

</details>

---

## Question 16

Which Linux command is used to change file permissions?

A. chmod

B. chown

C. pwd

D. cat

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. chmod.**

**Explanation:**

The `chmod` command changes file and directory permissions in Linux.

Example:

`chmod 755 file.txt`

Permission 755 means:

- Owner: Read, Write, Execute
- Group: Read, Execute
- Others: Read, Execute

</details>

---

## Question 17

Which of the following commands is used to display running processes in Linux?

A. ps

B. mkdir

C. touch

D. pwd

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. ps.**

**Explanation:**

The `ps` command displays information about processes.

Common examples:

- `ps` – Displays processes associated with the current terminal.
- `ps -ef` – Displays a detailed process listing.
- `top` – Displays processes dynamically.

</details>

---

## Question 18

Which RAID level uses disk mirroring?

A. RAID 0

B. RAID 1

C. RAID 5

D. RAID 6

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. RAID 1.**

**Explanation:**

RAID 1 uses disk mirroring.

The same data is stored on two or more disks to provide redundancy.

If one disk fails, data can still be accessed from the mirrored disk.

</details>

---

## Question 19

Which of the following is a real-time Operating System?

A. VxWorks

B. QNX

C. FreeRTOS

D. All of the above

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

VxWorks, QNX and FreeRTOS are examples of real-time operating systems.

An RTOS is designed to provide predictable responses within specified timing constraints.

</details>

---

## Question 20

Which of the following statements about an Operating System kernel is correct?

A. It is the core component of an Operating System.

B. It manages hardware resources.

C. It provides essential services to system programs.

D. All of the above.

E. More than one of the above

F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

The kernel is the central component of an Operating System.

Its responsibilities include:

- Process Management
- Memory Management
- Device Management
- Interrupt Handling
- System Call Handling
- Resource Allocation

</details>

---

## Important Topics Covered

1. Round Robin Scheduling
2. CPU Scheduling and Time Quantum
3. Shortest Remaining Time First
4. Aging and Starvation
5. CPU Utilization
6. Deadlock Conditions
7. Resource Allocation Graph
8. Wait-for Graph
9. Safe Sequence
10. Paging and Internal Fragmentation
11. Page Table Base Register
12. LRU and Stack Algorithms
13. Memory Management Unit
14. File Attributes
15. Linux Commands
16. Linux File Permissions
17. RAID Levels
18. Real-Time Operating Systems
19. Operating System Kernel

---

**The Dheeraj Academy**

*Learn Computer Science | Prepare for Teaching Exams | Build Your Career*
