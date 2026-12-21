**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 5: Process Synchronization

## 1. Introduction to Process Synchronization

Process Synchronization is the technique used by an operating system to coordinate multiple processes or threads that execute concurrently and share common resources.

When multiple processes access shared data simultaneously, incorrect results may occur.

Synchronization ensures that shared resources are accessed in a controlled and coordinated manner.

### 1.1 Why is Process Synchronization Required?

Process synchronization is required to:

1. Prevent race conditions.
2. Maintain data consistency.
3. Avoid incorrect results during concurrent execution.
4. Control access to shared resources.
5. Ensure proper execution order between processes.
6. Protect critical sections.

**Example:**

Suppose two processes access the same bank account balance.

Initial balance = ₹10,000.

- Process P1 deposits ₹2,000.
- Process P2 withdraws ₹1,000.

Expected final balance:

\[
10000+2000-1000=11000
\]

Without proper synchronization, concurrent updates may overwrite each other and produce an incorrect balance.

---

## 2. Process Concept

A Process is a program in execution.

A process may execute independently or communicate with other processes.

In concurrent systems, multiple processes may execute during overlapping periods.

### 2.1 Types of Processes Based on Interaction

**A. Independent Process**

An Independent Process does not share data or affect the execution of other processes.

Characteristics:

- Does not share data with other processes.
- Its execution is not affected by other processes.
- Does not require synchronization for shared data.

**B. Cooperating Process**

A Cooperating Process can affect or be affected by other processes executing in the system.

Characteristics:

- May share data.
- May exchange information.
- May require synchronization.
- Can communicate through IPC mechanisms.

Examples:

- Producer and Consumer processes.
- Client and Server processes.
- Multiple processes accessing a shared file.

### 2.2 Independent vs Cooperating Processes

| Basis | Independent Process | Cooperating Process |
|---|---|---|
| Interaction | No direct interaction | Interacts with other processes |
| Shared data | Generally absent | May share data |
| Effect on other processes | Does not affect others | Can affect others |
| Synchronization | Usually not required for shared data | Often required |
| Example | Independent calculator application | Producer-Consumer system |

---

## 3. Principle of Concurrency

Concurrency means multiple processes or threads make progress during overlapping periods.

In a single-core system, concurrency is achieved through CPU scheduling and context switching.

In a multicore system, multiple processes or threads may also execute in parallel.

### 3.1 Concurrency vs Parallelism

**Concurrency**

Concurrency means multiple tasks make progress during overlapping periods.

They may take turns using a single CPU.

**Parallelism**

Parallelism means multiple tasks execute simultaneously on different processing units or cores.

### Comparison

| Basis | Concurrency | Parallelism |
|---|---|---|
| Meaning | Overlapping execution periods | Simultaneous execution |
| Requirement | Can occur on a single core | Requires multiple execution units |
| Execution | Tasks may take turns | Tasks execute at the same time |
| Main objective | Manage multiple tasks | Perform multiple tasks simultaneously |
| Example | CPU switches between P1 and P2 | P1 and P2 execute on separate cores |

### 3.2 Advantages of Concurrency

1. Better CPU utilization.
2. Improved system responsiveness.
3. Efficient resource utilization.
4. Supports multitasking.
5. Improves application performance when tasks can overlap.

### 3.3 Problems Associated with Concurrency

1. Race conditions.
2. Deadlocks.
3. Starvation.
4. Data inconsistency.
5. Synchronization overhead.

---

## 4. Race Condition

### 4.1 Definition

A Race Condition occurs when multiple processes or threads access shared data concurrently and the final result depends on the order or timing of their execution.

It may produce unexpected or incorrect results.

### 4.2 Example of Race Condition

Suppose a shared variable is:

```text
Counter = 5
```

Two processes execute:

```text
P1: Counter = Counter + 1
P2: Counter = Counter + 1
```

Expected result:

\[
Counter=5+1+1=7
\]

However, both processes may read the initial value before either writes the updated value.

| Step | Process P1 | Process P2 | Counter |
|---|---|---|---:|
| 1 | Reads Counter = 5 | | 5 |
| 2 | | Reads Counter = 5 | 5 |
| 3 | Calculates 5 + 1 | | 5 |
| 4 | | Calculates 5 + 1 | 5 |
| 5 | Writes 6 | | 6 |
| 6 | | Writes 6 | 6 |

Final result = 6 instead of 7.

This is a Race Condition.

### 4.3 Causes of Race Condition

- Multiple processes accessing shared data.
- Lack of synchronization.
- Non-atomic operations.
- Uncontrolled access to critical sections.

### 4.4 Prevention of Race Condition

Race conditions can be prevented using:

1. Mutex Locks.
2. Semaphores.
3. Monitors.
4. Atomic Operations.
5. Critical Section synchronization algorithms.

**Important:** Race conditions occur when the correctness of a result depends on the timing or interleaving of concurrent operations.

---

## 5. Critical Section Problem

### 5.1 Critical Section

A Critical Section is the part of a program where shared data or shared resources are accessed or modified.

Only one process should execute a particular protected critical section at a time when mutual exclusion is required.

**Example:**

```text
Process P1:

Entry Section
     |
     v
Critical Section
     |
     v
Exit Section
     |
     v
Remainder Section
```

### 5.2 Structure of a Process

A process that uses a critical section generally has four parts:

1. Entry Section
2. Critical Section
3. Exit Section
4. Remainder Section

```text
+----------------------+
|     Entry Section    |
+----------------------+
           |
           v
+----------------------+
|   Critical Section   |
+----------------------+
           |
           v
+----------------------+
|     Exit Section     |
+----------------------+
           |
           v
+----------------------+
|   Remainder Section  |
+----------------------+
           |
           |
           +----> Repeat
```

### 5.3 Entry Section

The Entry Section contains code that requests permission to enter the critical section.

### 5.4 Critical Section

The Critical Section contains code that accesses or modifies shared resources.

### 5.5 Exit Section

The Exit Section releases the lock or permission so that another process can enter the critical section.

### 5.6 Remainder Section

The Remainder Section contains the remaining code that does not access the protected shared resource.

---

## 6. Requirements of a Correct Critical Section Solution

A correct solution to the Critical Section Problem must satisfy three conditions:

1. Mutual Exclusion
2. Progress
3. Bounded Waiting

These are extremely important for competitive examinations.

### 6.1 Mutual Exclusion

Mutual Exclusion means that if one process is executing in its critical section, no other process can execute in the same protected critical section simultaneously.

**Example:**

If P1 is inside the critical section, P2 must wait before entering it.

### 6.2 Progress

Progress means that if no process is executing in the critical section and some processes want to enter, the selection of the next process must not be postponed indefinitely.

Only processes that want to enter the critical section should participate in the decision.

### 6.3 Bounded Waiting

Bounded Waiting means there must be a limit on the number of times other processes can enter their critical sections after a process has requested entry and before its request is granted.

It prevents indefinite waiting.

### 6.4 Summary

| Condition | Meaning |
|---|---|
| Mutual Exclusion | Only one process enters the protected critical section at a time |
| Progress | Selection of the next process cannot be postponed indefinitely |
| Bounded Waiting | A finite limit exists on waiting for entry |

**Important Exam Point:** Mutual Exclusion, Progress and Bounded Waiting are the three essential requirements of a correct Critical Section solution.

---

## 7. Mutual Exclusion

### 7.1 Definition

Mutual Exclusion is a synchronization technique that ensures only one process or thread at a time accesses a particular shared resource or protected critical section.

### 7.2 Example

Consider a shared printer.

If multiple processes try to use the printer simultaneously, their output may become mixed.

Mutual Exclusion ensures that only one process uses the protected printer operation at a time.

### 7.3 Methods of Achieving Mutual Exclusion

1. Mutex Locks.
2. Semaphores.
3. Monitors.
4. Peterson's Algorithm.
5. Dekker's Algorithm.
6. Hardware Atomic Instructions.

### 7.4 Mutex Lock

A Mutex (Mutual Exclusion) Lock is a synchronization mechanism used to protect a critical section.

Basic operations:

- `acquire()` – obtains the lock.
- `release()` – releases the lock.

Conceptual example:

```text
acquire(lock);

Critical Section

release(lock);
```

If a process holds the lock, another process must wait until it is released.

---

## 8. Software Solutions to Critical Section Problem

Several algorithms have been developed to solve the Critical Section Problem.

Important classical software solutions include:

1. Dekker's Algorithm.
2. Peterson's Algorithm.

Both are designed for two processes in their classical forms.

---

## 9. Dekker's Algorithm

### 9.1 Introduction

Dekker's Algorithm is a classical software solution to the Critical Section Problem for two processes.

It uses:

- Two Boolean flags.
- One shared turn variable.

The algorithm ensures mutual exclusion and provides progress and bounded waiting under its classical assumptions.

### 9.2 Variables Used

```text
boolean flag[2] = {false, false};
int turn = 0;
```

Meaning:

- `flag[0]` indicates whether Process P0 wants to enter the critical section.
- `flag[1]` indicates whether Process P1 wants to enter the critical section.
- `turn` indicates which process has priority when both want to enter.

### 9.3 Algorithm for Process P0

```text
do
{
    flag[0] = true;

    while (flag[1])
    {
        if (turn == 1)
        {
            flag[0] = false;

            while (turn == 1);

            flag[0] = true;
        }
    }

    // Critical Section

    turn = 1;
    flag[0] = false;

    // Remainder Section

} while (true);
```

### 9.4 Algorithm for Process P1

```text
do
{
    flag[1] = true;

    while (flag[0])
    {
        if (turn == 0)
        {
            flag[1] = false;

            while (turn == 0);

            flag[1] = true;
        }
    }

    // Critical Section

    turn = 0;
    flag[1] = false;

    // Remainder Section

} while (true);
```

### 9.5 Working of Dekker's Algorithm

1. A process sets its flag to true when it wants to enter.
2. It checks whether the other process also wants to enter.
3. If both want to enter, the turn variable decides who gets priority.
4. The process without priority temporarily withdraws its request.
5. After the other process completes, it can try again.
6. The process releases its flag after leaving the critical section.

### 9.6 Characteristics

- Works for two processes in its classical form.
- Uses Boolean flags and a turn variable.
- Does not require special hardware atomic instructions in its classical theoretical model.
- Provides mutual exclusion.
- Satisfies progress and bounded waiting under the classical assumptions.

### 9.7 Limitation

The classical algorithm assumes suitable memory ordering and atomic reads/writes. Modern multiprocessor systems may require appropriate memory-ordering guarantees.

---

## 10. Peterson's Algorithm

### 10.1 Introduction

Peterson's Algorithm is a classical software solution to the Critical Section Problem for two processes.

It uses:

1. Two Boolean flags.
2. One shared turn variable.

It provides:

- Mutual Exclusion.
- Progress.
- Bounded Waiting.

### 10.2 Variables Used

```text
boolean flag[2] = {false, false};
int turn;
```

Meaning:

- `flag[0] = true` means P0 wants to enter the critical section.
- `flag[1] = true` means P1 wants to enter the critical section.
- `turn` indicates which process should wait when both processes request entry.

### 10.3 Algorithm for Process P0

```text
do
{
    flag[0] = true;
    turn = 1;

    while (flag[1] && turn == 1);

    // Critical Section

    flag[0] = false;

    // Remainder Section

} while (true);
```

### 10.4 Algorithm for Process P1

```text
do
{
    flag[1] = true;
    turn = 0;

    while (flag[0] && turn == 0);

    // Critical Section

    flag[1] = false;

    // Remainder Section

} while (true);
```

### 10.5 Working of Peterson's Algorithm

1. A process sets its flag to true.
2. It gives the other process priority by updating the turn variable.
3. It checks whether the other process wants to enter.
4. If the other process wants to enter and has priority, the current process waits.
5. Otherwise, it enters the critical section.
6. After completing the critical section, it sets its flag to false.

### 10.6 Characteristics

- Designed for two processes.
- Uses two Boolean flags.
- Uses one shared turn variable.
- Ensures mutual exclusion under classical assumptions.
- Satisfies progress.
- Satisfies bounded waiting.
- Does not require a special hardware lock instruction in its classical theoretical model.

### 10.7 Limitation

Peterson's Algorithm is a theoretical software solution. On modern processors and compilers, appropriate atomic operations and memory-ordering guarantees are needed to preserve its correctness.

---

## 11. Dekker's Algorithm vs Peterson's Algorithm

| Basis | Dekker's Algorithm | Peterson's Algorithm |
|---|---|---|
| Type | Software solution | Software solution |
| Processes | Two | Two |
| Boolean flags | Two | Two |
| Turn variable | One | One |
| Mutual Exclusion | Yes | Yes |
| Progress | Yes, under classical assumptions | Yes, under classical assumptions |
| Bounded Waiting | Yes, under classical assumptions | Yes, under classical assumptions |
| Complexity | More complex | Simpler |
| Main mechanism | Flags and turn with withdrawal/retry | Flags and turn with a waiting condition |

**Important:** Peterson's Algorithm is generally simpler than Dekker's Algorithm.

---

## 12. Hardware Support for Synchronization

Operating systems also use hardware-supported atomic instructions to implement synchronization mechanisms.

An Atomic Operation is an operation that executes as one indivisible unit.

Other processes cannot observe it in a partially completed state.

Examples:

1. Test-and-Set.
2. Compare-and-Swap.
3. Swap instruction.
4. Fetch-and-Add.

### 12.1 Test-and-Set

Test-and-Set is an atomic hardware instruction used to implement locks.

Conceptual operation:

```text
boolean TestAndSet(boolean *target)
{
    boolean old = *target;
    *target = true;
    return old;
}
```

The operation reads the old value and sets the target to true atomically.

It is commonly used to implement spinlocks.

### 12.2 Compare-and-Swap (CAS)

Compare-and-Swap is an atomic operation that compares a memory value with an expected value.

If both values match, it replaces the memory value with a new value.

It is widely used to build lock-free and lock-based synchronization mechanisms.

---

## 13. Busy Waiting

Busy Waiting occurs when a process continuously checks a condition while waiting for a resource or event.

Example:

```text
while (lock == true)
{
    // Keep checking the lock
}
```

### Advantages

- Simple implementation.
- Useful when waiting periods are very short.
- Avoids the overhead of sleeping and waking a process.

### Disadvantages

- Wastes CPU cycles.
- Reduces CPU efficiency.
- Can be harmful when waiting periods are long.

### 13.1 Spinlock

A Spinlock is a lock in which a process repeatedly checks whether the lock is available.

It uses busy waiting.

**Important:** Busy waiting is also known as spinning.

---

## 14. Blocking vs Busy Waiting

| Basis | Blocking | Busy Waiting |
|---|---|---|
| Meaning | Process sleeps or blocks while waiting | Process continuously checks a condition |
| CPU usage | Does not continuously consume CPU while blocked | Consumes CPU cycles |
| Waiting | Process is placed in a waiting state | Process remains actively executing |
| Overhead | May involve context switching | Avoids sleep/wakeup context switching |
| Suitable for | Longer waiting periods | Very short waiting periods |

---

## 15. Important Terms

### 15.1 Atomic Operation

An Atomic Operation is an indivisible operation that either completes entirely or is not observed as partially completed by other concurrent operations.

### 15.2 Critical Section

The portion of code that accesses shared data or resources.

### 15.3 Mutual Exclusion

Ensures that only one process at a time enters a protected critical section.

### 15.4 Synchronization

Coordination of processes or threads to ensure correct execution and shared-resource access.

### 15.5 Race Condition

A condition in which the result depends on the timing or order of concurrent execution.

### 15.6 Starvation

A situation in which a process waits indefinitely because it does not receive the required resource or CPU time.

### 15.7 Deadlock

A situation in which a set of processes are permanently blocked because each process is waiting for a resource held by another process in the set.

*Deadlock is discussed in detail in Chapter 7.*

---

## 16. Important Differences for BPSC TRE 4.0

### 16.1 Race Condition vs Critical Section

| Race Condition | Critical Section |
|---|---|
| A concurrency problem | A part of program code |
| Can cause incorrect results | Accesses shared data/resources |
| Depends on execution timing | Requires controlled access when shared resources are protected |
| Prevented using synchronization | Protected using synchronization mechanisms |

### 16.2 Mutual Exclusion vs Synchronization

| Mutual Exclusion | Synchronization |
|---|---|
| Prevents simultaneous access to a protected resource | Coordinates execution among processes/threads |
| One of the synchronization requirements/mechanisms | Broader concept |
| Focuses on exclusive access | Focuses on coordination and ordering |

### 16.3 Peterson's Algorithm vs Semaphore

| Peterson's Algorithm | Semaphore |
|---|---|
| Classical software solution for two processes | General synchronization mechanism |
| Uses flags and turn variable | Uses an integer-like synchronization variable and atomic operations |
| Designed for two processes in its basic form | Can coordinate multiple processes |
| Busy waiting in its basic form | May use blocking or busy waiting depending on implementation |

---

## 17. Important Exam Facts

1. Process synchronization coordinates concurrent processes.
2. A process is a program in execution.
3. Independent processes do not depend on shared data with other processes.
4. Cooperating processes can affect one another.
5. Concurrency means overlapping execution periods.
6. Parallelism means simultaneous execution.
7. Race Condition occurs when results depend on execution timing or order.
8. Shared data access can cause race conditions.
9. Synchronization helps prevent race conditions.
10. Critical Section contains code that accesses shared resources.
11. A process has Entry, Critical, Exit and Remainder sections in the classical model.
12. Mutual Exclusion is one of the three critical section requirements.
13. Progress is one of the three critical section requirements.
14. Bounded Waiting is one of the three critical section requirements.
15. Mutual Exclusion prevents simultaneous entry into a protected critical section.
16. Progress prevents indefinite postponement of selection.
17. Bounded Waiting prevents indefinite waiting for entry.
18. Mutex stands for Mutual Exclusion.
19. `acquire()` obtains a lock.
20. `release()` releases a lock.
21. Dekker's Algorithm is a classical solution for two processes.
22. Dekker's Algorithm uses two Boolean flags and one turn variable.
23. Peterson's Algorithm is a classical solution for two processes.
24. Peterson's Algorithm uses two Boolean flags and one turn variable.
25. Peterson's Algorithm satisfies Mutual Exclusion, Progress and Bounded Waiting under classical assumptions.
26. Peterson's Algorithm is simpler than Dekker's Algorithm.
27. Test-and-Set is an atomic hardware instruction.
28. Compare-and-Swap is an atomic synchronization operation.
29. Busy Waiting is also called spinning.
30. Spinlocks use busy waiting.
31. Busy waiting consumes CPU cycles.
32. Blocking allows a process to wait without continuously using the CPU.
33. Independent processes generally do not need shared-data synchronization.
34. Cooperating processes may require synchronization.
35. Race conditions can lead to data inconsistency.
36. Atomic operations are useful for implementing synchronization mechanisms.
37. A mutex lock protects a critical section.
38. Deadlock and starvation are important concurrency problems.
39. Shared-memory communication often requires synchronization.
40. Modern implementations of classical software algorithms require suitable memory-ordering guarantees.

---

## 18. Quick Revision

| Topic | Key Point |
|---|---|
| Process Synchronization | Coordinates concurrent processes |
| Independent Process | Does not depend on other processes |
| Cooperating Process | Can affect or be affected by other processes |
| Concurrency | Overlapping execution |
| Parallelism | Simultaneous execution |
| Race Condition | Result depends on execution timing |
| Critical Section | Code accessing shared resources |
| Entry Section | Requests permission |
| Exit Section | Releases permission |
| Mutual Exclusion | Only one process in protected critical section |
| Progress | No indefinite postponement |
| Bounded Waiting | Limits waiting for entry |
| Mutex | Mutual Exclusion Lock |
| Dekker's Algorithm | Two flags and one turn variable |
| Peterson's Algorithm | Two flags and one turn variable |
| Test-and-Set | Atomic hardware instruction |
| Compare-and-Swap | Atomic compare and update |
| Busy Waiting | Repeatedly checks a condition |
| Spinlock | Lock using busy waiting |
| Starvation | Indefinite waiting |
| Deadlock | Processes wait indefinitely for one another's resources |

---


**The Dheeraj Academy | Learn Concepts. Practice Questions. Achieve Excellence.**
