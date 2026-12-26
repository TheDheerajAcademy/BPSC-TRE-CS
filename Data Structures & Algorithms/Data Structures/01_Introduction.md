**The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter-1: Introduction

## 1. Basic Terminology

Data Structures and Algorithms are fundamental concepts of computer science. They help us store, organize, process and retrieve data efficiently.

### 1.1 Data

- Data refers to raw facts and figures that have not yet been processed.
- Data can be numbers, characters, symbols, images, audio or video.

**Example:**
- 85, 90, 75 are marks of students.
- Names, roll numbers and addresses are also examples of data.

### 1.2 Information

- Information is processed and organized data that has meaningful value.
- It helps in decision-making.

**Example:**

If marks are 85, 90 and 75, their average is 83.33. This average is information derived from data.

### 1.3 Data Item

A data item is a single unit of data.

**Example:** Student name, roll number, age and marks.

### 1.4 Elementary Item

An elementary item is a data item that cannot be divided into smaller meaningful sub-items.

**Example:** Age = 25.

### 1.5 Group Item

A group item is a data item that can be divided into smaller sub-items.

**Example:** Address can be divided into house number, street, city, state and PIN code.

### 1.6 Entity

An entity is a real-world object or concept about which data is stored.

**Examples:** Student, Employee, Book, Bank Account.

### 1.7 Attribute

An attribute is a property or characteristic of an entity.

**Example:** A Student entity may have Roll Number, Name, Age and Marks.

### 1.8 Field

A field is a single unit of information in a record.

**Example:** Name field, Age field and Roll Number field.

### 1.9 Record

A record is a collection of related fields describing one entity.

**Example:**

| Roll No. | Name | Age | Marks |
|---|---|---:|---:|
| 101 | Amit | 20 | 85 |

The above row represents one student record.

### 1.10 File

A file is a collection of related records.

**Example:** A student file containing records of all students in a college.

### 1.11 Database

A database is an organized collection of related data that can be easily accessed, managed and updated.

**Example:** A college database containing student, teacher, course and examination details.

### 1.12 Key Terminology Summary

| Term | Meaning |
|---|---|
| Data | Raw facts and figures |
| Information | Processed and meaningful data |
| Data Item | Single unit of data |
| Elementary Item | Indivisible data item |
| Group Item | Data item consisting of sub-items |
| Entity | Real-world object |
| Attribute | Property of an entity |
| Field | Single unit of information |
| Record | Collection of related fields |
| File | Collection of related records |
| Database | Organized collection of related data |

---

## 2. Elementary Data Organization

Data is generally organized in a hierarchical manner.

**Data Organization Hierarchy:**

```text
Database
   |
   v
  Files
   |
   v
 Records
   |
   v
 Fields
   |
   v
 Characters / Bytes
   |
   v
    Bits
```

### Explanation

1. **Bit:** Smallest unit of data. It can be 0 or 1.
2. **Byte:** A group of 8 bits.
3. **Character:** A letter, digit or symbol represented using a character encoding.
4. **Field:** Collection of characters representing one attribute.
5. **Record:** Collection of related fields.
6. **File:** Collection of related records.
7. **Database:** Collection of related files or organized data.

### Important Facts

- Bit is the smallest unit of data.
- 1 Byte = 8 Bits.
- A record consists of fields.
- A file consists of records.
- A database contains organized and related data.

---

## 3. Built-in Data Types in C

A data type specifies the type of data that a variable can store.

C language provides several built-in data types.

### 3.1 Basic Data Types

| Data Type | Description | Example |
|---|---|---|
| int | Stores integer values | 10 |
| char | Stores a character | 'A' |
| float | Stores decimal values (single precision) | 10.5f |
| double | Stores decimal values (double precision) | 10.5678 |
| void | Represents no value or no type | void function() |

### 3.2 Type Modifiers

Type modifiers modify the range or representation of basic data types.

- short
- long
- signed
- unsigned

**Examples:**

```c
short int a;
long int b;
unsigned int c;
signed int d;
long double e;
```

### 3.3 Classification of C Data Types

```text
C Data Types
    |
    |--- Basic / Primary
    |      |--- int
    |      |--- char
    |      |--- float
    |      |--- double
    |      |--- void
    |
    |--- Derived
    |      |--- Array
    |      |--- Pointer
    |      |--- Function
    |
    |--- User Defined
           |--- Structure
           |--- Union
           |--- Enumeration
           |--- typedef
```

### Important Facts

- `int`, `char`, `float` and `double` are basic data types.
- Arrays and pointers are derived data types.
- Structure, union and enumeration are user-defined data types.
- `void` represents the absence of a value or type.
- The exact size of a data type depends on the compiler and system architecture.

---

## 4. Abstract Data Type (ADT)

### 4.1 Definition

An Abstract Data Type (ADT) is a logical description of a data type that defines:

- What data is stored.
- What operations can be performed.
- What those operations do.

It does not specify how the data and operations are implemented internally.

**In simple words:** ADT describes what to do, not how to do it.

### 4.2 Example: Stack ADT

A Stack is an ADT that follows the LIFO (Last In, First Out) principle.

Operations:

| Operation | Description |
|---|---|
| push() | Inserts an element into the stack |
| pop() | Removes the top element |
| peek() / top() | Returns the top element |
| isEmpty() | Checks whether the stack is empty |
| isFull() | Checks whether the stack is full (for a bounded stack) |

The Stack ADT can be implemented using:
- Arrays.
- Linked Lists.

The logical operations remain the same, but the implementation is different.

### 4.3 Example: Queue ADT

A Queue follows the FIFO (First In, First Out) principle.

Operations:

| Operation | Description |
|---|---|
| enqueue() | Inserts an element |
| dequeue() | Removes an element |
| front() | Returns the front element |
| rear() | Returns the last element |
| isEmpty() | Checks whether the queue is empty |

### 4.4 Advantages of ADT

1. Data abstraction.
2. Encapsulation of implementation details.
3. Reusability.
4. Modularity.
5. Easier maintenance.
6. Implementation independence.

### 4.5 ADT vs Data Structure

| ADT | Data Structure |
|---|---|
| Logical model of data | Physical implementation of data |
| Defines what operations do | Defines how operations are performed |
| Independent of implementation | Depends on implementation |
| Focuses on behavior | Focuses on organization and storage |
| Example: Stack ADT | Example: Stack using Array |

**Important Exam Point:** Stack is an ADT, while an array or linked list can be used to implement it.

---

## 5. Data Structures

### 5.1 Definition

A Data Structure is a particular way of organizing, storing and managing data in a computer so that it can be accessed and modified efficiently.

**Examples:**
- Array
- Linked List
- Stack
- Queue
- Tree
- Graph
- Hash Table

### 5.2 Need for Data Structures

1. Efficient data storage.
2. Faster data searching.
3. Efficient insertion and deletion.
4. Better memory utilization.
5. Easy data management.
6. Improved program performance.

### 5.3 Characteristics of a Good Data Structure

- Correctness
- Time efficiency
- Space efficiency
- Simplicity
- Reusability
- Scalability

---

## 6. Classification of Data Structures

Data Structures are broadly classified into two categories:

1. Primitive Data Structures
2. Non-Primitive Data Structures

```text
              Data Structures
                     |
          -----------------------
          |                     |
      Primitive            Non-Primitive
          |                     |
     int, char,          ----------------
     float, etc.         |              |
                       Linear       Non-Linear
                         |              |
                  Array, Stack,     Tree, Graph
                  Queue, Linked
                  List
```

### 6.1 Primitive Data Structures

Primitive data structures are the basic data types directly supported by a programming language.

**Examples:**
- int
- char
- float
- double
- pointer (in C)

### 6.2 Non-Primitive Data Structures

Non-primitive data structures are constructed using primitive data types.

They are divided into:

- Linear Data Structures
- Non-Linear Data Structures

### 6.3 Linear Data Structures

A Linear Data Structure stores elements in a sequential manner.

Each element generally has a logical predecessor and successor, except the first and last elements.

**Examples:**
- Array
- Linked List
- Stack
- Queue

**Diagram:**

```text
[10] ---> [20] ---> [30] ---> [40]
```

**Characteristics:**

1. Elements are arranged sequentially.
2. Traversal generally takes place in a linear order.
3. Each element has a logical position.
4. Implementation can be static or dynamic.

### 6.4 Non-Linear Data Structures

A Non-Linear Data Structure does not store elements in a simple sequential arrangement.

Elements may have hierarchical or network-based relationships.

**Examples:**
- Tree
- Graph

**Tree Diagram:**

```text
          A
         / \
        B   C
       / \
      D   E
```

**Graph Diagram:**

```text
      A -------- B
      |          |
      |          |
      C -------- D
```

### 6.5 Linear vs Non-Linear Data Structures

| Linear Data Structure | Non-Linear Data Structure |
|---|---|
| Elements are arranged sequentially | Elements are arranged hierarchically or as a network |
| Generally follows a single logical sequence | May have multiple relationships |
| Traversal is comparatively straightforward | Traversal may be more complex |
| Examples: Array, Stack, Queue | Examples: Tree, Graph |

---

## 7. Static and Dynamic Data Structures

### 7.1 Static Data Structure

A Static Data Structure has a fixed size, generally determined before execution or at the time of its creation.

**Example:** Array with a fixed size.

```c
int arr[5];
```

The array can store five integers.

**Characteristics:**

1. Fixed size.
2. Memory allocation is generally done before or at creation.
3. May cause memory wastage if not fully utilized.
4. Cannot grow or shrink automatically.

### 7.2 Dynamic Data Structure

A Dynamic Data Structure can grow or shrink during program execution.

**Examples:**
- Linked List
- Dynamic Stack
- Dynamic Queue
- Trees
- Graphs

**Characteristics:**

1. Size can change during execution.
2. Memory is allocated and released dynamically.
3. Better flexibility.
4. Requires memory management.

### 7.3 Static vs Dynamic Data Structures

| Static Data Structure | Dynamic Data Structure |
|---|---|
| Fixed size | Variable size |
| Size generally decided at creation | Size can change during execution |
| May cause memory wastage | Memory can be allocated as needed |
| Simple memory management | Requires dynamic memory management |
| Example: Fixed-size array | Example: Linked list |

**Important Exam Point:** An array is generally considered a static data structure, whereas a linked list is a dynamic data structure.

---

## 8. Operations on Data Structures

Common operations performed on data structures are:

### 8.1 Traversal

Visiting each element of a data structure exactly once or according to a specified traversal procedure.

**Example:** Displaying all elements of an array.

```text
10  20  30  40  50
```

### 8.2 Insertion

Adding a new element to a data structure.

**Example:** Inserting 25 into an array.

```text
Before: 10  20  30  40
After:  10  20  25  30  40
```

### 8.3 Deletion

Removing an existing element from a data structure.

**Example:**

```text
Before: 10  20  30  40
After:  10  20  40
```

### 8.4 Searching

Finding the location of a particular element.

**Example:** Searching for 30 in an array.

### 8.5 Sorting

Arranging elements in a particular order.

**Example:**

```text
Before: 40  10  30  20
After:  10  20  30  40
```

### 8.6 Merging

Combining two or more data structures into a single data structure.

**Example:**

```text
Array A: 10  20
Array B: 30  40

Merged:  10  20  30  40
```

### 8.7 Updating

Changing the value of an existing element.

**Example:** Changing an array element from 20 to 25.

### Summary

| Operation | Meaning |
|---|---|
| Traversal | Visiting elements |
| Insertion | Adding elements |
| Deletion | Removing elements |
| Searching | Finding elements |
| Sorting | Arranging elements |
| Merging | Combining data structures |
| Updating | Modifying existing values |

---

## 9. Time and Space Complexity

Algorithm analysis is used to measure the efficiency of an algorithm.

### 9.1 Algorithm

An algorithm is a finite sequence of well-defined steps used to solve a particular problem.

**Example:** Algorithm to add two numbers:

1. Start.
2. Read A and B.
3. Calculate Sum = A + B.
4. Display Sum.
5. Stop.

### 9.2 Complexity

Complexity measures the resources required by an algorithm as the input size increases.

The two major types are:

1. Time Complexity
2. Space Complexity

### 9.3 Time Complexity

Time Complexity measures how the number of operations performed by an algorithm grows with input size.

It does not necessarily measure actual execution time in seconds.

**Example:**

```c
for (int i = 0; i < n; i++)
{
    printf("%d", i);
}
```

The loop executes `n` times.

Therefore:

Time Complexity = O(n)

### 9.4 Space Complexity

Space Complexity measures the total memory required by an algorithm during execution.

It includes:
- Input space.
- Auxiliary space.

**Auxiliary Space:** Extra memory used by an algorithm, excluding the memory required to store the input.

**Example:**

```c
int sum = 0;

for (int i = 0; i < n; i++)
{
    sum = sum + i;
}
```

Only a constant amount of extra memory is used.

Auxiliary Space Complexity = O(1)

### 9.5 Time vs Space Complexity

| Time Complexity | Space Complexity |
|---|---|
| Measures growth in operations | Measures growth in memory usage |
| Concerned with execution efficiency | Concerned with memory efficiency |
| Depends on input size | Depends on memory requirements and input size |

### 9.6 Best, Average and Worst Case

**Best Case:**
Minimum number of operations required for an input of size n.

**Average Case:**
Expected number of operations over possible inputs of size n, based on an assumed input distribution.

**Worst Case:**
Maximum number of operations required for an input of size n.

**Example: Linear Search**

Array: [10, 20, 30, 40, 50]

Search for 10:
- Element found at the first position.
- Best Case = O(1)

Search for 30:
- Element found after checking three elements.
- Average Case = O(n) in asymptotic analysis.

Search for 50 or an absent element:
- Up to n elements may be checked.
- Worst Case = O(n)

### Important Facts

- Best case represents the minimum work.
- Average case represents expected work.
- Worst case represents the maximum work.
- Worst-case analysis is commonly used to provide an upper bound on algorithm performance.

---

## 10. Asymptotic Notations

### 10.1 Definition

Asymptotic Notations are mathematical tools used to describe the growth rate of an algorithm's time or space complexity as input size approaches infinity.

They help compare algorithms independently of hardware and programming language.

The three major asymptotic notations are:

1. Big O Notation – O
2. Omega Notation – Ω
3. Theta Notation – Θ

### 10.2 Big O Notation (O)

Big O represents an asymptotic upper bound on the growth of a function.

It is commonly used to express the worst-case complexity of an algorithm.

**Mathematical Definition:**

f(n) = O(g(n)) if there exist positive constants c and n₀ such that:

0 ≤ f(n) ≤ c × g(n), for all n ≥ n₀.

**Example:**

f(n) = 3n² + 5n + 2

For large values of n, the highest-order term dominates.

Therefore:

f(n) = O(n²)

### 10.3 Omega Notation (Ω)

Omega represents an asymptotic lower bound on the growth of a function.

**Mathematical Definition:**

f(n) = Ω(g(n)) if there exist positive constants c and n₀ such that:

0 ≤ c × g(n) ≤ f(n), for all n ≥ n₀.

**Example:**

f(n) = 3n² + 5n + 2

Therefore:

f(n) = Ω(n²)

### 10.4 Theta Notation (Θ)

Theta represents a tight asymptotic bound.

It means the function is bounded both above and below by the same asymptotic growth rate.

**Mathematical Definition:**

f(n) = Θ(g(n)) if there exist positive constants c₁, c₂ and n₀ such that:

0 ≤ c₁ × g(n) ≤ f(n) ≤ c₂ × g(n), for all n ≥ n₀.

**Example:**

f(n) = 3n² + 5n + 2

Therefore:

f(n) = Θ(n²)

### 10.5 Comparison of Asymptotic Notations

| Notation | Meaning | Bound |
|---|---|---|
| Big O (O) | Upper bound | Upper |
| Omega (Ω) | Lower bound | Lower |
| Theta (Θ) | Tight bound | Both upper and lower |

### 10.6 Graphical Understanding

```text
Big O: Upper Bound

Time
 ^
 |        c.g(n)
 |       /
 |      /  f(n)
 |     /  /
 |____/__/____________> n


Omega: Lower Bound

Time
 ^
 |        f(n)
 |       /
 |      / 
 |     /  c.g(n)
 |____/__/____________> n


Theta: Tight Bound

Time
 ^
 |       c2.g(n)
 |      /---------
 |     /  f(n)
 |    /  /
 |   /  / c1.g(n)
 |__/__/______________> n
```

**Important:** Big O, Omega and Theta are mathematical bounds. They are not inherently identical to worst, best and average cases, although they are often used to describe those cases.

### 10.7 Common Asymptotic Complexities

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | Accessing an array element by index |
| O(log n) | Logarithmic | Binary Search |
| O(n) | Linear | Linear Search |
| O(n log n) | Linearithmic | Merge Sort, average-case Heap Sort |
| O(n²) | Quadratic | Bubble Sort, Selection Sort |
| O(n³) | Cubic | Basic matrix multiplication |
| O(2ⁿ) | Exponential | Recursive solution to some subset problems |
| O(n!) | Factorial | Brute-force generation of permutations |

### 10.8 Order of Growth

From lower to higher growth rate:

```text
O(1)
  |
O(log n)
  |
O(n)
  |
O(n log n)
  |
O(n²)
  |
O(n³)
  |
O(2ⁿ)
  |
O(n!)
```

**Exam Point:** For sufficiently large input sizes, an algorithm with lower asymptotic growth generally scales better, although constants and practical implementation also matter.

---

## 11. Rules for Finding Time Complexity

### Rule 1: Ignore Constants

O(5n) = O(n)

O(10n²) = O(n²)

### Rule 2: Ignore Lower-Order Terms

O(n² + n + 10) = O(n²)

### Rule 3: Sequential Statements

When statements execute one after another, add their complexities and retain the dominant term.

Example:

```c
for (int i = 0; i < n; i++)
{
    // O(n)
}

for (int j = 0; j < n; j++)
{
    // O(n)
}
```

Total = O(n + n) = O(n)

### Rule 4: Nested Loops

For two nested loops, each running n times:

```c
for (int i = 0; i < n; i++)
{
    for (int j = 0; j < n; j++)
    {
        printf("*");
    }
}
```

Total operations = n × n

Time Complexity = O(n²)

### Rule 5: Loop Dividing the Input

```c
for (int i = 1; i < n; i = i * 2)
{
    printf("%d", i);
}
```

The value of i doubles in every iteration.

Time Complexity = O(log n)

### Rule 6: Consecutive Nested Loops

```c
for (int i = 0; i < n; i++)
{
    for (int j = 0; j < n; j++)
    {
        // O(1)
    }
}

for (int k = 0; k < n; k++)
{
    // O(1)
}
```

Total = O(n² + n)

Time Complexity = O(n²)

---

## 12. Important Exam Facts

1. A bit is the smallest unit of data.
2. One byte contains 8 bits.
3. A record is a collection of related fields.
4. A file is a collection of related records.
5. A database is an organized collection of related data.
6. ADT defines what operations do, not how they are implemented.
7. Stack follows LIFO.
8. Queue follows FIFO.
9. Array, Linked List, Stack and Queue are linear data structures.
10. Tree and Graph are non-linear data structures.
11. Array is generally a static data structure.
12. Linked List is a dynamic data structure.
13. Traversal means visiting elements.
14. Insertion means adding an element.
15. Deletion means removing an element.
16. Searching means finding an element.
17. Sorting means arranging elements in order.
18. Merging means combining two or more data structures.
19. Time Complexity measures growth in operations.
20. Space Complexity measures memory requirements.
21. Auxiliary Space is the extra space used by an algorithm.
22. Big O represents an asymptotic upper bound.
23. Omega represents an asymptotic lower bound.
24. Theta represents a tight asymptotic bound.
25. O(1) represents constant complexity.
26. O(log n) represents logarithmic complexity.
27. O(n) represents linear complexity.
28. O(n²) represents quadratic complexity.
29. Binary Search has O(log n) time complexity in its best-known iterative implementation's worst case.
30. Linear Search has O(n) worst-case time complexity.

---

## 13. Quick Revision Table

| Topic | Key Point |
|---|---|
| Data | Raw facts and figures |
| Information | Processed data |
| Bit | Smallest unit of data |
| Byte | 8 bits |
| ADT | Defines behavior and operations |
| Data Structure | Organizes and stores data |
| Linear Structure | Sequential arrangement |
| Non-Linear Structure | Hierarchical or network arrangement |
| Static Structure | Fixed size |
| Dynamic Structure | Variable size |
| Traversal | Visiting elements |
| Insertion | Adding elements |
| Deletion | Removing elements |
| Searching | Finding elements |
| Sorting | Arranging elements |
| Time Complexity | Growth in operations |
| Space Complexity | Memory requirement |
| Big O | Upper bound |
| Omega | Lower bound |
| Theta | Tight bound |

---

**The Dheeraj Academy | Making Complex Concepts Simple**
