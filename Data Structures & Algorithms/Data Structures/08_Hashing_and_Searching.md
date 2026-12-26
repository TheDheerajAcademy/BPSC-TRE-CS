**The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter 8: Hashing and Searching

## 1. Introduction to Searching

Searching is the process of finding a particular element (key) from a collection of data.

The element being searched is called the **search key**.

**Example:**

Consider the array:

`A = [10, 20, 30, 40, 50]`

If we want to search for `30`, the searching algorithm checks the elements until it finds the required value.

### Applications of Searching

1. Searching records in a database.
2. Finding a contact in a phone directory.
3. Searching files in a computer.
4. Finding an element in an array.
5. Searching information on the Internet.

---

## 2. Types of Searching Techniques

The major searching techniques are:

1. Linear Search (Sequential Search)
2. Index Sequential Search
3. Binary Search
4. Hashing

---

## 3. Linear Search (Sequential Search)

Linear Search is the simplest searching technique.

It checks each element of an array sequentially until the required element is found or the entire array has been checked.

### Example

Array:

`A = [10, 25, 30, 45, 50]`

Search key = `45`

| Step | Element Checked | Result |
|---|---:|---|
| 1 | 10 | Not Found |
| 2 | 25 | Not Found |
| 3 | 30 | Not Found |
| 4 | 45 | Found |

The element is found at index `3` (position `4`).

### Algorithm

```text
LinearSearch(A, n, key)

1. Start
2. For i = 0 to n-1:
      If A[i] == key:
          Return i
3. Return -1
4. Stop
```

### C Program

```c
#include <stdio.h>

int main() {
    int a[] = {10, 25, 30, 45, 50};
    int n = 5, key = 45;
    int i, found = 0;

    for (i = 0; i < n; i++) {
        if (a[i] == key) {
            printf("Element found at index %d", i);
            found = 1;
            break;
        }
    }

    if (found == 0) {
        printf("Element not found");
    }

    return 0;
}
```

### Time Complexity

| Case | Time Complexity | Explanation |
|---|---|---|
| Best Case | O(1) | Element is at the first position. |
| Average Case | O(n) | Element is generally found after checking several elements. |
| Worst Case | O(n) | Element is at the last position or is absent. |

**Space Complexity:** O(1)

### Advantages

- Simple and easy to implement.
- Works on sorted and unsorted arrays.
- Does not require extra memory.
- Suitable for small datasets.

### Disadvantages

- Slow for large datasets.
- May require checking every element.

**Important Exam Facts:**

- Linear Search is also called Sequential Search.
- It works on both sorted and unsorted data.
- Worst-case time complexity is O(n).
- Best-case time complexity is O(1).

---

## 4. Index Sequential Search

Index Sequential Search is a searching technique that combines the advantages of indexing and sequential searching.

It uses an additional index to identify the block in which the required element may be present. After identifying the block, sequential search is performed within that block.

### Working Principle

Suppose the sorted data is divided into blocks:

```text
Block 1: 10, 20, 30
Block 2: 40, 50, 60
Block 3: 70, 80, 90
```

An index is created using the largest key of each block.

| Index Key | Block |
|---:|---|
| 30 | Block 1 |
| 60 | Block 2 |
| 90 | Block 3 |

Suppose we want to search for `50`.

**Steps:**

1. Search the index.
2. Identify the block whose maximum key is greater than or equal to 50.
3. Select Block 2.
4. Perform sequential search inside Block 2.
5. Element 50 is found.

### Structure

```text
                INDEX
          -----------------
          30  |  Block 1
          60  |  Block 2
          90  |  Block 3
          -----------------
                 |
                 v
          DATA BLOCKS
          -----------------
          Block 1: 10, 20, 30
          Block 2: 40, 50, 60
          Block 3: 70, 80, 90
          -----------------
```

### Advantages

- Faster than searching the entire file sequentially for large datasets.
- Reduces the number of records that need to be examined.
- Useful for files stored in blocks.

### Disadvantages

- Requires additional memory for the index.
- Index must be maintained when data changes.
- Generally requires sorted data.

**Important:** Index Sequential Search first uses an index to identify a block and then performs sequential searching within that block.

---

## 5. Binary Search

Binary Search is an efficient searching technique that repeatedly divides a sorted array into two halves.

It compares the search key with the middle element.

**Important Condition:** Binary Search requires sorted data.

### Working Principle

Consider the sorted array:

`A = [10, 20, 30, 40, 50, 60, 70]`

Search key = `60`

Initial values:

- Low = 0
- High = 6
- Mid = (Low + High) / 2 = 3

Middle element = 40

Since 60 is greater than 40, search the right half.

New values:

- Low = 4
- High = 6
- Mid = 5

Middle element = 60.

Therefore, the element is found at index 5.

### Binary Search Algorithm (Iterative)

```text
BinarySearch(A, n, key)

1. low = 0
2. high = n - 1

3. While low <= high:
      mid = low + (high - low) / 2

      If A[mid] == key:
          Return mid

      Else if key < A[mid]:
          high = mid - 1

      Else:
          low = mid + 1

4. Return -1
```

### C Program (Iterative Binary Search)

```c
#include <stdio.h>

int main() {
    int a[] = {10, 20, 30, 40, 50, 60, 70};
    int n = 7, key = 60;
    int low = 0, high = n - 1, mid;

    while (low <= high) {
        mid = low + (high - low) / 2;

        if (a[mid] == key) {
            printf("Element found at index %d", mid);
            return 0;
        }
        else if (key < a[mid]) {
            high = mid - 1;
        }
        else {
            low = mid + 1;
        }
    }

    printf("Element not found");

    return 0;
}
```

### Recursive Binary Search

Binary Search can also be implemented using recursion.

```c
int binarySearch(int a[], int low, int high, int key) {

    if (low > high)
        return -1;

    int mid = low + (high - low) / 2;

    if (a[mid] == key)
        return mid;

    if (key < a[mid])
        return binarySearch(a, low, mid - 1, key);

    return binarySearch(a, mid + 1, high, key);
}
```

### Time Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(log n) |
| Worst Case | O(log n) |

**Space Complexity:**

- Iterative Binary Search: O(1)
- Recursive Binary Search: O(log n), due to the recursion call stack.

### Advantages

- Very efficient for large sorted datasets.
- Requires fewer comparisons than Linear Search.
- Worst-case time complexity is O(log n).

### Disadvantages

- Requires sorted data.
- Maintaining sorted data can be costly when frequent insertions and deletions occur.
- Not suitable for ordinary linked lists because accessing the middle element is not efficient.

### Number of Comparisons

Binary Search reduces the search space by half at every step.

Approximate maximum number of comparisons:

`floor(log2(n)) + 1`

For example:

If n = 16:

`log2(16) = 4`

Maximum comparisons = 5 under the above formula.

**Important Exam Facts:**

- Binary Search follows the Divide and Conquer technique.
- It requires sorted data.
- Its worst-case time complexity is O(log n).
- Iterative Binary Search uses O(1) auxiliary space.
- Recursive Binary Search uses O(log n) stack space.

---

## 6. Comparison of Linear Search and Binary Search

| Basis | Linear Search | Binary Search |
|---|---|---|
| Method | Sequential checking | Divides data into halves |
| Data Requirement | Sorted or unsorted | Sorted |
| Best Case | O(1) | O(1) |
| Average Case | O(n) | O(log n) |
| Worst Case | O(n) | O(log n) |
| Implementation | Simple | Comparatively complex |
| Suitable For | Small datasets | Large sorted datasets |

---

# 7. Hashing

Hashing is a searching technique that maps a key to a specific location in a hash table using a mathematical function called a **Hash Function**.

It allows efficient insertion, deletion and searching of data.

### Basic Terminology

**1. Hashing**

The process of converting a key into an index using a hash function.

**2. Hash Table**

A data structure that stores keys at locations determined by a hash function.

**3. Hash Function**

A function that converts a key into a valid index of a hash table.

**4. Hash Key**

The value used to calculate the index.

**5. Hash Address**

The location in the hash table where the key is stored.

**6. Collision**

A collision occurs when two or more different keys produce the same hash table index.

### Example

Suppose the hash function is:

`h(k) = k % 10`

For key = 25:

`h(25) = 25 % 10 = 5`

Therefore, key 25 is stored at index 5.

For key = 35:

`h(35) = 35 % 10 = 5`

Both keys produce index 5.

This situation is called a **Collision**.

### Hash Table Representation

```text
Hash Function: h(k) = k % 10

Key = 25
Hash Address = 5

       HASH TABLE
    ----------------
Index | Value
    ----------------
  0   | Empty
  1   | Empty
  2   | Empty
  3   | Empty
  4   | Empty
  5   | 25
  6   | Empty
  7   | Empty
  8   | Empty
  9   | Empty
    ----------------
```

---

## 8. Characteristics of a Good Hash Function

A good hash function should have the following properties:

1. **Deterministic:** The same key should always generate the same hash value.
2. **Uniform Distribution:** Keys should be distributed as uniformly as possible.
3. **Minimum Collisions:** It should minimize collisions.
4. **Fast Computation:** It should be easy and quick to calculate.
5. **Valid Index:** It must generate an index within the valid range of the hash table.
6. **Use of Key Information:** It should use the key effectively rather than ignoring most of its information.

---

## 9. Types of Hash Functions

Several methods are used to calculate hash addresses.

### 9.1 Division Method

In this method, the key is divided by the table size and the remainder is used as the hash address.

**Formula:**

`h(k) = k mod m`

Where:

- k = Key
- m = Size of hash table

**Example:**

Key = 123

Table size = 10

`h(123) = 123 mod 10 = 3`

Hash address = 3.

**Important:** Choosing a suitable table size, often a prime number, can help improve distribution for many key patterns.

### 9.2 Multiplication Method

In this method, the key is multiplied by a constant A, where 0 < A < 1.

The fractional part of the result is multiplied by the table size.

**Formula:**

`h(k) = floor(m × fractional_part(k × A))`

Where:

- k = Key
- m = Table size
- A = Constant between 0 and 1

### 9.3 Mid-Square Method

In this method:

1. Square the key.
2. Extract the middle digits or bits.
3. Use the extracted value as the hash address.

**Example:**

Key = 44

Square:

`44² = 1936`

Take the middle two digits:

`93`

Hash address = 93.

The extracted digits must be adjusted if necessary to fit the table size.

### 9.4 Folding Method

In this method, the key is divided into equal-sized parts. These parts are added together to generate the hash address.

**Example:**

Key = 123456789

Divide into parts:

`123 + 456 + 789 = 1368`

If the table size is 100:

`1368 mod 100 = 68`

Hash address = 68.

### 9.5 Digit Extraction Method

In this method, selected digits from the key are used to generate the hash address.

**Example:**

Key = 987654

Selected digits = 975

The selected digits are used as the hash address, after ensuring that the result fits the table.

---

# 10. Collision in Hashing

Collision occurs when two or more keys generate the same hash address.

**Example:**

Hash function:

`h(k) = k mod 10`

Keys:

- 25 → 5
- 35 → 5
- 45 → 5

All three keys produce the same address.

Therefore, a collision occurs.

### Collision Resolution Techniques

The main collision resolution techniques are:

1. Separate Chaining
2. Linear Probing
3. Quadratic Probing
4. Double Hashing

---

## 11. Separate Chaining

Separate Chaining is a collision resolution technique in which each index of the hash table stores a linked list of elements.

If multiple keys produce the same hash address, they are stored in the same linked list.

### Example

Hash Function:

`h(k) = k mod 10`

Keys:

`25, 35, 45, 12`

All keys are inserted into the hash table.

| Index | Linked List |
|---:|---|
| 0 | NULL |
| 1 | NULL |
| 2 | 12 |
| 3 | NULL |
| 4 | NULL |
| 5 | 25 → 35 → 45 |
| 6 | NULL |
| 7 | NULL |
| 8 | NULL |
| 9 | NULL |

### Diagram

```text
Index 2  ---> 12 ---> NULL

Index 5  ---> 25 ---> 35 ---> 45 ---> NULL
```

### Advantages

- Simple to implement.
- Multiple elements can be stored at the same index.
- The load factor can be greater than 1.
- Deletion is comparatively easy.

### Disadvantages

- Requires additional memory for pointers.
- Linked-list traversal may increase search time.
- Poor hash functions can create long linked lists.

**Time Complexity:**

- Average Search: O(1 + α), under uniform hashing.
- Worst-case Search: O(n).

Where α is the load factor.

---

## 12. Linear Probing

Linear Probing is an open addressing collision resolution technique.

When a collision occurs, the next available position in the hash table is searched sequentially.

### Formula

`h(k, i) = (h'(k) + i) mod m`

Where:

- h'(k) = Original hash function
- i = Probe number (0, 1, 2, ...)
- m = Size of hash table

### Example

Hash function:

`h(k) = k mod 10`

Insert keys:

`25, 35, 45, 12`

**Insertion Process:**

| Key | Hash Address | Final Position |
|---:|---:|---:|
| 25 | 5 | 5 |
| 35 | 5 | 6 |
| 45 | 5 | 7 |
| 12 | 2 | 2 |

Explanation:

- 25 is inserted at index 5.
- 35 collides at index 5, so it is inserted at index 6.
- 45 collides at indexes 5 and 6, so it is inserted at index 7.
- 12 is inserted at index 2.

### Final Hash Table

| Index | Value |
|---:|---:|
| 0 | Empty |
| 1 | Empty |
| 2 | 12 |
| 3 | Empty |
| 4 | Empty |
| 5 | 25 |
| 6 | 35 |
| 7 | 45 |
| 8 | Empty |
| 9 | Empty |

### Advantages

- Simple implementation.
- Does not require pointers.
- Good cache performance because elements are stored in an array.

### Disadvantages

- Causes Primary Clustering.
- Performance decreases as the table becomes full.
- Deletion requires special handling, such as marking a slot as deleted.

### Primary Clustering

Primary Clustering occurs when consecutive occupied positions form groups.

These groups tend to become larger as more elements are inserted.

**Important:** Linear Probing causes Primary Clustering.

---

## 13. Quadratic Probing

Quadratic Probing is another open addressing collision resolution technique.

Instead of checking consecutive positions, it checks positions using a quadratic function.

### Formula

`h(k, i) = (h'(k) + c1 × i + c2 × i²) mod m`

A common simplified form is:

`h(k, i) = (h'(k) + i²) mod m`

Where:

- h'(k) = Original hash function
- i = Probe number
- m = Table size
- c1 and c2 = Constants

### Example

Hash function:

`h(k) = k mod 10`

Use:

`h(k, i) = (h(k) + i²) mod 10`

Insert keys:

`25, 35, 45`

**Insertion Process:**

| Key | Initial Index | Probe | Final Index |
|---:|---:|---:|---:|
| 25 | 5 | 0 | 5 |
| 35 | 5 | 1 | 6 |
| 45 | 5 | 2 | 9 |

Explanation:

For key 25:

`(5 + 0²) mod 10 = 5`

For key 35:

`(5 + 1²) mod 10 = 6`

For key 45:

`(5 + 2²) mod 10 = 9`

### Advantages

- Reduces Primary Clustering.
- Does not require linked lists.
- Can improve distribution compared with Linear Probing.

### Disadvantages

- May cause Secondary Clustering.
- It may not examine every position in the table.
- Proper table size and constants are important.

### Secondary Clustering

Secondary Clustering occurs when keys having the same initial hash address follow the same probe sequence.

**Important:**

- Linear Probing causes Primary Clustering.
- Quadratic Probing avoids Primary Clustering but can cause Secondary Clustering.

---

## 14. Double Hashing

Double Hashing is an open addressing collision resolution technique that uses two hash functions.

The first hash function calculates the initial position.

The second hash function determines the step size for probing.

### Formula

`h(k, i) = (h1(k) + i × h2(k)) mod m`

Where:

- h1(k) = First hash function
- h2(k) = Second hash function
- i = Probe number
- m = Table size

### Example

Let:

`h1(k) = k mod 10`

`h2(k) = 7 - (k mod 7)`

Insert keys:

`25, 35, 45`

For key 25:

`h1(25) = 5`

Index = 5.

For key 35:

`h1(35) = 5`

Collision occurs.

`h2(35) = 7 - 0 = 7`

Next position:

`(5 + 1 × 7) mod 10 = 2`

For key 45:

`h1(45) = 5`

Collision occurs.

`h2(45) = 7 - 3 = 4`

First probe:

`(5 + 1 × 4) mod 10 = 9`

Key 45 is inserted at index 9.

### Advantages

- Reduces both Primary and Secondary Clustering.
- Generally provides better distribution than Linear and Quadratic Probing.
- Does not require linked lists.

### Disadvantages

- More complex than other probing methods.
- Requires two hash functions.
- The second hash function must generate a suitable step size.

**Important:** For a table size m, the step size h2(k) should be non-zero and relatively prime to m so that the probe sequence can visit every table position.

---

## 15. Comparison of Collision Resolution Techniques

| Technique | Method | Clustering |
|---|---|---|
| Separate Chaining | Linked List | No probing-based clustering |
| Linear Probing | Sequential next position | Primary Clustering |
| Quadratic Probing | Quadratic distance | Secondary Clustering |
| Double Hashing | Two hash functions | Minimizes both types |

### Important Exam Facts

1. Linear Probing is an open addressing technique.
2. Quadratic Probing is an open addressing technique.
3. Double Hashing uses two hash functions.
4. Separate Chaining uses linked lists.
5. Linear Probing causes Primary Clustering.
6. Quadratic Probing can cause Secondary Clustering.
7. Double Hashing reduces clustering.

---

# 16. Load Factor

Load Factor is the ratio of the number of stored elements to the total number of slots in a hash table.

### Formula

`α = n / m`

Where:

- α = Load Factor
- n = Number of elements stored
- m = Total number of slots in the hash table

### Example

Suppose:

- Number of elements = 6
- Hash table size = 10

Then:

`α = 6 / 10 = 0.6`

Load Factor = 0.6 or 60%.

### Important Points

- In Separate Chaining, load factor can be greater than 1.
- In Open Addressing, load factor must be less than 1 for insertion into an available slot.
- As the load factor increases, collisions generally increase.
- A lower load factor generally improves performance but may waste memory.

---

## 17. Rehashing

Rehashing is the process of creating a new, usually larger, hash table and inserting all existing keys into it again using a hash function.

It is generally performed when the load factor becomes too high.

### Steps of Rehashing

1. Create a new hash table with a larger size.
2. Select an appropriate hash function or new table size.
3. Calculate new hash addresses for existing keys.
4. Insert all keys into the new table.
5. Replace the old table with the new table.

### Example

Old hash table size = 10

Number of elements = 8

`α = 8 / 10 = 0.8`

If the chosen load-factor threshold is 0.75, rehashing may be performed.

A new table of size 20 can be created, and all keys can be inserted again.

**Important:** Rehashing is performed to reduce collisions and maintain efficient operations. The threshold is implementation-dependent.

---

# 18. Comparison of Searching Techniques

| Searching Technique | Sorted Data Required? | Best Case | Average Case | Worst Case |
|---|---|---|---|---|
| Linear Search | No | O(1) | O(n) | O(n) |
| Index Sequential Search | Generally Yes | Depends on index | Depends on block size and index | Can be O(n) |
| Binary Search | Yes | O(1) | O(log n) | O(log n) |
| Hashing | No | O(1) | Expected O(1) under suitable assumptions | O(n) |

**Note:** Hashing has expected constant-time operations with a good hash function and suitable collision handling. Its worst-case time can be linear.

---

# 19. Important Time Complexities

| Algorithm / Operation | Best Case | Average Case | Worst Case |
|---|---|---|---|
| Linear Search | O(1) | O(n) | O(n) |
| Binary Search | O(1) | O(log n) | O(log n) |
| Hash Search (Expected) | O(1) | O(1) | O(n) |
| Hash Insertion (Expected) | O(1) | O(1) | O(n) |
| Hash Deletion (Expected) | O(1) | O(1) | O(n) |

---

# 20. Important Formulas for BPSC TRE 4.0

| Concept | Formula |
|---|---|
| Division Hash Function | h(k) = k mod m |
| Load Factor | α = n / m |
| Linear Probing | h(k,i) = (h'(k) + i) mod m |
| Quadratic Probing | h(k,i) = (h'(k) + c1i + c2i²) mod m |
| Simplified Quadratic Probing | h(k,i) = (h'(k) + i²) mod m |
| Double Hashing | h(k,i) = (h1(k) + i × h2(k)) mod m |
| Binary Search Middle | mid = low + (high - low) / 2 |
| Binary Search Complexity | O(log n) |
| Linear Search Complexity | O(n) |

---

# 21. Most Important Facts for Competitive Exams

1. Linear Search is also known as Sequential Search.
2. Binary Search follows the Divide and Conquer approach.
3. Binary Search requires sorted data.
4. Linear Search works on sorted as well as unsorted data.
5. The worst-case complexity of Linear Search is O(n).
6. The worst-case complexity of Binary Search is O(log n).
7. Hashing maps a key to an index using a hash function.
8. A collision occurs when two keys generate the same hash address.
9. Separate Chaining uses linked lists.
10. Linear Probing causes Primary Clustering.
11. Quadratic Probing can cause Secondary Clustering.
12. Double Hashing uses two hash functions.
13. Load Factor is the ratio of stored elements to table size.
14. Load Factor = n/m.
15. Separate Chaining can have a load factor greater than 1.
16. Open Addressing requires at least one empty slot for insertion.
17. Rehashing creates a new table and reinserts existing keys.
18. A good hash function should distribute keys uniformly.
19. Mid-Square Method uses the middle digits of the squared key.
20. Folding Method divides the key into parts and adds them.
21. Division Method uses the remainder after division.
22. Iterative Binary Search requires O(1) auxiliary space.
23. Recursive Binary Search requires O(log n) auxiliary stack space.
24. Hashing provides expected O(1) search time under suitable assumptions.
25. Dijkstra's algorithm is a graph algorithm, not a hashing technique.

---

# 22. Quick Revision

| Topic | Key Point |
|---|---|
| Linear Search | Checks elements one by one |
| Index Sequential Search | Index followed by block-level sequential search |
| Binary Search | Repeatedly divides sorted data into halves |
| Hashing | Maps keys to table indexes |
| Hash Function | Converts key into hash address |
| Collision | Two or more keys get the same address |
| Separate Chaining | Uses linked lists |
| Linear Probing | Checks next available slot |
| Quadratic Probing | Uses quadratic probing sequence |
| Double Hashing | Uses two hash functions |
| Primary Clustering | Mainly associated with Linear Probing |
| Secondary Clustering | Can occur in Quadratic Probing |
| Load Factor | Number of keys / Table size |
| Rehashing | Creates a new table and reinserts keys |

---

**The Dheeraj Academy | Learn • Practice • Achieve**
