**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter 2: Sorting and Order Statistics

## 1. Introduction to Sorting

Sorting is the process of arranging data elements in a particular order, generally ascending or descending.

**Example:**

Unsorted array:

`[40, 10, 50, 20, 30]`

Ascending order:

`[10, 20, 30, 40, 50]`

Descending order:

`[50, 40, 30, 20, 10]`

### Applications of Sorting

1. Database management systems.
2. Searching and indexing.
3. Ranking systems.
4. Data analysis.
5. File organization.
6. Finding minimum and maximum elements.

### Types of Sorting

**1. Internal Sorting**

Internal Sorting is performed when all data elements can fit into the main memory (RAM).

Examples:
- Bubble Sort
- Selection Sort
- Insertion Sort
- Quick Sort
- Heap Sort
- Merge Sort

**2. External Sorting**

External Sorting is used when the data is too large to fit into main memory and secondary storage is required.

Example:
- External Merge Sort.

### Internal Sorting vs External Sorting

| Basis | Internal Sorting | External Sorting |
|---|---|---|
| Memory | Entire data fits in RAM | Data does not fit in RAM |
| Storage | Main memory | Secondary storage |
| Speed | Generally faster | Generally slower due to I/O |
| Example | Quick Sort | External Merge Sort |

---

## 2. Important Properties of Sorting Algorithms

### 2.1 Stability

A sorting algorithm is called Stable if it preserves the relative order of elements having equal keys.

**Example:**

Suppose records are:

`(A, 80), (B, 60), (C, 80)`

After stable sorting in ascending order of marks:

`(B, 60), (A, 80), (C, 80)`

A and C retain their original relative order.

### 2.2 In-Place Sorting

An algorithm is called In-Place if it uses only a small, constant amount of auxiliary memory, generally O(1), apart from the input array.

Examples:
- Selection Sort
- Insertion Sort
- Bubble Sort
- Heap Sort

**Note:** Recursive Quick Sort is in-place with respect to the array partitioning, but it uses recursion stack space.

### 2.3 Adaptive Sorting

An adaptive sorting algorithm performs better when the input is already or nearly sorted.

Examples:
- Insertion Sort
- Optimized Bubble Sort

### 2.4 Comparison-Based Sorting

Comparison-based sorting algorithms determine the order of elements by comparing pairs of keys.

Examples:
- Bubble Sort
- Selection Sort
- Insertion Sort
- Merge Sort
- Quick Sort
- Heap Sort

### 2.5 Non-Comparison-Based Sorting

These algorithms use properties of keys, such as digits or value ranges, instead of relying only on pairwise comparisons.

Examples:
- Counting Sort
- Radix Sort
- Bucket Sort

---

## 3. Bubble Sort

Bubble Sort is a simple comparison-based sorting algorithm.

It repeatedly compares adjacent elements and swaps them if they are in the wrong order.

After every pass, the largest unsorted element moves to its correct position at the end.

### Working Principle

Consider the array:

`[5, 3, 8, 4, 2]`

**Pass 1:**

- Compare 5 and 3 → Swap.
- Compare 5 and 8 → No swap.
- Compare 8 and 4 → Swap.
- Compare 8 and 2 → Swap.

Array:

`[3, 5, 4, 2, 8]`

**Pass 2:**

- Compare 3 and 5 → No swap.
- Compare 5 and 4 → Swap.
- Compare 5 and 2 → Swap.

Array:

`[3, 4, 2, 5, 8]`

**Pass 3:**

Array:

`[3, 2, 4, 5, 8]`

**Pass 4:**

Array:

`[2, 3, 4, 5, 8]`

<LearningViz type_id="BUBBLE_SORT" locale_override="en-IN"/>

### Algorithm

```text
BubbleSort(A, n)

1. For i = 0 to n-2:
2.     swapped = false
3.     For j = 0 to n-i-2:
4.         If A[j] > A[j+1]:
5.             Swap A[j], A[j+1]
6.             swapped = true
7.     If swapped == false:
8.         Break
```

### C Program

```c
#include <stdio.h>

int main() {
    int a[] = {5, 3, 8, 4, 2};
    int n = 5, temp;

    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;

        for (int j = 0; j < n - i - 1; j++) {
            if (a[j] > a[j + 1]) {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
                swapped = 1;
            }
        }

        if (!swapped)
            break;
    }

    for (int i = 0; i < n; i++)
        printf("%d ", a[i]);

    return 0;
}
```

### Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case (Optimized) | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

- Space Complexity: O(1)
- Stable: Yes
- In-Place: Yes
- Adaptive: Yes, with early termination.

**Important:** The standard unoptimized Bubble Sort has O(n²) best-case time complexity. The O(n) best case applies when an early-exit flag is used.

---

## 4. Selection Sort

Selection Sort repeatedly selects the smallest element from the unsorted portion and places it at the beginning of that portion.

### Working Principle

Array:

`[64, 25, 12, 22, 11]`

**Pass 1:**

Smallest element = 11.

Swap 11 with 64.

`[11, 25, 12, 22, 64]`

**Pass 2:**

Smallest element in remaining array = 12.

`[11, 12, 25, 22, 64]`

**Pass 3:**

Smallest element = 22.

`[11, 12, 22, 25, 64]`

**Pass 4:**

Array is sorted:

`[11, 12, 22, 25, 64]`

### Algorithm

```text
SelectionSort(A, n)

1. For i = 0 to n-2:
2.     min = i
3.     For j = i+1 to n-1:
4.         If A[j] < A[min]:
5.             min = j
6.     Swap A[i], A[min]
```

### C Program

```c
#include <stdio.h>

int main() {
    int a[] = {64, 25, 12, 22, 11};
    int n = 5, min, temp;

    for (int i = 0; i < n - 1; i++) {
        min = i;

        for (int j = i + 1; j < n; j++) {
            if (a[j] < a[min])
                min = j;
        }

        temp = a[i];
        a[i] = a[min];
        a[min] = temp;
    }

    for (int i = 0; i < n; i++)
        printf("%d ", a[i]);

    return 0;
}
```

### Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case | O(n²) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

- Space Complexity: O(1)
- Stable: No, in its standard implementation.
- In-Place: Yes.
- Adaptive: No.

**Important Exam Facts:**

- Selection Sort performs O(n²) comparisons in all cases.
- It performs at most n-1 swaps.
- It is generally not stable.
- It is useful when the number of swaps needs to be minimized.

---

## 5. Insertion Sort

Insertion Sort builds the sorted array one element at a time.

Each new element is inserted into its correct position within the already sorted portion.

It works similarly to arranging playing cards in your hand.

### Working Principle

Array:

`[5, 3, 4, 1, 2]`

Initially, 5 is considered sorted.

**Pass 1:** Insert 3 before 5.

`[3, 5, 4, 1, 2]`

**Pass 2:** Insert 4 between 3 and 5.

`[3, 4, 5, 1, 2]`

**Pass 3:** Insert 1 at the beginning.

`[1, 3, 4, 5, 2]`

**Pass 4:** Insert 2 after 1.

`[1, 2, 3, 4, 5]`

<LearningViz type_id="INSERTION_SORT" locale_override="en-IN"/>

### Algorithm

```text
InsertionSort(A, n)

1. For i = 1 to n-1:
2.     key = A[i]
3.     j = i-1
4.     While j >= 0 and A[j] > key:
5.         A[j+1] = A[j]
6.         j = j-1
7.     A[j+1] = key
```

### C Program

```c
#include <stdio.h>

int main() {
    int a[] = {5, 3, 4, 1, 2};
    int n = 5, key, j;

    for (int i = 1; i < n; i++) {
        key = a[i];
        j = i - 1;

        while (j >= 0 && a[j] > key) {
            a[j + 1] = a[j];
            j--;
        }

        a[j + 1] = key;
    }

    for (int i = 0; i < n; i++)
        printf("%d ", a[i]);

    return 0;
}
```

### Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case | O(n) |
| Average Case | O(n²) |
| Worst Case | O(n²) |

- Space Complexity: O(1)
- Stable: Yes.
- In-Place: Yes.
- Adaptive: Yes.

**Important:** Insertion Sort is efficient for small or nearly sorted datasets.

---

## 6. Shell Sort

Shell Sort is an improvement over Insertion Sort.

It compares elements that are separated by a particular gap and gradually reduces the gap until it becomes 1.

When the gap becomes 1, the algorithm performs a final Insertion Sort-like pass.

### Working Principle

Consider:

`[23, 12, 1, 8, 34, 54, 2, 3]`

Initially:

`n = 8`

Using Shell's original gap sequence:

`4, 2, 1`

**Gap = 4**

Elements separated by four positions are compared and arranged.

**Gap = 2**

Elements separated by two positions are compared and arranged.

**Gap = 1**

A final Insertion Sort pass is performed.

Final sorted array:

`[1, 2, 3, 8, 12, 23, 34, 54]`

### Algorithm

```text
ShellSort(A, n)

1. gap = n/2
2. While gap > 0:
3.     For i = gap to n-1:
4.         temp = A[i]
5.         j = i
6.         While j >= gap and A[j-gap] > temp:
7.             A[j] = A[j-gap]
8.             j = j-gap
9.         A[j] = temp
10.    gap = gap/2
```

### Complexity Analysis

Shell Sort complexity depends on the gap sequence.

For the original Shell gap sequence (repeatedly halving the gap):

| Case | Time Complexity |
|---|---|
| Best Case | Depends on gap sequence |
| Average Case | Depends on gap sequence |
| Worst Case | O(n²) |

- Space Complexity: O(1)
- Stable: No.
- In-Place: Yes.

**Important:** There is no single universal time complexity for Shell Sort. Its performance depends on the selected gap sequence.

---

## 7. Merge Sort

Merge Sort is a comparison-based sorting algorithm based on the Divide and Conquer technique.

It divides the array into smaller subarrays, sorts them recursively and merges the sorted subarrays.

### Working Principle

Consider:

`[38, 27, 43, 3, 9, 82, 10]`

**Step 1: Divide**

```text
[38, 27, 43, 3, 9, 82, 10]

        /             \
[38, 27, 43]       [3, 9, 82, 10]
```

**Step 2: Continue Dividing**

The subarrays are repeatedly divided until each subarray contains one element.

**Step 3: Merge**

Individual elements are combined in sorted order.

Final result:

`[3, 9, 10, 27, 38, 43, 82]`

<LearningViz type_id="MERGE_SORT" locale_override="en-IN"/>

### Algorithm

```text
MergeSort(A, low, high)

1. If low < high:
2.     mid = low + (high-low)/2
3.     MergeSort(A, low, mid)
4.     MergeSort(A, mid+1, high)
5.     Merge(A, low, mid, high)
```

### Merge Procedure

```text
Merge(A, low, mid, high)

1. Create temporary arrays for both halves.
2. Compare the first available elements.
3. Copy the smaller element into the output.
4. Repeat until one half becomes empty.
5. Copy all remaining elements.
```

### Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |

- Auxiliary Space: O(n) for the usual array implementation.
- Stable: Yes, if equal elements from the left half are selected first.
- In-Place: Generally No, for the standard array implementation.
- Adaptive: No, in its standard implementation.

**Important Exam Facts:**

- Merge Sort follows Divide and Conquer.
- Its time complexity is O(n log n) in all cases.
- It is stable.
- It generally requires O(n) auxiliary space for arrays.

---

## 8. Quick Sort

Quick Sort is a comparison-based sorting algorithm based on Divide and Conquer.

It selects an element called a Pivot and partitions the array so that:

- Elements smaller than the pivot are placed before it.
- Elements larger than the pivot are placed after it.

The two partitions are then sorted recursively.

### Working Principle

Array:

`[10, 80, 30, 90, 40, 50, 70]`

Suppose pivot = 70.

After partitioning:

`[10, 30, 40, 50, 70, 90, 80]`

The pivot reaches its correct final position.

The left and right portions are then sorted recursively.

Final array:

`[10, 30, 40, 50, 70, 80, 90]`

<LearningViz type_id="QUICKSORT" locale_override="en-IN"/>

### Algorithm

```text
QuickSort(A, low, high)

1. If low < high:
2.     p = Partition(A, low, high)
3.     QuickSort(A, low, p-1)
4.     QuickSort(A, p+1, high)
```

### Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n²) |

- Auxiliary Space: O(log n) on average for recursion stack; O(n) in the worst case.
- Stable: No, in its standard in-place implementation.
- In-Place: Generally Yes with respect to array storage.
- Adaptive: No, in its standard implementation.

### Why Does Worst-Case O(n²) Occur?

Worst-case performance may occur when the pivot repeatedly produces highly unbalanced partitions.

For example:

`[1, 2, 3, 4, 5]`

If the smallest element is repeatedly selected as the pivot, the partitions may contain:

- 0 elements on one side.
- n-1 elements on the other side.

The recurrence becomes:

`T(n) = T(n-1) + O(n)`

Therefore:

`T(n) = O(n²)`

**Important Exam Facts:**

- Quick Sort uses a pivot.
- It follows Divide and Conquer.
- Average-case complexity is O(n log n).
- Worst-case complexity is O(n²).
- It is generally not stable.
- Randomized pivot selection helps reduce the likelihood of consistently poor partitions.

---

## 9. Heap Sort

Heap Sort is a comparison-based sorting algorithm that uses a Binary Heap.

For ascending order, a Max Heap is generally used.

A Max Heap is a complete binary tree in which every parent node is greater than or equal to its children.

### Working Principle

Consider:

`[4, 10, 3, 5, 1]`

**Step 1: Build a Max Heap**

```text
        10
       /  \
      5    3
     / \
    4   1
```

Array representation:

`[10, 5, 3, 4, 1]`

**Step 2: Swap the Root with the Last Element**

`[1, 5, 3, 4, 10]`

The largest element 10 reaches its correct position.

**Step 3: Heapify the Remaining Elements**

The process is repeated until the array is sorted.

Final array:

`[1, 3, 4, 5, 10]`

### Algorithm

```text
HeapSort(A, n)

1. Build a Max Heap.
2. For i = n-1 down to 1:
3.     Swap A[0] and A[i].
4.     Reduce heap size by 1.
5.     Heapify the root.
```

### Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Build Heap | O(n) |
| Heapify | O(log n) |
| Extract Maximum | O(log n) |
| Heap Sort | O(n log n) |

- Best Case: O(n log n)
- Average Case: O(n log n)
- Worst Case: O(n log n)
- Auxiliary Space: O(1) for the standard iterative implementation.
- Stable: No.
- In-Place: Yes.

**Important:** Building a heap using bottom-up heap construction takes O(n), not O(n log n).

---

## 10. Radix Sort

Radix Sort is a non-comparison-based sorting algorithm.

It sorts elements by processing individual digits or characters, starting from either the least significant digit or the most significant digit.

The common LSD Radix Sort processes digits from right to left.

### Working Principle

Consider:

`[170, 45, 75, 90, 802, 24, 2, 66]`

**Pass 1: Sort by Unit Digit**

`[170, 90, 802, 2, 24, 45, 75, 66]`

**Pass 2: Sort by Tens Digit**

`[802, 2, 24, 45, 66, 170, 75, 90]`

**Pass 3: Sort by Hundreds Digit**

`[2, 24, 45, 66, 75, 90, 170, 802]`

Final sorted array:

`[2, 24, 45, 66, 75, 90, 170, 802]`

**Note:** Each digit-wise pass must use a stable sorting method, commonly Counting Sort.

### Complexity Analysis

Let:
- n = Number of elements.
- d = Maximum number of digits.
- b = Base or number of possible digit values.

Time Complexity:

`O(d × (n + b))`

For decimal numbers, b = 10.

- Space Complexity: O(n + b).
- Stable: Yes, when each digit pass uses a stable sorting algorithm.
- Comparison-Based: No.

**Important:** Radix Sort can be linear in n when d and b are treated as constants.

---

## 11. Counting Sort

Counting Sort is a non-comparison-based sorting algorithm that counts the frequency of each distinct key.

It is suitable when the range of integer keys is reasonably small.

### Working Principle

Input:

`[4, 2, 2, 8, 3, 3, 1]`

Frequency table:

| Element | Frequency |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 4 | 1 |
| 5 | 0 |
| 6 | 0 |
| 7 | 0 |
| 8 | 1 |

Sorted output:

`[1, 2, 2, 3, 3, 4, 8]`

### Complexity

Let:
- n = Number of elements.
- k = Range of keys.

Time Complexity:

`O(n + k)`

Space Complexity:

`O(n + k)` for the usual stable implementation.

- Stable: Yes, when implemented using cumulative counts and reverse placement.
- In-Place: No, in the standard stable implementation.
- Comparison-Based: No.

---

## 12. Bucket Sort

Bucket Sort distributes elements into different buckets, sorts individual buckets and combines them.

It is especially useful when data is uniformly distributed over a known range.

### Working Principle

1. Create multiple buckets.
2. Distribute elements into appropriate buckets.
3. Sort each bucket.
4. Concatenate all buckets.

### Complexity

- Average Case: O(n + k), under suitable distribution assumptions and bucket-sorting choices.
- Worst Case: O(n²) in a common implementation where all elements fall into one bucket and that bucket uses Insertion Sort.
- Space Complexity: O(n + k), depending on implementation.

**Important:** Bucket Sort performs well when data is distributed uniformly.

---

## 13. Comparison of Sorting Algorithms

| Algorithm | Best Case | Average Case | Worst Case | Stable | In-Place |
|---|---|---|---|---|---|
| Bubble Sort (Optimized) | O(n) | O(n²) | O(n²) | Yes | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | No | Yes |
| Insertion Sort | O(n) | O(n²) | O(n²) | Yes | Yes |
| Shell Sort* | Depends on gap sequence | Depends on gap sequence | Depends on gap sequence | No | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | Yes | No (standard array version) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | No | Generally Yes |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | No | Yes |
| Counting Sort | O(n + k) | O(n + k) | O(n + k) | Yes (standard stable version) | No |
| Radix Sort | O(d(n+b)) | O(d(n+b)) | O(d(n+b)) | Yes (stable digit passes) | No |
| Bucket Sort | O(n+k) expected | O(n+k) expected | O(n²) in a common implementation | Depends on bucket sorting | No |

*Shell Sort complexity depends on the selected gap sequence.

---

## 14. Lower Bound for Comparison-Based Sorting

A comparison-based sorting algorithm determines the order of elements using comparisons.

For n distinct elements, there are n! possible input permutations.

A comparison-based sorting algorithm can be represented using a Decision Tree.

Each internal node represents a comparison, and each leaf represents a possible sorted outcome.

A binary decision tree with height h has at most 2^h leaves.

To distinguish all n! possible permutations:

`2^h ≥ n!`

Taking logarithms:

`h ≥ log₂(n!)`

Using Stirling's approximation:

`log₂(n!) = Θ(n log n)`

Therefore, the worst-case lower bound for comparison-based sorting is:

`Ω(n log n)`

**Important Exam Fact:**

No comparison-based sorting algorithm can have a worst-case time complexity better than Ω(n log n).

**Exception:** Non-comparison sorting algorithms such as Counting Sort and Radix Sort can achieve linear or near-linear complexity under suitable assumptions.

---

## 15. Order Statistics

Order Statistics refers to finding an element based on its position in the sorted order of a collection.

For example:
- First smallest element.
- Second smallest element.
- Median.
- Largest element.

### Definition

The kth order statistic is the kth smallest element in a set.

### Example

Consider:

`A = [7, 2, 9, 4, 1, 6]`

Sorted array:

`[1, 2, 4, 6, 7, 9]`

Therefore:

| Order Statistic | Value |
|---|---:|
| 1st Smallest | 1 |
| 2nd Smallest | 2 |
| 3rd Smallest | 4 |
| 4th Smallest | 6 |
| 5th Smallest | 7 |
| 6th Smallest | 9 |

### Median

The Median is the middle element of a sorted dataset.

For an odd number of elements:

`Median = (n+1)/2 th smallest element`

For an even number of elements:

`Median = Average of the two middle elements`

Example:

`[2, 4, 6, 8, 10]`

Median = 6.

For:

`[2, 4, 6, 8]`

Median = (4 + 6) / 2 = 5.

---

## 16. Selection Algorithms

Selection Algorithms find the kth smallest or kth largest element without necessarily sorting the entire array.

### 16.1 Sorting-Based Method

1. Sort the array.
2. Select the kth element.

Time Complexity depends on the sorting algorithm.

Using Merge Sort:

`O(n log n)`

### 16.2 Quickselect Algorithm

Quickselect is based on the partitioning idea of Quick Sort.

It partitions the array around a pivot.

- If the pivot reaches position k, the required element is found.
- If the pivot position is greater than k, search the left partition.
- If the pivot position is smaller than k, search the right partition.

Only one partition is processed recursively or iteratively.

### Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n) |
| Average Case | O(n) |
| Worst Case | O(n²) |

Quickselect is generally faster than sorting the entire array when only one order statistic is required.

### 16.3 Median of Medians

Median of Medians is a selection algorithm that guarantees worst-case linear time.

Its worst-case time complexity is:

`O(n)`

It works by:
1. Dividing elements into groups, commonly groups of five.
2. Finding the median of each group.
3. Finding the median of those medians.
4. Using that value as a pivot.
5. Partitioning and continuing in the relevant partition.

**Important:** Median of Medians provides a guaranteed worst-case O(n) selection algorithm.

---

## 17. Sequential Search

Sequential Search, also known as Linear Search, checks elements one by one until the required element is found.

### Algorithm

```text
LinearSearch(A, n, key)

1. For i = 0 to n-1:
2.     If A[i] == key:
3.         Return i
4. Return -1
```

### Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(n) |
| Worst Case | O(n) |

- Space Complexity: O(1).
- Sorted data is not required.

---

## 18. Index Sequential Search

Index Sequential Search combines indexing with sequential searching.

The data is generally maintained in sorted blocks, and an index stores representative keys for those blocks.

### Working

1. Search the index.
2. Identify the appropriate block.
3. Perform sequential search inside that block.

### Example

Data blocks:

```text
Block 1: 10, 20, 30
Block 2: 40, 50, 60
Block 3: 70, 80, 90
```

Index:

| Index Key | Block |
|---:|---|
| 30 | Block 1 |
| 60 | Block 2 |
| 90 | Block 3 |

To search for 50:
- Search the index.
- Select Block 2.
- Search sequentially inside Block 2.
- Find 50.

**Important:** Index Sequential Search is useful for large sorted files organized into blocks.

---

## 19. Binary Search

Binary Search is an efficient searching algorithm that repeatedly divides a sorted array into two halves.

### Algorithm

```text
BinarySearch(A, low, high, key)

1. While low <= high:
2.     mid = low + (high-low)/2
3.     If A[mid] == key:
4.         Return mid
5.     Else if key < A[mid]:
6.         high = mid-1
7.     Else:
8.         low = mid+1
9. Return -1
```

### Example

Array:

`[10, 20, 30, 40, 50, 60, 70]`

Search key = 60.

First middle element = 40.

Since 60 > 40, search the right half.

New middle element = 60.

Element found.

### Complexity

- Best Case: O(1)
- Average Case: O(log n)
- Worst Case: O(log n)
- Iterative Auxiliary Space: O(1)
- Recursive Auxiliary Space: O(log n)

**Important:** Binary Search requires sorted data.

---

## 20. Comparison of Searching Algorithms

| Searching Method | Sorted Data Required? | Average Time | Worst Time |
|---|---|---|---|
| Sequential Search | No | O(n) | O(n) |
| Index Sequential Search | Generally Yes | Depends on index and block size | Can be O(n) |
| Binary Search | Yes | O(log n) | O(log n) |

---

## 21. Practical Considerations for Internal Sorting

When selecting an internal sorting algorithm, consider the following factors:

### 1. Input Size

For small datasets, Insertion Sort can be efficient due to low overhead.

### 2. Initial Order of Data

For nearly sorted data, Insertion Sort performs well.

### 3. Memory Availability

If auxiliary memory is limited, Heap Sort is a suitable choice.

### 4. Stability Requirement

If equal-key records must retain their relative order, use a stable sorting algorithm such as Merge Sort or Insertion Sort.

### 5. Worst-Case Guarantee

Heap Sort and Merge Sort guarantee O(n log n) worst-case time complexity.

### 6. Average-Case Performance

Quick Sort commonly performs very well in practice due to good cache behaviour and low constant factors, although its worst case is O(n²).

### 7. Data Distribution

Counting Sort, Radix Sort and Bucket Sort can be useful when the key range or data distribution is suitable.

---

## 22. Important Formulas for BPSC TRE 4.0

| Concept | Formula / Complexity |
|---|---|
| Bubble Sort | O(n²) average and worst |
| Selection Sort | O(n²) |
| Insertion Sort | O(n²) average and worst |
| Merge Sort | O(n log n) |
| Quick Sort | O(n log n) average, O(n²) worst |
| Heap Sort | O(n log n) |
| Counting Sort | O(n + k) |
| Radix Sort | O(d(n + b)) |
| Bucket Sort | O(n + k) expected under suitable assumptions |
| Binary Search | O(log n) |
| Linear Search | O(n) |
| Comparison Sorting Lower Bound | Ω(n log n) |
| Quickselect | O(n) average, O(n²) worst |
| Median of Medians | O(n) worst case |
| Median for Odd n | (n+1)/2 th smallest element |
| Load of a Merge Sort Level | O(n) |
| Number of Merge Sort Levels | O(log n) |

---

## 23. Most Important Facts for Competitive Exams

1. Sorting arranges elements in a particular order.
2. Internal Sorting takes place when data fits in main memory.
3. External Sorting is used when data does not fit in main memory.
4. Stability preserves the relative order of equal-key elements.
5. Insertion Sort is stable and adaptive.
6. Selection Sort performs O(n²) comparisons in all cases.
7. Bubble Sort is stable in its standard adjacent-swap implementation.
8. Optimized Bubble Sort has O(n) best-case complexity.
9. Merge Sort follows Divide and Conquer.
10. Merge Sort has O(n log n) time complexity in all cases.
11. Quick Sort uses a pivot.
12. Quick Sort has O(n²) worst-case complexity.
13. Heap Sort uses a Binary Heap.
14. Building a heap takes O(n) time.
15. Heap Sort is not stable in its standard implementation.
16. Shell Sort is an improvement over Insertion Sort.
17. Shell Sort complexity depends on the gap sequence.
18. Radix Sort is a non-comparison-based sorting algorithm.
19. Counting Sort uses frequency counts.
20. Bucket Sort is effective for suitably distributed data.
21. The lower bound of comparison-based sorting is Ω(n log n).
22. Order Statistics identifies elements by their sorted position.
23. The median is the middle value in sorted order.
24. Quickselect finds the kth smallest element.
25. Median of Medians guarantees O(n) worst-case selection time.
26. Binary Search requires sorted data.
27. Linear Search works on sorted and unsorted data.
28. Index Sequential Search uses an index and block-level sequential search.
29. Merge Sort generally requires O(n) auxiliary memory for arrays.
30. Heap Sort provides O(n log n) worst-case time with O(1) auxiliary space in its standard iterative implementation.

---

## 24. Quick Revision Table

| Topic | Key Point |
|---|---|
| Sorting | Arranging elements |
| Internal Sorting | Data fits in RAM |
| External Sorting | Uses secondary storage |
| Stable Sorting | Preserves equal-key order |
| In-Place Sorting | Uses O(1) auxiliary space |
| Bubble Sort | Adjacent comparisons and swaps |
| Selection Sort | Selects minimum element |
| Insertion Sort | Inserts element into sorted portion |
| Shell Sort | Uses decreasing gaps |
| Merge Sort | Divide, sort and merge |
| Quick Sort | Pivot-based partitioning |
| Heap Sort | Uses Binary Heap |
| Radix Sort | Digit-wise sorting |
| Counting Sort | Frequency-based sorting |
| Bucket Sort | Distributes elements into buckets |
| Order Statistics | kth smallest or largest |
| Quickselect | Partition-based selection |
| Median of Medians | Worst-case O(n) selection |
| Linear Search | Sequential checking |
| Binary Search | Repeatedly divides sorted data |
| Comparison Sorting Bound | Ω(n log n) |

---

**The Dheeraj Academy | Learn • Practice • Achieve**
