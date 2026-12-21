**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 8: Thread

## 8.1 Introduction to Thread

A **Thread** is the smallest unit of CPU execution within a process. It is also called a lightweight process.

A process can contain one or more threads.

Threads belonging to the same process share resources such as:
- Code section.
- Data section.
- Heap memory.
- Open files and other process resources.

However, each thread has its own:
- Thread ID.
- Program Counter (PC).
- Register set.
- Stack.

### Example

Consider a web browser.

It may use separate threads for:
- Loading web pages.
- Playing videos.
- Downloading files.
- Handling user input.

All these threads can belong to the same browser process.

### Diagram

```text
             Process
                |
      +---------+---------+
      |         |         |
    Thread 1  Thread 2  Thread 3
      |         |         |
    Stack     Stack     Stack
    PC        PC        PC
    Registers Registers Registers

      Shared Process Resources
      - Code
      - Data
      - Heap
      - Open Files
```

**Important:** Threads of the same process share the process's code, data and heap, but each thread has its own stack, registers and program counter.

---

## 8.2 Process vs Thread

A process is an independent program in execution, whereas a thread is an execution unit within a process.

| Process | Thread |
|---|---|
| Heavyweight process. | Lightweight process. |
| Has its own address space. | Shares the address space of its process. |
| Has separate process resources. | Shares many process resources. |
| Process creation is generally more expensive. | Thread creation is generally less expensive. |
| Context switching is generally more expensive. | Context switching between threads of the same process is generally less expensive. |
| Communication may require IPC mechanisms. | Threads can communicate through shared memory. |
| Failure of one process is generally isolated from other processes. | A faulty thread can affect the entire process. |

### Important Exam Point

Threads of the same process share:
- Code.
- Data.
- Heap.
- Open files.

Threads have separate:
- Stack.
- Program Counter.
- Registers.
- Thread ID.

---

## 8.3 Why Are Threads Used?

Threads are used to improve application performance and responsiveness.

### Major Advantages

**1. Responsiveness**

If one thread is blocked, another thread can continue execution.

Example: A word processor can remain responsive while saving a document.

**2. Resource Sharing**

Threads of the same process share memory and other process resources.

**3. Economy**

Creating and managing threads is generally less expensive than creating and managing processes.

**4. Scalability**

Multiple threads can run in parallel on a multiprocessor system.

**5. Improved Throughput**

Multiple tasks can make progress concurrently.

### Disadvantages of Threads

- Synchronization is required when accessing shared data.
- Race conditions may occur.
- Deadlocks may occur.
- A faulty thread can affect the entire process.
- Debugging multithreaded programs can be difficult.

---

## 8.4 Types of Threads

There are two major types of threads:

1. User-Level Threads (ULT).
2. Kernel-Level Threads (KLT).

### 1. User-Level Threads (ULT)

User-Level Threads are managed by a thread library in user space.

The kernel is generally unaware of the individual user-level threads.

**Features:**
- Managed by user-level thread libraries.
- Thread operations can be fast.
- No kernel mode transition is required for ordinary user-level thread management.
- In a many-to-one model, a blocking system call can block the entire process.
- Pure many-to-one implementations cannot execute multiple threads in parallel on multiple CPUs.

### 2. Kernel-Level Threads (KLT)

Kernel-Level Threads are managed directly by the operating system kernel.

The kernel schedules individual threads.

**Features:**
- Managed by the operating system.
- Thread management may involve system calls.
- If one thread blocks, another thread of the same process may continue.
- Multiple threads can execute in parallel on multiple processors, depending on the mapping model and available CPUs.
- Management overhead is generally higher than for user-level threads.

### Difference Between ULT and KLT

| User-Level Threads | Kernel-Level Threads |
|---|---|
| Managed by user-level thread library. | Managed by OS kernel. |
| Kernel may be unaware of individual threads. | Kernel is aware of individual threads. |
| Thread management is generally faster. | Management may involve kernel operations. |
| No kernel transition is needed for ordinary library-managed thread operations. | Kernel operations may require system calls. |
| Blocking system calls can block the entire process in many-to-one mapping. | A blocked thread does not necessarily block other threads. |
| Pure many-to-one ULTs cannot provide multicore parallelism. | Can support multicore parallelism. |

---

## 8.5 Multithreading

**Multithreading** is the ability of a process or program to execute multiple threads concurrently.

A multithreaded process contains multiple threads that share common process resources.

### Example

A web server may create multiple threads to handle requests from different clients.

```text
              Web Server
                  |
       +----------+----------+
       |          |          |
    Thread 1   Thread 2   Thread 3
       |          |          |
    Client 1   Client 2   Client 3
```

### Advantages of Multithreading

1. Better application responsiveness.
2. Improved resource sharing.
3. Better CPU utilization.
4. Increased throughput.
5. Better scalability on multicore systems.
6. Lower overhead compared with creating separate processes for every task.

### Concurrency vs Parallelism

**Concurrency:** Multiple tasks make progress during overlapping periods, possibly by sharing CPU time.

**Parallelism:** Multiple tasks execute simultaneously on different processing units.

| Concurrency | Parallelism |
|---|---|
| Tasks make progress in overlapping periods. | Tasks execute at the same time. |
| Can occur on a single CPU through time sharing. | Requires multiple execution units. |
| Does not always require simultaneous execution. | Involves simultaneous execution. |

---

## 8.6 Multithreading Models

Multithreading models describe the relationship between user-level threads and kernel-level threads.

There are four commonly discussed models:

1. Many-to-One.
2. One-to-One.
3. Many-to-Many.
4. Two-Level Model.

### 1. Many-to-One Model

Many user-level threads are mapped to one kernel thread.

```text
User Threads          Kernel Threads

   T1  ───────┐
   T2  ───────┼──────── K1
   T3  ───────┘
```

**Advantages:**
- Thread management is fast.
- Multiple user threads can be managed without creating multiple kernel threads.

**Disadvantages:**
- If one thread makes a blocking system call, the entire process may block.
- Multiple threads cannot execute in parallel on multiple CPUs.

### 2. One-to-One Model

Each user-level thread is mapped to a separate kernel thread.

```text
User Threads          Kernel Threads

   T1  ─────────────── K1

   T2  ─────────────── K2

   T3  ─────────────── K3
```

**Advantages:**
- If one thread blocks, other threads can continue.
- Supports parallel execution on multiple CPUs.

**Disadvantages:**
- Creating a large number of threads can increase kernel overhead.
- Operating systems may impose limits on the number of threads.

### 3. Many-to-Many Model

Many user-level threads are mapped to a smaller or equal number of kernel threads.

```text
User Threads          Kernel Threads

   T1  ───────┐
   T2  ───────┼──────── K1
              |
   T3  ───────┼──────── K2
   T4  ───────┘
```

**Advantages:**
- Supports concurrency and parallelism.
- Allows many user threads to be mapped over multiple kernel threads.
- Avoids requiring one kernel thread for every user thread.

**Disadvantages:**
- More complex to implement.
- Requires coordination between user-level and kernel-level thread management.

### 4. Two-Level Model

The Two-Level Model is a variation of the Many-to-Many Model.

It allows some user-level threads to be bound to specific kernel threads, while other user threads are multiplexed over kernel threads.

**Advantages:**
- Provides flexibility.
- Supports binding selected user threads to kernel threads.
- Can support parallel execution.

### Comparison of Multithreading Models

| Model | Mapping | Parallelism |
|---|---|---|
| Many-to-One | Many ULTs → One KLT | No multicore parallelism for those ULTs. |
| One-to-One | One ULT → One KLT | Yes. |
| Many-to-Many | Many ULTs → Multiple KLTs | Yes. |
| Two-Level | Many-to-Many with optional binding | Yes. |

**Important Exam Point:** Many-to-One does not support true parallel execution of its user threads on multiple processors.

---

## 8.7 Thread Control Block (TCB)

A **Thread Control Block (TCB)** is a data structure maintained by the operating system or thread management system to store information about a thread.

It is similar to a Process Control Block (PCB), but it stores thread-specific information.

### Information Stored in TCB

- Thread ID.
- Thread state.
- Program Counter.
- CPU registers.
- Stack pointer.
- Scheduling information.
- Thread priority.
- Pointer to the associated process.

### PCB vs TCB

| PCB | TCB |
|---|---|
| Stores process information. | Stores thread information. |
| Contains process ID. | Contains thread ID. |
| Contains process state. | Contains thread state. |
| Maintains process resource information. | Maintains thread execution information. |
| Represents a process. | Represents an individual thread. |

---

## 8.8 Thread States

A thread generally passes through different execution states.

Common states include:

1. New – Thread is being created.
2. Ready – Thread is ready to execute.
3. Running – Thread is currently executing.
4. Blocked/Waiting – Thread is waiting for an event or resource.
5. Terminated – Thread has completed execution.

### Thread State Diagram

```text
             New
              |
              v
            Ready
              |
           Dispatch
              |
              v
           Running
          /   |    \
         /    |     \
        v     v      v
     Waiting  Ready  Terminated
        |
        | Event Completed
        |
        v
      Ready
```

**Note:** Exact thread states and transitions depend on the operating system.

---

## 8.9 Thread Libraries

A thread library provides an API for creating and managing threads.

It allows programmers to perform operations such as:

- Creating threads.
- Terminating threads.
- Joining threads.
- Synchronizing threads.
- Managing thread attributes.

### Common Thread Libraries

**1. POSIX Pthreads**

- Standardized by POSIX.
- Commonly used in Unix-like systems.
- Provides thread creation and synchronization functions.

Example:

```c
pthread_create();
pthread_join();
pthread_exit();
```

**2. Windows Thread Library**

- Provided by Microsoft Windows.
- Supports thread creation and management through Windows APIs.

**3. Java Thread API**

- Used in Java applications.
- Supports multithreading through the `Thread` class and related concurrency APIs.

Example:

```java
Thread t = new Thread();
t.start();
```

### Important Exam Point

Pthreads is a POSIX standard, not a programming language.

---

## 8.10 Thread Management

Thread management includes creating, scheduling, synchronizing and terminating threads.

### 1. Thread Creation

A process can create multiple threads to perform different tasks.

### 2. Thread Scheduling

The operating system or thread library decides which ready thread should execute.

### 3. Thread Synchronization

Synchronization ensures that multiple threads access shared resources safely.

Common synchronization tools include:

- Mutex.
- Semaphore.
- Condition variable.
- Read-write lock.

### 4. Thread Termination

A thread terminates when:
- It completes its task.
- It explicitly exits.
- It is cancelled.
- Its process terminates.

---

## 8.11 Fork() System Call

The `fork()` system call is used in Unix-like operating systems to create a new process.

The newly created process is called the **Child Process**, and the calling process is called the **Parent Process**.

### Syntax

```c
pid_t pid = fork();
```

### Return Values

| Return Value | Meaning |
|---|---|
| Negative value | Process creation failed. |
| 0 | Executing in the child process. |
| Positive value | Executing in the parent process; value is the child's PID. |

### Example

```c
#include <stdio.h>
#include <unistd.h>

int main()
{
    pid_t pid = fork();

    if (pid == 0)
    {
        printf("Child Process\n");
    }
    else if (pid > 0)
    {
        printf("Parent Process\n");
    }
    else
    {
        printf("Fork Failed\n");
    }

    return 0;
}
```

### Working of fork()

Before calling `fork()`, there is one process.

After a successful `fork()`, there are two processes:

```text
          Parent Process
                |
             fork()
                |
          +-----+-----+
          |           |
       Parent       Child
       Process      Process
```

Both processes continue execution from the statement following `fork()`.

The exact execution order is determined by the scheduler.

### Important Exam Facts

- `fork()` creates a new process, not a new thread.
- The child process receives a separate process identity.
- The child initially inherits many attributes and resources from the parent.
- Modern Unix-like systems commonly use copy-on-write to avoid immediately copying all memory pages.
- The parent receives the child's PID.
- The child receives 0.
- On failure, `fork()` returns -1.

---

## 8.12 fork() vs exec()

The `fork()` and `exec()` system calls are commonly used together in Unix-like operating systems.

| fork() | exec() |
|---|---|
| Creates a new process. | Replaces the current process image with a new program. |
| Returns in both parent and child after success. | Does not return on success. |
| Child initially inherits many attributes from parent. | Loads a new program into the calling process. |
| Commonly used to create a child process. | Commonly used to execute another program. |

### Example Workflow

```text
Parent Process
      |
    fork()
      |
      v
Child Process
      |
     exec()
      |
      v
New Program Executes
```

**Important:** `exec()` does not create a new process by itself. It replaces the current process image.

---

## 8.13 fork() in a Multithreaded Process

When a multithreaded process calls `fork()` in a POSIX environment:

- The child process contains only the thread that called `fork()`.
- The child does not automatically contain copies of all the parent's threads.
- The child inherits a copy of the process address space and other applicable process attributes.
- Special care is required with locks and synchronization objects that may have been held by threads that do not exist in the child.

**Important Exam Point:** After `fork()` in a multithreaded POSIX process, only the calling thread exists in the child process.

---

## 8.14 Multithreading vs Multiprocessing

| Multithreading | Multiprocessing |
|---|---|
| Uses multiple threads within a process or across processes. | Uses multiple independent processes. |
| Threads of the same process share address space. | Processes generally have separate address spaces. |
| Communication can use shared memory. | Communication often uses IPC mechanisms. |
| Thread creation is generally less expensive. | Process creation is generally more expensive. |
| Synchronization is needed for shared data. | IPC and synchronization may be required. |
| A faulty thread can affect its entire process. | Process isolation can limit the effect of failures. |

---

## 8.15 Important Formulas and Concepts

### Number of Threads

A process may contain:

\[
1 \ or \ more\ threads
\]

### Multithreading Model Mapping

| Model | Mapping |
|---|---|
| Many-to-One | Many ULTs → One KLT |
| One-to-One | One ULT → One KLT |
| Many-to-Many | Many ULTs → Multiple KLTs |
| Two-Level | Many-to-Many with optional binding |

There is no universal numerical formula for thread performance. Actual performance depends on CPU cores, scheduling, synchronization overhead and the nature of the workload.

---

## 8.16 Important Exam Facts

1. A thread is the smallest unit of CPU execution within a process.
2. A thread is also called a lightweight process.
3. A process can contain multiple threads.
4. Threads of the same process share code, data and heap.
5. Each thread has its own stack.
6. Each thread has its own program counter.
7. Each thread has its own register set.
8. Each thread has its own Thread ID.
9. Thread creation is generally less expensive than process creation.
10. Thread context switching within the same process is generally less expensive than process switching.
11. Threads improve application responsiveness.
12. Multithreading can improve throughput.
13. Concurrency does not always require simultaneous execution.
14. Parallelism means simultaneous execution.
15. User-Level Threads are managed by a user-level thread library.
16. Kernel-Level Threads are managed by the operating system kernel.
17. In Many-to-One, many user threads map to one kernel thread.
18. Many-to-One does not provide multicore parallelism for its user threads.
19. In One-to-One, each user thread maps to one kernel thread.
20. One-to-One supports parallel execution on multiple CPUs.
21. Many-to-Many maps many user threads to multiple kernel threads.
22. Two-Level Model is a variation of Many-to-Many.
23. TCB stands for Thread Control Block.
24. PCB stands for Process Control Block.
25. TCB stores thread-specific information.
26. Pthreads is a POSIX thread standard.
27. `pthread_create()` is used to create a POSIX thread.
28. `pthread_join()` waits for a thread to terminate.
29. `fork()` creates a child process.
30. `fork()` does not create a thread.
31. A successful `fork()` returns 0 in the child.
32. A successful `fork()` returns the child's PID in the parent.
33. `fork()` returns -1 on failure.
34. `exec()` replaces the current process image.
35. `exec()` does not create a new process by itself.
36. In a multithreaded POSIX process, the child created by `fork()` contains only the calling thread.
37. Threads can suffer from race conditions.
38. Mutexes and semaphores are used for thread synchronization.
39. A faulty thread can affect the entire process.
40. A process generally provides stronger isolation than threads of the same process.

---

## 8.17 Quick Revision

| Topic | Key Point |
|---|---|
| Thread | Smallest unit of CPU execution within a process. |
| Lightweight Process | Another name for thread. |
| Shared Resources | Code, data, heap and open files. |
| Private Resources | Stack, registers and program counter. |
| ULT | Managed in user space. |
| KLT | Managed by the kernel. |
| Many-to-One | Many ULTs map to one KLT. |
| One-to-One | Each ULT maps to one KLT. |
| Many-to-Many | Many ULTs map to multiple KLTs. |
| Two-Level | Many-to-Many with optional binding. |
| TCB | Thread Control Block. |
| Pthreads | POSIX thread library interface. |
| fork() | Creates a child process. |
| exec() | Replaces the current process image. |
| Concurrency | Overlapping progress of tasks. |
| Parallelism | Simultaneous execution of tasks. |

---

## Conclusion

Threads are important for improving responsiveness, resource sharing and application performance. Understanding thread types, multithreading models, thread management and the `fork()` system call is essential for operating system examinations.

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Success.** 
