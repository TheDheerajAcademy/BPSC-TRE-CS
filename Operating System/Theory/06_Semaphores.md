**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 6: Semaphores

## 6.1 Introduction to Semaphore

A **Semaphore** is a synchronization tool used in operating systems to control access to shared resources by multiple processes or threads.

It helps prevent race conditions and ensures proper coordination among concurrent processes.

A semaphore is an integer variable that is accessed only through two atomic operations:

1. `wait()` – Also called P(), down().
2. `signal()` – Also called V(), up().

**Main purposes of Semaphores:**
- Process synchronization.
- Mutual exclusion.
- Resource management.
- Preventing race conditions.
- Coordinating multiple processes.

### Example

Suppose two processes want to access a shared printer.

A semaphore can ensure that only one process uses the printer at a time.

---

## 6.2 Semaphore Operations

Two fundamental operations are used to manipulate a semaphore.

### 1. wait(S) Operation

The `wait()` operation decreases the semaphore value.

```c
wait(S)
{
    while (S <= 0)
        ; // Wait

    S--;
}
```

In a blocking semaphore implementation, the process is blocked and placed in a waiting queue instead of continuously checking the value.

### 2. signal(S) Operation

The `signal()` operation increases the semaphore value or releases a resource.

```c
signal(S)
{
    S++;
}
```

If a process is waiting on the semaphore, the operating system may wake one of the waiting processes.

**Important:** Both `wait()` and `signal()` must execute atomically. Their internal operations cannot be interrupted in a way that causes incorrect updates.

### Working of Semaphore

Suppose:

```text
S = 1
```

Process P1 executes:

```c
wait(S);
```

Now:

```text
S = 0
```

If Process P2 also executes `wait(S)`, it must wait until the resource becomes available.

When P1 finishes, it executes:

```c
signal(S);
```

Now the resource can be acquired by another process.

---

## 6.3 Types of Semaphores

There are two major types of semaphores.

### 1. Binary Semaphore

A binary semaphore can have only two logical values:

```text
0 or 1
```

It is commonly used for mutual exclusion and signaling.

**Example:**

```c
semaphore mutex = 1;
```

Only one process can enter the protected critical section at a time.

### 2. Counting Semaphore

A counting semaphore can have a non-negative integer value representing the number of available instances of a resource.

**Example:**

Suppose a system has five identical printers.

```c
semaphore printer = 5;
```

Up to five processes can acquire the printers simultaneously.

### Difference Between Binary and Counting Semaphore

| Binary Semaphore | Counting Semaphore |
|---|---|
| Has two logical values: 0 and 1. | Represents multiple resource instances. |
| Commonly used for mutual exclusion. | Commonly used for resource counting. |
| Allows one resource holder at a time when used as a lock. | Can allow multiple processes to access available resources. |
| Example: One printer. | Example: Five printers. |

---

## 6.4 Semaphore vs Mutex

A mutex is a locking mechanism used to provide mutual exclusion. A semaphore is a more general synchronization mechanism.

| Mutex | Semaphore |
|---|---|
| Primarily used for mutual exclusion. | Used for synchronization and resource management. |
| Usually has two states: locked and unlocked. | Can be binary or counting. |
| Generally has ownership. | Does not necessarily have ownership. |
| Usually unlocked by the thread that locked it. | A signal operation may be performed by another thread. |
| Used to protect critical sections. | Used to coordinate processes and control resource access. |

**Important:** A binary semaphore and a mutex may look similar, but they are not exactly the same.

---

## 6.5 Blocking and Busy-Waiting Semaphores

Semaphore implementations can handle unavailable resources in different ways.

### 1. Busy Waiting

In busy waiting, a process continuously checks whether the resource is available.

```c
while (S <= 0)
    ;
```

The process remains active and consumes CPU time while waiting.

**Advantages:**
- Useful for very short waiting periods.
- Can be efficient on some multiprocessor systems.

**Disadvantages:**
- Wastes CPU time.
- Not suitable for long waiting periods.

A lock implemented using busy waiting is commonly called a **Spinlock**.

### 2. Blocking Semaphore

In a blocking semaphore, a process is placed in a waiting queue when the resource is unavailable.

The process is suspended until another process releases the resource.

**Advantages:**
- Avoids unnecessary CPU consumption.
- Suitable for longer waiting periods.

**Disadvantages:**
- Blocking and waking up processes have overhead.

### Difference

| Busy Waiting | Blocking |
|---|---|
| Continuously checks the condition. | Sleeps until awakened. |
| Consumes CPU time. | Does not consume CPU while blocked. |
| Also called spinning. | Uses a waiting queue. |
| Suitable for short waits in suitable systems. | Suitable for longer waits. |

---

## 6.6 Classical Problems in Concurrency

Classical synchronization problems are frequently used to understand semaphores and process synchronization.

The four important problems are:

1. Producer-Consumer Problem.
2. Reader-Writer Problem.
3. Dining Philosopher Problem.
4. Sleeping Barber Problem.

---

## 6.7 Producer-Consumer Problem (Bounded Buffer Problem)

The Producer-Consumer Problem is also known as the **Bounded Buffer Problem**.

In this problem:

- Producer produces data and places it into a shared buffer.
- Consumer removes data from the shared buffer.
- Buffer has a limited capacity.
- Producer must wait when the buffer is full.
- Consumer must wait when the buffer is empty.

### Diagram

```text
       Producer
           |
           v
    +--------------+
    | Shared Buffer|
    |              |
    |  [ ][ ][ ]   |
    |              |
    +--------------+
           |
           v
        Consumer
```

### Semaphores Used

Suppose buffer size is N.

Three semaphores are used:

| Semaphore | Initial Value | Purpose |
|---|---:|---|
| mutex | 1 | Provides mutual exclusion. |
| empty | N | Counts empty buffer slots. |
| full | 0 | Counts occupied buffer slots. |

### Producer Pseudocode

```c
do
{
    produce_item();

    wait(empty);
    wait(mutex);

    insert_item();

    signal(mutex);
    signal(full);

} while (true);
```

### Consumer Pseudocode

```c
do
{
    wait(full);
    wait(mutex);

    remove_item();

    signal(mutex);
    signal(empty);

    consume_item();

} while (true);
```

### Explanation

- `empty` prevents the producer from inserting into a full buffer.
- `full` prevents the consumer from removing from an empty buffer.
- `mutex` ensures that only one process accesses the buffer at a time.

**Important Exam Points:**

- Producer increases the number of full slots.
- Consumer increases the number of empty slots.
- `mutex` is initialized to 1.
- `empty` is initialized to buffer size N.
- `full` is initialized to 0.

---

## 6.8 Reader-Writer Problem

The Reader-Writer Problem involves multiple processes accessing a shared data resource.

There are two types of processes:

1. Reader – Reads the shared data.
2. Writer – Modifies the shared data.

### Rules

- Multiple readers can read simultaneously.
- Only one writer can write at a time.
- A writer must have exclusive access.
- Readers cannot read while a writer is modifying the shared data.

### Semaphores Used

```c
semaphore mutex = 1;
semaphore rw_mutex = 1;

int read_count = 0;
```

- `mutex` protects the `read_count` variable.
- `rw_mutex` controls access to the shared data.

### Reader Pseudocode

```c
wait(mutex);

read_count++;

if (read_count == 1)
    wait(rw_mutex);

signal(mutex);

// Reading is performed here

wait(mutex);

read_count--;

if (read_count == 0)
    signal(rw_mutex);

signal(mutex);
```

### Writer Pseudocode

```c
wait(rw_mutex);

// Writing is performed here

signal(rw_mutex);
```

### Explanation

- The first reader locks the shared resource against writers.
- Other readers can read simultaneously.
- The last reader releases the shared resource.
- A writer obtains exclusive access using `rw_mutex`.

### Types of Reader-Writer Solutions

**1. Reader Preference**

- Readers are given priority.
- Multiple readers can access the data together.
- Writers may suffer starvation if readers continuously arrive.

**2. Writer Preference**

- Waiting writers are given priority over new readers.
- Prevents indefinite writer starvation.
- Readers may experience starvation in some implementations.

**3. Fair Reader-Writer Solution**

- Attempts to serve readers and writers fairly.
- Prevents indefinite starvation under suitable scheduling assumptions.

**Important Exam Point:** In the classical first Readers-Writers solution, readers may starve writers.

---

## 6.9 Dining Philosopher Problem

The Dining Philosopher Problem is a classical synchronization problem introduced by Edsger W. Dijkstra.

It demonstrates problems related to:

- Deadlock.
- Starvation.
- Resource sharing.
- Mutual exclusion.

### Problem Description

Suppose five philosophers are sitting around a circular table.

Each philosopher alternates between:

1. Thinking.
2. Eating.

There is one fork between every two adjacent philosophers.

Each philosopher needs two forks to eat.

### Diagram

```text
             P0
          F0    F1
       P4          P1

       F4          F2
          P3    P2
             F3
```

### Basic Problem

If every philosopher picks up the fork on their left simultaneously, each waits for the fork on their right.

As a result, no philosopher can continue.

This situation can cause **Deadlock**.

### Naive Pseudocode

```c
do
{
    think();

    wait(left_fork);
    wait(right_fork);

    eat();

    signal(left_fork);
    signal(right_fork);

} while (true);
```

### Solutions to Dining Philosopher Problem

**1. Allow at Most N-1 Philosophers**

Allow only four philosophers to compete for forks at a time when there are five philosophers.

This breaks the circular-wait condition.

**2. Asymmetric Solution**

- Even-numbered philosophers pick up the left fork first.
- Odd-numbered philosophers pick up the right fork first.

This prevents all philosophers from acquiring forks in the same order.

**3. Resource Hierarchy Solution**

Assign a unique number to every fork.

Every philosopher must pick up the lower-numbered fork first and then the higher-numbered fork.

This prevents circular waiting.

**4. Waiter or Arbitrator Solution**

A waiter controls access to forks and grants permission only when the required forks are available.

**Important Exam Points:**

- Five philosophers and five forks are used in the classic example.
- Each philosopher requires two forks to eat.
- The problem illustrates deadlock and starvation.
- Improper resource allocation can cause deadlock.

---

## 6.10 Sleeping Barber Problem

The Sleeping Barber Problem is another classical synchronization problem.

It describes coordination between a barber and customers in a barber shop.

### Problem Description

Suppose a barber shop contains:

- One barber.
- One barber chair.
- A limited number of waiting chairs.
- Multiple customers.

### Working

1. If there are no customers, the barber sleeps.
2. When a customer arrives, the customer wakes the barber if the barber is sleeping.
3. If the barber is busy, the customer waits if a chair is available.
4. If all waiting chairs are occupied, the customer leaves.
5. After completing a haircut, the barber serves the next waiting customer.

### Semaphores Used

```c
semaphore customers = 0;
semaphore barber = 0;
semaphore mutex = 1;

int waiting = 0;
int chairs = N;
```

| Semaphore | Initial Value | Purpose |
|---|---:|---|
| customers | 0 | Counts waiting customers. |
| barber | 0 | Indicates barber availability. |
| mutex | 1 | Protects the waiting counter. |

### Barber Pseudocode

```c
do
{
    wait(customers);

    wait(mutex);

    waiting--;

    signal(barber);

    signal(mutex);

    cut_hair();

} while (true);
```

### Customer Pseudocode

```c
wait(mutex);

if (waiting < chairs)
{
    waiting++;

    signal(customers);

    signal(mutex);

    wait(barber);

    get_haircut();
}
else
{
    signal(mutex);

    leave_shop();
}
```

### Explanation

- If there are no customers, the barber blocks on `customers`.
- A customer signals `customers` when joining the waiting queue.
- `mutex` protects the shared variable `waiting`.
- `barber` coordinates the customer's turn with the barber.

**Important Exam Point:** The Sleeping Barber Problem demonstrates synchronization between a service provider and multiple customers with limited waiting capacity.

---

## 6.11 Test-and-Set Operation

Test-and-Set is an atomic hardware instruction used to implement synchronization mechanisms.

It is commonly used to implement spinlocks and mutual exclusion.

### Definition

The Test-and-Set instruction reads the old value of a memory location and sets it to TRUE (or 1) as one indivisible operation.

### Pseudocode

```c
boolean TestAndSet(boolean *target)
{
    boolean old = *target;

    *target = true;

    return old;
}
```

### Lock Implementation

```c
boolean lock = false;

do
{
    while (TestAndSet(&lock))
        ;

    // Critical Section

    lock = false;

    // Remainder Section

} while (true);
```

### Explanation

- Initially, `lock = false`.
- The first process executes Test-and-Set and receives the old value `false`.
- It sets the lock to `true` and enters the critical section.
- Another process receives `true` and continues waiting.
- After the first process exits, it sets the lock to `false`.

### Advantages

- Provides atomic synchronization.
- Useful for implementing mutual exclusion.
- Supported by hardware instructions.

### Disadvantages

- Can cause busy waiting.
- May waste CPU time.
- Does not guarantee bounded waiting by itself.

**Important:** Test-and-Set is a hardware atomic instruction, not a semaphore itself.

---

## 6.12 Important Differences

### Semaphore vs Test-and-Set

| Semaphore | Test-and-Set |
|---|---|
| Synchronization mechanism. | Atomic hardware instruction. |
| Can be binary or counting. | Typically operates on a lock variable. |
| Can support blocking implementations. | Commonly used in busy-waiting locks. |
| Used for mutual exclusion and coordination. | Used to implement low-level mutual exclusion. |

### Mutex vs Binary Semaphore

| Mutex | Binary Semaphore |
|---|---|
| Mainly provides mutual exclusion. | Can provide mutual exclusion or signaling. |
| Usually has ownership. | Does not necessarily have ownership. |
| Locking and unlocking are ownership-based. | Wait and signal operations are used. |

### Deadlock vs Starvation

| Deadlock | Starvation |
|---|---|
| Processes wait indefinitely for resources held by one another. | A process waits indefinitely because resources or CPU time are repeatedly given to others. |
| Involves circular waiting in the classical deadlock situation. | Can occur due to unfair scheduling or resource allocation. |
| Processes may remain permanently blocked. | Other processes may continue making progress. |

---

## 6.13 Important Terms

| Term | Meaning |
|---|---|
| Semaphore | Synchronization variable used to control access to shared resources. |
| wait() | Decreases semaphore value and may block the process. |
| signal() | Increases semaphore value or releases a waiting process. |
| P() | Another name for wait(). |
| V() | Another name for signal(). |
| Binary Semaphore | Semaphore with two logical values, 0 and 1. |
| Counting Semaphore | Semaphore used to count available resource instances. |
| Mutex | Locking mechanism for mutual exclusion. |
| Busy Waiting | Continuously checking a condition. |
| Spinlock | Lock implemented using busy waiting. |
| Bounded Buffer | Shared buffer with fixed capacity. |
| Race Condition | Result depends on the timing or order of concurrent operations. |
| Deadlock | Processes wait indefinitely for resources held by one another. |
| Starvation | A process waits indefinitely because it is repeatedly denied service. |
| Test-and-Set | Atomic hardware instruction used for synchronization. |

---

## 6.14 Important Formulas and Values

### Producer-Consumer Problem

For a buffer of size N:

```text
mutex = 1
empty = N
full  = 0
```

Relationship:

\[
empty + full = N
\]

### Reader-Writer Problem

```text
mutex = 1
rw\_mutex = 1
read\_count = 0
```

### Sleeping Barber Problem

For N waiting chairs:

```text
customers = 0
barber = 0
mutex = 1
waiting = 0
chairs = N
```

---

## 6.15 Important Exam Facts

1. Semaphore was introduced by Edsger W. Dijkstra.
2. Semaphore is used for process synchronization.
3. P() is equivalent to wait().
4. V() is equivalent to signal().
5. Both wait() and signal() must be atomic.
6. Binary semaphore has two logical values: 0 and 1.
7. Counting semaphore represents multiple resource instances.
8. Mutex is primarily used for mutual exclusion.
9. Busy waiting wastes CPU cycles.
10. Spinlock uses busy waiting.
11. Blocking semaphores use waiting queues.
12. Producer-Consumer Problem is also called Bounded Buffer Problem.
13. Producer waits when the buffer is full.
14. Consumer waits when the buffer is empty.
15. In the Producer-Consumer Problem, `mutex` is initialized to 1.
16. In the Producer-Consumer Problem, `empty` is initialized to N.
17. In the Producer-Consumer Problem, `full` is initialized to 0.
18. Reader-Writer Problem allows multiple readers simultaneously.
19. A writer requires exclusive access.
20. The first Readers-Writers solution may cause writer starvation.
21. Dining Philosopher Problem was introduced by Dijkstra.
22. The classical Dining Philosopher Problem uses five philosophers.
23. Each philosopher requires two forks to eat.
24. Dining Philosopher Problem illustrates deadlock and starvation.
25. Allowing at most N-1 philosophers to compete can prevent deadlock in the classic problem.
26. Resource ordering can prevent circular wait.
27. Sleeping Barber Problem involves a barber and multiple customers.
28. The barber sleeps when there are no customers.
29. The number of waiting chairs is limited in the Sleeping Barber Problem.
30. Test-and-Set is an atomic hardware instruction.
31. Test-and-Set is commonly used to implement spinlocks.
32. Test-and-Set alone does not guarantee bounded waiting.
33. Semaphore is a synchronization mechanism, whereas Test-and-Set is a hardware instruction.
34. A semaphore can be used for both synchronization and resource counting.
35. Incorrect semaphore ordering can lead to deadlock.

---

## 6.16 Quick Revision

| Topic | Key Point |
|---|---|
| Semaphore | Synchronization mechanism. |
| wait() | P(), down operation. |
| signal() | V(), up operation. |
| Binary Semaphore | Logical values 0 and 1. |
| Counting Semaphore | Counts available resources. |
| Mutex | Mutual exclusion. |
| Busy Waiting | Repeatedly checks a condition. |
| Spinlock | Busy-waiting lock. |
| Producer-Consumer | Bounded buffer problem. |
| Reader-Writer | Multiple readers, exclusive writer. |
| Dining Philosopher | Deadlock and starvation. |
| Sleeping Barber | Coordination of barber and customers. |
| Test-and-Set | Atomic hardware instruction. |

### Most Important Initial Values

| Problem | Semaphore | Initial Value |
|---|---|---:|
| Producer-Consumer | mutex | 1 |
| Producer-Consumer | empty | N |
| Producer-Consumer | full | 0 |
| Reader-Writer | mutex | 1 |
| Reader-Writer | rw_mutex | 1 |
| Sleeping Barber | customers | 0 |
| Sleeping Barber | barber | 0 |
| Sleeping Barber | mutex | 1 |

---

## Conclusion

Semaphores are essential synchronization tools in operating systems. They help coordinate concurrent processes, protect shared resources and prevent race conditions.

The Producer-Consumer, Reader-Writer, Dining Philosopher and Sleeping Barber problems are especially important for understanding synchronization in operating systems.

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Success.**
