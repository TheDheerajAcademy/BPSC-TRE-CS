**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 3: Process Basics

## 1. Introduction to Process

A **Process** is a program that is currently in execution.

A program is a passive entity stored on secondary storage, whereas a process is an active entity that requires CPU time, memory, files and other resources.

**Example:**

- A program such as Google Chrome stored on a hard disk is a program.
- When Chrome is opened and starts executing, it becomes a process.
- Multiple Chrome tabs or processes may run simultaneously.

### 1.1 Program vs Process

| Basis | Program | Process |
|---|---|---|
| Meaning | Set of instructions | Program in execution |
| Nature | Passive | Active |
| Storage | Stored on secondary storage | Resides in memory while executing |
| State | No execution state | Has execution state |
| Resources | Does not require execution resources | Requires CPU, memory and other resources |
| Example | An executable file | Running application |

**Important:** A single program can have multiple processes executing at the same time.

---

## 2. Components of a Process

A process generally consists of the following components:

1. **Text Section:** Contains the executable instructions of the program.
2. **Data Section:** Contains global and static variables.
3. **Heap:** Used for dynamic memory allocation.
4. **Stack:** Stores function calls, local variables, return addresses and related information.
5. **Program Counter:** Contains the address of the next instruction to execute.
6. **CPU Registers:** Store temporary data and execution information.

### 2.1 Process Memory Layout

```text
+-----------------------------+
|           Stack             |
|    Local Variables          |
|    Function Calls           |
|    Return Addresses         |
+-----------------------------+
|             |               |
|             v               |
|        Free Memory           |
|                             |
|             ^               |
|             |               |
+-----------------------------+
|            Heap             |
|    Dynamic Allocation       |
+-----------------------------+
|            Data             |
|    Global and Static        |
|        Variables            |
+-----------------------------+
|            Text             |
|    Program Instructions     |
+-----------------------------+
```

*Note: This is a conceptual process memory layout. Exact memory organization depends on the operating system and architecture.*

---

## 3. Process Control Block (PCB)

### 3.1 Definition

A **Process Control Block (PCB)** is a data structure maintained by the operating system to store all important information about a process.

The PCB is also known as a **Process Descriptor** in some operating systems.

The OS uses the PCB to manage processes and perform context switching.

### 3.2 Information Stored in PCB

A PCB generally contains the following information:

1. Process State
2. Process ID (PID)
3. Program Counter
4. CPU Registers
5. CPU Scheduling Information
6. Memory Management Information
7. Accounting Information
8. I/O Status Information

### 3.3 PCB Structure

```text
+--------------------------------+
|     Process Control Block      |
+--------------------------------+
| Process State                  |
+--------------------------------+
| Process ID (PID)               |
+--------------------------------+
| Program Counter                |
+--------------------------------+
| CPU Registers                  |
+--------------------------------+
| CPU Scheduling Information     |
+--------------------------------+
| Memory Management Information  |
+--------------------------------+
| Accounting Information         |
+--------------------------------+
| I/O Status Information         |
+--------------------------------+
```

### 3.4 Explanation of PCB Components

| Component | Description |
|---|---|
| Process State | Indicates the current state of the process |
| Process ID | Unique identifier assigned to a process |
| Program Counter | Address of the next instruction to execute |
| CPU Registers | Stores register values of the process |
| Scheduling Information | Priority, scheduling queue pointers and other scheduling data |
| Memory Information | Page tables, segment tables and memory allocation details |
| Accounting Information | CPU usage, time limits and process-related statistics |
| I/O Status Information | Allocated devices, open files and pending I/O information |

### 3.5 Importance of PCB

- Helps the OS manage processes.
- Stores process execution information.
- Supports context switching.
- Maintains scheduling information.
- Tracks resource allocation.
- Helps the OS resume a suspended process.

**Important Exam Point:** PCB is essential for process management and context switching.

---

## 4. Process Identification Information

Every process is identified and managed using identification information.

Important identification information includes:

### 4.1 Process ID (PID)

A Process ID is a unique numerical identifier assigned to a process by the operating system.

Example:

```text
Process A → PID 101
Process B → PID 102
Process C → PID 103
```

### 4.2 Parent Process ID (PPID)

PPID identifies the parent process that created a particular process.

Example:

```text
Parent Process (PID 100)
          |
     +----+----+
     |         |
Child A     Child B
PID 101     PID 102
PPID 100    PPID 100
```

### 4.3 User ID (UID)

UID identifies the user who owns or is associated with the process.

### 4.4 Group ID (GID)

GID identifies the group associated with the process.

### 4.5 Process Name

The process name identifies the executable or application associated with a process.

**Important:** PID, PPID, UID and GID are useful for process identification and access control.

---

## 5. Process States

A process passes through different states during its execution.

The basic five-state process model contains:

1. New
2. Ready
3. Running
4. Waiting (Blocked)
5. Terminated (Exit)

### 5.1 New State

A process is in the New state when it is being created.

The operating system performs activities such as:

- Creating the PCB.
- Assigning a process ID.
- Allocating initial resources.

### 5.2 Ready State

A process is in the Ready state when it is loaded into memory and is waiting for CPU allocation.

**Important:** A ready process is not waiting for I/O. It is waiting for the CPU.

### 5.3 Running State

A process is in the Running state when its instructions are being executed by the CPU.

On a single-core CPU, only one process can execute at a time.

### 5.4 Waiting or Blocked State

A process enters the Waiting state when it is waiting for an event or I/O operation to complete.

Examples:

- Waiting for keyboard input.
- Waiting for disk I/O.
- Waiting for a resource or event.

### 5.5 Terminated State

A process enters the Terminated state when its execution has completed or it has been stopped.

The OS performs the necessary cleanup and releases resources.

---

## 6. Process State Transition Diagram

```text
              Admitted
       +----------------------+
       |                      v
    +-----+               +-------+
    | New |               | Ready |
    +-----+               +-------+
                              |
                              | Scheduler Dispatch
                              v
                         +---------+
                         | Running |
                         +---------+
                          /   |   \
                         /    |    \
        I/O or Event Wait     |     \ Exit
                       /      |      \
                      v       |       v
                 +---------+  |  +------------+
                 | Waiting |  |  | Terminated |
                 +---------+  |  +------------+
                      |       |
                      |       | Preemption /
                      |       | Time Quantum
                      |       |
                      v       v
                   +-------------+
                   |    Ready    |
                   +-------------+
```

### 6.1 Process State Transitions

| Transition | Explanation |
|---|---|
| New → Ready | Process is admitted into the ready queue |
| Ready → Running | CPU scheduler selects the process |
| Running → Ready | Process is preempted or its time quantum expires |
| Running → Waiting | Process waits for I/O or an event |
| Waiting → Ready | I/O or the required event completes |
| Running → Terminated | Process completes or is terminated |

### 6.2 Important Points

- Ready means waiting for CPU.
- Waiting means waiting for an event or I/O.
- Running means currently executing on the CPU.
- A process cannot directly move from Waiting to Running in the basic five-state model; it first returns to Ready.
- The scheduler selects a process from the Ready queue.

---

## 7. Extended Process State Model

Some operating systems use additional states to represent processes that have been swapped out of main memory.

Common additional states include:

1. Ready Suspended
2. Blocked Suspended

### 7.1 Ready Suspended

A process is ready to execute but has been moved from main memory to secondary storage.

It must be brought back into main memory before it can execute.

### 7.2 Blocked Suspended

A process is waiting for an event and has also been moved from main memory to secondary storage.

### 7.3 Difference

| Ready Suspended | Blocked Suspended |
|---|---|
| Ready to execute | Waiting for an event |
| Waiting for memory/CPU availability | Waiting for event completion and memory availability |
| Not currently in main memory | Not currently in main memory |

**Important:** Suspended states are used in extended process models and are not part of the basic five-state model.

---

## 8. Process Queues

The operating system maintains different queues to manage processes.

### 8.1 Job Queue

Contains processes that have entered the system and are waiting to be admitted for execution.

### 8.2 Ready Queue

Contains processes that are in main memory and waiting for CPU allocation.

### 8.3 Device Queue

Contains processes waiting for a particular I/O device or I/O operation.

### 8.4 Queue Diagram

```text
             +-----------+
             | Job Queue |
             +-----------+
                   |
                   v
             +-------------+
             | Ready Queue |
             +-------------+
                   |
                   v
                  CPU
                   |
          +--------+--------+
          |                 |
          v                 v
      I/O Request        Process
          |             Completed
          v                 |
     +------------+         v
     | Device     |     Terminated
     | Queue      |
     +------------+
          |
          v
      I/O Complete
          |
          v
      Ready Queue
```

---

## 9. Schedulers in Operating System

A Scheduler is an OS component that selects processes from different queues and decides which processes should be admitted into memory or allocated the CPU.

There are three major types of schedulers:

1. Long-Term Scheduler
2. Short-Term Scheduler
3. Medium-Term Scheduler

### 9.1 Long-Term Scheduler (Job Scheduler)

The Long-Term Scheduler selects processes from the Job Queue and admits them into main memory for execution.

**Functions:**

- Selects jobs from secondary storage.
- Loads selected processes into memory.
- Controls the degree of multiprogramming.
- Maintains a suitable mix of CPU-bound and I/O-bound processes.

**Important Points:**

- Executes less frequently.
- Controls the degree of multiprogramming.
- Also known as Job Scheduler.

### 9.2 Short-Term Scheduler (CPU Scheduler)

The Short-Term Scheduler selects a process from the Ready Queue and allocates the CPU to it.

**Functions:**

- Selects the next process for CPU execution.
- Makes scheduling decisions frequently.
- Works closely with the dispatcher.

**Important Points:**

- Executes very frequently.
- Must be fast.
- Also known as CPU Scheduler.

### 9.3 Medium-Term Scheduler

The Medium-Term Scheduler temporarily removes processes from main memory and later brings them back.

This process is known as **Swapping**.

**Functions:**

- Removes processes from memory.
- Reduces memory pressure.
- Reintroduces suspended processes into memory.
- Helps control the degree of multiprogramming.

### 9.4 Comparison of Schedulers

| Basis | Long-Term | Short-Term | Medium-Term |
|---|---|---|---|
| Also known as | Job Scheduler | CPU Scheduler | Swapper |
| Main function | Admits processes into memory | Allocates CPU | Swaps processes in/out |
| Selects from | Job Queue | Ready Queue | Processes in memory |
| Frequency | Less frequent | Very frequent | Intermediate |
| Speed | Relatively slower | Must be very fast | Intermediate |
| Controls | Degree of multiprogramming | CPU allocation | Memory load |
| Main purpose | Admission control | CPU scheduling | Swapping |

### 9.5 Degree of Multiprogramming

The Degree of Multiprogramming is the number of processes present in main memory at a particular time.

**Example:**

If 5 processes are loaded into main memory, the degree of multiprogramming is 5.

**Important:** The Long-Term Scheduler primarily controls the degree of multiprogramming.

---

## 10. Dispatcher

The Dispatcher is the OS component that gives control of the CPU to the process selected by the Short-Term Scheduler.

### Functions

1. Performs context switching when required.
2. Switches the CPU to user mode.
3. Transfers execution to the appropriate instruction of the selected process.

### Dispatch Latency

Dispatch Latency is the time required by the dispatcher to stop one process and start another.

**Important:** Lower dispatch latency is desirable for better responsiveness.

### Scheduler vs Dispatcher

| Scheduler | Dispatcher |
|---|---|
| Selects the next process | Gives CPU control to the selected process |
| Makes scheduling decisions | Performs the actual handover |
| Decides which process runs next | Starts execution of that process |

---

## 11. CPU-Bound and I/O-Bound Processes

Processes are classified according to their CPU and I/O requirements.

### 11.1 CPU-Bound Process

A CPU-bound process spends most of its time performing CPU computations.

Characteristics:

- Requires long CPU bursts.
- Performs fewer I/O operations.
- Execution depends heavily on CPU speed.

Examples:

- Mathematical calculations.
- Scientific simulations.
- Video encoding.
- Complex data processing.

### 11.2 I/O-Bound Process

An I/O-bound process spends most of its time waiting for input/output operations.

Characteristics:

- Requires relatively short CPU bursts.
- Performs frequent I/O operations.
- Spends more time waiting for I/O completion.

Examples:

- Reading data from a disk.
- Database queries involving frequent disk access.
- Keyboard input applications.
- Network communication.

### 11.3 CPU-Bound vs I/O-Bound

| Basis | CPU-Bound | I/O-Bound |
|---|---|---|
| Main requirement | CPU processing | Input/Output operations |
| CPU burst | Generally long | Generally short |
| I/O frequency | Relatively low | Relatively high |
| Waiting time | Less I/O waiting | More I/O waiting |
| Example | Scientific calculation | File reading |

### 11.4 Importance in Scheduling

A good operating system attempts to maintain a balanced mix of CPU-bound and I/O-bound processes.

- CPU-bound processes keep the CPU busy.
- I/O-bound processes frequently wait for I/O.
- While one process waits for I/O, another ready process can use the CPU.

**Exam Point:** A suitable combination of CPU-bound and I/O-bound processes can improve CPU utilization.

---

## 12. Context Switching

### 12.1 Definition

Context Switching is the process of saving the current execution state of a process or thread and restoring the execution state of another process or thread.

It allows multiple processes to share the CPU.

### 12.2 Why Is Context Switching Required?

Context switching is required when:

- A process's time quantum expires.
- A process requests I/O.
- A higher-priority process becomes ready.
- A process terminates.
- An interrupt or scheduling event leads to a different process being selected.

### 12.3 Context Switching Process

```text
       Process P1 Running
              |
              v
    Save P1 Context in PCB
              |
              v
       Select Process P2
              |
              v
    Load P2 Context from PCB
              |
              v
       Process P2 Running
```

### 12.4 Information Saved During Context Switching

The OS may save:

1. Program Counter.
2. CPU Registers.
3. Stack Pointer.
4. Process State.
5. Scheduling Information.
6. Memory Management Information.

The exact saved information depends on the processor and OS implementation.

### 12.5 Steps of Context Switching

1. An event occurs that requires a scheduling decision.
2. The OS saves the current process context in its PCB or related data structures.
3. The current process state is updated.
4. The Short-Term Scheduler selects another ready process.
5. The OS restores the selected process's context.
6. CPU execution resumes from the restored program counter.

### 12.6 Disadvantages of Context Switching

- It consumes CPU time.
- It introduces overhead.
- It does not directly perform useful application work.
- Excessive context switching can reduce system performance.

**Important:** Context switching is considered overhead because the CPU spends time saving and restoring execution states rather than executing application instructions.

---

## 13. Context Switching vs Mode Switching

| Basis | Context Switching | Mode Switching |
|---|---|---|
| Meaning | Changes the executing process or thread | Changes CPU privilege mode |
| Main purpose | CPU sharing | Controlled access to privileged operations |
| State handling | Saves and restores execution context | Changes execution privilege level |
| Process change | Usually changes process/thread | Not necessary |
| Example | Switching from P1 to P2 | User mode to kernel mode during a system call |

**Important Exam Point:**

A system call can cause a mode switch without causing a context switch.

---

## 14. Process Creation and Termination

### 14.1 Process Creation

A process can create another process during execution.

The creating process is called the **Parent Process**, and the newly created process is called the **Child Process**.

Example:

```text
       Parent Process
          PID 100
             |
       +-----+-----+
       |           |
   Child P1     Child P2
   PID 101      PID 102
```

In UNIX/Linux:

- `fork()` creates a child process.
- The `exec()` family replaces the process image with a new program.
- `wait()` allows a parent to wait for a child process.

### 14.2 Process Termination

A process terminates when:

1. It completes its execution.
2. It encounters an unrecoverable error.
3. It is terminated by another process or the OS.
4. It exceeds a resource limit or violates system rules.

### 14.3 Zombie Process

A Zombie Process is a process that has terminated but whose exit status has not yet been collected by its parent process.

Its process-table entry remains temporarily available.

### 14.4 Orphan Process

An Orphan Process is a process whose parent terminates before the child process.

The orphan is generally adopted by a system process or another designated process.

### Zombie vs Orphan

| Basis | Zombie Process | Orphan Process |
|---|---|---|
| Meaning | Terminated process whose exit status has not been collected | Running process whose parent has terminated |
| Execution | No longer executing | May continue executing |
| Process table entry | Remains until reaped | Maintained while process exists |
| Main reason | Parent has not collected exit status | Parent terminates first |

**Important:** A zombie is already terminated, whereas an orphan may still be running.

---

## 15. Process vs Thread

A process is an independent program in execution, whereas a thread is the smallest unit of CPU execution within a process.

| Basis | Process | Thread |
|---|---|---|
| Meaning | Program in execution | Execution unit within a process |
| Address space | Generally has its own address space | Shares process address space with other threads |
| Resource ownership | Owns process resources | Shares many resources with peer threads |
| Communication | IPC mechanisms are commonly used | Shared memory makes communication easier |
| Creation overhead | Generally higher | Generally lower |
| Context switching | Generally more expensive | Often less expensive |
| Failure impact | Process isolation can limit failures | A thread failure may affect the entire process |

**Important:** Threads within the same process generally share code, data and heap, but have separate stacks, registers and program counters.

---

## 16. Important Formulas and Concepts

### 16.1 Degree of Multiprogramming

\[
Degree\ of\ Multiprogramming =
\frac{\text{Number of Processes in Main Memory}}{1}
\]

In simple terms, it is the number of processes present in main memory.

### 16.2 CPU Utilization

\[
CPU\ Utilization =
\frac{CPU\ Busy\ Time}{Total\ Time}\times100
\]

### 16.3 Dispatch Latency

Dispatch latency is the time required by the dispatcher to stop one process and start another.

There is no single universal formula; it is measured as a time interval.

---

## 17. Important Exam Facts

1. A process is a program in execution.
2. A program is a passive entity.
3. A process is an active entity.
4. One program can have multiple processes.
5. PCB stands for Process Control Block.
6. PCB stores information about a process.
7. PCB is used during context switching.
8. PID stands for Process ID.
9. PPID stands for Parent Process ID.
10. UID stands for User ID.
11. GID stands for Group ID.
12. Program Counter stores the address of the next instruction.
13. The basic process model has five states.
14. The five states are New, Ready, Running, Waiting and Terminated.
15. Ready state means waiting for CPU allocation.
16. Waiting state means waiting for an event or I/O completion.
17. Running state means currently executing on the CPU.
18. A process moves from Ready to Running through scheduler dispatch.
19. A process moves from Running to Waiting when it requests I/O or waits for an event.
20. A process moves from Waiting to Ready when the event completes.
21. The Job Queue contains processes waiting for admission.
22. The Ready Queue contains processes waiting for CPU allocation.
23. Device Queues contain processes waiting for I/O devices.
24. Long-Term Scheduler is also called Job Scheduler.
25. Short-Term Scheduler is also called CPU Scheduler.
26. Medium-Term Scheduler is associated with swapping.
27. Long-Term Scheduler controls the degree of multiprogramming.
28. Short-Term Scheduler must be very fast.
29. Dispatcher transfers CPU control to the selected process.
30. Dispatch latency is the time required to stop one process and start another.
31. CPU-bound processes require long CPU bursts.
32. I/O-bound processes frequently wait for I/O operations.
33. Context switching involves saving and restoring process state.
34. Context switching introduces overhead.
35. A system call can cause mode switching without context switching.
36. `fork()` creates a child process in UNIX/Linux.
37. The `exec()` family replaces the current process image.
38. A Zombie Process has terminated but has not been fully reaped.
39. An Orphan Process has a terminated parent.
40. Threads within a process generally share code, data and heap.
41. Threads generally have separate stacks and registers.
42. Suspended states are used in extended process models.
43. A process cannot directly move from Waiting to Running in the basic five-state model.
44. Only one process can execute at a time on a single-core CPU.
45. A process may be preempted when its time quantum expires.

---

## 18. Quick Revision

| Topic | Key Point |
|---|---|
| Process | Program in execution |
| PCB | Stores process-related information |
| PID | Process identifier |
| PPID | Parent process identifier |
| New | Process is being created |
| Ready | Waiting for CPU |
| Running | Executing on CPU |
| Waiting | Waiting for I/O or event |
| Terminated | Execution completed or stopped |
| Job Queue | Processes waiting for admission |
| Ready Queue | Processes waiting for CPU |
| Device Queue | Processes waiting for I/O |
| Long-Term Scheduler | Controls process admission |
| Short-Term Scheduler | Selects process for CPU |
| Medium-Term Scheduler | Performs swapping |
| Dispatcher | Transfers CPU control |
| CPU-Bound | Requires more CPU computation |
| I/O-Bound | Requires frequent I/O |
| Context Switching | Saves and restores execution context |
| Zombie | Terminated process not yet reaped |
| Orphan | Process whose parent has terminated |

---

**The Dheeraj Academy | Learn Concepts. Practice Questions. Achieve Excellence.**
