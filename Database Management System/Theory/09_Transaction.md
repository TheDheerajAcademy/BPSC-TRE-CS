**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter 9: Transaction

## 1. Introduction to Transaction

A **Transaction** is a logical unit of work performed on a database. It consists of one or more database operations such as reading, inserting, updating or deleting data.

A transaction must be completed entirely or not executed at all.

**Example: Bank Account Transfer**

Suppose ₹1,000 is transferred from Account A to Account B.

Initial balance:

- Account A = ₹5,000
- Account B = ₹3,000

Operations:

1. Read balance of Account A.
2. Subtract ₹1,000 from Account A.
3. Write the updated balance of Account A.
4. Read balance of Account B.
5. Add ₹1,000 to Account B.
6. Write the updated balance of Account B.

Final balance:

- Account A = ₹4,000
- Account B = ₹4,000

If the system fails after deducting money from Account A but before adding it to Account B, the database becomes inconsistent.

Therefore, both operations must be treated as a single transaction.

### Transaction Operations

| Operation | Meaning |
|---|---|
| READ(X) | Reads data item X from the database |
| WRITE(X) | Writes or updates data item X |
| COMMIT | Permanently saves transaction changes |
| ROLLBACK | Cancels transaction changes and restores the previous state |

### Basic Transaction Structure

```text
BEGIN TRANSACTION

    READ(A)
    A = A - 1000
    WRITE(A)

    READ(B)
    B = B + 1000
    WRITE(B)

COMMIT
```

If an error occurs:

```text
ROLLBACK
```

---

## 2. ACID Properties

ACID properties ensure the reliability and correctness of database transactions.

ACID stands for:

- Atomicity
- Consistency
- Isolation
- Durability

### 2.1 Atomicity

Atomicity means **all operations of a transaction are performed or none of them are performed**.

It follows the principle of "All or Nothing".

Example:

In a bank transfer, if money is deducted from Account A but cannot be credited to Account B, the deduction must be rolled back.

**Important Points:**

- Ensures complete execution of a transaction.
- Prevents partial updates.
- Maintained using recovery mechanisms such as logs and rollback.

### 2.2 Consistency

Consistency means a transaction must take the database from one valid state to another valid state.

All integrity constraints must remain satisfied.

Example:

If Account A has ₹5,000 and Account B has ₹3,000, transferring ₹1,000 should maintain the total balance.

Before transaction:

Total = ₹5,000 + ₹3,000 = ₹8,000

After transaction:

Total = ₹4,000 + ₹4,000 = ₹8,000

The total balance remains unchanged.

### 2.3 Isolation

Isolation means concurrent transactions should not interfere with each other.

Each transaction should behave as if it is executing independently.

Example:

Two users simultaneously try to withdraw money from the same bank account. Proper isolation prevents incorrect results caused by interference between their transactions.

**Important Points:**

- Deals with concurrent transactions.
- Prevents interference between transactions.
- Achieved through concurrency control techniques.

### 2.4 Durability

Durability means once a transaction is committed, its changes remain permanent even if a system failure occurs.

Example:

After a successful bank transfer, the updated balances must remain saved even if the server crashes.

**Important Points:**

- Committed changes are permanent.
- Uses stable storage and recovery mechanisms.
- Protects committed data against system failures.

### ACID Properties Summary

| Property | Meaning | Main Purpose |
|---|---|---|
| Atomicity | All or Nothing | Prevents partial execution |
| Consistency | Valid state to valid state | Maintains database correctness |
| Isolation | Independent execution | Prevents transaction interference |
| Durability | Permanent changes after commit | Protects committed data |

**Exam Trick:**

- Atomicity → All or Nothing
- Consistency → Integrity constraints
- Isolation → Concurrent execution
- Durability → Permanent storage

---

## 3. Transaction States

A transaction passes through different states during its execution.

### Main Transaction States

1. Active
2. Partially Committed
3. Committed
4. Failed
5. Aborted
6. Terminated

### Transaction State Diagram

```text
             Start
               |
               v
            ACTIVE
               |
               v
       PARTIALLY COMMITTED
               |
               v
          COMMITTED
               |
               v
          TERMINATED


ACTIVE ----------------> FAILED
  |                        |
  |                        v
  |                     ABORTED
  |                        |
  |                 +------+------+
  |                 |             |
  |                 v             v
  |              RESTART       TERMINATED
  |
  +------> FAILED
```

### Explanation of Transaction States

| State | Explanation |
|---|---|
| Active | Transaction is currently executing |
| Partially Committed | Final statement has been executed, but changes are not yet guaranteed to be permanently recorded |
| Committed | Transaction has completed successfully and its changes are permanent |
| Failed | Transaction cannot proceed because of an error or system failure |
| Aborted | Transaction has been rolled back and database changes have been undone |
| Terminated | Transaction has finished and leaves the system |

### Important Differences

**Active vs Partially Committed**

- Active: Transaction is still executing its operations.
- Partially Committed: Last operation has been executed, but commit is not yet fully secured.

**Failed vs Aborted**

- Failed: Transaction cannot continue.
- Aborted: Transaction has been rolled back.

**Committed vs Terminated**

- Committed: Transaction has successfully completed.
- Terminated: Transaction has left the system after completion or abort.

---

## 4. Schedule

A **Schedule** is the chronological order in which operations of multiple transactions are executed.

A schedule must preserve the order of operations within each individual transaction.

Suppose there are two transactions:

Transaction T1:

```text
READ(A)
WRITE(A)
```

Transaction T2:

```text
READ(B)
WRITE(B)
```

A possible schedule is:

```text
S1:

T1: READ(A)
T2: READ(B)
T1: WRITE(A)
T2: WRITE(B)
```

### Types of Schedule

1. Serial Schedule
2. Non-Serial Schedule
3. Serializable Schedule
4. Non-Serializable Schedule

---

## 5. Serial Schedule

A **Serial Schedule** is a schedule in which one transaction completes entirely before another transaction starts.

There is no interleaving of operations.

Example:

```text
T1              T2
-----------------------
READ(A)
WRITE(A)
COMMIT
                READ(B)
                WRITE(B)
                COMMIT
```

Here, T1 completes before T2 starts.

### Characteristics

- Transactions execute one after another.
- No interleaving of operations.
- Easy to maintain consistency.
- No concurrency between transactions.
- May reduce system throughput.

### Types of Serial Schedules

For two transactions T1 and T2:

1. T1 followed by T2.
2. T2 followed by T1.

Number of possible serial schedules for n transactions = n!

Example:

For 3 transactions:

3! = 3 × 2 × 1 = 6 serial schedules.

---

## 6. Non-Serial Schedule

A **Non-Serial Schedule** is a schedule in which operations of different transactions are interleaved.

Example:

```text
T1              T2
-----------------------
READ(A)
                READ(B)
WRITE(A)
                WRITE(B)
COMMIT
                COMMIT
```

### Characteristics

- Operations of multiple transactions are interleaved.
- Supports concurrent execution.
- Improves CPU and resource utilization.
- Can improve throughput.
- May cause concurrency problems.

**Important:** Every serial schedule is serializable, but every non-serial schedule is not necessarily serializable.

---

## 7. Serializability

Serializability is a correctness criterion used to determine whether a concurrent schedule produces the same result as some serial schedule.

A schedule is **Serializable** if its effect is equivalent to a serial execution of the same transactions.

### Types of Serializability

1. Conflict Serializability
2. View Serializability

---

## 8. Conflict Serializability

Conflict serializability determines whether a schedule can be transformed into a serial schedule by swapping non-conflicting operations.

### 8.1 Conflicting Operations

Two operations are said to conflict if all the following conditions are satisfied:

1. They belong to different transactions.
2. They operate on the same data item.
3. At least one operation is a WRITE operation.

### Types of Conflicting Operations

| Operation 1 | Operation 2 | Conflict? |
|---|---|---|
| READ(A) | READ(A) | No |
| READ(A) | WRITE(A) | Yes |
| WRITE(A) | READ(A) | Yes |
| WRITE(A) | WRITE(A) | Yes |
| READ(A) | WRITE(B) | No |
| WRITE(A) | READ(B) | No |

**Important:**

- Read-Read → No conflict.
- Read-Write → Conflict.
- Write-Read → Conflict.
- Write-Write → Conflict.

### 8.2 Conflict Equivalent Schedules

Two schedules are conflict equivalent if:

1. They contain the same operations.
2. The order of every pair of conflicting operations is the same in both schedules.

### 8.3 Conflict Serializable Schedule

A schedule is conflict serializable if it is conflict equivalent to a serial schedule.

### Example

Consider the following schedule:

```text
S1:

T1: READ(A)
T1: WRITE(A)
T2: READ(A)
T2: WRITE(A)
```

The order of conflicting operations is:

```text
T1 operations before T2 operations
```

Therefore, the schedule is equivalent to the serial order:

```text
T1 → T2
```

Hence, S1 is conflict serializable.

---

## 9. Precedence Graph (Serialization Graph)

A **Precedence Graph** is a directed graph used to test conflict serializability.

It is also called a Serialization Graph.

### Components

- Each transaction is represented by a node.
- A directed edge Ti → Tj represents a conflict in which an operation of Ti occurs before a conflicting operation of Tj.

### Rules for Drawing a Precedence Graph

1. Create one node for each transaction.
2. Identify conflicting operations.
3. Check their execution order.
4. If an operation of Ti occurs before a conflicting operation of Tj, draw an edge Ti → Tj.
5. Check whether the graph contains a cycle.

### Important Rule

| Precedence Graph | Result |
|---|---|
| Acyclic graph | Conflict Serializable |
| Cyclic graph | Not Conflict Serializable |

### Example 1: Acyclic Graph

Consider:

```text
S1:

T1: READ(A)
T2: WRITE(A)
T1: WRITE(B)
T2: READ(B)
```

Conflicts:

- T1 READ(A) occurs before T2 WRITE(A).
- T1 WRITE(B) occurs before T2 READ(B).

Edges:

```text
T1 → T2
```

Graph:

```text
T1 --------> T2
```

There is no cycle.

Therefore, the schedule is conflict serializable.

Equivalent serial order:

```text
T1 → T2
```

### Example 2: Cyclic Graph

Consider:

```text
S2:

T1: READ(A)
T2: WRITE(A)
T2: READ(B)
T1: WRITE(B)
```

Conflicts:

- T1 READ(A) before T2 WRITE(A) gives T1 → T2.
- T2 READ(B) before T1 WRITE(B) gives T2 → T1.

Graph:

```text
       T1
      /  \
     v    ^
     T2 ---
```

The graph contains a cycle:

```text
T1 → T2 → T1
```

Therefore, the schedule is not conflict serializable.

### Topological Ordering

Topological ordering is a linear ordering of vertices in a directed acyclic graph (DAG).

It can be used to find an equivalent serial order.

**Important Facts:**

- Topological ordering is possible only for a DAG.
- A graph containing a cycle has no topological ordering.
- A conflict-serializable schedule may have more than one equivalent serial order.

---

## 10. View Serializability

View serializability is another method of testing schedule correctness.

A schedule is **View Serializable** if it is view equivalent to a serial schedule.

### Conditions for View Equivalence

Two schedules are view equivalent if all three conditions are satisfied:

**Condition 1: Initial Read**

If a transaction reads the initial value of a data item in one schedule, it must read the initial value of that item in the other schedule as well.

**Condition 2: Read-From Relationship**

If transaction Ti reads a value of data item X written by transaction Tj in one schedule, it must read the value of X written by the same transaction Tj in the other schedule.

**Condition 3: Final Write**

The transaction that performs the final write on a data item must be the same in both schedules.

### Example

Suppose:

```text
T1: WRITE(A)
T2: WRITE(A)
T3: WRITE(A)
```

If T3 performs the final write on A in one schedule, it must also perform the final write on A in the other schedule for view equivalence.

### Conflict Serializability vs View Serializability

| Conflict Serializability | View Serializability |
|---|---|
| Based on conflicting operations | Based on read and write relationships |
| Uses precedence graph | Uses view-equivalence conditions |
| Easier to test | More difficult to test |
| Every conflict-serializable schedule is view serializable | Not every view-serializable schedule is conflict serializable |
| Blind writes may cause a schedule to be view serializable but not conflict serializable | Can allow certain schedules containing blind writes |

### Relationship

```text
Conflict Serializable
          |
          v
   View Serializable
```

**Important:** Every conflict-serializable schedule is view serializable, but the reverse is not always true.

---

## 11. Blind Write

A **Blind Write** occurs when a transaction writes a data item without reading its previous value.

Example:

```text
T1: WRITE(A)
T2: WRITE(A)
```

Neither transaction reads A before writing it.

### Important Points

- Blind writes are important in view serializability.
- A schedule may be view serializable but not conflict serializable because of blind writes.

### Example: View Serializable but Not Conflict Serializable

```text
S:

T1: WRITE(A)
T2: WRITE(A)
T1: WRITE(A)
```

Conflicts produce:

- First T1 WRITE(A) before T2 WRITE(A): T1 → T2.
- T2 WRITE(A) before final T1 WRITE(A): T2 → T1.

The precedence graph contains a cycle.

Therefore, it is not conflict serializable.

However, it is view equivalent to the serial schedule:

```text
T2 → T1
```

Both schedules have:

- No reads.
- The same final writer: T1.

Therefore, it is view serializable.

---

## 12. Recoverability of Schedules

Recoverability deals with the safe execution of transactions when one transaction reads data written by another transaction.

Suppose transaction T2 reads a data item written by T1.

If T1 fails, T2 may also need to be rolled back.

### Types of Schedules Based on Recoverability

1. Recoverable Schedule
2. Non-Recoverable Schedule
3. Cascadeless Schedule
4. Strict Schedule

### 12.1 Recoverable Schedule

A schedule is recoverable if a transaction commits only after the transaction from which it has read data has committed.

Example:

```text
T1              T2
-----------------------
WRITE(A)
                READ(A)
COMMIT
                COMMIT
```

T2 reads data written by T1.

T1 commits before T2 commits.

Therefore, the schedule is recoverable.

**Rule:**

If Tj reads a value written by Ti, then:

```text
COMMIT(Ti) must occur before COMMIT(Tj)
```

### 12.2 Non-Recoverable Schedule

A schedule is non-recoverable if a transaction commits before the transaction whose uncommitted data it has read.

Example:

```text
T1              T2
-----------------------
WRITE(A)
                READ(A)
                COMMIT
ABORT
```

Here:

- T1 writes A.
- T2 reads the uncommitted value of A.
- T2 commits.
- T1 aborts.

T2 has already committed using invalid data.

Therefore, the schedule is non-recoverable.

**Important:** A non-recoverable schedule can lead to an inconsistent database.

---

## 13. Cascadeless Schedule

A schedule is cascadeless if a transaction can read a data item only after the transaction that last wrote that item has committed.

In simple words, a transaction must not read uncommitted data written by another transaction.

Example:

```text
T1              T2
-----------------------
WRITE(A)
COMMIT
                READ(A)
                COMMIT
```

T2 reads A only after T1 commits.

Therefore, the schedule is cascadeless.

### Advantages

- Prevents cascading rollbacks.
- Reduces recovery complexity.
- Avoids reading uncommitted data.

### Cascading Rollback

Cascading rollback occurs when the failure of one transaction forces other dependent transactions to roll back.

Example:

```text
T1: WRITE(A)
T2: READ(A)
T3: READ(A) through T2's update
T1: ABORT
```

If T1 aborts, T2 and possibly T3 must also roll back.

This chain of rollbacks is called cascading rollback.

---

## 14. Strict Schedule

A schedule is strict if a transaction cannot read or write a data item until the transaction that last wrote that item has committed or aborted.

In other words, no transaction can read or overwrite an uncommitted value written by another transaction.

Example:

```text
T1              T2
-----------------------
WRITE(A)
COMMIT
                READ(A)
                WRITE(A)
                COMMIT
```

T2 accesses A only after T1 commits.

Therefore, the schedule is strict.

### Advantages

- Prevents dirty reads.
- Prevents dirty writes.
- Simplifies recovery.
- Avoids cascading rollback.

### Recoverable vs Cascadeless vs Strict

| Feature | Recoverable | Cascadeless | Strict |
|---|---|---|---|
| Reads uncommitted data | Allowed | Not allowed | Not allowed |
| Writes over uncommitted data | May be allowed | May be allowed | Not allowed |
| Cascading rollback | Possible | Prevented | Prevented |
| Recovery | More complex | Easier | Easiest |

### Relationship Between Schedules

```text
Strict
   |
   v
Cascadeless
   |
   v
Recoverable
```

**Important Exam Fact:**

- Every strict schedule is cascadeless.
- Every cascadeless schedule is recoverable.
- Every recoverable schedule is not necessarily cascadeless.
- Every cascadeless schedule is not necessarily strict.

---

## 15. Deadlock

A **Deadlock** is a situation in which two or more transactions wait indefinitely for resources held by each other.

### Example

Suppose:

- T1 holds a lock on data item A and waits for B.
- T2 holds a lock on data item B and waits for A.

Neither transaction can proceed.

```text
T1 holds A
T1 waits for B

T2 holds B
T2 waits for A
```

Graphical representation:

```text
       T1
      /  ^
 waits    | holds
    /     |
   v      |
   B <--- T2
```

The transactions are waiting for each other.

This situation is called Deadlock.

### Real-Life Example

Two people are holding one resource each:

- Person A holds a pen and needs a notebook.
- Person B holds a notebook and needs a pen.

Neither can continue until the other releases the resource.

This is similar to deadlock in DBMS.

### Necessary Conditions for Deadlock

Four conditions must hold simultaneously for a deadlock to occur.

These are known as Coffman Conditions.

**1. Mutual Exclusion**

At least one resource must be held in a non-shareable mode.

**2. Hold and Wait**

A transaction holds one resource while waiting for another resource.

**3. No Preemption**

Resources cannot be forcibly taken away from a transaction. They must be released voluntarily.

**4. Circular Wait**

A circular chain of transactions exists, where each transaction waits for a resource held by the next transaction.

### Deadlock Conditions Summary

| Condition | Meaning |
|---|---|
| Mutual Exclusion | Resource is non-shareable |
| Hold and Wait | Holds one resource and waits for another |
| No Preemption | Resource cannot be forcibly taken |
| Circular Wait | Circular chain of waiting transactions |

**Important:** All four conditions must hold simultaneously for deadlock to occur.

### Deadlock Handling Methods

1. Deadlock Prevention
2. Deadlock Avoidance
3. Deadlock Detection and Recovery
4. Deadlock Ignorance

**Note:** Detailed deadlock prevention, detection, recovery, Wait-Die and Wound-Wait schemes are covered in Chapter 10.

---

## 16. Difference Between Serializability and Recoverability

| Serializability | Recoverability |
|---|---|
| Ensures correctness of concurrent execution | Ensures safe transaction commitment |
| Deals with equivalence to serial execution | Deals with dependencies between transactions |
| Focuses on conflicting operations or read/write relationships | Focuses on commit order |
| Includes conflict and view serializability | Includes recoverable, cascadeless and strict schedules |

---

## 17. Important Formulas and Rules

### 1. Number of Serial Schedules

For n transactions:

```text
Number of Serial Schedules = n!
```

Example:

For 4 transactions:

4! = 4 × 3 × 2 × 1 = 24

### 2. Conflict Rule

```text
Same Data Item + Different Transactions
+ At Least One WRITE = Conflict
```

### 3. Conflict Serializability

```text
Acyclic Precedence Graph
= Conflict Serializable
```

```text
Cyclic Precedence Graph
= Not Conflict Serializable
```

### 4. Recoverability Rule

```text
If Tj reads data written by Ti:

COMMIT(Ti) must occur before COMMIT(Tj)
```

### 5. Schedule Relationship

```text
Strict ⊂ Cascadeless ⊂ Recoverable
```

---

## 18. Important Differences for BPSC TRE 4.0

### Serial vs Non-Serial Schedule

| Serial Schedule | Non-Serial Schedule |
|---|---|
| No interleaving | Interleaving exists |
| Transactions execute sequentially | Transactions execute concurrently |
| Simple and safe | May cause concurrency problems |
| Lower concurrency | Higher concurrency |

### Conflict vs View Serializability

| Conflict | View |
|---|---|
| Based on conflicts | Based on view equivalence |
| Precedence graph is used | Three view-equivalence conditions are used |
| Easier to test | More difficult to test |
| Cannot allow a cyclic precedence graph | Can allow certain cyclic conflict graphs |

### Recoverable vs Non-Recoverable

| Recoverable | Non-Recoverable |
|---|---|
| Safe commit order | Unsafe commit order |
| Dependent transaction commits later | Dependent transaction may commit earlier |
| Recovery is possible without violating commit dependencies | May become impossible to recover correctly |

### Cascadeless vs Strict

| Cascadeless | Strict |
|---|---|
| Prevents reading uncommitted data | Prevents reading and writing uncommitted data |
| Dirty writes may occur | Dirty writes are prevented |
| Stronger than recoverable | Stronger than cascadeless |

---

## 19. Important One-Liners for BPSC TRE 4.0

1. A transaction is a logical unit of database operations.
2. ACID stands for Atomicity, Consistency, Isolation and Durability.
3. Atomicity follows the All-or-Nothing principle.
4. Consistency maintains database integrity constraints.
5. Isolation prevents interference between concurrent transactions.
6. Durability ensures permanent changes after commit.
7. READ(X) reads a data item X.
8. WRITE(X) updates a data item X.
9. COMMIT permanently saves transaction changes.
10. ROLLBACK undoes transaction changes.
11. A transaction begins in the Active state.
12. Partially Committed means the final statement has executed.
13. Committed means the transaction has successfully completed.
14. Failed means the transaction cannot proceed.
15. Aborted means the transaction has been rolled back.
16. A schedule is an ordered sequence of transaction operations.
17. A serial schedule has no interleaving.
18. A non-serial schedule contains interleaved operations.
19. Every serial schedule is conflict serializable.
20. A non-serial schedule may or may not be serializable.
21. Serializability ensures correctness of concurrent execution.
22. Conflict serializability is tested using a precedence graph.
23. A precedence graph is also called a serialization graph.
24. Each transaction is represented by a node.
25. A directed edge represents an ordering dependency.
26. An acyclic precedence graph indicates conflict serializability.
27. A cyclic precedence graph indicates non-conflict-serializability.
28. Topological sorting is possible only for a DAG.
29. READ-READ operations do not conflict.
30. READ-WRITE operations conflict on the same data item.
31. WRITE-READ operations conflict on the same data item.
32. WRITE-WRITE operations conflict on the same data item.
33. Operations on different data items do not conflict.
34. View serializability is based on view equivalence.
35. View equivalence has three conditions.
36. Initial reads must remain the same in view-equivalent schedules.
37. Read-from relationships must remain the same.
38. The final writer must remain the same.
39. Blind write means writing without reading the previous value.
40. Every conflict-serializable schedule is view serializable.
41. Every view-serializable schedule is not necessarily conflict serializable.
42. A recoverable schedule follows safe commit ordering.
43. A transaction must not commit before the transaction whose data it has read.
44. A non-recoverable schedule may commit using uncommitted data.
45. Cascadeless schedules prevent cascading rollback.
46. Strict schedules prevent dirty reads and dirty writes.
47. Every strict schedule is cascadeless.
48. Every cascadeless schedule is recoverable.
49. Every recoverable schedule is not necessarily cascadeless.
50. Deadlock occurs when transactions wait indefinitely for each other.
51. Deadlock has four necessary conditions.
52. Mutual Exclusion is one of the Coffman conditions.
53. Hold and Wait is one of the Coffman conditions.
54. No Preemption is one of the Coffman conditions.
55. Circular Wait is one of the Coffman conditions.
56. All four Coffman conditions must hold simultaneously for deadlock.
57. A serial schedule is easy to recover and analyze.
58. Non-serial schedules improve concurrency.
59. Strict schedules simplify database recovery.
60. The number of possible serial schedules for n transactions is n!.

---

## 20. Quick Revision

| Topic | Key Point |
|---|---|
| Transaction | Logical unit of work |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Atomicity | All or Nothing |
| Consistency | Valid state to valid state |
| Isolation | Independent execution |
| Durability | Permanent after commit |
| Active | Transaction is executing |
| Partially Committed | Last statement executed |
| Committed | Successfully completed |
| Failed | Cannot proceed |
| Aborted | Rolled back |
| Serial Schedule | No interleaving |
| Non-Serial Schedule | Interleaving |
| Serializability | Equivalent to serial execution |
| Conflict Serializability | Tested using precedence graph |
| Acyclic Graph | Conflict serializable |
| Cyclic Graph | Not conflict serializable |
| View Serializability | Based on view equivalence |
| Blind Write | Write without reading |
| Recoverable | Safe commit order |
| Cascadeless | No reading uncommitted data |
| Strict | No reading or writing uncommitted data |
| Deadlock | Transactions wait indefinitely |
| Coffman Conditions | Four necessary conditions |

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
