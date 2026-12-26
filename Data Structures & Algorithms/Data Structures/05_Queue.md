 **The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter 5: Queue

## 1. Introduction to Queue

A **Queue** is a linear data structure in which insertion takes place at one end, called **REAR**, and deletion takes place at the other end, called **FRONT**.

Queue follows the **FIFO (First In, First Out)** principle.

- The element inserted first is removed first.
- Insertion operation is called **ENQUEUE**.
- Deletion operation is called **DEQUEUE**.

### Real-Life Examples

1. People standing in a ticket counter line.
2. Printer queue.
3. CPU scheduling.
4. Customer service systems.
5. Network packet handling.

### Queue Representation

```text
FRONT                         REAR
  |                             |
  v                             v
+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |
+----+----+----+----+----+
```

If we perform DEQUEUE, element `10` will be removed first.

If we perform ENQUEUE with element `60`, it will be inserted at the REAR.

---

## 2. Queue as an Abstract Data Type (ADT)

A Queue ADT defines the operations that can be performed on a queue without specifying its implementation.

### Basic Queue Operations

| Operation | Description |
|---|---|
| ENQUEUE(x) | Inserts element x at the REAR |
| DEQUEUE() | Removes and returns the FRONT element |
| PEEK() / FRONT() | Returns the FRONT element without deleting it |
| REAR() | Returns the last element |
| isEmpty() | Checks whether the queue is empty |
| isFull() | Checks whether the queue is full |
| SIZE() | Returns the number of elements |

### Important Conditions

**Queue Overflow:**

Occurs when we try to insert an element into a full queue.

**Queue Underflow:**

Occurs when we try to delete an element from an empty queue.

---

## 3. Linear Queue

A **Linear Queue** is a simple queue in which insertion takes place at the REAR and deletion takes place at the FRONT.

It follows FIFO.

### Array Representation

Initially:

```c
front = -1;
rear = -1;
```

### ENQUEUE Operation

1. Check whether the queue is full.
2. If `rear == MAX - 1`, report Queue Overflow.
3. If the queue is empty, set `front = 0`.
4. Increment `rear`.
5. Insert the element at `queue[rear]`.

```c
void enqueue(int value)
{
    if (rear == MAX - 1)
    {
        printf("Queue Overflow\n");
    }
    else
    {
        if (front == -1)
            front = 0;

        queue[++rear] = value;
    }
}
```

### DEQUEUE Operation

1. Check whether the queue is empty.
2. If `front == -1` or `front > rear`, report Queue Underflow.
3. Remove the element at `queue[front]`.
4. Increment `front`.
5. If the queue becomes empty, reset `front` and `rear` to -1.

```c
int dequeue()
{
    if (front == -1 || front > rear)
    {
        printf("Queue Underflow\n");
        return -1;
    }

    int value = queue[front++];

    if (front > rear)
    {
        front = -1;
        rear = -1;
    }

    return value;
}
```

### Problem of Linear Queue: False Overflow

Consider an array of size 5:

```text
Index:  0   1   2   3   4
        10  20  30  40  50
        F               R
```

After deleting three elements:

```text
Index:  0   1   2   3   4
        X   X   X   40  50
                    F   R
```

Although the first three positions are empty, no new element can be inserted because `rear == MAX - 1`.

This condition is called **False Overflow** or **Wastage of Space** in a linear queue.

**Solution:** Circular Queue.

---

## 4. Circular Queue

A **Circular Queue** is a queue in which the last position is connected to the first position.

It treats the array as a circular structure.

Circular Queue solves the space wastage problem of a linear queue.

### Representation

```text
       +----+----+----+
       | 10 | 20 | 30 |
       +----+----+----+
        |              |
       +----+----+----+
       | 60 | 50 | 40 |
       +----+----+----+
```

The last position is logically connected to the first position.

### Circular Queue Formula

The next position is calculated using:

```text
(rear + 1) % MAX
```

Similarly, the next FRONT position is:

```text
(front + 1) % MAX
```

### Conditions

**Queue Empty:**

```text
front == -1
```

**Queue Full:**

```text
(rear + 1) % MAX == front
```

### ENQUEUE Operation

```c
void enqueue(int value)
{
    if ((rear + 1) % MAX == front)
    {
        printf("Queue Overflow\n");
        return;
    }

    if (front == -1)
    {
        front = 0;
        rear = 0;
    }
    else
    {
        rear = (rear + 1) % MAX;
    }

    queue[rear] = value;
}
```

### DEQUEUE Operation

```c
int dequeue()
{
    if (front == -1)
    {
        printf("Queue Underflow\n");
        return -1;
    }

    int value = queue[front];

    if (front == rear)
    {
        front = -1;
        rear = -1;
    }
    else
    {
        front = (front + 1) % MAX;
    }

    return value;
}
```

### Example

Assume MAX = 5.

Initially:

```text
front = -1
rear  = -1
```

Insert 10, 20, 30:

```text
Index:  0   1   2   3   4
        10  20  30  -   -
        F       R
```

Delete 10 and 20:

```text
Index:  0   1   2   3   4
        X   X   30  -   -
                F   R
```

Insert 40, 50, 60:

```text
Index:  0   1   2   3   4
        60  -   30  40  50
        R       F
```

The REAR wraps around to index 0.

### Complete Circular Queue Implementation in C

```c
#include <stdio.h>
#define MAX 5

int queue[MAX];
int front = -1;
int rear = -1;

void enqueue(int value)
{
    if ((rear + 1) % MAX == front)
    {
        printf("Queue Overflow\n");
        return;
    }

    if (front == -1)
    {
        front = 0;
        rear = 0;
    }
    else
    {
        rear = (rear + 1) % MAX;
    }

    queue[rear] = value;
}

int dequeue()
{
    if (front == -1)
    {
        printf("Queue Underflow\n");
        return -1;
    }

    int value = queue[front];

    if (front == rear)
    {
        front = -1;
        rear = -1;
    }
    else
    {
        front = (front + 1) % MAX;
    }

    return value;
}

void display()
{
    if (front == -1)
    {
        printf("Queue is Empty\n");
        return;
    }

    int i = front;

    while (1)
    {
        printf("%d ", queue[i]);

        if (i == rear)
            break;

        i = (i + 1) % MAX;
    }

    printf("\n");
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);

    display();

    printf("Deleted: %d\n", dequeue());

    enqueue(40);
    enqueue(50);
    enqueue(60);

    display();

    return 0;
}
```

### Linear Queue vs Circular Queue

| Basis | Linear Queue | Circular Queue |
|---|---|---|
| Structure | Linear | Circular |
| Last position | Does not connect to first | Logically connects to first |
| Space utilization | May waste free positions | Reuses free positions |
| False Overflow | Possible | Avoided when using circular conditions |
| Movement | Sequential | Circular using modulo |
| Full condition (array) | `rear == MAX - 1` | `(rear + 1) % MAX == front` |

---

## 5. Linked List Implementation of Queue

A Queue can be implemented using a linked list.

Two pointers are maintained:

- `front` – Points to the first node.
- `rear` – Points to the last node.

### Representation

```text
FRONT                               REAR
  |                                   |
  v                                   v
+------+-----+   +------+-----+   +------+------+
|  10  |  o----->|  20  |  o----->|  30  | NULL |
+------+-----+   +------+-----+   +------+------+
```

### ENQUEUE Operation

A new node is inserted at the end of the linked list.

```c
void enqueue(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    if (newNode == NULL)
    {
        printf("Memory Overflow\n");
        return;
    }

    newNode->data = value;
    newNode->next = NULL;

    if (rear == NULL)
    {
        front = rear = newNode;
    }
    else
    {
        rear->next = newNode;
        rear = newNode;
    }
}
```

### DEQUEUE Operation

The first node is deleted from the linked list.

```c
int dequeue()
{
    if (front == NULL)
    {
        printf("Queue Underflow\n");
        return -1;
    }

    struct Node *temp = front;
    int value = temp->data;

    front = front->next;

    if (front == NULL)
        rear = NULL;

    free(temp);

    return value;
}
```

### Complete Linked List Implementation in C

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

void enqueue(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    if (newNode == NULL)
    {
        printf("Memory Overflow\n");
        return;
    }

    newNode->data = value;
    newNode->next = NULL;

    if (rear == NULL)
    {
        front = rear = newNode;
    }
    else
    {
        rear->next = newNode;
        rear = newNode;
    }
}

int dequeue()
{
    if (front == NULL)
    {
        printf("Queue Underflow\n");
        return -1;
    }

    struct Node *temp = front;
    int value = temp->data;

    front = front->next;

    if (front == NULL)
        rear = NULL;

    free(temp);

    return value;
}

void display()
{
    struct Node *temp = front;

    while (temp != NULL)
    {
        printf("%d ", temp->data);
        temp = temp->next;
    }

    printf("\n");
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);

    display();

    printf("Deleted: %d\n", dequeue());

    display();

    return 0;
}
```

### Array vs Linked List Queue

| Basis | Array Implementation | Linked List Implementation |
|---|---|---|
| Memory allocation | Fixed capacity | Dynamic |
| Size | Limited by array size | Limited by available memory |
| Memory utilization | May have unused positions | Allocates nodes as needed |
| Extra memory | No pointer per element | Pointer per node |
| ENQUEUE | O(1) | O(1), with REAR pointer |
| DEQUEUE | O(1) | O(1), with FRONT pointer |

---

## 6. Deque (Double Ended Queue)

A **Deque** is a linear data structure in which insertion and deletion can take place at both ends.

Deque is pronounced as **Deck**.

### Operations

1. Insert at FRONT.
2. Insert at REAR.
3. Delete from FRONT.
4. Delete from REAR.

### Representation

```text
FRONT                         REAR
  |                             |
  v                             v
+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |
+----+----+----+----+----+
```

In a deque, elements can be inserted or deleted from either end.

### Types of Deque

1. Input Restricted Deque.
2. Output Restricted Deque.

---

## 7. Input Restricted Deque

An **Input Restricted Deque** allows insertion at only one end but deletion at both ends.

### Operations

| Operation | Allowed? |
|---|---|
| Insert at FRONT | No |
| Insert at REAR | Yes |
| Delete from FRONT | Yes |
| Delete from REAR | Yes |

### Representation

```text
Insertion only
     |
     v
+----+----+----+----+
| 10 | 20 | 30 | 40 |
+----+----+----+----+
  ^               ^
  |               |
Delete          Delete
```

**Important:** Input is restricted to one end.

---

## 8. Output Restricted Deque

An **Output Restricted Deque** allows deletion at only one end but insertion at both ends.

### Operations

| Operation | Allowed? |
|---|---|
| Insert at FRONT | Yes |
| Insert at REAR | Yes |
| Delete from FRONT | Yes |
| Delete from REAR | No |

### Representation

```text
Insert                  Insert
   |                       |
   v                       v
+----+----+----+----+
| 10 | 20 | 30 | 40 |
+----+----+----+----+
  |
  v
Delete only
```

**Important:** Output is restricted to one end.

### Input Restricted vs Output Restricted Deque

| Basis | Input Restricted Deque | Output Restricted Deque |
|---|---|---|
| Insertion | One end only | Both ends |
| Deletion | Both ends | One end only |
| Restriction | Input | Output |

---

## 9. Priority Queue

A **Priority Queue** is a queue in which every element is associated with a priority.

Elements are removed according to their priority rather than strictly following their insertion order.

If two elements have the same priority, their relative order is commonly maintained using FIFO.

### Example

| Element | Priority |
|---|---:|
| A | 3 |
| B | 1 |
| C | 2 |

Assuming a smaller number represents a higher priority, the deletion order is:

```text
B -> C -> A
```

### Types of Priority Queue

**1. Ascending Priority Queue**

The element with the smallest priority value is deleted first.

**2. Descending Priority Queue**

The element with the largest priority value is deleted first.

### Implementation Methods

A Priority Queue can be implemented using:

1. Array.
2. Linked List.
3. Binary Heap.

### Complexity Using Binary Heap

| Operation | Time Complexity |
|---|---|
| Insert | O(log n) |
| Delete highest/lowest priority | O(log n) |
| Peek highest/lowest priority | O(1) |
| Build Heap | O(n) |

**Important:** A Binary Heap is commonly used to implement an efficient Priority Queue.

---

## 10. Queue Applications

Queues are used in many computer science applications.

### Important Applications

1. CPU scheduling.
2. Printer spooling.
3. Disk scheduling.
4. Breadth First Search (BFS).
5. Network packet handling.
6. I/O buffering.
7. Request handling in servers.
8. Keyboard buffer.
9. Message queues.
10. Simulation of waiting lines.

### A. CPU Scheduling

Operating systems use queues to manage processes waiting for CPU execution.

Example:

```text
Ready Queue
     |
     v
+----+----+----+
| P1 | P2 | P3 |
+----+----+----+
     |
     v
    CPU
```

Round Robin scheduling commonly uses a circular queue to manage ready processes.

### B. Printer Spooling

When multiple users send print requests, the requests are stored in a queue.

The printer processes them according to the scheduling policy, commonly FIFO.

### C. Breadth First Search (BFS)

BFS uses a queue to visit graph vertices level by level.

### D. Network Buffering

Queues store packets temporarily when they are waiting for transmission or processing.

---

## 11. Queue vs Stack

| Basis | Stack | Queue |
|---|---|---|
| Principle | LIFO | FIFO |
| Insertion | PUSH | ENQUEUE |
| Deletion | POP | DEQUEUE |
| Insertion end | TOP | REAR |
| Deletion end | TOP | FRONT |
| Pointers | TOP | FRONT and REAR |
| Main applications | Recursion, expression evaluation | Scheduling, BFS, buffering |

### Example

**Stack:**

```text
Insert: 10, 20, 30
Delete: 30, 20, 10
```

**Queue:**

```text
Insert: 10, 20, 30
Delete: 10, 20, 30
```

---

## 12. Time Complexity of Queue Operations

| Operation | Array Queue | Linked List Queue |
|---|---|---|
| ENQUEUE | O(1) | O(1) |
| DEQUEUE | O(1) | O(1) |
| PEEK / FRONT | O(1) | O(1) |
| REAR | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Display | O(n) | O(n) |

**Note:** These complexities assume a properly implemented queue. A linked-list queue maintains both FRONT and REAR pointers.

---

## 13. Important Formulas and Conditions

### Linear Queue

Initial condition:

```text
front = -1
rear = -1
```

Empty condition:

```text
front == -1
```

Full condition:

```text
rear == MAX - 1
```

### Circular Queue

Empty condition:

```text
front == -1
```

Full condition:

```text
(rear + 1) % MAX == front
```

Next REAR position:

```text
(rear + 1) % MAX
```

Next FRONT position:

```text
(front + 1) % MAX
```

### Circular Queue Size

For a circular queue implemented using FRONT and REAR indices:

```text
If front == -1:
    Size = 0

If rear >= front:
    Size = rear - front + 1

If rear < front:
    Size = MAX - front + rear + 1
```

---

## 14. Important Facts for BPSC TRE 4.0

1. Queue follows FIFO (First In, First Out).
2. Insertion in a queue is called ENQUEUE.
3. Deletion in a queue is called DEQUEUE.
4. Insertion takes place at REAR.
5. Deletion takes place at FRONT.
6. A queue generally uses two pointers: FRONT and REAR.
7. Linear Queue may suffer from False Overflow.
8. Circular Queue solves the space wastage problem of a linear queue.
9. Circular Queue uses the modulo (`%`) operator.
10. In an array-based circular queue, the full condition is `(rear + 1) % MAX == front`.
11. In an array-based circular queue, the empty condition is `front == -1`.
12. Deque stands for Double Ended Queue.
13. In a Deque, insertion and deletion are possible at both ends.
14. Input Restricted Deque allows insertion at only one end.
15. Output Restricted Deque allows deletion at only one end.
16. Priority Queue removes elements according to priority.
17. Binary Heap is commonly used to implement Priority Queue.
18. BFS uses a Queue.
19. DFS commonly uses a Stack or recursion.
20. Round Robin CPU scheduling commonly uses a Circular Queue.
21. Printer spooling is an application of Queue.
22. A linked-list queue can grow dynamically, subject to available memory.
23. A linked-list queue should update REAR to NULL when its last node is deleted.
24. Queue is useful in buffering and scheduling.
25. A circular queue avoids the false overflow problem of a linear array queue.

---

## 15. Quick Revision

| Concept | Key Point |
|---|---|
| Queue | FIFO |
| ENQUEUE | Insert element |
| DEQUEUE | Delete element |
| FRONT | Deletion end |
| REAR | Insertion end |
| Linear Queue | Simple linear structure |
| False Overflow | Wastage of free positions in linear queue |
| Circular Queue | Last position connects logically to first |
| Deque | Insertion and deletion at both ends |
| Input Restricted Deque | Insertion at one end only |
| Output Restricted Deque | Deletion at one end only |
| Priority Queue | Deletion based on priority |
| BFS | Uses Queue |
| Round Robin | Commonly uses Circular Queue |
| Printer Spooling | Queue application |
| Binary Heap | Efficient Priority Queue implementation |

---

**The Dheeraj Academy | Learn • Practice • Succeed**
