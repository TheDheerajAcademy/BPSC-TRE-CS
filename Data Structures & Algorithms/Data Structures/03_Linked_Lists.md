**The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter-3: Linked Lists

## 1. Introduction to Linked List

### 1.1 Definition

A Linked List is a linear and dynamic data structure in which elements are stored in separate memory locations called nodes.

Each node contains:
1. Data – Stores the actual value.
2. Pointer – Stores the address of another node.

Unlike arrays, linked list nodes are not required to be stored in contiguous memory locations.

**Example:**

```text
HEAD
 |
 v
+------+------+
|  10  |   o--|---->
+------+------+
                  +------+------+
                  |  20  |   o--|---->
                  +------+------+
                                    +------+------+
                                    |  30  | NULL |
                                    +------+------+
```

### 1.2 Node Structure in C

```c
struct Node
{
    int data;
    struct Node *next;
};
```

Explanation:

- `data` stores the value.
- `next` stores the address of the next node.
- `NULL` indicates that there is no next node.

### 1.3 Characteristics of Linked List

1. It is a linear data structure.
2. It is generally dynamic in size.
3. Nodes are stored at non-contiguous memory locations.
4. Each node contains data and one or more links.
5. Insertion and deletion can be efficient when the required node or position is already known.
6. Random access is not supported directly.
7. Traversal is generally performed using pointers.

### 1.4 Advantages of Linked List

- Dynamic memory allocation.
- Efficient insertion and deletion at known positions.
- No requirement for contiguous memory.
- Memory can be allocated as needed.
- Useful in implementing stacks, queues and graphs.

### 1.5 Disadvantages of Linked List

- Extra memory is required for pointers.
- No direct/random access.
- Traversal is generally slower than array indexing.
- Pointer handling makes implementation more complex.
- Searching generally requires sequential traversal.

---

## 2. Structure of a Linked List Node

A node is the basic unit of a linked list.

**Singly Linked List Node:**

```text
+---------+---------+
|  Data   |  Next   |
+---------+---------+
```

**Doubly Linked List Node:**

```text
+---------+---------+---------+
|  Prev   |  Data   |  Next   |
+---------+---------+---------+
```

### 2.1 Creating a Node in C

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

int main()
{
    struct Node *newNode;

    newNode = (struct Node *)malloc(sizeof(struct Node));

    if (newNode == NULL)
    {
        printf("Memory allocation failed");
        return 1;
    }

    newNode->data = 10;
    newNode->next = NULL;

    printf("%d", newNode->data);

    free(newNode);

    return 0;
}
```

**Important Operators:**

| Operator | Meaning |
|---|---|
| `.` | Accesses a structure member using a structure variable |
| `->` | Accesses a structure member using a pointer |
| `&` | Address-of operator |
| `*` | Pointer declaration or dereferencing |

---

## 3. Types of Linked Lists

Linked Lists are mainly classified into:

1. Singly Linked List.
2. Doubly Linked List.
3. Circular Linked List.

```text
                 Linked List
                      |
          -------------------------
          |           |           |
       Singly      Doubly     Circular
```

---

## 4. Singly Linked List

### 4.1 Definition

A Singly Linked List is a linked list in which each node contains data and a pointer to the next node.

The last node contains `NULL` in its next pointer.

**Diagram:**

```text
HEAD
 |
 v
+----+------+     +----+------+     +----+------+
| 10 |   o--|---->| 20 |   o--|---->| 30 | NULL |
+----+------+     +----+------+     +----+------+
```

### 4.2 Characteristics

- Each node has one link.
- Traversal is possible only in the forward direction.
- The last node points to NULL.
- Requires less pointer memory than a doubly linked list.

### 4.3 Creating a Singly Linked List

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

int main()
{
    struct Node *head = NULL;
    struct Node *second = NULL;
    struct Node *third = NULL;

    head = malloc(sizeof(struct Node));
    second = malloc(sizeof(struct Node));
    third = malloc(sizeof(struct Node));

    head->data = 10;
    head->next = second;

    second->data = 20;
    second->next = third;

    third->data = 30;
    third->next = NULL;

    return 0;
}
```

---

## 5. Array Implementation of Singly Linked List

A linked list can also be represented using arrays instead of actual pointers.

In this representation, two arrays or equivalent fields are maintained:

1. INFO – Stores data.
2. LINK – Stores the index of the next node.

A special index value such as -1 represents NULL.

**Example:**

| Index | INFO | LINK |
|---:|---:|---:|
| 0 | 10 | 2 |
| 1 | 30 | -1 |
| 2 | 20 | 1 |

Logical linked list:

```text
HEAD = 0

10 → 20 → 30 → NULL
```

Explanation:

- Index 0 contains 10 and links to index 2.
- Index 2 contains 20 and links to index 1.
- Index 1 contains 30 and links to -1.

**Important:** Physical array order and logical linked-list order may be different.

### Array Implementation vs Pointer Implementation

| Array Implementation | Pointer Implementation |
|---|---|
| Uses arrays for data and links | Uses pointers |
| Nodes are represented by array indices | Nodes are represented by memory addresses |
| Usually has a fixed capacity | Can grow dynamically |
| Uses index values instead of addresses | Uses actual memory addresses |
| Memory management is simpler | Requires dynamic memory management |

---

## 6. Operations on Singly Linked List

Common operations include:

1. Insertion.
2. Deletion.
3. Traversal.
4. Searching.
5. Updating.
6. Reversing.

### 6.1 Insertion

Insertion means adding a new node to the linked list.

Common insertion operations:

- Insertion at the beginning.
- Insertion at the end.
- Insertion at a specific position.

#### A. Insertion at Beginning

Steps:

1. Create a new node.
2. Store the data.
3. Set new node's next pointer to the current head.
4. Update head to the new node.

**Diagram:**

Before:

```text
HEAD → 10 → 20 → 30 → NULL
```

After inserting 5:

```text
HEAD → 5 → 10 → 20 → 30 → NULL
```

**C Function:**

```c
struct Node* insertBeginning(struct Node *head, int value)
{
    struct Node *newNode = malloc(sizeof(struct Node));

    if (newNode == NULL)
        return head;

    newNode->data = value;
    newNode->next = head;

    return newNode;
}
```

Time Complexity = O(1)

#### B. Insertion at End

Steps:

1. Create a new node.
2. Set its next pointer to NULL.
3. If the list is empty, make it the head.
4. Otherwise, traverse to the last node.
5. Connect the last node to the new node.

**Diagram:**

Before:

```text
HEAD → 10 → 20 → 30 → NULL
```

After inserting 40:

```text
HEAD → 10 → 20 → 30 → 40 → NULL
```

**C Function:**

```c
struct Node* insertEnd(struct Node *head, int value)
{
    struct Node *newNode = malloc(sizeof(struct Node));

    if (newNode == NULL)
        return head;

    newNode->data = value;
    newNode->next = NULL;

    if (head == NULL)
        return newNode;

    struct Node *temp = head;

    while (temp->next != NULL)
    {
        temp = temp->next;
    }

    temp->next = newNode;

    return head;
}
```

Time Complexity = O(n) without a tail pointer.

#### C. Insertion at a Specific Position

Steps:

1. Create a new node.
2. Traverse to the node immediately before the required position.
3. Set new node's next pointer to the next node.
4. Connect the previous node to the new node.

**Example:**

Insert 25 at position 3 (using 1-based positions).

```text
Before:
10 → 20 → 30 → 40 → NULL

After:
10 → 20 → 25 → 30 → 40 → NULL
```

Time Complexity = O(n) in the general case.

### 6.2 Deletion

Deletion means removing a node from the linked list.

Common deletion operations:

- Deletion at beginning.
- Deletion at end.
- Deletion at a specific position.

#### A. Deletion at Beginning

Steps:

1. Check whether the list is empty.
2. Store the current head in a temporary pointer.
3. Move head to the next node.
4. Free the old first node.

**Diagram:**

Before:

```text
HEAD → 10 → 20 → 30 → NULL
```

After:

```text
HEAD → 20 → 30 → NULL
```

**C Function:**

```c
struct Node* deleteBeginning(struct Node *head)
{
    if (head == NULL)
        return NULL;

    struct Node *temp = head;
    head = head->next;

    free(temp);

    return head;
}
```

Time Complexity = O(1)

#### B. Deletion at End

Steps:

1. Check whether the list is empty.
2. If only one node exists, free it and set head to NULL.
3. Traverse to the second-last node.
4. Free the last node.
5. Set the second-last node's next pointer to NULL.

**Diagram:**

Before:

```text
HEAD → 10 → 20 → 30 → NULL
```

After:

```text
HEAD → 10 → 20 → NULL
```

Time Complexity = O(n)

#### C. Deletion at a Specific Position

Steps:

1. Traverse to the node before the target node.
2. Store the target node in a temporary pointer.
3. Connect the previous node to the next node.
4. Free the target node.

Time Complexity = O(n) in the general case.

### 6.3 Traversal

Traversal means visiting every node of the linked list.

**C Function:**

```c
void display(struct Node *head)
{
    struct Node *temp = head;

    while (temp != NULL)
    {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}
```

Time Complexity = O(n)

### 6.4 Searching

Searching means finding a particular element in a linked list.

**C Function:**

```c
int search(struct Node *head, int key)
{
    int position = 1;

    while (head != NULL)
    {
        if (head->data == key)
            return position;

        head = head->next;
        position++;
    }

    return -1;
}
```

Time Complexity:

- Best Case = O(1)
- Average Case = O(n)
- Worst Case = O(n)

---

## 7. Doubly Linked List

### 7.1 Definition

A Doubly Linked List is a linked list in which each node contains three parts:

1. Previous Pointer.
2. Data.
3. Next Pointer.

It supports traversal in both forward and backward directions.

**Diagram:**

```text
NULL ← [10] ⇄ [20] ⇄ [30] → NULL
         ↑
        HEAD
```

More precisely:

```text
       +------+------+------+
NULL ← | PREV |  10  | NEXT | ←→
       +------+------+------+
                    |
                    v
       +------+------+------+
←────→ | PREV |  20  | NEXT | ←────→
       +------+------+------+
                    |
                    v
       +------+------+------+
←────→ | PREV |  30  | NEXT | → NULL
       +------+------+------+
```

### 7.2 Node Structure in C

```c
struct Node
{
    int data;
    struct Node *prev;
    struct Node *next;
};
```

### 7.3 Characteristics

- Each node has two pointers.
- Supports forward traversal.
- Supports backward traversal.
- Requires more memory than a singly linked list.
- Insertion and deletion can be efficient when the target node is already known.

### 7.4 Insertion in Doubly Linked List

**Insertion at Beginning:**

1. Create a new node.
2. Set its previous pointer to NULL.
3. Set its next pointer to the current head.
4. If the current head exists, update its previous pointer.
5. Update head to the new node.

**Before:**

```text
NULL ← 10 ⇄ 20 ⇄ 30 → NULL
```

**After inserting 5:**

```text
NULL ← 5 ⇄ 10 ⇄ 20 ⇄ 30 → NULL
```

### 7.5 Deletion in Doubly Linked List

To delete a node:

1. Connect its previous node to its next node.
2. Connect its next node to its previous node.
3. Update head or tail if necessary.
4. Free the deleted node.

**Important:** Special handling is required when deleting the first or last node.

### 7.6 Advantages

- Bidirectional traversal.
- Easier deletion of a known node.
- Useful in browser navigation and undo/redo operations.

### 7.7 Disadvantages

- Requires extra memory for the previous pointer.
- More pointer updates are required.
- Implementation is comparatively complex.

---

## 8. Circular Linked List

### 8.1 Definition

A Circular Linked List is a linked list in which the last node points back to the first node instead of NULL.

**Diagram:**

```text
       +-----------------------------+
       |                             |
       v                             |
HEAD → 10 → 20 → 30 → 40 -------------+
```

### 8.2 Characteristics

1. Last node points to the first node.
2. There is no NULL link at the end in a non-empty circular list.
3. Traversal can start from any node.
4. Useful for cyclic operations.

### 8.3 Types of Circular Linked Lists

1. Circular Singly Linked List.
2. Circular Doubly Linked List.

#### A. Circular Singly Linked List

Each node has one next pointer, and the last node points to the first node.

```text
HEAD → 10 → 20 → 30
 ↑              |
 |______________|
```

#### B. Circular Doubly Linked List

Each node has previous and next pointers.

The last node's next points to the first node, and the first node's previous points to the last node.

```text
       +----------------------+
       |                      |
       v                      |
      10 ⇄ 20 ⇄ 30
       ^              |
       |______________|
```

### 8.4 Traversal in Circular Linked List

A circular linked list cannot be traversed using the condition `temp != NULL`, because the last node does not contain NULL.

A typical traversal is:

```c
void display(struct Node *head)
{
    if (head == NULL)
        return;

    struct Node *temp = head;

    do
    {
        printf("%d ", temp->data);
        temp = temp->next;
    }
    while (temp != head);
}
```

### 8.5 Applications

- Round Robin CPU Scheduling.
- Multiplayer turn management.
- Circular playlists.
- Repeated task scheduling.

---

## 9. Comparison of Types of Linked Lists

| Feature | Singly Linked List | Doubly Linked List | Circular Linked List |
|---|---|---|---|
| Pointers per node | 1 | 2 | 1 or 2 |
| Traversal | Forward | Forward and backward | Circular traversal |
| Last node points to | NULL | NULL in ordinary DLL | First node |
| Memory | Less | More | Depends on type |
| Reverse traversal | Not directly supported | Supported | Depends on type |
| Implementation | Simple | More complex | Requires careful traversal |

---

## 10. Array vs Linked List

| Array | Linked List |
|---|---|
| Usually fixed size | Dynamic size |
| Contiguous memory | Non-contiguous memory |
| Direct/random access | Sequential access |
| Access by index: O(1) | Access by position: O(n) |
| Insertion/deletion may require shifting | Insertion/deletion can be O(1) when the required link or node is already available |
| No pointer overhead for elements | Extra memory required for pointers |
| Better cache locality in typical implementations | Usually poorer cache locality |
| May waste allocated space | Memory allocated as required |

**Important Exam Point:** Arrays support direct access, while linked lists generally require sequential traversal.

---

## 11. Header Linked List

### 11.1 Definition

A Header Linked List is a linked list that contains a special node called the Header Node at the beginning.

The header node may store information about the list or simply act as a starting node.

**Diagram:**

```text
HEAD
 |
 v
+---------+------+     +----+------+     +----+------+
| Header  |   o--|---->| 10 |   o--|---->| 20 | NULL |
+---------+------+     +----+------+     +----+------+
```

### 11.2 Types of Header Linked List

1. Grounded Header Linked List.
2. Circular Header Linked List.

**Grounded Header Linked List:** The last node points to NULL.

**Circular Header Linked List:** The last node points back to the header node.

### 11.3 Advantages

- Simplifies some insertion and deletion operations.
- Provides a permanent starting node.
- Can store metadata such as node count.
- Useful for representing empty lists consistently.

---

## 12. Reversing a Singly Linked List

### 12.1 Definition

Reversing a linked list means changing the direction of links so that the last node becomes the first node.

**Before:**

```text
HEAD → 10 → 20 → 30 → 40 → NULL
```

**After:**

```text
HEAD → 40 → 30 → 20 → 10 → NULL
```

### 12.2 Iterative Method

Three pointers are commonly used:

- `prev`
- `current`
- `next`

**Algorithm:**

1. Initialize prev = NULL.
2. Set current = head.
3. Store current->next in next.
4. Change current->next to prev.
5. Move prev to current.
6. Move current to next.
7. Repeat until current becomes NULL.
8. Update head to prev.

### C Program

```c
struct Node* reverse(struct Node *head)
{
    struct Node *prev = NULL;
    struct Node *current = head;
    struct Node *next = NULL;

    while (current != NULL)
    {
        next = current->next;
        current->next = prev;
        prev = current;
        current = next;
    }

    return prev;
}
```

**Complexity:**

- Time Complexity = O(n)
- Auxiliary Space = O(1)

### 12.3 Recursive Method

A linked list can also be reversed using recursion.

```c
struct Node* reverseRecursive(struct Node *head)
{
    if (head == NULL || head->next == NULL)
        return head;

    struct Node *newHead = reverseRecursive(head->next);

    head->next->next = head;
    head->next = NULL;

    return newHead;
}
```

**Complexity:**

- Time Complexity = O(n)
- Auxiliary Space = O(n), due to the recursion call stack.

---

## 13. Detecting a Loop in Linked List

### 13.1 Definition

A Loop or Cycle exists in a linked list when a node points to a previously visited node instead of pointing to NULL.

**Example:**

```text
HEAD → 10 → 20 → 30 → 40
              ↑         |
              |_________|
```

In this example, node 40 points back to node 20.

### 13.2 Floyd's Cycle Detection Algorithm

Floyd's Cycle Detection Algorithm is also called the Tortoise and Hare Algorithm.

It uses two pointers:

- Slow Pointer: Moves one node at a time.
- Fast Pointer: Moves two nodes at a time.

**Algorithm:**

1. Initialize slow and fast to head.
2. Move slow by one node.
3. Move fast by two nodes.
4. If slow and fast meet, a loop exists.
5. If fast or fast->next becomes NULL, no loop exists.

### C Program

```c
int detectLoop(struct Node *head)
{
    struct Node *slow = head;
    struct Node *fast = head;

    while (fast != NULL && fast->next != NULL)
    {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast)
            return 1;
    }

    return 0;
}
```

### Complexity

| Complexity | Value |
|---|---|
| Time Complexity | O(n) |
| Auxiliary Space | O(1) |

**Important Exam Point:** Floyd's Cycle Detection Algorithm uses two pointers moving at different speeds and requires O(1) auxiliary space.

---

## 14. Polynomial Representation Using Linked List

### 14.1 Introduction

A polynomial is an expression containing variables, coefficients and exponents.

Example:

P(x) = 5x³ + 4x² + 2x + 7

Each term contains:

- Coefficient.
- Exponent.

A linked list can represent a polynomial by storing each term in a separate node.

### 14.2 Node Structure

```c
struct PolyNode
{
    int coeff;
    int exp;
    struct PolyNode *next;
};
```

### 14.3 Polynomial Representation

Consider:

P(x) = 5x³ + 4x² + 2x + 7

Linked List:

```text
HEAD
 |
 v
+------+------+------+    +------+------+------+    +------+------+------+    +------+------+------+
|  5   |  3   |   o--|--->|  4   |  2   |   o--|--->|  2   |  1   |   o--|--->|  7   |  0   | NULL |
+------+------+------+    +------+------+------+    +------+------+------+    +------+------+------+
  Coeff  Exp                  Coeff  Exp                  Coeff  Exp                  Coeff  Exp
```

### 14.4 Advantages

- Stores only non-zero polynomial terms.
- Saves memory for sparse polynomials.
- Supports efficient polynomial operations.
- Dynamic representation allows varying numbers of terms.

---

## 15. Polynomial Addition Using Linked List

### 15.1 Concept

To add two polynomials:

1. Compare the exponents of the current terms.
2. If exponents are equal, add coefficients.
3. If one exponent is greater, copy that term to the result.
4. Continue until all terms are processed.

### Example

P(x) = 5x³ + 4x² + 2x + 7

Q(x) = 3x³ + 2x² + 6

Addition:

P(x) + Q(x)

= (5+3)x³ + (4+2)x² + 2x + (7+6)

= 8x³ + 6x² + 2x + 13

### 15.2 Complexity

If the first polynomial has m terms and the second has n terms, and both are sorted by exponent:

Time Complexity = O(m+n)

---

## 16. Polynomial Subtraction Using Linked List

### 16.1 Concept

To subtract two polynomials:

1. Compare the exponents.
2. If exponents are equal, subtract coefficients.
3. If an exponent appears only in the first polynomial, copy its coefficient.
4. If an exponent appears only in the second polynomial, copy its negative coefficient.

### Example

P(x) = 5x³ + 4x² + 2x + 7

Q(x) = 3x³ + 2x² + 6

P(x) - Q(x)

= (5-3)x³ + (4-2)x² + 2x + (7-6)

= 2x³ + 2x² + 2x + 1

### 16.2 Complexity

For two polynomials containing m and n terms:

Time Complexity = O(m+n), when both are sorted by exponent.

---

## 17. Polynomial Multiplication Using Linked List

### 17.1 Concept

To multiply two polynomials:

1. Multiply every term of the first polynomial by every term of the second polynomial.
2. Multiply their coefficients.
3. Add their exponents.
4. Combine terms having the same exponent.

### Example

P(x) = 2x + 3

Q(x) = x + 4

Multiplication:

= (2x + 3)(x + 4)

= 2x² + 8x + 3x + 12

= 2x² + 11x + 12

### 17.2 Complexity

For polynomials containing m and n terms:

- Basic multiplication generates m × n term products.
- Time Complexity is O(mn) before combining like terms.
- Additional processing may be required to combine terms with equal exponents.

---

## 18. Two-Variable Polynomial Representation

A two-variable polynomial contains two variables, such as x and y.

**Example:**

P(x,y) = 5x²y + 3xy² + 4x + 7

Each term contains:

- Coefficient.
- Exponent of x.
- Exponent of y.

### 18.1 Node Structure

```c
struct PolyNode
{
    int coeff;
    int expX;
    int expY;
    struct PolyNode *next;
};
```

### 18.2 Representation

| Coefficient | Exponent of x | Exponent of y | Term |
|---:|---:|---:|---|
| 5 | 2 | 1 | 5x²y |
| 3 | 1 | 2 | 3xy² |
| 4 | 1 | 0 | 4x |
| 7 | 0 | 0 | 7 |

### 18.3 Addition and Subtraction

Two terms can be combined only when their exponents of both variables are equal.

**Example:**

P(x,y) = 5x²y + 3xy + 4

Q(x,y) = 2x²y + 6xy + 7

Addition:

= 7x²y + 9xy + 11

Subtraction:

= 3x²y - 3xy - 3

### 18.4 Multiplication

For multiplication:

1. Multiply coefficients.
2. Add exponents of x.
3. Add exponents of y.
4. Combine like terms.

**Example:**

(2xy)(3x²y²) = 6x³y³

### 18.5 Complexity

For two polynomials containing m and n terms:

- Addition and subtraction can be O(m+n) when terms are sorted by the same exponent ordering.
- Basic multiplication generates O(mn) term products before combining like terms.

---

## 19. Applications of Linked Lists

1. Implementing stacks.
2. Implementing queues.
3. Polynomial representation.
4. Graph adjacency lists.
5. Dynamic memory management.
6. Music playlists.
7. Browser navigation.
8. Undo and redo operations.
9. Round Robin scheduling.
10. Hash table collision resolution using separate chaining.

---

## 20. Time Complexity of Linked List Operations

| Operation | Singly Linked List | Doubly Linked List |
|---|---:|---:|
| Access by Position | O(n) | O(n) |
| Search | O(n) | O(n) |
| Insert at Beginning | O(1) | O(1) |
| Insert at End | O(n) without tail | O(1) with tail |
| Delete at Beginning | O(1) | O(1) |
| Delete at End | O(n) without previous pointer | O(1) with tail |
| Traversal | O(n) | O(n) |
| Reverse | O(n) | O(n) |

**Note:** Insertion or deletion at a known node can take O(1) time if the required links are already available. Finding that node may still take O(n).

---

## 21. Important Exam Facts

1. A linked list is a linear data structure.
2. Linked list nodes are not necessarily stored in contiguous memory.
3. Each node of a singly linked list contains data and one pointer.
4. The last node of an ordinary singly linked list points to NULL.
5. A doubly linked list contains previous and next pointers.
6. A doubly linked list supports forward and backward traversal.
7. A circular linked list has no NULL link at the end.
8. In a circular singly linked list, the last node points to the first node.
9. A linked list can grow and shrink dynamically.
10. Random access is not directly supported in a linked list.
11. Insertion at the beginning of a singly linked list takes O(1) time.
12. Searching in a linked list takes O(n) worst-case time.
13. Traversal of a linked list takes O(n) time.
14. Array implementation of a linked list can use INFO and LINK arrays.
15. A header linked list contains a special header node.
16. Floyd's Algorithm detects cycles in linked lists.
17. Floyd's Algorithm uses slow and fast pointers.
18. Floyd's Algorithm takes O(n) time and O(1) auxiliary space.
19. Reversing a linked list iteratively takes O(n) time.
20. Polynomial linked lists store coefficient and exponent.
21. Two-variable polynomial nodes store two exponents.
22. Polynomial addition can be performed in O(m+n) time when terms are sorted.
23. Basic polynomial multiplication generates O(mn) term products.
24. Doubly linked lists require more pointer memory than singly linked lists.
25. Circular linked lists are useful in Round Robin scheduling.

---

## 22. Quick Revision Table

| Topic | Key Point |
|---|---|
| Linked List | Collection of connected nodes |
| Node | Data + Pointer |
| Singly Linked List | One pointer per node |
| Doubly Linked List | Two pointers per node |
| Circular Linked List | Last node points to first |
| Header Linked List | Contains a special header node |
| Array Implementation | Uses INFO and LINK |
| Pointer Implementation | Uses memory addresses |
| Insertion at Beginning | O(1) |
| Searching | O(n) |
| Traversal | O(n) |
| Reversing | O(n) |
| Loop Detection | Floyd's Algorithm |
| Floyd's Algorithm Space | O(1) |
| Polynomial Node | Coefficient + Exponent |
| Two-Variable Polynomial | Coefficient + Two Exponents |
| Array vs Linked List | Direct access vs sequential access |

---

**The Dheeraj Academy | Making Complex Concepts Simple**
