**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 4: CPU Scheduling

## 1. Introduction to CPU Scheduling

CPU Scheduling is the process of selecting a process from the Ready Queue and allocating the CPU to it for execution.

In a multiprogramming operating system, multiple processes remain in memory, but only one process can execute on a single-core CPU at a time.

The CPU Scheduler selects the next process to execute.

### 1.1 Why is CPU Scheduling Required?

CPU scheduling is required to:

1. Improve CPU utilization.
2. Increase system throughput.
3. Reduce waiting time.
4. Reduce turnaround time.
5. Improve response time.
6. Provide fair CPU allocation.
7. Improve overall system performance.

### 1.2 Basic CPU Scheduling Diagram

```text
       +------------------+
       |   Ready Queue    |
       |                  |
       | P1  P2  P3  P4   |
       +------------------+
                |
                v
       +------------------+
       |   CPU Scheduler  |
       +------------------+
                |
                v
       +------------------+
       |       CPU        |
       |                  |
       |  Process Executes|
       +------------------+
                |
         +------+------+
         |             |
         v             v
      I/O Wait      Completed
         |
         v
     Ready Queue
```

---

## 2. Types of CPU Scheduling

CPU scheduling algorithms are mainly classified into two categories:

1. Preemptive Scheduling
2. Non-Preemptive Scheduling

### 2.1 Preemptive Scheduling

In Preemptive Scheduling, the operating system can take the CPU away from a running process before it completes its CPU burst.

The CPU may be allocated to another process based on scheduling rules.

**Examples:**

- Round Robin (RR)
- Shortest Remaining Time First (SRTF)
- Preemptive Priority Scheduling

**Advantages:**

1. Better response time.
2. Suitable for time-sharing systems.
3. Allows higher-priority processes to execute quickly.
4. Prevents a process from occupying the CPU indefinitely.

**Disadvantages:**

1. More context-switching overhead.
2. More complex implementation.
3. Can cause starvation in some algorithms.

### 2.2 Non-Preemptive Scheduling

In Non-Preemptive Scheduling, once a process gets the CPU, it continues executing until it terminates or enters the Waiting/Blocked state.

The OS does not forcibly remove the CPU from the running process.

**Examples:**

- First Come First Serve (FCFS)
- Non-Preemptive Shortest Job First (SJF)
- Non-Preemptive Priority Scheduling

**Advantages:**

1. Simple implementation.
2. Less context-switching overhead.
3. Easier to manage.

**Disadvantages:**

1. Poor response time for short processes when a long process is running.
2. Not suitable for highly interactive systems.
3. May cause the Convoy Effect.

### 2.3 Preemptive vs Non-Preemptive Scheduling

| Basis | Preemptive | Non-Preemptive |
|---|---|---|
| CPU control | CPU can be taken away | CPU is not forcibly taken away |
| Execution | Process may be interrupted | Process continues until completion or blocking |
| Response time | Generally better | May be slower |
| Context switching | Generally more frequent | Generally less frequent |
| Complexity | More complex | Simpler |
| Example | Round Robin, SRTF | FCFS, SJF |

---

## 3. Scheduling Performance Criteria

Scheduling algorithms are evaluated using different performance criteria.

The major criteria are:

1. CPU Utilization
2. Throughput
3. Turnaround Time
4. Waiting Time
5. Response Time

### 3.1 CPU Utilization

CPU Utilization is the percentage of time the CPU remains busy executing processes.

\[
CPU\ Utilization =
\frac{CPU\ Busy\ Time}{Total\ Time}\times100
\]

**Goal:** Maximize CPU Utilization.

### 3.2 Throughput

Throughput is the number of processes completed per unit of time.

\[
Throughput =
\frac{Number\ of\ Completed\ Processes}{Total\ Time}
\]

**Goal:** Maximize Throughput.

### 3.3 Turnaround Time (TAT)

Turnaround Time is the total time taken by a process from its arrival in the system until its completion.

\[
Turnaround\ Time = Completion\ Time - Arrival\ Time
\]

**Goal:** Minimize Turnaround Time.

### 3.4 Waiting Time (WT)

Waiting Time is the total time a process spends waiting in the Ready Queue.

For a simple single-CPU scheduling problem without additional blocking intervals:

\[
Waiting\ Time = Turnaround\ Time - Burst\ Time
\]

**Goal:** Minimize Waiting Time.

### 3.5 Response Time (RT)

Response Time is the time between the arrival of a process and the first time it gets the CPU.

\[
Response\ Time = First\ Start\ Time - Arrival\ Time
\]

**Goal:** Minimize Response Time.

**Important:** Response Time is not the same as Turnaround Time.

### 3.6 Summary of Scheduling Criteria

| Criteria | Meaning | Objective |
|---|---|---|
| CPU Utilization | Percentage of time CPU is busy | Maximize |
| Throughput | Processes completed per unit time | Maximize |
| Turnaround Time | Completion time − Arrival time | Minimize |
| Waiting Time | Time spent waiting in Ready Queue | Minimize |
| Response Time | First CPU start − Arrival time | Minimize |

---

## 4. Important Terms Used in CPU Scheduling

### 4.1 Arrival Time (AT)

Arrival Time is the time at which a process enters the Ready Queue and becomes available for CPU scheduling.

### 4.2 Burst Time (BT)

Burst Time is the amount of CPU time required by a process to complete its execution.

It is also called CPU Burst Time.

### 4.3 Completion Time (CT)

Completion Time is the time at which a process finishes execution.

### 4.4 Start Time (ST)

Start Time is the time at which a process first gets the CPU.

### 4.5 Time Quantum

Time Quantum is the fixed amount of CPU time allocated to a process in the Round Robin scheduling algorithm.

### 4.6 Gantt Chart

A Gantt Chart is a graphical representation of process execution over time.

Example:

```text
+--------+--------+--------+
|   P1   |   P2   |   P3   |
+--------+--------+--------+
0        4        7        9
```

It shows:

- Which process executes.
- The order of execution.
- The start and completion times.

---

## 5. First Come First Serve (FCFS) Scheduling

FCFS is the simplest CPU scheduling algorithm.

The process that arrives first gets the CPU first.

It follows the **FIFO (First In First Out)** principle.

### 5.1 Characteristics

1. Non-preemptive scheduling algorithm.
2. Processes are executed in arrival order.
3. Simple to implement.
4. Uses a FIFO queue.
5. May cause the Convoy Effect.

### 5.2 Example

Consider the following processes:

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 2 |

**Step 1: Determine execution order**

P1 arrives first, followed by P2 and P3.

Execution order:

P1 → P2 → P3

**Step 2: Draw Gantt Chart**

```text
+--------+--------+--------+
|   P1   |   P2   |   P3   |
+--------+--------+--------+
0        5        8        10
```

**Step 3: Calculate Completion Time**

| Process | Completion Time |
|---|---:|
| P1 | 5 |
| P2 | 8 |
| P3 | 10 |

**Step 4: Calculate Turnaround Time**

\[
TAT = CT - AT
\]

| Process | CT | AT | TAT |
|---|---:|---:|---:|
| P1 | 5 | 0 | 5 |
| P2 | 8 | 1 | 7 |
| P3 | 10 | 2 | 8 |

**Step 5: Calculate Waiting Time**

\[
WT = TAT - BT
\]

| Process | TAT | BT | WT |
|---|---:|---:|---:|
| P1 | 5 | 5 | 0 |
| P2 | 7 | 3 | 4 |
| P3 | 8 | 2 | 6 |

**Step 6: Average Waiting Time**

\[
Average\ WT = \frac{0+4+6}{3}
\]

\[
\boxed{Average\ WT = 3.33}
\]

**Step 7: Average Turnaround Time**

\[
Average\ TAT = \frac{5+7+8}{3}
\]

\[
\boxed{Average\ TAT = 6.67}
\]

### 5.3 Advantages

- Simple and easy to implement.
- Fair according to arrival order.
- No starvation due to priority differences.

### 5.4 Disadvantages

- Can produce high average waiting time.
- Not suitable for interactive systems.
- A long process can delay all shorter processes.

### 5.5 Convoy Effect

The Convoy Effect occurs when many short processes wait for a long CPU-bound process to finish.

**Example:**

A long process occupies the CPU while several short processes remain in the Ready Queue.

**Important:** Convoy Effect is commonly associated with FCFS scheduling.

---

## 6. Shortest Job First (SJF) Scheduling

Shortest Job First selects the process with the smallest CPU Burst Time.

The process requiring the least CPU time is executed first.

### 6.1 Types of SJF

1. Non-Preemptive SJF
2. Preemptive SJF (Shortest Remaining Time First)

### 6.2 Non-Preemptive SJF

In Non-Preemptive SJF, once a process starts execution, it continues until completion or blocking.

The CPU is allocated to the available process having the shortest burst time.

### 6.3 Example

Consider the following processes. All processes arrive at time 0.

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 6 |
| P2 | 0 | 2 |
| P3 | 0 | 4 |
| P4 | 0 | 1 |

**Step 1: Arrange processes according to Burst Time**

Shortest Burst Time first:

P4 → P2 → P3 → P1

**Step 2: Gantt Chart**

```text
+------+------+--------+----------+
|  P4  |  P2  |   P3   |    P1    |
+------+------+--------+----------+
0      1      3        7          13
```

**Step 3: Calculate Completion Time**

| Process | CT |
|---|---:|
| P1 | 13 |
| P2 | 3 |
| P3 | 7 |
| P4 | 1 |

**Step 4: Calculate Turnaround Time**

\[
TAT = CT - AT
\]

| Process | CT | AT | TAT |
|---|---:|---:|---:|
| P1 | 13 | 0 | 13 |
| P2 | 3 | 0 | 3 |
| P3 | 7 | 0 | 7 |
| P4 | 1 | 0 | 1 |

**Step 5: Calculate Waiting Time**

\[
WT = TAT - BT
\]

| Process | TAT | BT | WT |
|---|---:|---:|---:|
| P1 | 13 | 6 | 7 |
| P2 | 3 | 2 | 1 |
| P3 | 7 | 4 | 3 |
| P4 | 1 | 1 | 0 |

**Step 6: Average Waiting Time**

\[
Average\ WT = \frac{7+1+3+0}{4}
\]

\[
\boxed{Average\ WT = 2.75}
\]

**Step 7: Average Turnaround Time**

\[
Average\ TAT = \frac{13+3+7+1}{4}
\]

\[
\boxed{Average\ TAT = 6}
\]

### 6.4 Advantages

1. Minimizes average waiting time when all processes are available together and burst times are known.
2. Provides faster execution to short processes.
3. Useful for batch processing.

### 6.5 Disadvantages

1. Exact CPU burst time is difficult to know in advance.
2. Long processes may suffer starvation.
3. Not ideal for interactive systems.

### 6.6 Important Point

SJF is optimal for minimizing average waiting time when all processes are available at the same time and their CPU burst times are known.

---

## 7. Shortest Remaining Time First (SRTF)

SRTF is the preemptive version of SJF.

The CPU is allocated to the process having the smallest remaining CPU burst time.

If a new process arrives with a shorter remaining time than the currently running process, the current process is preempted.

### 7.1 Characteristics

- Preemptive scheduling algorithm.
- Selects the process with the shortest remaining time.
- New arrivals can preempt the currently running process.
- Can cause starvation of long processes.

### 7.2 Example

Consider the following processes:

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 2 |
| P4 | 3 | 1 |

**Step 1: Scheduling decisions**

- At time 0, P1 starts.
- At time 1, P2 arrives. P1 has 7 units remaining, while P2 requires 4 units. P2 preempts P1.
- At time 2, P3 arrives with 2 units, so P3 preempts P2.
- At time 3, P4 arrives with 1 unit. P3 also has 1 unit remaining. Assuming the currently running process wins a tie, P3 completes first.
- P4 then executes, followed by P2 and P1.

**Step 2: Gantt Chart**

```text
+----+----+----+----+--------+-------------+
| P1 | P2 | P3 | P4 |   P2   |     P1      |
+----+----+----+----+--------+-------------+
0    1    2    4    5        8             15
```

**Step 3: Completion Time**

| Process | CT |
|---|---:|
| P1 | 15 |
| P2 | 8 |
| P3 | 4 |
| P4 | 5 |

**Step 4: Turnaround Time**

\[
TAT = CT - AT
\]

| Process | CT | AT | TAT |
|---|---:|---:|---:|
| P1 | 15 | 0 | 15 |
| P2 | 8 | 1 | 7 |
| P3 | 4 | 2 | 2 |
| P4 | 5 | 3 | 2 |

**Step 5: Waiting Time**

\[
WT = TAT - BT
\]

| Process | TAT | BT | WT |
|---|---:|---:|---:|
| P1 | 15 | 8 | 7 |
| P2 | 7 | 4 | 3 |
| P3 | 2 | 2 | 0 |
| P4 | 2 | 1 | 1 |

**Step 6: Average Waiting Time**

\[
Average\ WT = \frac{7+3+0+1}{4}
\]

\[
\boxed{Average\ WT = 2.75}
\]

**Step 7: Average Turnaround Time**

\[
Average\ TAT = \frac{15+7+2+2}{4}
\]

\[
\boxed{Average\ TAT = 6.5}
\]

**Note:** Tie-breaking rules can change the order of execution in scheduling problems. Always follow the rule specified in the question.

---

## 8. Priority Scheduling

In Priority Scheduling, each process is assigned a priority.

The CPU is allocated to the process having the highest priority among the available processes.

**Important:** In many textbook problems, a smaller priority number represents a higher priority. However, the convention must be checked in the question.

### 8.1 Types of Priority Scheduling

1. Preemptive Priority Scheduling
2. Non-Preemptive Priority Scheduling

### 8.2 Non-Preemptive Priority Scheduling

Once a process starts execution, it continues until it completes or enters the Waiting state.

### 8.3 Preemptive Priority Scheduling

If a new process arrives with a higher priority than the currently running process, it can preempt the current process.

### 8.4 Example

Assume lower priority number means higher priority. All processes arrive at time 0.

| Process | Burst Time | Priority |
|---|---:|---:|
| P1 | 4 | 3 |
| P2 | 3 | 1 |
| P3 | 2 | 4 |
| P4 | 1 | 2 |

**Execution Order:**

P2 → P4 → P1 → P3

**Gantt Chart**

```text
+--------+------+------+--------+
|   P2   |  P4  |  P1  |   P3   |
+--------+------+------+--------+
0        3      4      8        10
```

### 8.5 Advantages

- Important processes can execute earlier.
- Suitable for priority-based systems.
- Supports differentiated service levels.

### 8.6 Disadvantages

- Low-priority processes may suffer starvation.
- Priority assignment can be difficult.
- Priority inversion may occur.

### 8.7 Starvation

Starvation is a situation in which a process waits indefinitely because other processes keep receiving CPU resources.

### 8.8 Aging

Aging is a technique used to prevent starvation.

In Aging, the priority of a process is gradually increased as its waiting time increases.

**Example:**

A process waiting for a long time receives a higher priority so that it can eventually execute.

**Important:** Aging is commonly used with Priority Scheduling to reduce starvation.

### 8.9 Priority Inversion

Priority Inversion occurs when a high-priority process is forced to wait because a lower-priority process holds a resource required by it.

Priority inheritance is one technique used to address this problem.

---

## 9. Round Robin (RR) Scheduling

Round Robin is a preemptive CPU scheduling algorithm mainly used in time-sharing systems.

Each process gets a fixed amount of CPU time called the **Time Quantum**.

If a process does not complete within its time quantum, it is preempted and placed at the end of the Ready Queue.

### 9.1 Characteristics

1. Preemptive scheduling algorithm.
2. Uses a fixed time quantum.
3. Follows circular queue order.
4. Suitable for time-sharing systems.
5. Provides fair CPU sharing among ready processes.

### 9.2 Working

1. Processes are placed in the Ready Queue.
2. The first process gets the CPU.
3. It executes for one time quantum or until it completes or blocks.
4. If unfinished when its quantum expires, it goes to the end of the Ready Queue.
5. The next process receives the CPU.

### 9.3 Example

Consider the following processes:

| Process | Arrival Time | Burst Time |
|---|---:|---:|
| P1 | 0 | 5 |
| P2 | 0 | 4 |
| P3 | 0 | 2 |

Time Quantum = 2 units.

**Step 1: Execution**

- P1 executes for 2 units; remaining time = 3.
- P2 executes for 2 units; remaining time = 2.
- P3 executes for 2 units and completes.
- P1 executes for 2 units; remaining time = 1.
- P2 executes for 2 units and completes.
- P1 executes for 1 unit and completes.

**Step 2: Gantt Chart**

```text
+------+------+------+------ +------+------+
|  P1  |  P2  |  P3  |  P1   |  P2  |  P1  |
+------+------+------+-------+------+------+
0      2      4      6       8      10     11
```

**Step 3: Completion Time**

| Process | CT |
|---|---:|
| P1 | 11 |
| P2 | 10 |
| P3 | 6 |

**Step 4: Turnaround Time**

\[
TAT = CT - AT
\]

| Process | CT | AT | TAT |
|---|---:|---:|---:|
| P1 | 11 | 0 | 11 |
| P2 | 10 | 0 | 10 |
| P3 | 6 | 0 | 6 |

**Step 5: Waiting Time**

\[
WT = TAT - BT
\]

| Process | TAT | BT | WT |
|---|---:|---:|---:|
| P1 | 11 | 5 | 6 |
| P2 | 10 | 4 | 6 |
| P3 | 6 | 2 | 4 |

**Step 6: Average Waiting Time**

\[
Average\ WT = \frac{6+6+4}{3}
\]

\[
\boxed{Average\ WT = 5.33}
\]

**Step 7: Average Turnaround Time**

\[
Average\ TAT = \frac{11+10+6}{3}
\]

\[
\boxed{Average\ TAT = 9}
\]

### 9.4 Advantages

1. Fair CPU allocation.
2. Good response time for interactive processes.
3. Prevents indefinite CPU occupation by one process.
4. Suitable for time-sharing systems.

### 9.5 Disadvantages

1. Too small a time quantum causes excessive context switching.
2. Too large a time quantum makes RR behave like FCFS.
3. Performance depends heavily on the selected time quantum.

### 9.6 Effect of Time Quantum

| Time Quantum | Effect |
|---|---|
| Very small | More context switching and overhead |
| Very large | Behaves like FCFS |
| Properly selected | Balances responsiveness and overhead |

**Important:** The time quantum should be large compared with context-switching time, but small enough to provide good response time.

---

## 10. Highest Response Ratio Next (HRRN)

HRRN is a non-preemptive CPU scheduling algorithm.

It selects the process having the highest Response Ratio.

### 10.1 Formula

\[
Response\ Ratio =
\frac{Waiting\ Time + Burst\ Time}{Burst\ Time}
\]

Or:

\[
Response\ Ratio = 1 + \frac{Waiting\ Time}{Burst\ Time}
\]

### 10.2 Working

1. Calculate the waiting time of each ready process.
2. Calculate its response ratio.
3. Select the process with the highest ratio.
4. Execute the selected process until it completes or blocks.
5. Repeat the process.

### 10.3 Example

| Process | Waiting Time | Burst Time |
|---|---:|---:|
| P1 | 4 | 4 |
| P2 | 2 | 2 |
| P3 | 6 | 3 |

Calculate response ratios:

For P1:

\[
RR = \frac{4+4}{4}=2
\]

For P2:

\[
RR = \frac{2+2}{2}=2
\]

For P3:

\[
RR = \frac{6+3}{3}=3
\]

Therefore, P3 is selected because it has the highest response ratio.

### 10.4 Advantages

- Reduces the possibility of starvation.
- Considers both waiting time and burst time.
- Gives preference to processes that have waited longer.

### 10.5 Disadvantages

- Requires response ratio calculation.
- More complex than FCFS.
- It is non-preemptive.

---

## 11. Multilevel Queue Scheduling

In Multilevel Queue Scheduling, the Ready Queue is divided into multiple separate queues based on process characteristics.

Each queue may have its own scheduling algorithm.

### 11.1 Example

```text
       +----------------------+
       | System Processes     |
       | Priority Queue       |
       +----------------------+
                  |
       +----------------------+
       | Interactive Processes|
       | Round Robin           |
       +----------------------+
                  |
       +----------------------+
       | Batch Processes      |
       | FCFS                  |
       +----------------------+
                  |
                 CPU
```

### 11.2 Characteristics

- Processes are permanently assigned to a queue in the basic model.
- Different queues can use different scheduling algorithms.
- Scheduling between queues can use fixed priority or time slicing.

### 11.3 Advantages

- Separates different types of processes.
- Allows different scheduling policies.
- Useful for systems with different process categories.

### 11.4 Disadvantages

- A lower-priority queue may suffer starvation.
- Processes generally cannot move between queues in the basic model.
- Queue management can be complex.

---

## 12. Multilevel Feedback Queue Scheduling (MLFQ)

Multilevel Feedback Queue Scheduling is an advanced scheduling algorithm in which processes can move between different queues according to their CPU usage and scheduling behaviour.

### 12.1 Characteristics

1. Uses multiple priority queues.
2. Processes can move between queues.
3. CPU-bound processes may move to lower-priority queues.
4. Interactive or short CPU-burst processes may remain in higher-priority queues.
5. Aging or priority boosting can help prevent starvation.

### 12.2 Example

```text
       +----------------------+
       | Queue 0              |
       | Highest Priority    |
       | Time Quantum = 4     |
       +----------------------+
                  |
                  v
       +----------------------+
       | Queue 1              |
       | Medium Priority     |
       | Time Quantum = 8     |
       +----------------------+
                  |
                  v
       +----------------------+
       | Queue 2              |
       | Lowest Priority     |
       | FCFS                  |
       +----------------------+
```

*Note: Time quantum values and queue policies are illustrative. Actual MLFQ configurations vary.*

### 12.3 Advantages

- Flexible scheduling.
- Suitable for interactive systems.
- Adapts to process behaviour.
- Can provide good response time.

### 12.4 Disadvantages

- Complex implementation.
- Requires careful selection of queue policies.
- Incorrect configuration may cause starvation.

### 12.5 Multilevel Queue vs Multilevel Feedback Queue

| Basis | Multilevel Queue | Multilevel Feedback Queue |
|---|---|---|
| Queue movement | Generally fixed | Processes can move |
| Flexibility | Less flexible | More flexible |
| Process classification | Usually based on process type | Based on process behaviour and other rules |
| Complexity | Lower | Higher |
| Starvation | Possible | Can be reduced using aging or priority boosting |

---

## 13. Comparison of CPU Scheduling Algorithms

| Algorithm | Type | Main Selection Rule | Starvation |
|---|---|---|---|
| FCFS | Non-preemptive | Arrival order | No starvation due to priority |
| SJF | Non-preemptive | Shortest CPU burst | Possible |
| SRTF | Preemptive | Shortest remaining time | Possible |
| Priority | Both | Highest priority | Possible |
| Round Robin | Preemptive | Circular order and time quantum | Generally avoids indefinite waiting under normal assumptions |
| HRRN | Non-preemptive | Highest response ratio | Reduces starvation |
| Multilevel Queue | Usually fixed queue policies | Queue priority and internal policy | Possible |
| Multilevel Feedback Queue | Usually preemptive | Dynamic queue priority | Possible, but aging can reduce it |

---

## 14. Important Formulas for CPU Scheduling

### 14.1 Turnaround Time

\[
TAT = CT - AT
\]

### 14.2 Waiting Time

\[
WT = TAT - BT
\]

### 14.3 Response Time

\[
RT = First\ Start\ Time - AT
\]

### 14.4 Average Waiting Time

\[
Average\ WT =
\frac{\sum Waiting\ Time}{Number\ of\ Processes}
\]

### 14.5 Average Turnaround Time

\[
Average\ TAT =
\frac{\sum Turnaround\ Time}{Number\ of\ Processes}
\]

### 14.6 CPU Utilization

\[
CPU\ Utilization =
\frac{CPU\ Busy\ Time}{Total\ Time}\times100
\]

### 14.7 Throughput

\[
Throughput =
\frac{Number\ of\ Completed\ Processes}{Total\ Time}
\]

### 14.8 HRRN Response Ratio

\[
Response\ Ratio =
\frac{Waiting\ Time + Burst\ Time}{Burst\ Time}
\]

---

## 15. Important Exam Facts

1. CPU Scheduling selects a process from the Ready Queue.
2. The Short-Term Scheduler is also called the CPU Scheduler.
3. FCFS stands for First Come First Serve.
4. FCFS follows the FIFO principle.
5. FCFS is non-preemptive.
6. Convoy Effect is associated with FCFS.
7. SJF stands for Shortest Job First.
8. SJF selects the process with the shortest CPU burst.
9. SJF is optimal for minimum average waiting time when all processes arrive together and burst times are known.
10. SRTF is the preemptive version of SJF.
11. SRTF selects the process with the shortest remaining CPU time.
12. Priority Scheduling assigns priority to each process.
13. Priority Scheduling may be preemptive or non-preemptive.
14. Starvation may occur in Priority Scheduling.
15. Aging helps prevent starvation.
16. Priority Inversion occurs when a high-priority process waits for a resource held by a lower-priority process.
17. Round Robin is a preemptive scheduling algorithm.
18. Round Robin uses a fixed time quantum.
19. Round Robin is suitable for time-sharing systems.
20. A very large time quantum makes Round Robin behave like FCFS.
21. A very small time quantum increases context-switching overhead.
22. HRRN stands for Highest Response Ratio Next.
23. HRRN is non-preemptive.
24. HRRN considers waiting time and burst time.
25. Multilevel Queue Scheduling uses separate queues for different process categories.
26. In basic Multilevel Queue Scheduling, processes generally do not move between queues.
27. Multilevel Feedback Queue allows processes to move between queues.
28. CPU Utilization should be maximized.
29. Throughput should be maximized.
30. Waiting Time should be minimized.
31. Turnaround Time should be minimized.
32. Response Time should be minimized.
33. Turnaround Time = Completion Time − Arrival Time.
34. Waiting Time = Turnaround Time − Burst Time, for the standard CPU scheduling model without additional blocking intervals.
35. Response Time = First Start Time − Arrival Time.
36. Dispatch Latency is the time required to stop one process and start another.
37. Gantt Charts represent process execution over time.
38. A process may be preempted when its time quantum expires.
39. Non-preemptive scheduling generally has less scheduling-related context-switching overhead.
40. Preemptive scheduling is useful for interactive and time-sharing systems.

---

## 16. Quick Revision

| Algorithm / Term | Important Point |
|---|---|
| FCFS | FIFO, non-preemptive |
| SJF | Shortest CPU burst first |
| SRTF | Preemptive SJF |
| Priority | Highest-priority process first |
| Aging | Helps prevent starvation |
| Priority Inversion | High-priority process waits for lower-priority resource holder |
| Round Robin | Fixed time quantum |
| HRRN | Highest response ratio |
| Multilevel Queue | Separate queues, generally fixed assignment |
| MLFQ | Processes can move between queues |
| Convoy Effect | Associated with FCFS |
| Gantt Chart | Graphical process execution timeline |
| CPU Utilization | Maximize |
| Throughput | Maximize |
| Waiting Time | Minimize |
| Turnaround Time | Minimize |
| Response Time | Minimize |

---


**The Dheeraj Academy | Learn Concepts. Practice Questions. Achieve Excellence.**
