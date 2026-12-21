**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 11: Disk Management

## 11.1 Introduction to Disk Management

**Disk Management** is an important function of an operating system that deals with the organization, storage, retrieval and scheduling of data on secondary storage devices.

The operating system manages disk space and controls how disk requests are processed.

### Main Functions of Disk Management

1. Disk formatting.
2. Disk partitioning.
3. Disk scheduling.
4. Free-space management.
5. Storage allocation.
6. Disk initialization.
7. Bad block management.
8. Disk performance monitoring.

### Objectives of Disk Management

- Efficient utilization of disk space.
- Faster data access.
- Reduced disk access time.
- Improved system performance.
- Reliable storage of data.

---

## 11.2 Disk Basics

A magnetic disk is a secondary storage device used to store data permanently.

It provides non-volatile storage, meaning data remains stored even when power is switched off.

### Structure of a Magnetic Disk

A magnetic disk consists of the following components:

1. **Platter:** A circular disk coated with magnetic material.
2. **Track:** A concentric circular path on a platter where data is stored.
3. **Sector:** A subdivision of a track that stores a fixed amount of data.
4. **Cylinder:** A collection of tracks at the same radius on different platter surfaces.
5. **Read/Write Head:** Reads data from and writes data to the disk.
6. **Disk Arm:** Moves the read/write heads to the required track.
7. **Spindle:** Rotates the platters.

### Disk Structure Diagram

```text
          Magnetic Disk

       ___________________
      /                   \
     /    _____________    \
    |    /             \    |
    |   /   Track       \   |
    |  |   ___________   |  |
    |  |  /           \  |  |
    |  | |   Sector    | |  |
    |  |  \___________/  |  |
    |   \               /   |
     \    \___________/     /
      \___________________/
```

### Important Terms

| Term | Meaning |
|---|---|
| Platter | Circular magnetic disk |
| Track | Circular path on a platter |
| Sector | Subdivision of a track |
| Cylinder | Same-radius tracks across platter surfaces |
| Read/Write Head | Reads and writes data |
| Disk Arm | Moves the heads |
| Spindle | Rotates the platters |

**Important:** A cylinder consists of tracks located at the same radius on different recording surfaces.

---

## 11.3 Disk Access Mechanism

When a disk request is received, the disk must locate the required data.

The main components of disk access time are:

### 1. Seek Time

**Seek Time** is the time required to move the read/write head to the required track.

- It depends on the movement of the disk arm.
- It is generally reduced by efficient disk scheduling.

### 2. Rotational Latency

**Rotational Latency** is the time required for the required sector to rotate under the read/write head.

It depends on the rotational speed of the disk.

### 3. Transfer Time

**Transfer Time** is the time required to transfer data between the disk and main memory.

### 4. Controller Overhead

It is the additional time spent by the disk controller processing a request.

### Disk Access Time Formula

\[
Disk\ Access\ Time =
Seek\ Time + Rotational\ Latency + Transfer\ Time
\]

If controller overhead is included:

\[
Total\ Time =
Seek + Rotational\ Latency + Transfer + Overhead
\]

**Important:** Some exam questions define disk access time without controller overhead. Follow the formula specified in the question.

---

## 11.4 Rotational Latency Calculation

Rotational latency depends on the rotational speed of the disk, measured in RPM (Revolutions Per Minute).

### Average Rotational Latency

For a disk rotating at a constant speed, average rotational latency is approximately half of one complete rotation.

\[
Average\ Rotational\ Latency =
\frac{1}{2}\times Rotation\ Time
\]

### Rotation Time

\[
Rotation\ Time = \frac{60}{RPM}\ seconds
\]

Therefore:

\[
Average\ Rotational\ Latency =
\frac{30}{RPM}\ seconds
\]

### Example

Given:

- Disk speed = 7200 RPM

Average rotational latency:

\[
=\frac{30}{7200}
\]

\[
=0.004167\ seconds
\]

\[
=4.167\ ms
\]

<badge color="success">Important Formula</badge>

For a 7200 RPM disk, average rotational latency is approximately **4.17 ms**.

---

## 11.5 Disk Scheduling

**Disk Scheduling** is the technique used by an operating system to determine the order in which pending disk I/O requests are serviced.

The main objective is to reduce head movement and improve disk performance.

### Need for Disk Scheduling

- Reduces seek time.
- Reduces unnecessary head movement.
- Improves disk throughput.
- Reduces average waiting time.
- Improves overall system performance.

### Disk Scheduling Algorithms

1. FCFS (First Come First Serve)
2. SSTF (Shortest Seek Time First)
3. SCAN
4. C-SCAN (Circular SCAN)
5. LOOK
6. C-LOOK

---

## 11.6 FCFS Disk Scheduling

**FCFS (First Come First Serve)** services disk requests in the order in which they arrive.

It is the simplest disk scheduling algorithm.

### Working

1. Disk requests are placed in a queue.
2. The first request is serviced first.
3. The next request is serviced after completing the previous request.
4. Requests are processed in arrival order.

### Example

Request Queue:

```text
98, 183, 37, 122, 14, 124, 65, 67
```

Initial Head Position = 53

Head Movement:

\[
|53-98|=45
\]

\[
|98-183|=85
\]

\[
|183-37|=146
\]

\[
|37-122|=85
\]

\[
|122-14|=108
\]

\[
|14-124|=110
\]

\[
|124-65|=59
\]

\[
|65-67|=2
\]

Total Head Movement:

\[
45+85+146+85+108+110+59+2
\]

\[
\boxed{640\ cylinders}
\]

### Advantages

- Simple to implement.
- Fair in arrival order.
- No starvation due to scheduling order.

### Disadvantages

- May cause large head movements.
- Average seek time can be high.
- Does not consider the location of requests.

---

## 11.7 SSTF Disk Scheduling

**SSTF (Shortest Seek Time First)** selects the request that is closest to the current head position.

It tries to minimize the immediate head movement.

### Working

1. Check all pending disk requests.
2. Calculate the distance from the current head position to each request.
3. Select the request with the shortest distance.
4. Move the head to that request.
5. Repeat until all requests are completed.

### Example

Request Queue:

```text
98, 183, 37, 122, 14, 124, 65, 67
```

Initial Head Position = 53

One possible service order:

```text
53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183
```

Head Movement:

\[
12+2+30+23+84+24+2+59
\]

\[
\boxed{236\ cylinders}
\]

### Advantages

- Usually provides less head movement than FCFS.
- Reduces average seek time in many workloads.
- Improves disk throughput.

### Disadvantages

- May cause starvation.
- Requests far from the current head position may wait for a long time.
- It is not always globally optimal.

**Important:** SSTF selects the nearest pending request, not necessarily the request with the smallest cylinder number.

---

## 11.8 SCAN Disk Scheduling

**SCAN** is also known as the **Elevator Algorithm**.

In this algorithm, the disk head moves in one direction and services all requests along its path. After reaching the end of the disk, it reverses direction.

### Working

1. The head moves in a particular direction.
2. It services requests in that direction.
3. It reaches the end of the disk.
4. It reverses direction.
5. It services the remaining requests.

### Example

Request Queue:

```text
98, 183, 37, 122, 14, 124, 65, 67
```

Initial Head Position = 53

Assume:

- Disk cylinders: 0 to 199
- Initial direction: Towards higher-numbered cylinders

Service order:

```text
53 → 65 → 67 → 98 → 122 → 124 → 183 → 199 → 37 → 14
```

Total Head Movement:

\[
(199-53)+(199-14)
\]

\[
146+185
\]

\[
\boxed{331\ cylinders}
\]

### Advantages

- Provides better performance than FCFS in many cases.
- Reduces the possibility of starvation.
- Provides more predictable waiting times.

### Disadvantages

- Requests just behind the head may have to wait for a complete sweep.
- The head may travel to the physical end even when no request exists there.

**Important:** SCAN moves to the end of the disk before reversing direction.

---

## 11.9 C-SCAN Disk Scheduling

**C-SCAN (Circular SCAN)** services requests in only one direction.

When the head reaches the end of the disk, it returns to the beginning without servicing requests during the return movement.

It then continues servicing requests in the original direction.

### Working

1. The head moves in one direction.
2. It services requests along the path.
3. It reaches the last cylinder.
4. It jumps to the first cylinder.
5. It continues in the same direction.

### Example

Request Queue:

```text
98, 183, 37, 122, 14, 124, 65, 67
```

Initial Head Position = 53

Assume:

- Disk cylinders: 0 to 199
- Direction: Towards higher-numbered cylinders

Service order:

```text
53 → 65 → 67 → 98 → 122 → 124 → 183
   → 199 → 0 → 14 → 37
```

Total Head Movement:

\[
(199-53)+(199-0)+37
\]

\[
146+199+37
\]

\[
\boxed{382\ cylinders}
\]

### Advantages

- Provides more uniform waiting time than SCAN in many workloads.
- Services requests in one direction.
- Reduces differences in waiting time across cylinder locations.

### Disadvantages

- The return movement adds head movement.
- It may not be efficient when requests are concentrated in a small region.

**Important:** During the return from the last cylinder to the first cylinder, C-SCAN does not service requests.

---

## 11.10 LOOK Disk Scheduling

**LOOK** is an improved version of SCAN.

In LOOK, the head moves in one direction and services all requests until the last pending request in that direction. It then reverses direction.

Unlike SCAN, it does not move to the physical end of the disk unless a request exists there.

### Working

1. The head moves in one direction.
2. It services all requests along the path.
3. It stops at the last request in that direction.
4. It reverses direction.
5. It services the remaining requests.

### Example

Request Queue:

```text
98, 183, 37, 122, 14, 124, 65, 67
```

Initial Head Position = 53

Assume direction towards higher-numbered cylinders.

Service order:

```text
53 → 65 → 67 → 98 → 122 → 124 → 183
   → 37 → 14
```

Total Head Movement:

\[
(183-53)+(183-14)
\]

\[
130+169
\]

\[
\boxed{299\ cylinders}
\]

### Advantages

- Avoids unnecessary movement to disk boundaries.
- Usually reduces head movement compared with SCAN.
- Provides good performance.

### Disadvantages

- Waiting time may vary depending on request distribution.
- Requests just behind the head may wait for the next sweep.

---

## 11.11 C-LOOK Disk Scheduling

**C-LOOK** is an improved version of C-SCAN.

The head services requests in one direction until it reaches the last pending request in that direction. It then jumps to the lowest pending request and continues in the same direction.

It does not move to the physical disk boundaries unless requests exist there.

### Working

1. The head moves in one direction.
2. It services requests along the path.
3. It reaches the last pending request in that direction.
4. It jumps to the first pending request at the other end.
5. It continues in the same direction.

### Example

Request Queue:

```text
98, 183, 37, 122, 14, 124, 65, 67
```

Initial Head Position = 53

Assume direction towards higher-numbered cylinders.

Service order:

```text
53 → 65 → 67 → 98 → 122 → 124 → 183
   → 14 → 37
```

Total Head Movement:

\[
(183-53)+(183-14)+(37-14)
\]

\[
130+169+23
\]

\[
\boxed{322\ cylinders}
\]

### Advantages

- Avoids unnecessary movement to disk boundaries.
- Provides more uniform waiting time than LOOK in many workloads.
- Services requests in one direction.

### Disadvantages

- The circular jump adds head movement.
- Performance depends on request distribution.

---

## 11.12 Comparison of Disk Scheduling Algorithms

| Algorithm | Working Principle | Main Disadvantage |
|---|---|---|
| FCFS | Services requests in arrival order | High head movement |
| SSTF | Selects nearest request | Starvation possible |
| SCAN | Moves to disk end, then reverses | Unnecessary boundary movement |
| C-SCAN | Services in one direction, then returns to start | Circular return movement |
| LOOK | Reverses at last pending request | Variable waiting time |
| C-LOOK | Jumps between last and first pending requests | Circular jump movement |

### Important Differences

| SCAN | LOOK |
|---|---|
| Moves to physical disk boundary before reversing | Reverses at the last pending request |
| May perform unnecessary movement | Avoids unnecessary movement |
| Also called Elevator Algorithm | Improved version of SCAN |

| C-SCAN | C-LOOK |
|---|---|
| Moves to physical disk boundary | Moves to last pending request |
| Returns to the opposite disk boundary | Jumps to the first pending request |
| Circular version of SCAN | Circular version of LOOK |

### Key Points

- FCFS follows arrival order.
- SSTF selects the nearest request.
- SCAN moves in both directions.
- C-SCAN services requests in one direction.
- LOOK reverses at the last pending request.
- C-LOOK jumps between pending requests.

---

## 11.13 Total Head Movement

Total Head Movement is the sum of the absolute differences between consecutive head positions.

\[
Total\ Head\ Movement =
\sum_{i=1}^{n}|H_i-H_{i-1}|
\]

Where:

- \(H_i\) = Current head position
- \(H_{i-1}\) = Previous head position
- n = Number of movements

### Example

Head Movement:

```text
50 → 80 → 120 → 90
```

\[
=|80-50|+|120-80|+|90-120|
\]

\[
=30+40+30
\]

\[
\boxed{100\ cylinders}
\]

**Important:** Always calculate the absolute difference between consecutive head positions.

---

## 11.14 Total Disk Transfer Time

Total disk transfer time can include seek time, rotational latency and data transfer time.

\[
Disk\ Access\ Time =
Seek\ Time + Rotational\ Latency + Transfer\ Time
\]

### Example

Given:

- Seek Time = 5 ms
- Average Rotational Latency = 4 ms
- Transfer Time = 2 ms

\[
Disk\ Access\ Time=5+4+2
\]

\[
\boxed{11\ ms}
\]

### Transfer Time Calculation

If the disk rotates at R RPM and transfers N sectors per rotation, then the time for transferring S sectors (assuming continuous transfer and no additional overhead) is:

\[
Transfer\ Time =
\frac{S}{N}\times\frac{60}{R}
\]

Where:

- S = Number of sectors to transfer
- N = Number of sectors per track/rotation
- R = Rotations per minute

The result is in seconds.

---

## 11.15 Disk Formatting

**Disk Formatting** is the process of preparing a storage device for storing data.

### Types of Formatting

#### 1. Low-Level Formatting (Physical Formatting)

- Divides a disk into tracks and sectors.
- Creates the basic physical organization of a disk.
- Usually performed by the manufacturer on modern disks.

#### 2. Partitioning

- Divides a physical disk into logical sections called partitions.
- Each partition can be managed separately.

#### 3. Logical Formatting

- Creates a file system on a partition.
- Organizes storage using structures such as directories and file allocation metadata.

### Comparison

| Low-Level Formatting | Logical Formatting |
|---|---|
| Creates tracks and sectors | Creates file system structures |
| Deals with physical organization | Deals with file organization |
| Usually performed during manufacturing | Usually performed by users or operating systems |

---

## 11.16 Disk Partitioning

**Disk Partitioning** is the process of dividing a physical storage device into multiple logical sections.

Each partition can be used independently.

### Advantages

- Allows multiple file systems.
- Helps organize data.
- Supports multiple operating systems.
- Separates system files from user data.

### Partitioning Schemes

#### 1. MBR (Master Boot Record)

- Traditional partitioning scheme.
- Uses a partition table stored in the first sector of the disk.
- Supports a maximum of four primary partition entries.
- Uses 32-bit sector addressing in the traditional format.
- Commonly associated with a practical disk-size limit of about 2 TiB when using 512-byte sectors.

#### 2. GPT (GUID Partition Table)

- Modern partitioning scheme.
- Supports very large disks.
- Supports many partitions, depending on implementation.
- Stores backup partition information.
- Commonly used with UEFI systems.

### MBR vs GPT

| MBR | GPT |
|---|---|
| Older partitioning scheme | Modern partitioning scheme |
| Maximum four primary partition entries | Supports many partitions |
| Traditional 32-bit LBA addressing | Uses 64-bit LBA addressing |
| Limited disk size | Supports much larger disks |
| No built-in backup partition table | Stores backup partition table |

---

## 11.17 Bad Block Management

A **Bad Block** is a disk sector that cannot reliably store or retrieve data.

Bad blocks may occur due to physical damage or storage-device errors.

### Methods of Bad Block Management

1. Sector sparing.
2. Sector slipping.
3. Bad block marking.
4. Error detection and correction mechanisms.

### Sector Sparing

A defective sector is replaced by a spare sector.

### Sector Slipping

The logical sector sequence is adjusted to bypass a defective sector by shifting subsequent sectors.

**Important:** Modern storage devices generally perform much of the physical bad-sector management internally.

---

## 11.18 HDD vs SSD

### HDD (Hard Disk Drive)

HDD stores data on rotating magnetic platters.

### SSD (Solid State Drive)

SSD stores data using flash memory and has no moving mechanical parts.

| HDD | SSD |
|---|---|
| Uses magnetic platters | Uses flash memory |
| Has moving mechanical parts | No moving mechanical parts |
| Has seek time | No mechanical seek time |
| Has rotational latency | No rotational latency |
| Generally slower random access | Generally faster random access |
| Often cheaper per GB | Often more expensive per GB |
| Can produce mechanical noise | Silent operation |

**Important:** Traditional disk scheduling algorithms such as SCAN and SSTF are primarily designed for magnetic disks. Their benefits are generally less significant for SSDs because SSDs have no mechanical head movement.

---

## 11.19 Important Formulas

### 1. Disk Access Time

\[
Disk\ Access\ Time =
Seek\ Time + Rotational\ Latency + Transfer\ Time
\]

### 2. Rotation Time

\[
Rotation\ Time=\frac{60}{RPM}
\]

### 3. Average Rotational Latency

\[
Average\ Rotational\ Latency=\frac{30}{RPM}
\]

### 4. Total Head Movement

\[
Total\ Head\ Movement =
\sum_{i=1}^{n}|H_i-H_{i-1}|
\]

### 5. Disk Transfer Time

\[
Transfer\ Time =
\frac{S}{N}\times\frac{60}{R}
\]

### 6. Average Seek Time

Average seek time is the average time required to move the disk head to the required track over a specified set of requests.

---

## 11.20 Important Facts for BPSC TRE 4.0

1. Disk management is an important function of the operating system.
2. Magnetic disks are non-volatile storage devices.
3. A platter is a circular magnetic disk.
4. A track is a circular path on a platter.
5. A sector is a subdivision of a track.
6. A cylinder consists of tracks at the same radius on different platter surfaces.
7. Read/write heads perform reading and writing operations.
8. The disk arm moves the read/write heads.
9. The spindle rotates the platters.
10. Seek Time is the time required to move the head to the required track.
11. Rotational Latency is the time required for the required sector to rotate under the head.
12. Transfer Time is the time required to transfer data.
13. Average rotational latency is half the rotation time.
14. RPM stands for Revolutions Per Minute.
15. Disk scheduling determines the order of disk I/O requests.
16. FCFS stands for First Come First Serve.
17. FCFS services requests in arrival order.
18. SSTF stands for Shortest Seek Time First.
19. SSTF selects the request closest to the current head position.
20. SSTF may cause starvation.
21. SCAN is also known as the Elevator Algorithm.
22. SCAN moves towards one end and then reverses direction.
23. C-SCAN services requests in one direction.
24. C-SCAN returns to the beginning without servicing requests during the return.
25. LOOK reverses direction at the last pending request.
26. C-LOOK is the circular version of LOOK.
27. LOOK avoids unnecessary movement to physical disk boundaries.
28. Total Head Movement is measured in cylinders in typical disk scheduling problems.
29. Disk access time includes seek time, rotational latency and transfer time.
30. Low-Level Formatting creates tracks and sectors.
31. Logical Formatting creates file system structures.
32. Partitioning divides a physical disk into logical sections.
33. MBR is an older partitioning scheme.
34. GPT is a modern partitioning scheme.
35. Traditional MBR supports four primary partition entries.
36. GPT supports much larger disks than traditional MBR.
37. A bad block is a sector that cannot reliably store or retrieve data.
38. Sector sparing replaces a defective sector with a spare sector.
39. HDD uses magnetic platters.
40. SSD uses flash memory.
41. SSD has no mechanical seek time.
42. SSD has no rotational latency.
43. SSTF attempts to minimize immediate head movement.
44. FCFS does not cause starvation due to its arrival-order scheduling.
45. Disk scheduling algorithms mainly improve mechanical disk performance.

---

## 11.21 Quick Revision

| Topic | Key Point |
|---|---|
| Platter | Circular magnetic disk |
| Track | Circular path on disk |
| Sector | Subdivision of a track |
| Cylinder | Same-radius tracks across surfaces |
| Seek Time | Head movement time |
| Rotational Latency | Waiting for sector rotation |
| Transfer Time | Time to transfer data |
| FCFS | Arrival-order scheduling |
| SSTF | Nearest request first |
| SCAN | Elevator Algorithm |
| C-SCAN | Circular SCAN |
| LOOK | Reverses at last pending request |
| C-LOOK | Circular LOOK |
| MBR | Traditional partitioning scheme |
| GPT | Modern partitioning scheme |
| HDD | Magnetic storage |
| SSD | Flash storage |
| Bad Block | Defective storage sector |
| Sector Sparing | Replaces bad sector with spare sector |

### Most Important Exam Points

- **Seek Time:** Time to move the disk head to the required track.
- **Rotational Latency:** Time to bring the required sector under the head.
- **Average Rotational Latency:** Half of one complete rotation.
- **FCFS:** Services requests in arrival order.
- **SSTF:** Selects the nearest pending request.
- **SCAN:** Also called the Elevator Algorithm.
- **C-SCAN:** Services requests in one direction.
- **LOOK:** Reverses at the last pending request.
- **C-LOOK:** Circular version of LOOK.
- **MBR:** Maximum four primary partition entries.
- **GPT:** Modern partitioning scheme.
- **SSD:** No mechanical seek time or rotational latency.

---

**The Dheeraj Academy | Making Complex Concepts Simple!**
