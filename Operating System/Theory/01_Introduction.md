**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 1 – Introduction

## 1. Introduction to Operating System

An Operating System (OS) is system software that acts as an interface between the user and computer hardware.

It manages computer hardware and software resources and provides an environment in which application programs can execute.

**Examples:**
- Microsoft Windows
- Linux
- UNIX
- macOS
- Android
- iOS

### 1.1 Basic Structure of a Computer System

A computer system can be divided into four major components:

1. Hardware
2. Operating System
3. Application Programs
4. Users

**Diagram:**

```text
+----------------------------+
|           Users            |
+----------------------------+
              |
+----------------------------+
|    Application Programs    |
|  Browser, Editor, Database |
+----------------------------+
              |
+----------------------------+
|      Operating System      |
|  Windows, Linux, UNIX etc. |
+----------------------------+
              |
+----------------------------+
|          Hardware          |
| CPU, Memory, I/O Devices   |
+----------------------------+
```

**Explanation:**

- **Hardware:** Physical components of a computer.
- **Operating System:** Manages hardware resources and provides services.
- **Application Programs:** Software used to perform specific tasks.
- **Users:** People or other systems that interact with the computer.

### 1.2 Why Do We Need an Operating System?

Without an operating system, users and application programs would need to manage hardware resources directly.

An OS provides:
- Easy interaction with the computer.
- Efficient utilization of hardware resources.
- Management of running programs.
- Memory management.
- File management.
- Security and protection.
- Device management.

---

## 2. Goals of an Operating System

The main goals of an operating system are:

### 2.1 Convenience

An OS makes a computer system easier to use.

It provides interfaces through which users can interact with the computer.

### 2.2 Efficiency

An OS manages hardware resources efficiently.

It tries to maximize CPU utilization, memory utilization and overall system performance.

### 2.3 Ability to Evolve

An OS should be designed so that new hardware, features and technologies can be introduced without completely redesigning the system.

### 2.4 Resource Management

It manages resources such as:
- CPU
- Main memory
- Storage devices
- I/O devices
- Network resources

### 2.5 Security and Protection

It protects system resources and user data from unauthorized access.

**Important Exam Point:** The three commonly discussed goals are convenience, efficiency and ability to evolve.

---

## 3. Functions of an Operating System

An operating system performs several important functions.

### 3.1 Process Management

A process is a program in execution.

The OS manages processes by:
- Creating and terminating processes.
- Scheduling processes.
- Allocating CPU time.
- Synchronizing processes.
- Managing process communication.
- Handling deadlocks.

### 3.2 Memory Management

The OS manages main memory (RAM).

Its responsibilities include:
- Keeping track of memory usage.
- Allocating memory to processes.
- Deallocating memory.
- Managing virtual memory.
- Providing memory protection.

### 3.3 File Management

The OS manages files and directories.

Functions include:
- Creating and deleting files.
- Creating and deleting directories.
- Reading and writing files.
- Managing file permissions.
- Organizing files on storage devices.

### 3.4 Device Management

The OS manages input/output devices.

Functions include:
- Allocating devices.
- Controlling device operations.
- Managing device drivers.
- Handling interrupts.
- Managing I/O operations.

### 3.5 Secondary Storage Management

The OS manages secondary storage devices such as HDDs and SSDs.

Functions include:
- Free-space management.
- Storage allocation.
- Disk scheduling.
- Disk organization.

### 3.6 Security and Protection

The OS protects the system from unauthorized access.

Functions include:
- User authentication.
- Access control.
- File permissions.
- Process isolation.
- Data protection.

### 3.7 User Interface

The OS provides an interface between users and the computer.

Two common interfaces are:

**Command Line Interface (CLI):**
- Users interact through text commands.
- Example: Linux Terminal, Windows Command Prompt.

**Graphical User Interface (GUI):**
- Users interact through graphical elements.
- Example: Windows Desktop, macOS interface.

### 3.8 Networking

Modern operating systems provide networking facilities.

Functions include:
- Network communication.
- Resource sharing.
- Network connection management.
- Communication protocol support.

### 3.9 Error Detection and Handling

The OS detects and handles errors related to:
- CPU operations.
- Memory.
- I/O devices.
- Storage devices.
- Application execution.

### 3.10 Accounting and Resource Allocation

The OS can track resource usage by users and processes.

It also allocates resources according to system requirements and policies.

---

## 4. System Components of an Operating System

An operating system consists of several components that work together to manage the computer system.

### 4.1 Process Management

Responsible for managing the execution of processes.

Major activities:
- Process creation and termination.
- CPU scheduling.
- Process synchronization.
- Inter-process communication.
- Deadlock handling.

### 4.2 Main Memory Management

Responsible for managing RAM.

Major activities:
- Memory allocation and deallocation.
- Memory protection.
- Address translation support.
- Virtual memory management.

### 4.3 File System Management

Responsible for managing files and directories.

Major activities:
- File creation and deletion.
- Directory management.
- File access control.
- Storage allocation.

### 4.4 I/O System Management

Responsible for managing input/output operations.

Major activities:
- Device drivers.
- Device allocation.
- Buffering.
- Caching.
- Spooling.
- Interrupt handling.

### 4.5 Secondary Storage Management

Responsible for managing permanent storage.

Major activities:
- Free-space management.
- Storage allocation.
- Disk scheduling.

### 4.6 Networking Management

Provides communication between computer systems.

Major activities:
- Network connections.
- Data transmission.
- Protocol management.
- Resource sharing.

### 4.7 Protection System

Controls access to system resources.

It ensures that one process or user does not improperly access another process's resources.

### 4.8 Command Interpreter System

The command interpreter accepts commands from users and executes them.

It is commonly known as a shell in UNIX and Linux systems.

Examples:
- Bash
- Zsh
- PowerShell
- Windows Command Prompt

### 4.9 Relationship Between OS Components

```text
       +----------------------+
       |   User Interface     |
       |      (Shell/GUI)     |
       +----------------------+
                  |
       +----------------------+
       |    System Services   |
       +----------------------+
                  |
  +---------------+----------------+
  |               |                |
  v               v                v
+---------+   +---------+      +---------+
| Process |   | Memory  |      |  File   |
| Mgmt.   |   | Mgmt.   |      | System  |
+---------+   +---------+      +---------+
  |               |                |
  +---------------+----------------+
                  |
       +----------------------+
       |    I/O Management    |
       +----------------------+
                  |
       +----------------------+
       |      Hardware        |
       +----------------------+
```

---

## 5. Operating System Services

An operating system provides services to users and application programs.

These services make program execution easier and provide efficient resource management.

### 5.1 User Interface

Provides an interface through which users interact with the computer.

Examples:
- CLI
- GUI
- Touch interface

### 5.2 Program Execution

The OS loads a program into memory and manages its execution.

It also handles normal and abnormal program termination.

### 5.3 I/O Operations

The OS provides services for reading from and writing to I/O devices.

Applications generally use OS-provided interfaces rather than controlling hardware directly.

### 5.4 File System Manipulation

The OS provides services to:
- Create files.
- Delete files.
- Open and close files.
- Read and write files.
- Search directories.
- Manage permissions.

### 5.5 Communication

The OS allows processes to communicate with each other.

Communication can occur through:
- Shared memory.
- Message passing.

It also supports communication between systems over networks.

### 5.6 Error Detection

The OS detects errors in hardware and software operations and takes appropriate action.

### 5.7 Resource Allocation

The OS allocates resources among multiple processes and users.

Examples:
- CPU time.
- Memory space.
- I/O devices.
- Storage space.

### 5.8 Accounting

The OS tracks resource usage.

Examples:
- CPU time used by a process.
- Memory consumption.
- User activity.

### 5.9 Protection and Security

The OS controls access to resources and protects data from unauthorized use.

### 5.10 Operating System Services vs Functions

| OS Functions | OS Services |
|---|---|
| Describe what the OS manages internally | Describe facilities provided to users and programs |
| Process management | Program execution |
| Memory management | I/O operations |
| File management | File manipulation |
| Device management | Communication |
| Resource allocation | Resource allocation service |

**Note:** Functions and services are closely related concepts. Their classification can vary across textbooks.

---

## 6. Classification of Operating Systems

Operating systems can be classified according to how they execute programs, allocate resources and support users.

The major types included in the syllabus are:

1. Batch Operating System
2. Interactive Operating System
3. Multiprogramming Operating System
4. Multiuser Operating System
5. Time-Sharing Operating System
6. Multiprocessor Operating System
7. Real-Time Operating System

---

## 7. Batch Operating System

A Batch Operating System executes a group of similar jobs in batches without requiring direct user interaction during the execution of each job.

Users submit jobs to the system, and the OS processes them in batches.

### 7.1 Working of Batch Operating System

1. Users submit jobs.
2. Jobs are collected into a batch.
3. The system processes jobs one after another.
4. Results are produced after execution.

**Diagram:**

```text
+---------+   +---------+   +---------+
|  Job 1  |   |  Job 2  |   |  Job 3  |
+---------+   +---------+   +---------+
      \           |           /
       \          |          /
        +------------------+
        |   Job Queue      |
        +------------------+
                 |
                 v
        +------------------+
        | Batch Operating  |
        |     System       |
        +------------------+
                 |
                 v
        +------------------+
        |      Output      |
        +------------------+
```

### 7.2 Characteristics

- Jobs are collected into batches.
- Little or no direct user interaction during execution.
- Jobs are generally processed sequentially within a batch.
- Suitable for repetitive and large-volume processing.
- Output may not be available immediately.

### 7.3 Advantages

- Suitable for large-scale repetitive tasks.
- Reduces manual intervention.
- Jobs can be processed automatically.
- Useful for routine data processing.

### 7.4 Disadvantages

- Long turnaround time may occur.
- Difficult to debug individual jobs interactively.
- A job may have to wait for its turn.
- Users cannot usually interact directly with a running job.

### 7.5 Examples

- Payroll processing.
- Electricity bill generation.
- Bank statement processing.
- Bulk transaction processing.

**Exam Point:** Batch systems execute jobs in groups and generally do not provide direct interaction during job execution.

---

## 8. Interactive Operating System

An Interactive Operating System allows users to interact directly with the computer while programs are executing.

Users can provide input and receive responses during execution.

### 8.1 Characteristics

- Direct user interaction.
- Quick response to user commands.
- Supports interactive applications.
- Uses CLI or GUI.
- Can support multiple users or processes depending on the system.

### 8.2 Examples

- Windows.
- Linux desktop systems.
- macOS.
- Interactive command-line environments.

### 8.3 Advantages

- Immediate user feedback.
- Easier debugging.
- User can modify input during execution.
- Suitable for interactive applications.

### 8.4 Disadvantages

- Requires efficient response management.
- User interaction can consume system resources.
- Performance may decrease under heavy workloads.

**Exam Point:** Interactive OS focuses on communication between the user and the running system.

---

## 9. Multiprogramming Operating System

Multiprogramming is an operating system technique in which multiple programs are kept in main memory at the same time.

When one program waits for an I/O operation, the CPU switches to another ready program.

The main objective is to increase CPU utilization.

### 9.1 Working of Multiprogramming

Suppose three programs P1, P2 and P3 are loaded into memory.

- P1 is executing.
- P1 requests an I/O operation.
- Instead of remaining idle, the CPU executes P2.
- When P2 waits for I/O, the CPU may execute P3.

**Diagram:**

```text
          Main Memory
      +------------------+
      | Program P1       |
      +------------------+
      | Program P2       |
      +------------------+
      | Program P3       |
      +------------------+
               |
               v
          +---------+
          |   CPU   |
          +---------+
               |
      Executes another
      ready program when
      current one waits
```

### 9.2 Characteristics

- Multiple programs reside in memory.
- CPU switches among programs.
- CPU remains busy when another program waits for I/O, if a ready program is available.
- Improves CPU utilization.
- Requires memory management and CPU scheduling.

### 9.3 Advantages

- Better CPU utilization.
- Reduced CPU idle time.
- Increased system throughput.
- Efficient use of system resources.

### 9.4 Disadvantages

- Requires more complex OS management.
- Needs memory protection.
- Requires CPU scheduling.
- May create memory and resource contention.

**Exam Point:** The main objective of multiprogramming is to maximize CPU utilization.

---

## 10. Multiuser Operating System

A Multiuser Operating System allows multiple users to access and use the same computer system or its resources.

Users may access the system through separate terminals or network connections.

### 10.1 Characteristics

- Supports multiple user accounts.
- Provides resource sharing.
- Maintains user-specific permissions.
- Supports concurrent user activities.
- Provides security and access control.

### 10.2 Examples

- UNIX.
- Linux server systems.
- Mainframe operating systems.

### 10.3 Advantages

- Resource sharing.
- Centralized administration.
- Multiple users can work on the same system.
- Better utilization of expensive resources.

### 10.4 Disadvantages

- Requires strong security.
- Resource contention may occur.
- System administration is more complex.
- Failure of a central system can affect multiple users.

**Exam Point:** Multiuser operating systems support multiple users, whereas multiprogramming refers to keeping multiple programs in memory and switching CPU execution among them.

---

## 11. Time-Sharing Operating System

A Time-Sharing Operating System allows multiple users or processes to share CPU time.

The CPU is divided into small time intervals called time slices or time quanta.

Each ready process receives CPU time according to the scheduling policy.

### 11.1 Working of Time-Sharing System

1. Multiple processes are kept ready.
2. The scheduler selects a process.
3. The process executes for a fixed time quantum or until it blocks or finishes.
4. If it does not finish within its quantum, the CPU may be assigned to another process.
5. The cycle continues.

**Diagram:**

```text
             CPU
              |
       +--------------+
       | Time Quantum |
       +--------------+
              |
       +------+------+------+
       |      |      |      |
       v      v      v      v
      P1     P2     P3     P4
```

### 11.2 Characteristics

- Uses CPU time slicing.
- Supports interactive use.
- Provides quick response.
- Allows multiple processes to share CPU time.
- Commonly uses preemptive scheduling.

### 11.3 Advantages

- Better response time for interactive users.
- Fair sharing of CPU time.
- Supports multiple users.
- Improves overall resource utilization.

### 11.4 Disadvantages

- Context-switching overhead.
- Requires efficient scheduling.
- Security and reliability become important.
- Performance may decrease with too many active users.

### 11.5 Examples

- UNIX time-sharing systems.
- Linux systems.
- Multitasking desktop operating systems.

**Important Exam Point:** Time-sharing uses time slices, whereas multiprogramming primarily aims to keep the CPU busy by switching to another program when one waits.

---

## 12. Multiprocessor Operating System

A Multiprocessor Operating System supports a computer system containing two or more processors or CPU cores that can execute tasks concurrently.

Multiple processors may share memory, buses and other resources.

### 12.1 Characteristics

- Uses multiple processing units.
- Supports parallel processing.
- Can increase throughput.
- Requires processor coordination.
- May share memory and I/O resources.

### 12.2 Types of Multiprocessor Systems

**1. Symmetric Multiprocessing (SMP)**

- All processors have equal status.
- Processors generally share main memory.
- Each processor can execute operating-system tasks.
- Work can be distributed among processors.

**2. Asymmetric Multiprocessing (AMP)**

- Processors have different roles.
- One processor may control or assign work to other processors.
- Processing responsibilities are not equally distributed.

### 12.3 Advantages

- Increased processing capability.
- Higher throughput.
- Better parallel execution.
- Improved resource utilization.
- Can improve reliability in certain configurations.

### 12.4 Disadvantages

- Higher hardware complexity.
- More expensive in many implementations.
- Synchronization is required.
- Shared resources may become bottlenecks.

**Examples:** Linux, Windows and other modern operating systems support multiprocessor and multicore systems.

**Exam Point:** Multiprocessor systems contain multiple processing units, while multiprogramming can operate on a single CPU.

---

## 13. Real-Time Operating System (RTOS)

A Real-Time Operating System is an operating system designed to process events and produce responses within specified timing constraints.

In real-time systems, correctness depends on both:
- Correctness of the result.
- Timeliness of the result.

A response that arrives too late may be considered incorrect.

### 13.1 Characteristics

- Predictable response time.
- Deterministic behavior.
- Priority-based scheduling is commonly used.
- Low interrupt latency is desirable.
- Reliability is important.
- Meets specified timing deadlines.

### 13.2 Types of Real-Time Operating Systems

**1. Hard Real-Time Operating System**

In a hard real-time system, missing a critical deadline is considered a system failure.

Examples:
- Aircraft flight control systems.
- Certain medical life-support control systems.
- Critical industrial control systems.

**2. Soft Real-Time Operating System**

In a soft real-time system, missing a deadline occasionally is undesirable but does not necessarily cause complete system failure.

Examples:
- Multimedia streaming.
- Video conferencing.
- Online audio/video applications.

**3. Firm Real-Time System**

In a firm real-time system, a result delivered after its deadline has no useful value, although occasional missed deadlines may not cause catastrophic failure.

Example:
- Certain time-sensitive industrial inspection systems.

### 13.3 Advantages

- Predictable timing behavior.
- Suitable for time-critical applications.
- Supports priority-based task execution.
- Can provide reliable control of external devices.

### 13.4 Disadvantages

- Complex design.
- Requires careful scheduling.
- Resource management can be difficult.
- May have limited flexibility compared with general-purpose systems.

### 13.5 Examples of RTOS

- VxWorks.
- QNX.
- FreeRTOS.
- RTLinux.
- Zephyr.

**Important Exam Point:** In a hard real-time system, a missed critical deadline is unacceptable.

---

## 14. Comparison of Operating System Types

| Feature | Batch OS | Interactive OS | Multiprogramming OS | Multiuser OS | Time-Sharing OS | Multiprocessor OS | Real-Time OS |
|---|---|---|---|---|---|---|---|
| Main Idea | Jobs processed in batches | Direct user interaction | Multiple programs in memory | Multiple users | CPU time shared | Multiple processors | Deadline-based response |
| User Interaction | Usually low during execution | High | Not essential | Supported | High | Depends on system | Depends on application |
| Main Objective | Batch processing | Quick interaction | High CPU utilization | User/resource sharing | Quick response and sharing | Parallel processing | Meet timing constraints |
| CPU | May use one or more CPUs | One or more | Can use one CPU | One or more | One or more | Multiple | One or more |
| Example | Payroll processing | Desktop OS | Traditional multiprogramming system | UNIX/Linux server | UNIX time-sharing system | SMP systems | VxWorks |

**Note:** These classifications describe different operating-system capabilities and are not mutually exclusive. A modern OS can be interactive, multiuser, time-sharing and multiprocessor at the same time.

---

## 15. Important Differences for BPSC TRE

### 15.1 Multiprogramming vs Multitasking

| Multiprogramming | Multitasking |
|---|---|
| Multiple programs are kept in memory | Multiple tasks appear to execute concurrently |
| Main objective is CPU utilization | Main objective includes responsive task execution |
| CPU switches when a program waits or according to scheduling | CPU switches frequently among tasks |
| Historically associated with batch systems | Common in modern interactive systems |

### 15.2 Multiprogramming vs Time-Sharing

| Multiprogramming | Time-Sharing |
|---|---|
| Main goal is high CPU utilization | Main goal includes quick response and sharing |
| CPU may switch when a process waits for I/O | CPU is commonly preempted after a time quantum |
| User interaction is not essential | Interactive use is common |
| May use non-preemptive scheduling | Commonly uses preemptive scheduling |

### 15.3 Batch OS vs Time-Sharing OS

| Batch OS | Time-Sharing OS |
|---|---|
| Jobs are grouped into batches | CPU time is divided into time slices |
| Little direct interaction during execution | Supports interactive use |
| Response may be delayed | Designed for quick response |
| Jobs generally wait for their turn | Processes receive CPU time repeatedly |

### 15.4 Multiprogramming vs Multiprocessing

| Multiprogramming | Multiprocessing |
|---|---|
| Multiple programs reside in memory | Multiple processors execute tasks |
| Can use a single CPU | Uses two or more processors/cores |
| Improves CPU utilization | Enables parallel processing |
| CPU switches among programs | Multiple processing units can work concurrently |

### 15.5 Hard Real-Time vs Soft Real-Time

| Hard Real-Time | Soft Real-Time |
|---|---|
| Critical deadline must not be missed | Occasional deadline misses may be tolerated |
| Missing a deadline is a system failure | Missing a deadline reduces quality |
| Strict timing constraints | Less strict timing constraints |
| Example: Flight control | Example: Video streaming |

---

## 16. Important Terms

| Term | Meaning |
|---|---|
| Kernel | Core component of an operating system |
| Shell | Command interpreter |
| Booting | Process of starting a computer and loading the OS |
| GUI | Graphical User Interface |
| CLI | Command Line Interface |
| Process | Program in execution |
| CPU Scheduling | Selecting a process for CPU execution |
| Multiprogramming | Keeping multiple programs in memory |
| Multitasking | Executing multiple tasks through CPU scheduling |
| Time Quantum | Fixed CPU time allocated to a process |
| Throughput | Number of processes completed per unit time |
| Turnaround Time | Total time from process submission to completion |
| Response Time | Time from submission/request to first response |
| Interrupt | Event that requires processor attention |
| Deadlock | Situation where processes wait indefinitely for resources |
| RTOS | Real-Time Operating System |

---

## 17. Important Exam Facts – BPSC TRE 4.0

1. An operating system is system software.
2. An OS acts as an interface between users and computer hardware.
3. The major goals of an OS include convenience, efficiency and ability to evolve.
4. Process management is a major OS function.
5. Memory management controls the allocation and deallocation of RAM.
6. File management handles files and directories.
7. Device management controls I/O devices.
8. The kernel is the core component of an operating system.
9. A shell is a command interpreter.
10. CLI stands for Command Line Interface.
11. GUI stands for Graphical User Interface.
12. Batch OS processes jobs in batches.
13. Batch systems generally provide little direct interaction during job execution.
14. Payroll processing is a common batch-processing example.
15. Interactive OS allows direct communication between users and the computer.
16. Multiprogramming keeps multiple programs in main memory.
17. The main objective of multiprogramming is to maximize CPU utilization.
18. In multiprogramming, the CPU can execute another ready program when one program waits for I/O.
19. Multiuser OS supports multiple users.
20. UNIX and Linux are examples of operating systems used in multiuser environments.
21. Time-sharing divides CPU time into small time slices.
22. A time slice is also called a time quantum.
23. Time-sharing systems commonly use preemptive scheduling.
24. Time-sharing aims to provide quick response to users.
25. Multiprocessing uses two or more processors or cores.
26. Multiprocessing supports parallel processing.
27. SMP stands for Symmetric Multiprocessing.
28. AMP stands for Asymmetric Multiprocessing.
29. In SMP, processors generally have equal status.
30. In AMP, processors may have different responsibilities.
31. RTOS stands for Real-Time Operating System.
32. Real-time systems have timing constraints.
33. Hard real-time systems cannot tolerate missed critical deadlines.
34. Soft real-time systems can tolerate occasional deadline misses.
35. Firm real-time systems consider results useless after their deadlines.
36. VxWorks and QNX are examples of real-time operating systems.
37. Windows, Linux and macOS are general-purpose operating systems.
38. A modern OS can support multiple operating-system capabilities simultaneously.
39. Resource allocation is an important OS service.
40. Protection and security prevent unauthorized access to system resources.

---

## 18. Quick Revision

| Topic | Key Point |
|---|---|
| Operating System | Interface between user and hardware |
| Main Goals | Convenience, efficiency, ability to evolve |
| Kernel | Core of OS |
| Shell | Command interpreter |
| Process Management | Manages processes |
| Memory Management | Manages RAM |
| File Management | Manages files and directories |
| Device Management | Manages I/O devices |
| Batch OS | Executes jobs in batches |
| Interactive OS | Direct user interaction |
| Multiprogramming | Multiple programs in memory |
| Multiuser OS | Multiple users |
| Time-Sharing OS | CPU time slices |
| Multiprocessing OS | Multiple processors |
| SMP | Equal-status processors |
| AMP | Different processor roles |
| Hard RTOS | Critical deadlines must be met |
| Soft RTOS | Occasional deadline misses tolerated |
| Firm RTOS | Late result has no useful value |
| CLI | Command Line Interface |
| GUI | Graphical User Interface |

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Success.**
