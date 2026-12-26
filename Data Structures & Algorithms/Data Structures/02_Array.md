**The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter-2: Array

## 1. Introduction to Array

### 1.1 Definition

An Array is a linear data structure that stores a collection of elements of the same data type in contiguous memory locations.

Each element is identified by an index or subscript.

**Example:**

```c
int arr[5] = {10, 20, 30, 40, 50};
```

Array representation:

```text
Index:    0    1    2    3    4
        +----+----+----+----+----+
Array:  | 10 | 20 | 30 | 40 | 50 |
        +----+----+----+----+----+
```

### 1.2 Characteristics of Array

1. Stores elements of the same data type.
2. Elements are stored in contiguous memory locations.
3. Each element is accessed using an index.
4. In C, array indexing starts from 0.
5. Array size is fixed after declaration for ordinary fixed-size arrays.
6. Direct access to an element takes O(1) time.
7. Insertion and deletion at arbitrary positions may require shifting elements.

### 1.3 Advantages of Array

- Easy to access elements using an index.
- Simple to implement.
- Efficient traversal.
- Suitable for storing large collections of similar data.
- Useful in implementing stacks, queues, matrices and other data structures.

### 1.4 Disadvantages of Array

- Fixed size for ordinary arrays.
- Insertion and deletion can be costly.
- Requires contiguous memory.
- May cause memory wastage if allocated space is not fully used.
- Stores elements of the same data type.

---

## 2. Types of Arrays

Arrays are classified according to their dimensions.

1. One-Dimensional Array
2. Two-Dimensional Array
3. Multidimensional Array

### 2.1 One-Dimensional Array (1-D Array)

A One-Dimensional Array is a linear collection of elements stored using a single index.

**Declaration:**

```c
int arr[5];
```

**Initialization:**

```c
int arr[5] = {10, 20, 30, 40, 50};
```

**Accessing Elements:**

```c
printf("%d", arr[2]);
```

Output:

```text
30
```

**Diagram:**

```text
Index:    0    1    2    3    4
        +----+----+----+----+----+
        | 10 | 20 | 30 | 40 | 50 |
        +----+----+----+----+----+
```

### 2.2 Two-Dimensional Array (2-D Array)

A Two-Dimensional Array is an array arranged in rows and columns. It is commonly used to represent matrices and tables.

**Declaration:**

```c
int arr[2][3];
```

**Initialization:**

```c
int arr[2][3] = {
    {10, 20, 30},
    {40, 50, 60}
};
```

**Representation:**

```text
        Column
          0    1    2
       +----+----+----+
Row 0  | 10 | 20 | 30 |
       +----+----+----+
Row 1  | 40 | 50 | 60 |
       +----+----+----+
```

Accessing an element:

```c
printf("%d", arr[1][2]);
```

Output:

```text
60
```

### 2.3 Multidimensional Array

An array having more than two dimensions is called a Multidimensional Array.

**Example: Three-Dimensional Array**

```c
int arr[2][3][4];
```

It contains:

2 × 3 × 4 = 24 elements.

**General Declaration:**

```c
data_type array_name[size1][size2]...[sizeN];
```

**Examples:**

```c
int a[2][3][4];
int b[2][3][4][5];
```

### 2.4 Comparison of Arrays

| Type | Dimensions | Example | Total Elements |
|---|---:|---|---:|
| 1-D | 1 | `int a[5]` | 5 |
| 2-D | 2 | `int a[2][3]` | 6 |
| 3-D | 3 | `int a[2][3][4]` | 24 |
| n-D | n | `int a[d1][d2]...` | Product of all dimensions |

---

## 3. Memory Representation of Arrays

Array elements are stored in contiguous memory locations.

The address of an element can be calculated using its base address, index and element size.

### Important Terms

| Term | Meaning |
|---|---|
| Base Address (BA) | Address of the first element |
| Element Size (w) | Memory occupied by one element in bytes |
| Lower Bound (LB) | Starting index of an array |
| Upper Bound (UB) | Last valid index |
| Index | Position of an element |
| Address | Memory location of an element |

**Example:**

Suppose:

- Base Address = 1000
- Each integer occupies 4 bytes.
- Array = `int A[5]`

Memory representation:

```text
Address       Index       Value
1000            0          10
1004            1          20
1008            2          30
1012            3          40
1016            4          50
```

Address of A[3]:

1000 + (3 × 4) = 1012

---

## 4. Row Major Order

### 4.1 Definition

In Row Major Order, all elements of the first row are stored first, followed by the elements of the second row and so on.

C language uses Row Major Order to store multidimensional arrays.

**Example:**

Consider a matrix:

```text
A =  10  20  30
     40  50  60
```

Row Major Order:

```text
10 → 20 → 30 → 40 → 50 → 60
```

Memory representation:

```text
+----+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 | 60 |
+----+----+----+----+----+----+
  A00  A01  A02  A10  A11  A12
```

### 4.2 Row Major Address Formula for 2-D Array

For an array A[M][N]:

**Address(A[i][j]) = BA + w × [N × (i - Lr) + (j - Lc)]**

Where:

- BA = Base address.
- w = Size of each element in bytes.
- N = Number of columns.
- i = Row index.
- j = Column index.
- Lr = Lower bound of row index.
- Lc = Lower bound of column index.

For a zero-based array:

**Address(A[i][j]) = BA + w × (i × N + j)**

### 4.3 Example

Given:

- Array = A[3][4]
- Base Address = 1000
- Element Size = 4 bytes
- Find the address of A[2][1].
- Indexing starts from 0.

Formula:

Address(A[i][j]) = BA + w × (i × N + j)

Substitute:

= 1000 + 4 × (2 × 4 + 1)

= 1000 + 4 × 9

= 1000 + 36

**Answer = 1036**

---

## 5. Column Major Order

### 5.1 Definition

In Column Major Order, all elements of the first column are stored first, followed by the elements of the second column and so on.

**Example:**

```text
A =  10  20  30
     40  50  60
```

Column Major Order:

```text
10 → 40 → 20 → 50 → 30 → 60
```

Memory representation:

```text
+----+----+----+----+----+----+
| 10 | 40 | 20 | 50 | 30 | 60 |
+----+----+----+----+----+----+
  A00  A10  A01  A11  A02  A12
```

### 5.2 Column Major Address Formula for 2-D Array

For an array A[M][N]:

**Address(A[i][j]) = BA + w × [M × (j - Lc) + (i - Lr)]**

Where:

- BA = Base address.
- w = Size of each element in bytes.
- M = Number of rows.
- i = Row index.
- j = Column index.
- Lr = Lower bound of row index.
- Lc = Lower bound of column index.

For a zero-based array:

**Address(A[i][j]) = BA + w × (j × M + i)**

### 5.3 Example

Given:

- Array = A[3][4]
- Base Address = 1000
- Element Size = 4 bytes
- Find the address of A[2][1].
- Indexing starts from 0.

Formula:

Address(A[i][j]) = BA + w × (j × M + i)

Substitute:

= 1000 + 4 × (1 × 3 + 2)

= 1000 + 4 × 5

= 1000 + 20

**Answer = 1020**

### 5.4 Row Major vs Column Major

| Row Major Order | Column Major Order |
|---|---|
| Stores elements row by row | Stores elements column by column |
| First row is stored first | First column is stored first |
| Address formula uses number of columns | Address formula uses number of rows |
| Used by C and C++ | Used by languages such as Fortran |

**Important Exam Point:** C language uses Row Major Order.

---

## 6. Address Calculation of 1-D Array

For a one-dimensional array:

**Address(A[i]) = BA + w × (i - LB)**

Where:

- BA = Base address.
- w = Size of each element.
- i = Required index.
- LB = Lower bound.

For zero-based indexing:

**Address(A[i]) = BA + w × i**

### Example

Given:

- BA = 500
- Element Size = 4 bytes
- Find address of A[5].
- Lower bound = 0.

Address(A[5]) = 500 + 4 × 5

= 500 + 20

**Answer = 520**

---

## 7. Address Calculation of 3-D Array

Consider a three-dimensional array:

A[L1...U1][L2...U2][L3...U3]

Let:

- N1 = Number of elements in first dimension.
- N2 = Number of elements in second dimension.
- N3 = Number of elements in third dimension.

### 7.1 Row Major Formula for 3-D Array

**Address(A[i][j][k]) = BA + w × [(i-L1) × N2 × N3 + (j-L2) × N3 + (k-L3)]**

For zero-based indexing:

**Address(A[i][j][k]) = BA + w × (i × N2 × N3 + j × N3 + k)**

### Example

Given:

- Array = A[2][3][4]
- BA = 1000
- w = 4 bytes
- Find address of A[1][2][3].

Formula:

= 1000 + 4 × (1 × 3 × 4 + 2 × 4 + 3)

= 1000 + 4 × (12 + 8 + 3)

= 1000 + 4 × 23

**Answer = 1092**

### 7.2 Column Major Formula for 3-D Array

**Address(A[i][j][k]) = BA + w × [(k-L3) × N1 × N2 + (j-L2) × N1 + (i-L1)]**

For zero-based indexing:

**Address(A[i][j][k]) = BA + w × (k × N1 × N2 + j × N1 + i)**

---

## 8. Address Calculation of n-D Array

An n-dimensional array is stored in a linear memory space.

### 8.1 Row Major Formula

For an n-dimensional array:

A[d1][d2]...[dn]

The address of A[i1][i2]...[in] is:

**Address = BA + w × [i1 × (d2 × d3 × ... × dn) + i2 × (d3 × d4 × ... × dn) + ... + i(n-1) × dn + in]**

For non-zero lower bounds, replace each index with its offset from the corresponding lower bound.

### 8.2 Column Major Formula

**Address = BA + w × [in × (d1 × d2 × ... × d(n-1)) + i(n-1) × (d1 × d2 × ... × d(n-2)) + ... + i2 × d1 + i1]**

For non-zero lower bounds, use index offsets from the corresponding lower bounds.

### Important Formula Summary

| Array | Row Major Order | Column Major Order |
|---|---|---|
| 1-D | BA + w(i-LB) | Same as row major |
| 2-D | BA + w[(i-Lr)N + (j-Lc)] | BA + w[(j-Lc)M + (i-Lr)] |
| 3-D | BA + w[(i-L1)N2N3 + (j-L2)N3 + (k-L3)] | BA + w[(k-L3)N1N2 + (j-L2)N1 + (i-L1)] |

---

## 9. Applications of Arrays

Arrays are used in many areas of computer science.

1. Storing lists of similar elements.
2. Representing matrices.
3. Implementing stacks and queues.
4. Searching and sorting algorithms.
5. Graph representation using adjacency matrices.
6. Polynomial representation.
7. Image processing.
8. Dynamic programming tables.
9. Lookup tables.
10. Maintaining student records and marks.

---

## 10. Sparse Matrix

### 10.1 Definition

A Sparse Matrix is a matrix in which most of the elements are zero.

A matrix is generally considered sparse when the number of zero elements is significantly greater than the number of non-zero elements.

**Example:**

```text
+----+----+----+
|  0 |  0 |  5 |
+----+----+----+
|  0 |  0 |  0 |
+----+----+----+
|  8 |  0 |  0 |
+----+----+----+
```

Total elements = 3 × 3 = 9

Non-zero elements = 2

Zero elements = 7

### 10.2 Advantages of Sparse Matrix

1. Saves memory.
2. Reduces unnecessary storage of zero values.
3. Can improve processing efficiency for suitable operations.
4. Useful for large matrices with very few non-zero elements.

### 10.3 Representations of Sparse Matrix

Common representations include:

1. Triplet Representation.
2. Linked List Representation.
3. Compressed Sparse Row (CSR).
4. Compressed Sparse Column (CSC).

### 10.4 Triplet Representation (3-Tuple Representation)

In Triplet Representation, only non-zero elements are stored along with their row and column positions.

The first row stores:
- Total number of rows.
- Total number of columns.
- Total number of non-zero elements.

**Example Matrix:**

```text
+----+----+----+
|  0 |  0 |  5 |
+----+----+----+
|  0 |  0 |  0 |
+----+----+----+
|  8 |  0 |  0 |
+----+----+----+
```

Triplet Representation:

| Row | Column | Value |
|---:|---:|---:|
| 3 | 3 | 2 |
| 0 | 2 | 5 |
| 2 | 0 | 8 |

Explanation:

- First row indicates 3 rows, 3 columns and 2 non-zero elements.
- Second row stores 5 at position (0, 2).
- Third row stores 8 at position (2, 0).

### 10.5 Linked List Representation

In Linked List Representation, each non-zero element is stored in a node.

Each node generally contains:
- Row number.
- Column number.
- Value.
- Pointer to the next node.

```text
+-----+-----+-------+------+
| Row | Col | Value | Next |
+-----+-----+-------+------+
    |
    v
  [0,2,5] ---> [2,0,8] ---> NULL
```

### 10.6 CSR Representation

Compressed Sparse Row (CSR) stores a sparse matrix using three arrays:

1. **Values:** Stores all non-zero values.
2. **Column Index:** Stores the column position of each non-zero value.
3. **Row Pointer:** Stores the starting index of each row in the Values array.

For the matrix:

```text
0 0 5
0 0 0
8 0 0
```

CSR representation:

```text
Values      = [5, 8]
ColumnIndex = [2, 0]
RowPointer  = [0, 1, 1, 2]
```

**Important:** The row pointer array has number of rows + 1 elements.

### 10.7 Dense Matrix vs Sparse Matrix

| Dense Matrix | Sparse Matrix |
|---|---|
| Contains comparatively more non-zero elements | Contains comparatively more zero elements |
| Usually stored in ordinary matrix form | Often stored using compressed representations |
| May require more memory for zero-heavy data | Can save memory for zero-heavy data |
| Suitable for dense data | Suitable for sparse data |

---

## 11. Matrix Operations

A matrix is a rectangular arrangement of elements in rows and columns.

### 11.1 Matrix Addition

Two matrices can be added only when they have the same dimensions.

If A and B are matrices of the same order:

C = A + B

Each element is calculated as:

C[i][j] = A[i][j] + B[i][j]

**Example:**

```text
A =  1  2       B =  5  6
     3  4            7  8

A + B =  6   8
         10  12
```

### 11.2 Matrix Subtraction

Two matrices must have the same dimensions.

C[i][j] = A[i][j] - B[i][j]

### 11.3 Matrix Multiplication

If A has order m × n and B has order n × p, then their product AB has order m × p.

**Condition:** Number of columns of the first matrix must equal the number of rows of the second matrix.

Each element is calculated as:

C[i][j] = Σ A[i][k] × B[k][j]

**Example:**

```text
A =  1  2       B =  5  6
     3  4            7  8

AB =  19  22
      43  50
```

### 11.4 Matrix Transpose

Transpose of a matrix is obtained by interchanging rows and columns.

If A is an m × n matrix, its transpose Aᵀ has order n × m.

**Example:**

```text
A =  1  2  3
     4  5  6

Aᵀ = 1  4
     2  5
     3  6
```

---

## 12. Array Traversal

### Definition

Traversal means visiting each element of an array to perform an operation such as printing or processing.

**C Program:**

```c
#include <stdio.h>

int main()
{
    int arr[5] = {10, 20, 30, 40, 50};

    for (int i = 0; i < 5; i++)
    {
        printf("%d ", arr[i]);
    }

    return 0;
}
```

Output:

```text
10 20 30 40 50
```

Time Complexity = O(n)

Auxiliary Space = O(1)

---

## 13. Array Insertion

### Definition

Insertion means adding a new element at a specified position in an array.

In an array, elements after the insertion position must be shifted one position to the right.

**Example:**

Insert 25 at index 2.

```text
Before:
10  20  30  40  50

After:
10  20  25  30  40  50
```

### C Program

```c
#include <stdio.h>

int main()
{
    int arr[10] = {10, 20, 30, 40, 50};
    int n = 5;
    int pos = 2;
    int value = 25;

    for (int i = n; i > pos; i--)
    {
        arr[i] = arr[i - 1];
    }

    arr[pos] = value;
    n++;

    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }

    return 0;
}
```

Output:

```text
10 20 25 30 40 50
```

**Time Complexity:**

- Insertion at beginning = O(n)
- Insertion at middle = O(n)
- Insertion at end = O(1), when free capacity is available and position is already known.

---

## 14. Array Deletion

### Definition

Deletion means removing an element from a specified position in an array.

After deletion, subsequent elements are shifted one position to the left.

**Example:**

Delete the element at index 2.

```text
Before:
10  20  30  40  50

After:
10  20  40  50
```

### C Program

```c
#include <stdio.h>

int main()
{
    int arr[10] = {10, 20, 30, 40, 50};
    int n = 5;
    int pos = 2;

    for (int i = pos; i < n - 1; i++)
    {
        arr[i] = arr[i + 1];
    }

    n--;

    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }

    return 0;
}
```

Output:

```text
10 20 40 50
```

**Time Complexity:**

- Deletion at beginning = O(n)
- Deletion at middle = O(n)
- Deletion at end = O(1), when the last element is directly removed.

---

## 15. Searching in an Array

Searching means finding the location of a particular element in an array.

Two common searching techniques are:

1. Linear Search.
2. Binary Search.

### 15.1 Linear Search

Linear Search checks elements one by one until the required element is found or the array ends.

**Example:**

Array = [10, 20, 30, 40, 50]

Search = 30

```text
10 → 20 → 30
           |
         Found
```

**C Program:**

```c
#include <stdio.h>

int main()
{
    int arr[] = {10, 20, 30, 40, 50};
    int n = 5;
    int key = 30;
    int found = 0;

    for (int i = 0; i < n; i++)
    {
        if (arr[i] == key)
        {
            printf("Found at index %d", i);
            found = 1;
            break;
        }
    }

    if (!found)
    {
        printf("Not Found");
    }

    return 0;
}
```

**Complexity:**

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(n) |
| Worst Case | O(n) |
| Auxiliary Space | O(1) |

### 15.2 Binary Search

Binary Search repeatedly divides a sorted array into two halves to find the required element.

**Important:** Binary Search requires sorted data when applied to an ordinary array.

**Example:**

Array = [10, 20, 30, 40, 50, 60, 70]

Search = 60

1. Find the middle element.
2. Compare it with the key.
3. If the key is greater, search the right half.
4. Repeat until the element is found or the search range becomes empty.

**C Program:**

```c
#include <stdio.h>

int main()
{
    int arr[] = {10, 20, 30, 40, 50, 60, 70};
    int low = 0;
    int high = 6;
    int key = 60;
    int mid;
    int found = 0;

    while (low <= high)
    {
        mid = low + (high - low) / 2;

        if (arr[mid] == key)
        {
            printf("Found at index %d", mid);
            found = 1;
            break;
        }
        else if (arr[mid] < key)
        {
            low = mid + 1;
        }
        else
        {
            high = mid - 1;
        }
    }

    if (!found)
    {
        printf("Not Found");
    }

    return 0;
}
```

**Complexity:**

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(log n) |
| Worst Case | O(log n) |
| Auxiliary Space (Iterative) | O(1) |

---

## 16. Sorting in an Array

Sorting means arranging elements in ascending or descending order.

Common sorting algorithms include:

1. Bubble Sort.
2. Selection Sort.
3. Insertion Sort.
4. Merge Sort.
5. Quick Sort.
6. Heap Sort.

### 16.1 Bubble Sort

Bubble Sort repeatedly compares adjacent elements and swaps them if they are in the wrong order.

**Example:**

Initial Array:

```text
5  3  8  2
```

After sorting:

```text
2  3  5  8
```

**C Program:**

```c
#include <stdio.h>

int main()
{
    int arr[] = {5, 3, 8, 2};
    int n = 4;
    int temp;

    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < n - i - 1; j++)
        {
            if (arr[j] > arr[j + 1])
            {
                temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }

    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }

    return 0;
}
```

Output:

```text
2 3 5 8
```

**Complexity:**

| Case | Time Complexity |
|---|---|
| Best Case (Optimized) | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |
| Auxiliary Space | O(1) |

### 16.2 Selection Sort

Selection Sort repeatedly selects the smallest element from the unsorted portion and places it at the beginning.

**Example:**

```text
Initial:  64  25  12  22  11
Sorted:   11  12  22  25  64
```

**Complexity:**

| Case | Time Complexity |
|---|---|
| Best Case | O(n²) |
| Average Case | O(n²) |
| Worst Case | O(n²) |
| Auxiliary Space | O(1) |

### 16.3 Insertion Sort

Insertion Sort builds the sorted portion of an array by inserting each new element into its correct position.

**Example:**

```text
Initial:  5  3  4  1
Sorted:   1  3  4  5
```

**Complexity:**

| Case | Time Complexity |
|---|---|
| Best Case | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |
| Auxiliary Space | O(1) |

---

## 17. Time Complexity of Common Array Operations

| Operation | Time Complexity |
|---|---|
| Access by Index | O(1) |
| Traversal | O(n) |
| Linear Search | O(n) |
| Binary Search (Sorted Array) | O(log n) |
| Insertion at Beginning | O(n) |
| Insertion at End | O(1), if capacity is available |
| Deletion at Beginning | O(n) |
| Deletion at End | O(1) |
| Bubble Sort | O(n²) average/worst |
| Selection Sort | O(n²) |
| Insertion Sort | O(n²) average/worst |

---

## 18. Important Exam Facts

1. An array is a linear data structure.
2. Array elements are generally stored in contiguous memory locations.
3. Array elements are accessed using an index.
4. In C, array indexing starts from 0.
5. The first element of an array is A[0].
6. The last element of an array of size n is A[n-1].
7. C language uses Row Major Order.
8. For Row Major Order, the number of columns is used in the 2-D address formula.
9. For Column Major Order, the number of rows is used in the 2-D address formula.
10. Direct array access takes O(1) time.
11. Linear Search has O(n) worst-case time complexity.
12. Binary Search has O(log n) worst-case time complexity.
13. Binary Search requires sorted data.
14. A sparse matrix contains comparatively more zero elements.
15. Triplet representation stores row, column and value.
16. CSR uses Values, Column Index and Row Pointer arrays.
17. In CSR, Row Pointer contains number of rows + 1 elements.
18. Matrix addition requires matrices of the same order.
19. Matrix multiplication requires columns of the first matrix to equal rows of the second matrix.
20. Transpose interchanges rows and columns.
21. Insertion in the middle of an array requires shifting elements.
22. Deletion from the middle of an array requires shifting elements.
23. Bubble Sort repeatedly compares adjacent elements.
24. Selection Sort repeatedly selects the minimum element for ascending order.
25. Insertion Sort builds a sorted portion one element at a time.
26. Bubble Sort and Insertion Sort can be stable when implemented appropriately.
27. Standard Selection Sort is generally unstable.
28. Array size in an ordinary fixed-size declaration cannot be changed during its lifetime.

---

## 19. Quick Revision Table

| Topic | Key Point |
|---|---|
| Array | Collection of same-type elements |
| Indexing in C | Starts from 0 |
| Memory | Contiguous |
| 1-D Array | Single index |
| 2-D Array | Rows and columns |
| Multidimensional Array | More than two dimensions |
| Row Major | Row by row |
| Column Major | Column by column |
| C Array Storage | Row Major |
| Direct Access | O(1) |
| Linear Search | O(n) |
| Binary Search | O(log n) |
| Sparse Matrix | Mostly zero elements |
| Triplet | Row, Column, Value |
| CSR | Values, Column Index, Row Pointer |
| Matrix Addition | Same dimensions required |
| Matrix Multiplication | Columns of A = Rows of B |
| Transpose | Rows become columns |
| Bubble Sort | Adjacent comparison |
| Selection Sort | Select minimum |
| Insertion Sort | Insert into sorted portion |

---

**The Dheeraj Academy | Making Complex Concepts Simple**
