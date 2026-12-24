**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 7: Deadlock

## 7.1 Introduction to Deadlock

A **Deadlock** is a situation in an operating system in which a set of processes becomes permanently blocked because each process is waiting for a resource that is held by another process in the same set.

In simple words, deadlock occurs when processes wait for each other indefinitely.

### Example

Suppose there are two processes, P1 and P2, and two resources, R1 and R2.

- P1 holds R1 and requests R2.
- P2 holds R2 and requests R1.

Both processes wait for each other, so neither can proceed.

### Diagram

```text
       P1                         P2
       |                          |
   Holds R1                   Holds R2
       |                          |
   Requests R2                Requests R1
       |                          |
       +------ Waiting -----------+
```

**Result:** Both processes remain blocked.

---

## 7.2 System Model

An operating system contains a finite number of resources that are shared among processes.

Examples of resources:

- CPU.
- Main memory.
- Printers.
- Files.
- I/O devices.
- Locks and semaphores.
- Database resources.

### Resource Types

Resources can be classified into two categories:

**1. Preemptable Resources**

A resource that can be taken away from a process without causing failure or losing its work.

Example:
- CPU time.

**2. Non-Preemptable Resources**

A resource that cannot normally be taken away from a process without affecting its execution.

Example:
- A printer currently performing a printing operation.
- A mutex lock held by a process.

### Resource Usage Sequence

A process generally uses a resource in the following order:

1. Request – Process requests a resource.
2. Use – Process uses the allocated resource.
3. Release – Process releases the resource.

```text
Request → Use → Release
```

If a requested resource is unavailable, the process may have to wait.

---

## 7.3 Deadlock Characterization

Deadlock can occur only when all four necessary conditions hold simultaneously.

These are known as the **Coffman Conditions**.

### Four Necessary Conditions

#### 1. Mutual Exclusion

At least one resource must be non-shareable.

Only one process can use that resource at a time.

Example: A printer being used by one process.

#### 2. Hold and Wait

A process holds at least one resource while waiting for additional resources held by other processes.

Example:
- P1 holds R1.
- P1 requests R2.

#### 3. No Preemption

Resources cannot be forcibly taken away from a process.

A process must release the resource voluntarily after completing its task.

#### 4. Circular Wait

A circular chain of processes exists in which each process waits for a resource held by the next process.

Example:

```text
P1 → P2 → P3 → P1
```

### Important Exam Point

All four conditions must be present simultaneously for a deadlock to occur.

If any one of these four conditions is eliminated, deadlock can be prevented.

### Quick Revision Table

| Condition | Meaning |
|---|---|
| Mutual Exclusion | Resource cannot be shared simultaneously. |
| Hold and Wait | Process holds one resource and waits for another. |
| No Preemption | Resource cannot be forcibly taken away. |
| Circular Wait | Processes form a circular waiting chain. |

---

## 7.4 Resource Allocation Graph (RAG)

A **Resource Allocation Graph** is a directed graph used to represent the allocation of resources to processes and the resource requests made by processes.

It helps analyze the possibility of deadlock.

### Components of RAG

1. Process – Represented by a circle.
2. Resource – Represented by a rectangle.
3. Request Edge – Directed edge from process to resource.
4. Assignment Edge – Directed edge from resource to process.

### 1. Process Node

Represented by a circle.

```text
   (P1)
```

### 2. Resource Node

Represented by a rectangle.

```text
  +----+
  | R1 |
  +----+
```

### 3. Request Edge

A request edge indicates that a process is requesting a resource.

```text
(P1) ─────→ [R1]
```

### 4. Assignment Edge

An assignment edge indicates that a resource has been allocated to a process.

```text
[R1] ─────→ (P1)
```

### Cycle in Resource Allocation Graph

Example:

```text
[R1] → (P1) → [R2] → (P2) → [R1]
```

````markdown
### Resource Allocation Graph (RAG)

**Example:**

```text
       ┌──────────┐
       │          ▼
     [R1]       (P1)
       ▲          │
       │          ▼
     (P2)       [R2]
       ▲          │
       └──────────┘
````

This graph contains a cycle.

### Important Rules

| Resource Instances | Cycle in RAG |
|---|---|
| One instance per resource type | Cycle implies deadlock. |
| Multiple instances per resource type | Cycle indicates the possibility of deadlock, not necessarily deadlock. |
| No cycle | No deadlock. |

**Important:** For single-instance resource types, a cycle is both necessary and sufficient for deadlock.

For multiple-instance resource types, a cycle is necessary but not sufficient.

---

## 7.5 Methods for Handling Deadlock

There are four major approaches to handling deadlock:

1. Deadlock Prevention.
2. Deadlock Avoidance.
3. Deadlock Detection.
4. Deadlock Recovery.

### Comparison

| Method | Description |
|---|---|
| Prevention | Ensures at least one necessary condition never holds. |
| Avoidance | Allocates resources only if the system remains in a safe state. |
| Detection | Allows deadlock to occur and identifies it later. |
| Recovery | Takes action to remove an existing deadlock. |

---

## 7.6 Deadlock Prevention

Deadlock prevention is a technique in which at least one of the four necessary conditions is eliminated.

### 1. Eliminate Mutual Exclusion

Make resources shareable wherever possible.

Example:
- Spooling can allow multiple processes to submit print jobs to a printer queue.

**Limitation:** Some resources are inherently non-shareable.

### 2. Eliminate Hold and Wait

A process must request all required resources before starting execution.

Alternatively, a process must release its currently held resources before requesting additional ones.

**Disadvantage:**
- Low resource utilization.
- Possible starvation.
- A process may hold resources without using them.

### 3. Eliminate No Preemption

If a process requests an unavailable resource, it may be required to release its currently held resources.

The released resources can be allocated to other processes.

**Limitation:** Preemption may not be practical for resources such as printers.

### 4. Eliminate Circular Wait

Assign a unique numerical order to all resource types.

Processes must request resources only in increasing order.

Example:

```text
R1 → R2 → R3 → R4
```

A process holding R2 cannot request R1.

This prevents circular waiting.

### Summary

| Condition | Prevention Technique |
|---|---|
| Mutual Exclusion | Make resources shareable where possible. |
| Hold and Wait | Request all resources together. |
| No Preemption | Allow resource preemption where possible. |
| Circular Wait | Impose a fixed resource ordering. |

---

## 7.7 Deadlock Avoidance

Deadlock avoidance is a technique in which the operating system checks resource allocation requests before granting them.

A request is granted only if the system remains in a **Safe State**.

### Safe State

A system is in a safe state if there exists at least one sequence of process execution in which every process can obtain its remaining required resources and finish.

This sequence is called a **Safe Sequence**.

### Unsafe State

A system is in an unsafe state if no safe sequence can be established using the current allocation and maximum claims.

**Important:** An unsafe state does not necessarily mean that deadlock has already occurred. It means deadlock cannot be ruled out.

### Safe State vs Unsafe State

| Safe State | Unsafe State |
|---|---|
| At least one safe sequence exists. | No safe sequence exists. |
| System can guarantee completion under the declared maximum demands. | System cannot guarantee completion. |
| Deadlock can be avoided. | Deadlock may occur. |

### Important Exam Point

Every deadlocked state is unsafe, but every unsafe state is not necessarily deadlocked.

---

## 7.8 Banker's Algorithm

The **Banker's Algorithm** is a deadlock avoidance algorithm proposed by Edsger W. Dijkstra.

It is used to determine whether resource allocation will keep the system in a safe state.

It is called Banker's Algorithm because it works like a bank that grants loans only when it can ensure that all customers can eventually be served.

### Data Structures Used

Suppose:

- N = Number of processes.
- M = Number of resource types.

The algorithm uses four major data structures.

#### 1. Available

An array representing the number of available instances of each resource type.

```text
Available[j]
```

#### 2. Max

Maximum number of instances of each resource type that a process may require.

```text
Max[i][j]
```

#### 3. Allocation

Number of resources of each type currently allocated to a process.

```text
Allocation[i][j]
```

#### 4. Need

Number of additional resources required by a process to complete its execution.

Formula:

\[
Need = Max - Allocation
\]

### Example

Consider three resource types: A, B and C.

Total resources:

```text
A = 10
B = 5
C = 7
```

There are five processes: P0, P1, P2, P3 and P4.

### Allocation Matrix

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 0 | 1 | 0 |
| P1 | 2 | 0 | 0 |
| P2 | 3 | 0 | 2 |
| P3 | 2 | 1 | 1 |
| P4 | 0 | 0 | 2 |

### Max Matrix

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 7 | 5 | 3 |
| P1 | 3 | 2 | 2 |
| P2 | 9 | 0 | 2 |
| P3 | 2 | 2 | 2 |
| P4 | 4 | 3 | 3 |

### Available

```text
Available = [3, 3, 2]
```

### Need Matrix

Using:

\[
Need = Max - Allocation
\]

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 7 | 4 | 3 |
| P1 | 1 | 2 | 2 |
| P2 | 6 | 0 | 0 |
| P3 | 0 | 1 | 1 |
| P4 | 4 | 3 | 1 |

### Safety Algorithm

Steps:

1. Initialize `Work = Available`.
2. Initialize `Finish[i] = false` for every process.
3. Find a process whose `Finish[i] = false` and `Need[i] <= Work`.
4. Assume that process finishes.
5. Update `Work = Work + Allocation[i]`.
6. Set `Finish[i] = true`.
7. Repeat until all processes finish or no eligible process can be found.

If all processes can finish, the system is in a safe state.

### Finding a Safe Sequence

Initial:

```text
Work = [3, 3, 2]
```

P1 can execute because:

```text
Need[P1] = [1, 2, 2]
Work     = [3, 3, 2]
```

After P1 finishes:

```text
Work = [3, 3, 2] + [2, 0, 0]
     = [5, 3, 2]
```

P3 can execute.

After P3 finishes:

```text
Work = [5, 3, 2] + [2, 1, 1]
     = [7, 4, 3]
```

P4 can execute.

After P4 finishes:

```text
Work = [7, 4, 3] + [0, 0, 2]
     = [7, 4, 5]
```

P0 can execute.

After P0 finishes:

```text
Work = [7, 4, 5] + [0, 1, 0]
     = [7, 5, 5]
```

P2 can execute.

After P2 finishes:

```text
Work = [7, 5, 5] + [3, 0, 2]
     = [10, 5, 7]
```

Therefore, one safe sequence is:

\[
P1 \rightarrow P3 \rightarrow P4 \rightarrow P0 \rightarrow P2
\]

**Conclusion:** The system is in a safe state.

### Resource Request Algorithm

When process Pi requests resources:

1. Check whether `Request[i] <= Need[i]`.
2. Check whether `Request[i] <= Available`.
3. Temporarily allocate the requested resources.
4. Update Available, Allocation and Need.
5. Run the safety algorithm.
6. If the resulting state is safe, grant the request.
7. Otherwise, restore the previous state and make the process wait.

**Important:** Banker's Algorithm requires advance knowledge of the maximum resource requirements of processes.

---

## 7.9 Deadlock Detection

Deadlock detection allows the system to enter a deadlock state and then identifies it.

The operating system periodically checks whether deadlock has occurred.

### 1. Single Instance of Each Resource Type

A **Wait-for Graph** can be used.

In this graph:

- Each node represents a process.
- An edge Pi → Pj means Pi is waiting for a resource held by Pj.

Example:

```text
P1 → P2 → P3 → P1
```

A cycle in the Wait-for Graph indicates deadlock when each resource type has only one instance.

### 2. Multiple Instances of Resource Types

A detection algorithm uses three data structures:

- Available.
- Allocation.
- Request.

The detection algorithm works as follows:

1. Set `Work = Available`.
2. For each process, set `Finish[i] = false` if it holds allocated resources; otherwise set it to true.
3. Find a process with `Finish[i] = false` and `Request[i] <= Work`.
4. Assume the process completes and releases its resources.
5. Update `Work = Work + Allocation[i]`.
6. Set `Finish[i] = true`.
7. Repeat while an eligible process exists.
8. Any process remaining with `Finish[i] = false` is deadlocked.

**Important:** A cycle in a Wait-for Graph is sufficient to identify deadlock in the single-instance case. For multiple instances, the general detection algorithm is required.

---

## 7.10 Deadlock Recovery

Once deadlock is detected, the operating system must recover from it.

There are two major recovery methods.

### 1. Process Termination

The operating system terminates one or more processes to break the deadlock.

Two approaches:

**A. Abort All Deadlocked Processes**

- Terminates all processes involved in deadlock.
- Simple but causes significant loss of work.

**B. Abort One Process at a Time**

- Terminates processes one by one.
- Runs deadlock detection again after each termination.
- Continues until deadlock is removed.

### Factors for Selecting a Process to Terminate

- Process priority.
- Amount of work completed.
- Amount of work remaining.
- Resources currently held.
- Additional resources required.
- Number of processes affected.
- Whether the process is interactive or batch-oriented.

### 2. Resource Preemption

The operating system takes resources away from selected processes and reallocates them.

Important issues:

**A. Victim Selection**

Choose a process whose resource preemption causes the minimum cost.

**B. Rollback**

The affected process may be rolled back to a previous safe state and restarted later.

**C. Starvation**

The same process should not be selected repeatedly as a victim.

A cost-based selection or aging technique can help prevent starvation.

---

## 7.11 Deadlock Prevention vs Avoidance vs Detection

| Deadlock Prevention | Deadlock Avoidance | Deadlock Detection |
|---|---|---|
| Eliminates at least one necessary condition. | Checks whether allocation keeps the system safe. | Identifies deadlock after it occurs. |
| Restricts resource allocation. | Requires information about maximum demands in Banker's Algorithm. | Allows resource allocation without guaranteeing safety in advance. |
| Deadlock is prevented by design. | Deadlock is avoided through safe allocation. | Deadlock may occur. |
| Example: Resource ordering. | Example: Banker's Algorithm. | Example: Wait-for Graph. |

---

## 7.12 Important Formulas

### 1. Need Matrix

\[
Need = Max - Allocation
\]

### 2. Available Resources

For each resource type:

\[
Available = Total\ Resources - Allocated\ Resources
\]

### 3. Work Update in Banker's Algorithm

\[
Work = Work + Allocation[i]
\]

When process Pi finishes.

### 4. Resource Request Condition

\[
Request[i] \leq Need[i]
\]

and

\[
Request[i] \leq Available
\]

Both conditions must be satisfied before temporarily considering the allocation.

---

## 7.13 Important Differences

### Deadlock vs Starvation

| Deadlock | Starvation |
|---|---|
| Processes wait indefinitely for resources held by one another. | A process waits indefinitely because it is repeatedly denied resources or service. |
| Circular waiting can be involved. | Unfair scheduling or allocation can cause it. |
| A group of processes may be blocked. | Other processes may continue executing. |
| Prevention, avoidance, detection and recovery are used. | Fair scheduling and aging can help prevent it. |

### Safe State vs Deadlock State

| Safe State | Deadlock State |
|---|---|
| At least one safe sequence exists. | A set of processes cannot proceed because of resource dependencies. |
| Completion can be guaranteed under the declared maximum demands. | Deadlocked processes remain blocked. |
| Not deadlocked. | Always unsafe. |

### Prevention vs Recovery

| Prevention | Recovery |
|---|---|
| Stops deadlock from occurring. | Removes deadlock after detection. |
| Uses restrictions on resource allocation. | Uses termination or resource preemption. |
| Applied before deadlock. | Applied after deadlock. |

---

## 7.14 Important Exam Facts

1. Deadlock occurs when processes wait indefinitely for resources.
2. The four necessary conditions of deadlock are known as Coffman Conditions.
3. Mutual Exclusion is one of the necessary conditions for deadlock.
4. Hold and Wait means holding one resource while requesting another.
5. No Preemption means resources cannot be forcibly taken away.
6. Circular Wait means processes form a circular waiting chain.
7. All four necessary conditions must hold simultaneously for deadlock.
8. Eliminating any one necessary condition prevents deadlock.
9. A Resource Allocation Graph represents processes and resources.
10. A process is represented by a circle in RAG.
11. A resource is represented by a rectangle in RAG.
12. A request edge is directed from process to resource.
13. An assignment edge is directed from resource to process.
14. For single-instance resource types, a cycle in RAG implies deadlock.
15. For multiple-instance resource types, a cycle does not necessarily imply deadlock.
16. Deadlock prevention eliminates at least one necessary condition.
17. Deadlock avoidance checks whether the system remains safe.
18. Banker's Algorithm is a deadlock avoidance algorithm.
19. Banker's Algorithm was proposed by Edsger W. Dijkstra.
20. Banker's Algorithm requires advance knowledge of maximum resource needs.
21. A safe state has at least one safe sequence.
22. An unsafe state does not necessarily mean deadlock has occurred.
23. Every deadlocked state is unsafe.
24. Every unsafe state is not necessarily deadlocked.
25. Need = Max − Allocation.
26. Available = Total Resources − Allocated Resources.
27. The Banker's Algorithm uses Available, Max, Allocation and Need.
28. The Wait-for Graph is used for deadlock detection in the single-instance case.
29. A cycle in a Wait-for Graph indicates deadlock.
30. Deadlock detection allows deadlock to occur before identifying it.
31. Recovery can be performed through process termination.
32. Recovery can also be performed through resource preemption.
33. Rollback restores a process to a previous state.
34. Victim selection determines which process should lose resources or be terminated.
35. Repeated victim selection can cause starvation.
36. Resource ordering prevents circular wait.
37. Requesting all resources together can eliminate Hold and Wait.
38. Spooling can reduce the need for exclusive access to some devices.
39. CPU time is an example of a preemptable resource.
40. A printer performing a printing operation is commonly treated as a non-preemptable resource.

---

## 7.15 Quick Revision

| Topic | Key Point |
|---|---|
| Deadlock | Processes wait indefinitely for resources. |
| Mutual Exclusion | Non-shareable resource. |
| Hold and Wait | Holds one resource and waits for another. |
| No Preemption | Resource cannot be forcibly taken. |
| Circular Wait | Circular chain of waiting processes. |
| RAG | Resource Allocation Graph. |
| Request Edge | Process → Resource. |
| Assignment Edge | Resource → Process. |
| Prevention | Break at least one necessary condition. |
| Avoidance | Maintain a safe state. |
| Banker's Algorithm | Deadlock avoidance. |
| Safe Sequence | Sequence in which all processes can finish. |
| Wait-for Graph | Deadlock detection for single-instance resources. |
| Recovery | Process termination or resource preemption. |
| Rollback | Return to a previous state. |


## Conclusion

Deadlock is an important operating system concept involving resource allocation and process synchronization. Understanding the four necessary conditions, Resource Allocation Graph, Banker's Algorithm, detection and recovery methods is essential for solving conceptual and numerical questions.

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Success.** 
