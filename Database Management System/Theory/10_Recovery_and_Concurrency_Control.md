**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter 10: Recovery & Concurrency Control

## 1. Introduction

A Database Management System (DBMS) must ensure that database transactions execute correctly, even when multiple users access the database simultaneously or unexpected failures occur.

Two important concepts are:

1. **Concurrency Control:** Manages simultaneous execution of multiple transactions.
2. **Database Recovery:** Restores the database to a consistent state after a failure.

### Why Are They Required?

- To maintain database consistency.
- To prevent incorrect updates.
- To handle concurrent transactions.
- To avoid lost updates and dirty reads.
- To recover data after system crashes.
- To maintain ACID properties.

### Concurrency Control vs Recovery

| Concurrency Control | Database Recovery |
|---|---|
| Manages concurrent transactions | Handles failures |
| Prevents conflicting operations | Restores database consistency |
| Uses locks, timestamps and validation | Uses logs and shadow paging |
| Maintains isolation | Supports atomicity and durability |

---

# PART A: DATABASE RECOVERY

## 2. Database Failure

A database failure occurs when a transaction or system cannot complete its operations successfully.

### Types of Database Failures

**1. Transaction Failure**

A transaction fails before completion.

Possible reasons:

- Logical errors.
- Invalid input.
- Constraint violation.
- Deadlock.
- Explicit rollback.

**2. System Crash**

The system stops working because of hardware or software failure.

Examples:

- Power failure.
- Operating system crash.
- CPU failure.

Main memory contents are generally lost, but data stored on non-volatile storage may remain available.

**3. Disk Failure**

A storage device fails or becomes damaged.

Examples:

- Hard disk crash.
- Storage corruption.
- Physical damage.

This can result in loss of database files.

**4. Communication Failure**

Communication between distributed database components fails.

Examples:

- Network disconnection.
- Message loss.
- Communication timeout.

### Failure Types Summary

| Failure | Description |
|---|---|
| Transaction Failure | Individual transaction fails |
| System Crash | System stops working |
| Disk Failure | Secondary storage becomes unavailable or damaged |
| Communication Failure | Network communication fails |

---

## 3. Database Recovery

Database Recovery is the process of restoring a database to a consistent state after a failure.

The main objectives are:

- Undo incomplete transactions.
- Redo committed transactions when required.
- Maintain atomicity and durability.
- Prevent permanent loss of committed data.

### Recovery Operations

**UNDO**

UNDO reverses the changes made by a transaction.

It is generally required for transactions that did not commit before failure.

**REDO**

REDO reapplies the changes made by a transaction.

It is required when committed changes were not yet safely reflected in the database at the time of failure.

### UNDO vs REDO

| UNDO | REDO |
|---|---|
| Reverses changes | Reapplies changes |
| Removes effects of incomplete transactions | Restores effects of committed transactions |
| Uses old values | Uses new values |
| Commonly associated with uncommitted transactions | Commonly associated with committed transactions |

**Example:**

Suppose a transaction changes A from 100 to 200.

```text
Old Value = 100
New Value = 200
```

UNDO:

```text
A = 100
```

REDO:

```text
A = 200
```

---

## 4. Log-Based Recovery

Log-Based Recovery is a database recovery technique in which information about transaction operations is recorded in a log file.

A log is maintained on stable storage so that the database can be recovered after a failure.

### What is a Log?

A log is a sequence of records containing information about transaction operations.

Common log records:

| Log Record | Meaning |
|---|---|
| `<T1, START>` | Transaction T1 starts |
| `<T1, A, 100, 200>` | T1 changes A from 100 to 200 |
| `<T1, COMMIT>` | T1 commits |
| `<T1, ABORT>` | T1 aborts |

### Example

Suppose transaction T1 changes A from 100 to 200.

Log:

```text
<T1, START>
<T1, A, 100, 200>
<T1, COMMIT>
```

Here:

- 100 is the old value.
- 200 is the new value.

If T1 has not committed before a crash, the old value can be restored using UNDO.

If T1 has committed but its updated value was not written to the database, REDO can apply the new value.

### Types of Log-Based Recovery

1. Deferred Database Modification.
2. Immediate Database Modification.

---

## 5. Deferred Database Modification

Deferred Database Modification is a recovery technique in which actual database updates are postponed until the transaction commits.

The changes are first recorded in the log.

After successful commit, the updates are applied to the database.

It is also called the **NO-UNDO/REDO technique** in its traditional form.

### Example

Initial value:

```text
A = 100
```

Transaction T1:

```text
A = A + 50
```

Log:

```text
<T1, START>
<T1, A, 150>
<T1, COMMIT>
```

The database is updated only after the commit.

### Recovery Rules

| Transaction Status at Crash | Action |
|---|---|
| Not committed | No database UNDO is required |
| Committed | REDO if the update has not been applied |

### Characteristics

- Database changes are deferred until commit.
- Log records contain new values.
- UNDO is not required for uncommitted transactions.
- REDO may be required for committed transactions.

---

## 6. Immediate Database Modification

Immediate Database Modification allows database updates to be written before the transaction commits.

The log records both old and new values.

It is traditionally called the **UNDO/REDO technique**.

### Example

Initial value:

```text
A = 100
```

Transaction T1:

```text
A = A + 50
```

Log:

```text
<T1, START>
<T1, A, 100, 150>
<T1, COMMIT>
```

The database may be updated before the commit operation.

### Recovery Rules

| Transaction Status at Crash | Action |
|---|---|
| Not committed | UNDO |
| Committed | REDO if necessary |

### Characteristics

- Database updates can occur before commit.
- Log records contain old and new values.
- UNDO may be required.
- REDO may also be required.

### Deferred vs Immediate Modification

| Deferred Modification | Immediate Modification |
|---|---|
| Updates are postponed until commit | Updates may occur before commit |
| Uses new values in the traditional log format | Uses old and new values |
| NO-UNDO/REDO | UNDO/REDO |
| Uncommitted updates are not applied to the database | Uncommitted updates may already be applied |

---

## 7. Write-Ahead Logging (WAL)

Write-Ahead Logging is a rule that ensures log records are safely stored before corresponding database changes are written to disk.

### WAL Rules

**Rule 1: Before Writing a Data Item**

The log record describing the update must be written to stable storage before the modified database page is written to disk.

**Rule 2: Before Commit**

All log records belonging to a transaction, including its commit record, must be safely stored before the transaction is reported as committed.

### Importance

- Supports UNDO and REDO.
- Helps recover data after a crash.
- Protects committed transactions.
- Maintains database consistency.

**Exam Point:** The log must reach stable storage before the corresponding modified database page is written to disk.

---

## 8. Checkpoint

A Checkpoint is a recovery mechanism that reduces the amount of work required during database recovery.

At a checkpoint, the DBMS records a known recovery point in the log and performs the required checkpoint actions.

### Importance

- Reduces recovery time.
- Avoids scanning the entire log from the beginning in many recovery systems.
- Helps identify transactions active at the checkpoint.
- Improves recovery efficiency.

### Example

```text
<T1, START>
<T1, A, 100, 200>
<T1, COMMIT>

<CHECKPOINT>

<T2, START>
<T2, B, 300, 400>
```

If a crash occurs later, the recovery system can use checkpoint information to reduce the amount of log processing.

**Important:** Exact checkpoint behavior depends on the recovery algorithm and DBMS implementation.

---

## 9. Shadow Paging

Shadow Paging is a database recovery technique that maintains two page tables:

1. Shadow Page Table.
2. Current Page Table.

The shadow page table points to the original database pages, while the current page table is modified during transaction execution.

### Working of Shadow Paging

1. Initially, both page tables point to the same database pages.
2. A transaction starts.
3. The shadow page table remains unchanged.
4. Updates are made to new copies of modified pages.
5. The current page table is updated to point to the modified pages.
6. At commit, the current page table is made the new database page table.
7. If a failure occurs before commit, the current page table is discarded and the shadow page table is used.

### Diagram

```text
             Database
                |
        +-------+-------+
        |               |
        v               v
  Shadow Page       Current Page
     Table              Table
        |                 |
        v                 v
  Original Pages     Modified Pages
        |                 |
        |                 |
        +---- COMMIT -----+
                 |
                 v
       Current Table becomes
        the new Page Table
```

### Advantages

- No traditional UNDO operation is required for uncommitted changes.
- No traditional REDO operation is required after a crash.
- Recovery can be fast.
- Original pages remain protected until commit.

### Disadvantages

- Page copying creates overhead.
- Fragmentation may occur.
- Garbage collection is required.
- Less suitable for some large and highly concurrent databases.
- Managing page tables can be expensive.

### Shadow Paging vs Log-Based Recovery

| Shadow Paging | Log-Based Recovery |
|---|---|
| Uses shadow and current page tables | Uses transaction logs |
| Uses copy-on-write pages | Records old and/or new values |
| Does not require traditional UNDO/REDO recovery | May require UNDO and REDO |
| Can provide fast recovery | Recovery depends on log processing |
| Page management overhead | Log management overhead |

---

# PART B: CONCURRENCY CONTROL

## 10. Concurrency Control

Concurrency Control is the process of managing the simultaneous execution of multiple transactions without violating database consistency.

### Why Is Concurrency Control Required?

Without proper concurrency control, the following problems may occur:

1. Lost Update Problem.
2. Dirty Read Problem.
3. Unrepeatable Read Problem.
4. Incorrect Summary Problem.

### 10.1 Lost Update Problem

Lost Update occurs when two transactions update the same data item and one transaction overwrites the update made by the other.

Example:

Initial balance:

```text
A = 1000
```

Two transactions:

```text
T1: Add 500
T2: Subtract 200
```

Possible execution:

| Step | T1 | T2 |
|---|---|---|
| 1 | READ(A = 1000) | |
| 2 | | READ(A = 1000) |
| 3 | A = 1500 | |
| 4 | | A = 800 |
| 5 | WRITE(A = 1500) | |
| 6 | | WRITE(A = 800) |

Final value:

```text
A = 800
```

T1's update is lost.

Correct value should be:

```text
A = 1300
```

### 10.2 Dirty Read Problem

Dirty Read occurs when a transaction reads data written by another transaction that has not yet committed.

Example:

```text
T1: WRITE(A = 500)
T2: READ(A = 500)
T1: ABORT
```

T2 has read an uncommitted value.

This is called a Dirty Read.

### 10.3 Unrepeatable Read Problem

An Unrepeatable Read occurs when a transaction reads the same data item twice and gets different values because another transaction modified and committed that data in between.

Example:

```text
T1: READ(A = 100)
T2: WRITE(A = 200)
T2: COMMIT
T1: READ(A = 200)
```

T1 reads A twice but gets different values.

### 10.4 Incorrect Summary Problem

This problem occurs when one transaction calculates an aggregate value while another transaction updates some of the data items included in that calculation.

Example:

Suppose T1 calculates the total balance of two accounts.

```text
A = 1000
B = 2000
```

T1 reads A before T2 transfers money from A to B, and reads B after the transfer.

T1 may calculate a total using values from different stages of the transfer.

This can produce an incorrect summary.

### Concurrency Problems Summary

| Problem | Meaning |
|---|---|
| Lost Update | One transaction overwrites another transaction's update |
| Dirty Read | Reading uncommitted data |
| Unrepeatable Read | Same item gives different values in one transaction |
| Incorrect Summary | Aggregate calculation uses inconsistent values |

---

## 11. Lock-Based Protocol

A Lock-Based Protocol is a concurrency control technique in which a transaction must obtain a lock before accessing a data item.

A lock controls how transactions access shared database items.

### Types of Locks

1. Shared Lock (S-Lock).
2. Exclusive Lock (X-Lock).

### 11.1 Shared Lock (S-Lock)

A Shared Lock is used for reading a data item.

Multiple transactions can hold shared locks on the same data item simultaneously.

Example:

```text
T1: S-LOCK(A)
T2: S-LOCK(A)
```

Both transactions can read A.

### 11.2 Exclusive Lock (X-Lock)

An Exclusive Lock is used for writing a data item.

Only one transaction can hold an exclusive lock on a data item at a time.

No other transaction can hold a shared or exclusive lock on that item simultaneously.

Example:

```text
T1: X-LOCK(A)
```

T2 cannot obtain an S-lock or X-lock on A until T1 releases its exclusive lock.

### Lock Compatibility Matrix

| Requested / Existing | Shared (S) | Exclusive (X) |
|---|---|---|
| Shared (S) | Compatible | Not Compatible |
| Exclusive (X) | Not Compatible | Not Compatible |

### Important Points

- Multiple shared locks are allowed.
- Only one exclusive lock is allowed.
- Shared lock permits reading.
- Exclusive lock permits reading and writing by the lock holder.
- S and X locks are incompatible.

---

## 12. Two-Phase Locking Protocol (2PL)

Two-Phase Locking (2PL) is a concurrency control protocol in which every transaction has two phases:

1. Growing Phase.
2. Shrinking Phase.

### 12.1 Growing Phase

During the Growing Phase:

- A transaction can acquire new locks.
- It can upgrade locks.
- It cannot release any lock.

### 12.2 Shrinking Phase

During the Shrinking Phase:

- A transaction can release locks.
- It can downgrade locks.
- It cannot acquire new locks.

### Lock Point

The Lock Point is the instant when a transaction obtains its last lock.

It separates the growing phase from the shrinking phase.

### Diagram

```text
       Growing Phase       Shrinking Phase
     -----------------   -------------------
     Acquire Locks       Release Locks
     Upgrade Locks       Downgrade Locks
            |                    |
            +------ LOCK POINT --+
```

### Example

```text
T1:

LOCK-S(A)
LOCK-X(B)
READ(A)
WRITE(B)
UNLOCK(A)
UNLOCK(B)
```

The transaction acquires all required locks before releasing any lock.

Therefore, it follows 2PL.

### Advantages

- Ensures conflict serializability.
- Controls concurrent access.
- Prevents many concurrency anomalies.

### Disadvantages

- Deadlock may occur.
- Cascading rollback may occur under basic 2PL.
- Lock management adds overhead.

**Important:** Basic 2PL guarantees conflict serializability, but it does not guarantee freedom from deadlocks or cascading rollback.

---

## 13. Variants of Two-Phase Locking

There are four commonly studied forms:

1. Basic 2PL.
2. Conservative 2PL.
3. Strict 2PL.
4. Rigorous 2PL.

### 13.1 Basic 2PL

Basic 2PL follows the two phases:

- Growing Phase.
- Shrinking Phase.

Locks may be released before commit, provided the transaction does not acquire any new lock after releasing its first lock.

**Features:**

- Guarantees conflict serializability.
- Deadlock is possible.
- Cascading rollback is possible.

### 13.2 Conservative 2PL

Conservative 2PL is also called Static 2PL.

A transaction obtains all required locks before it starts execution.

If all locks are not available, the transaction waits without acquiring any lock.

**Features:**

- Prevents deadlock.
- Requires advance knowledge of all required data items.
- May reduce concurrency.
- Guarantees conflict serializability.

### 13.3 Strict 2PL

In Strict 2PL, all exclusive locks (X-locks) are held until the transaction commits or aborts.

Shared locks may be released earlier under the common definition of Strict 2PL, subject to the locking protocol.

**Features:**

- Prevents dirty writes.
- Produces strict schedules.
- Prevents cascading rollback.
- Deadlock is possible.

### 13.4 Rigorous 2PL

In Rigorous 2PL, all locks, both shared and exclusive, are held until the transaction commits or aborts.

**Features:**

- Holds S-locks and X-locks until completion.
- Produces strict schedules.
- Ensures serial order follows commit order.
- Deadlock is possible.

### Comparison of 2PL Variants

| Feature | Basic 2PL | Conservative 2PL | Strict 2PL | Rigorous 2PL |
|---|---|---|---|---|
| Two phases | Yes | Yes | Yes | Yes |
| Acquires all locks before execution | No | Yes | No | No |
| Holds all X-locks until completion | Not necessary | Not necessary | Yes | Yes |
| Holds all S-locks until completion | Not necessary | Not necessary | Not necessary | Yes |
| Prevents deadlock | No | Yes | No | No |
| Guarantees conflict serializability | Yes | Yes | Yes | Yes |
| Prevents cascading rollback | Not guaranteed | Not guaranteed | Yes | Yes |

**Important Exam Facts:**

- Conservative 2PL prevents deadlock.
- Strict 2PL holds all exclusive locks until commit or abort.
- Rigorous 2PL holds all locks until commit or abort.
- Rigorous 2PL is stronger than Strict 2PL.

---

## 14. Lock Conversion

Lock Conversion means changing the type of lock held by a transaction.

There are two types:

### 14.1 Upgrade

Upgrade means converting a Shared Lock into an Exclusive Lock.

```text
S-LOCK(A) → X-LOCK(A)
```

It is allowed during the Growing Phase.

### 14.2 Downgrade

Downgrade means converting an Exclusive Lock into a Shared Lock.

```text
X-LOCK(A) → S-LOCK(A)
```

It is allowed during the Shrinking Phase.

### Summary

| Operation | Meaning | Phase |
|---|---|---|
| Upgrade | S-lock to X-lock | Growing |
| Downgrade | X-lock to S-lock | Shrinking |

---

## 15. Timestamp Ordering Protocol

Timestamp Ordering is a concurrency control protocol in which transactions are ordered according to their timestamps.

Each transaction receives a unique timestamp when it starts.

A smaller timestamp indicates an older transaction.

Example:

```text
TS(T1) = 5
TS(T2) = 10
```

T1 is older than T2.

### Timestamp Values

For each data item X, the system maintains:

**1. Read Timestamp (RTS(X))**

The largest timestamp of any transaction that successfully read X.

**2. Write Timestamp (WTS(X))**

The largest timestamp of any transaction that successfully wrote X.

### Read Operation Rule

When transaction Ti wants to read X:

If:

```text
TS(Ti) < WTS(X)
```

The read operation is rejected and Ti is rolled back.

Otherwise:

- The read is allowed.
- RTS(X) is updated.

Formula:

```text
RTS(X) = MAX(RTS(X), TS(Ti))
```

### Write Operation Rule

When transaction Ti wants to write X:

**Condition 1:**

If:

```text
TS(Ti) < RTS(X)
```

The transaction is rolled back.

Reason: A younger transaction has already read the value that Ti wants to overwrite.

**Condition 2:**

If:

```text
TS(Ti) < WTS(X)
```

Under Basic Timestamp Ordering, the transaction is rolled back.

Otherwise:

- The write is allowed.
- WTS(X) is updated.

Formula:

```text
WTS(X) = TS(Ti)
```

### Timestamp Ordering Rules Summary

| Operation | Condition | Action |
|---|---|---|
| READ(X) | TS(Ti) < WTS(X) | Reject and rollback |
| READ(X) | TS(Ti) >= WTS(X) | Allow and update RTS |
| WRITE(X) | TS(Ti) < RTS(X) | Reject and rollback |
| WRITE(X) | TS(Ti) < WTS(X) | Reject under Basic TO; Thomas Write Rule may ignore this write |
| WRITE(X) | TS(Ti) >= RTS(X) and TS(Ti) >= WTS(X) | Allow and update WTS |

### Advantages

- Ensures conflict serializability.
- Does not require locks.
- Deadlock does not occur because transactions do not wait for locks.

### Disadvantages

- Transactions may be rolled back repeatedly.
- Starvation may occur.
- Timestamp management adds overhead.

**Important:** Timestamp Ordering is different from lock-based protocols because it uses timestamps rather than locks to order conflicting operations.

---

## 16. Thomas Write Rule

Thomas Write Rule is a modification of the basic timestamp ordering protocol.

It allows certain obsolete write operations to be ignored instead of aborting the transaction.

### Rule

When transaction Ti wants to write X:

**Condition 1:**

If:

```text
TS(Ti) < RTS(X)
```

Abort Ti.

**Condition 2:**

If:

```text
TS(Ti) < WTS(X)
```

Ignore the write operation.

**Condition 3:**

Otherwise, perform the write and update:

```text
WTS(X) = TS(Ti)
```

### Why Is Thomas Write Rule Used?

It avoids unnecessary transaction rollbacks when an older transaction tries to write a value that has already been overwritten by a newer transaction.

### Basic Timestamp Ordering vs Thomas Write Rule

| Basic Timestamp Ordering | Thomas Write Rule |
|---|---|
| Rejects outdated writes | Ignores outdated writes |
| May cause more rollbacks | Can reduce rollbacks |
| More restrictive | More flexible |
| Ensures conflict serializability | Ensures view serializability; may permit schedules that are not conflict serializable |

**Exam Point:** Thomas Write Rule ignores obsolete write operations instead of aborting the transaction.

---

## 17. Validation-Based Protocol

Validation-Based Protocol is also called Optimistic Concurrency Control (OCC).

It assumes that conflicts between transactions are relatively rare.

Transactions execute without locking data items during their read and computation phases.

Before committing, the system checks whether the transaction can safely commit.

### Three Phases

1. Read Phase.
2. Validation Phase.
3. Write Phase.

### 17.1 Read Phase

- Transaction reads data items.
- Updates are made in a private workspace.
- Database items are not directly modified.

### 17.2 Validation Phase

- The system checks whether the transaction conflicts with other transactions.
- If validation succeeds, the transaction can proceed.
- If validation fails, the transaction is rolled back or restarted.

### 17.3 Write Phase

- The transaction's changes are applied to the database.
- The transaction commits.

### Diagram

```text
       READ PHASE
            |
            v
    VALIDATION PHASE
            |
       +----+----+
       |         |
     PASS       FAIL
       |         |
       v         v
   WRITE       ROLLBACK
    PHASE
       |
       v
     COMMIT
```

### Advantages

- No locking overhead during the read phase.
- No deadlock caused by waiting for locks.
- Suitable when conflicts are rare.
- Allows high concurrency in read-intensive workloads.

### Disadvantages

- Validation may fail.
- Transactions may need to restart.
- Repeated validation failures can cause starvation.
- Less suitable when conflicts are frequent.

### Lock-Based vs Validation-Based Protocol

| Lock-Based | Validation-Based |
|---|---|
| Uses locks | Uses validation |
| Transactions may wait | Transactions generally do not wait for locks |
| Deadlock may occur | Lock-based deadlock does not occur |
| Suitable for many conflicting workloads | Suitable when conflicts are relatively rare |
| Blocking is possible | Restart may be required |

---

## 18. Multiple Granularity Locking

Multiple Granularity Locking allows transactions to lock database objects at different levels of a hierarchy.

A database may contain:

```text
Database
   |
   +---- Table
           |
           +---- Page
                   |
                   +---- Record
```

A transaction may lock:

- Entire database.
- Table.
- Page.
- Individual record.

### Why Is Multiple Granularity Used?

- To balance locking overhead and concurrency.
- To support both large and small transactions.
- To avoid locking every record individually when a whole table is required.
- To improve database performance.

### Lock Granularity

Lock Granularity refers to the size of the data item being locked.

| Granularity | Example |
|---|---|
| Database Level | Entire database |
| Table Level | Complete table |
| Page Level | Database page |
| Record Level | Individual row |

### Types of Intention Locks

1. Intention Shared (IS).
2. Intention Exclusive (IX).
3. Shared and Intention Exclusive (SIX).

**Intention Shared (IS):**

Indicates that the transaction intends to acquire shared locks on lower-level objects.

**Intention Exclusive (IX):**

Indicates that the transaction intends to acquire exclusive locks on lower-level objects.

**Shared and Intention Exclusive (SIX):**

Indicates that the transaction holds a shared lock on the current object and intends to acquire exclusive locks on lower-level objects.

### Intention Lock Compatibility Matrix

| Lock | IS | IX | S | SIX | X |
|---|---|---|---|---|---|
| IS | Yes | Yes | Yes | Yes | No |
| IX | Yes | Yes | No | No | No |
| S | Yes | No | Yes | No | No |
| SIX | Yes | No | No | No | No |
| X | No | No | No | No | No |

Here:

- Yes = Compatible.
- No = Not compatible.

### Important Rules

- Intention locks are acquired from higher-level objects to lower-level objects.
- Locks are released from lower-level objects to higher-level objects.
- A transaction must follow the required hierarchy.
- Multiple granularity locking improves flexibility.

---

## 19. Deadlock Management

Deadlock occurs when transactions wait indefinitely for resources held by each other.

### Four Necessary Conditions

1. Mutual Exclusion.
2. Hold and Wait.
3. No Preemption.
4. Circular Wait.

All four conditions must hold simultaneously for deadlock to occur.

### Deadlock Handling Methods

1. Deadlock Prevention.
2. Deadlock Avoidance.
3. Deadlock Detection and Recovery.

---

## 20. Deadlock Prevention

Deadlock Prevention ensures that at least one of the four necessary deadlock conditions never holds.

### Methods

**1. Eliminate Mutual Exclusion**

Make resources shareable whenever possible.

However, some resources cannot be shared.

**2. Eliminate Hold and Wait**

Require transactions to request all required resources before execution.

Alternatively, a transaction may release its held resources before requesting additional ones.

**3. Allow Preemption**

If a transaction cannot obtain a required resource, the system may force it to release some resources.

**4. Eliminate Circular Wait**

Assign an ordering to resources and require transactions to request resources only in that order.

### Important Point

Deadlock prevention avoids deadlocks by breaking at least one necessary condition.

---

## 21. Deadlock Avoidance

Deadlock Avoidance checks whether granting a resource request will keep the system in a safe state.

A transaction is allowed to proceed only if the resulting state is safe.

### Safe State

A system is in a safe state if there exists at least one safe sequence in which all transactions can complete.

### Unsafe State

An unsafe state does not guarantee that all transactions can complete without deadlock.

**Important:**

- Every deadlocked state is unsafe.
- Every unsafe state is not necessarily deadlocked.

### Banker's Algorithm

Banker's Algorithm is a deadlock avoidance algorithm.

It checks whether resource allocation keeps the system in a safe state.

It uses:

- Available
- Max
- Allocation
- Need

Formula:

```text
Need = Max - Allocation
```

### Banker's Algorithm Steps

1. Calculate Need for each process.
2. Find a process whose Need is less than or equal to Available.
3. Assume that process completes.
4. Release its allocated resources.
5. Update Available.
6. Repeat until all processes finish or no eligible process remains.

If all processes can finish, the system is in a safe state.

**Exam Point:** Banker's Algorithm is used for deadlock avoidance, not deadlock detection.

---

## 22. Deadlock Detection

Deadlock Detection allows deadlocks to occur but checks whether a deadlock has happened.

### Wait-For Graph

A Wait-For Graph is used to detect deadlocks in systems with a single instance of each resource type.

### Rules

- Each node represents a transaction.
- An edge Ti → Tj means Ti is waiting for a resource held by Tj.
- A cycle indicates deadlock in this single-instance setting.

### Example

```text
T1 → T2
T2 → T3
T3 → T1
```

The graph contains a cycle:

```text
T1 → T2 → T3 → T1
```

Therefore, deadlock exists.

**Important:** For multiple instances of resource types, a cycle in a resource-allocation graph is not by itself sufficient to prove deadlock.

---

## 23. Deadlock Recovery

After detecting a deadlock, the system must recover from it.

### Methods

**1. Transaction Termination**

The system terminates one or more transactions to break the deadlock.

Two approaches:

- Abort all deadlocked transactions.
- Abort one transaction at a time until the cycle is removed.

**2. Resource Preemption**

The system takes a resource away from one transaction and gives it to another.

### Victim Selection Factors

- Transaction priority.
- Work already completed.
- Resources held.
- Resources still required.
- Cost of rollback.
- Number of times the transaction has already been rolled back.

### Starvation

Starvation occurs when a transaction is repeatedly delayed or rolled back and never gets a chance to complete.

A proper victim-selection policy should prevent starvation.

---

## 24. Wait-Die Scheme

Wait-Die is a deadlock prevention scheme based on timestamps.

It is a **non-preemptive** scheme.

Rules:

- Older transaction requests a resource held by a younger transaction → Older transaction waits.
- Younger transaction requests a resource held by an older transaction → Younger transaction aborts (dies).

### Example

Suppose:

```text
TS(T1) = 5
TS(T2) = 10
```

T1 is older and T2 is younger.

Case 1:

T1 requests a resource held by T2.

```text
Older → Younger
```

T1 waits.

Case 2:

T2 requests a resource held by T1.

```text
Younger → Older
```

T2 aborts.

### Wait-Die Summary

| Requesting Transaction | Resource Held By | Action |
|---|---|---|
| Older | Younger | Wait |
| Younger | Older | Die (Abort) |

**Memory Trick:** Older waits, younger dies.

---

## 25. Wound-Wait Scheme

Wound-Wait is another timestamp-based deadlock prevention scheme.

It is a **preemptive** scheme.

Rules:

- Older transaction requests a resource held by a younger transaction → Younger transaction is aborted.
- Younger transaction requests a resource held by an older transaction → Younger transaction waits.

### Example

Suppose:

```text
TS(T1) = 5
TS(T2) = 10
```

T1 is older and T2 is younger.

Case 1:

T1 requests a resource held by T2.

```text
Older → Younger
```

T2 is aborted (wounded).

Case 2:

T2 requests a resource held by T1.

```text
Younger → Older
```

T2 waits.

### Wound-Wait Summary

| Requesting Transaction | Resource Held By | Action |
|---|---|---|
| Older | Younger | Wound (Abort younger) |
| Younger | Older | Wait |

**Memory Trick:** Older wounds, younger waits.

### Wait-Die vs Wound-Wait

| Wait-Die | Wound-Wait |
|---|---|
| Non-preemptive | Preemptive |
| Older waits for younger | Older aborts younger |
| Younger aborts when requesting older's resource | Younger waits for older |
| Older → Younger = Wait | Older → Younger = Wound |
| Younger → Older = Die | Younger → Older = Wait |

### Important Points

- Both schemes use timestamps.
- Both prevent deadlock.
- Older transactions receive priority.
- A restarted transaction generally retains its original timestamp to help prevent starvation.

---

## 26. Recovery vs Concurrency Control Protocols

| Protocol / Technique | Main Purpose |
|---|---|
| Log-Based Recovery | Recovery using log records |
| Deferred Modification | Postpones updates until commit |
| Immediate Modification | Allows updates before commit |
| Write-Ahead Logging | Log must be written before corresponding data page |
| Checkpoint | Reduces recovery work |
| Shadow Paging | Uses shadow and current page tables |
| 2PL | Ensures conflict serializability |
| Conservative 2PL | Prevents deadlock |
| Strict 2PL | Holds exclusive locks until completion |
| Rigorous 2PL | Holds all locks until completion |
| Timestamp Ordering | Orders operations by timestamps |
| Thomas Write Rule | Ignores obsolete writes |
| Validation Protocol | Uses read, validation and write phases |
| Multiple Granularity | Locks objects at different hierarchy levels |
| Wait-Die | Timestamp-based deadlock prevention |
| Wound-Wait | Timestamp-based deadlock prevention |

---

## 27. Important Formulas and Rules

### 1. Need Matrix

```text
Need = Max - Allocation
```

### 2. Timestamp Ordering: Read Rule

```text
If TS(Ti) < WTS(X):
    READ(X) is rejected
```

Otherwise, the read is allowed and:

```text
RTS(X) = MAX(RTS(X), TS(Ti))
```

### 3. Timestamp Ordering: Write Rule

Under Basic Timestamp Ordering:

```text
If TS(Ti) < RTS(X):
    ABORT Ti

Else if TS(Ti) < WTS(X):
    ABORT Ti

Else:
    WRITE(X)
    WTS(X) = TS(Ti)
```

### 4. Thomas Write Rule

```text
If TS(Ti) < RTS(X):
    ABORT Ti

Else if TS(Ti) < WTS(X):
    IGNORE WRITE

Else:
    WRITE(X)
    WTS(X) = TS(Ti)
```

### 5. WAL Rule

```text
Log record must reach stable storage
before the corresponding data page is written.
```

### 6. 2PL Rule

```text
Growing Phase:
Acquire locks, no release.

Shrinking Phase:
Release locks, no new acquisition.
```

### 7. Deadlock Prevention

```text
Break at least one of the four
necessary deadlock conditions.
```

---

## 28. Important Differences for BPSC TRE 4.0

### Deferred vs Immediate Modification

| Deferred | Immediate |
|---|---|
| Update after commit | Update may occur before commit |
| NO-UNDO/REDO | UNDO/REDO |
| New values recorded | Old and new values recorded |

### UNDO vs REDO

| UNDO | REDO |
|---|---|
| Reverses changes | Reapplies changes |
| Uses old values | Uses new values |
| Removes incomplete effects | Restores committed effects |

### Basic 2PL vs Strict 2PL

| Basic 2PL | Strict 2PL |
|---|---|
| Two phases | Two phases |
| May release exclusive locks before commit | Holds all exclusive locks until completion |
| Cascading rollback may occur | Cascading rollback is prevented |
| Deadlock possible | Deadlock possible |

### Strict 2PL vs Rigorous 2PL

| Strict 2PL | Rigorous 2PL |
|---|---|
| Holds all X-locks until completion | Holds all S-locks and X-locks until completion |
| Shared locks may be released earlier | Shared locks are also retained |
| Prevents cascading rollback | Prevents cascading rollback |

### Wait-Die vs Wound-Wait

| Wait-Die | Wound-Wait |
|---|---|
| Non-preemptive | Preemptive |
| Older waits | Older wounds younger |
| Younger dies | Younger waits |

### Deadlock Prevention vs Avoidance vs Detection

| Prevention | Avoidance | Detection |
|---|---|---|
| Breaks a necessary condition | Checks safe state before allocation | Finds deadlocks after they occur |
| Prevents deadlock by design | Avoids unsafe allocations | Allows deadlock to occur |
| Uses ordering and resource policies | Uses safe-state algorithms | Uses wait-for graphs or detection algorithms |

---

## 29. Important One-Liners for BPSC TRE 4.0

1. Database recovery restores the database to a consistent state after failure.
2. UNDO reverses transaction changes.
3. REDO reapplies transaction changes.
4. Log-based recovery uses log records.
5. A log records transaction operations.
6. Deferred modification postpones database updates until commit.
7. Deferred modification is traditionally called NO-UNDO/REDO.
8. Immediate modification allows updates before commit.
9. Immediate modification is traditionally called UNDO/REDO.
10. Write-Ahead Logging is abbreviated as WAL.
11. WAL requires the log record to be written before the corresponding data page.
12. Checkpoint reduces recovery work.
13. Shadow Paging uses two page tables.
14. The two page tables are Shadow Page Table and Current Page Table.
15. Shadow Paging uses copy-on-write pages.
16. Concurrency control manages simultaneous transactions.
17. Lost Update occurs when one update overwrites another.
18. Dirty Read means reading uncommitted data.
19. Unrepeatable Read means reading the same item twice and getting different values.
20. Incorrect Summary occurs when aggregate calculation uses inconsistent values.
21. Shared Lock is used for reading.
22. Exclusive Lock is used for writing.
23. Multiple shared locks can coexist.
24. Shared and Exclusive locks are incompatible.
25. Two-Phase Locking has Growing and Shrinking phases.
26. A transaction cannot acquire new locks during the Shrinking Phase.
27. The Lock Point is the instant when the last lock is acquired.
28. Basic 2PL guarantees conflict serializability.
29. Conservative 2PL is also called Static 2PL.
30. Conservative 2PL prevents deadlock.
31. Strict 2PL holds all exclusive locks until commit or abort.
32. Rigorous 2PL holds all locks until commit or abort.
33. Rigorous 2PL is stronger than Strict 2PL.
34. Lock Upgrade means S-lock to X-lock.
35. Lock Downgrade means X-lock to S-lock.
36. Timestamp Ordering assigns a timestamp to each transaction.
37. A smaller timestamp indicates an older transaction.
38. RTS means Read Timestamp.
39. WTS means Write Timestamp.
40. Thomas Write Rule ignores obsolete writes.
41. Validation-Based Protocol is also called Optimistic Concurrency Control.
42. Validation-Based Protocol has Read, Validation and Write phases.
43. Multiple Granularity allows locks at different levels.
44. Intention Shared is abbreviated as IS.
45. Intention Exclusive is abbreviated as IX.
46. SIX stands for Shared and Intention Exclusive.
47. Deadlock requires four necessary conditions.
48. Banker's Algorithm is used for deadlock avoidance.
49. A safe state has at least one safe sequence.
50. Every deadlocked state is unsafe.
51. Every unsafe state is not necessarily deadlocked.
52. A cycle in a wait-for graph indicates deadlock for single-instance resource types.
53. Deadlock recovery can use transaction termination or resource preemption.
54. Wait-Die is non-preemptive.
55. Wound-Wait is preemptive.
56. In Wait-Die, older waits and younger dies.
57. In Wound-Wait, older wounds younger and younger waits.
58. Both Wait-Die and Wound-Wait use timestamps.
59. Starvation occurs when a transaction is repeatedly delayed or rolled back.
60. Proper victim selection can help prevent starvation.

---

## 30. Quick Revision Table

| Topic | Key Point |
|---|---|
| Database Recovery | Restores database after failure |
| UNDO | Reverses changes |
| REDO | Reapplies changes |
| Log-Based Recovery | Uses logs |
| Deferred Modification | NO-UNDO/REDO |
| Immediate Modification | UNDO/REDO |
| WAL | Log before data page |
| Checkpoint | Reduces recovery time |
| Shadow Paging | Two page tables |
| Concurrency Control | Manages concurrent execution |
| Lost Update | Update overwritten |
| Dirty Read | Reads uncommitted data |
| Unrepeatable Read | Same item gives different values |
| Shared Lock | Read |
| Exclusive Lock | Write |
| Basic 2PL | Growing + Shrinking |
| Conservative 2PL | Prevents deadlock |
| Strict 2PL | Holds X-locks until completion |
| Rigorous 2PL | Holds all locks until completion |
| Timestamp Ordering | Uses timestamps |
| Thomas Write Rule | Ignores obsolete writes |
| Validation Protocol | Read + Validation + Write |
| Multiple Granularity | Multiple lock levels |
| IS | Intention Shared |
| IX | Intention Exclusive |
| SIX | Shared and Intention Exclusive |
| Deadlock Prevention | Breaks a necessary condition |
| Deadlock Avoidance | Checks safe state |
| Banker's Algorithm | Deadlock avoidance |
| Wait-Die | Older waits, younger dies |
| Wound-Wait | Older wounds, younger waits |

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
