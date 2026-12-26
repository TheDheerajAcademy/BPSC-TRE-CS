**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter-3: Divide and Conquer

## 1. Introduction to Divide and Conquer

**Divide and Conquer** is an important algorithm design technique in which a large problem is divided into smaller subproblems of the same type. These subproblems are solved recursively, and their solutions are combined to obtain the final solution.

It follows three major steps:

1. **Divide:** Divide the original problem into smaller subproblems.
2. **Conquer:** Solve the smaller subproblems recursively.
3. **Combine:** Combine the solutions of subproblems to get the final answer.

### Example

Suppose we want to sort the following array:

`[8, 3, 6, 2, 7, 1, 5, 4]`

- Divide: Split the array into smaller halves.
- Conquer: Sort each half separately.
- Combine: Merge the sorted halves.

Final sorted array:

`[1, 2, 3, 4, 5, 6, 7, 8]`

### General Structure

```text
DivideAndConquer(problem):
    if problem is small:
        return direct_solution(problem)

    divide problem into subproblems

    solve each subproblem recursively

    combine the solutions

    return final solution
```

## 2. Characteristics of Divide and Conquer

- It divides a problem into smaller subproblems.
- It generally uses recursion.
- Subproblems are usually independent of each other.
- It combines the results of subproblems.
- A base case is required to stop recursion.
- It can improve efficiency for many large problems.

## 3. Recursion and Base Case

**Recursion:** A programming technique in which a function calls itself to solve smaller instances of a problem.

**Base Case:** The condition that stops recursive calls.

Example: In Binary Search, when the search interval contains only one element, the algorithm checks that element and stops.

Without a proper base case, recursion may continue indefinitely and cause stack overflow.

## 4. Recurrence Relation

A recurrence relation expresses the running time of a recursive algorithm in terms of the running time on smaller inputs.

### General recurrence

For many divide-and-conquer algorithms:

\[
T(n)=aT(n/b)+f(n)
\]

Where:

- \(T(n)\) = Time complexity for input size \(n\).
- \(a\) = Number of subproblems.
- \(n/b\) = Size of each subproblem.
- \(b\) = Factor by which the problem size is reduced.
- \(f(n)\) = Time required for dividing and combining.

### Examples

| Algorithm | Recurrence Relation | Time Complexity |
|---|---|---|
| Binary Search | \(T(n)=T(n/2)+O(1)\) | \(O(\log n)\) |
| Merge Sort | \(T(n)=2T(n/2)+O(n)\) | \(O(n\log n)\) |
| Quick Sort (Best/Average) | \(T(n)=2T(n/2)+O(n)\) | \(O(n\log n)\) |
| Conventional D&C Matrix Multiplication | \(T(n)=8T(n/2)+O(n^2)\) | \(O(n^3)\) |
| Strassen's Matrix Multiplication | \(T(n)=7T(n/2)+O(n^2)\) | \(O(n^{2.807})\) |

## 5. Methods for Solving Recurrence Relations

Three commonly used methods are:

1. Substitution Method
2. Recursion Tree Method
3. Master Theorem

### 5.1 Substitution Method

In this method, we guess the time complexity and prove it using mathematical induction.

Example:

\[
T(n)=2T(n/2)+n
\]

The expected solution is:

\[
T(n)=O(n\log n)
\]

The result can be verified by substituting the assumed upper bound into the recurrence and proving the bound inductively.

### 5.2 Recursion Tree Method

In this method, a recursive algorithm is represented as a tree. The cost at each level is calculated, and the costs of all levels are added.

Example:

\[
T(n)=2T(n/2)+n
\]

| Level | Number of Subproblems | Work per Subproblem | Total Work |
|---|---:|---:|---:|
| 0 | 1 | \(n\) | \(n\) |
| 1 | 2 | \(n/2\) | \(n\) |
| 2 | 4 | \(n/4\) | \(n\) |
| 3 | 8 | \(n/8\) | \(n\) |
| ... | ... | ... | ... |
| \(\log_2 n\) | \(n\) | 1 | \(n\) |

Number of levels:

\[
\log_2 n+1
\]

Total work:

\[
T(n)=n\log_2 n+n
\]

Therefore:

\[
\boxed{T(n)=O(n\log n)}
\]

### 5.3 Master Theorem

Master Theorem is used to solve recurrence relations of the form:

\[
T(n)=aT(n/b)+f(n)
\]

Where:

- \(a\geq 1\)
- \(b>1\)
- \(f(n)\) represents the non-recursive work.

First calculate:

\[
p=\log_b a
\]

Then compare \(f(n)\) with \(n^p\).

#### Three Cases of Master Theorem

| Case | Condition | Time Complexity |
|---|---|---|
| Case 1 | \(f(n)=O(n^{p-\epsilon})\), where \(\epsilon>0\) | \(\Theta(n^p)\) |
| Case 2 | \(f(n)=\Theta(n^p\log^k n)\), where \(k\geq0\) | \(\Theta(n^p\log^{k+1}n)\) |
| Case 3 | \(f(n)=\Omega(n^{p+\epsilon})\), with regularity condition | \(\Theta(f(n))\) |

**Regularity condition for Case 3:**

\[
af(n/b)\leq cf(n)
\]

For some constant \(c<1\), for sufficiently large \(n\).

#### Example 1: Case 1

\[
T(n)=2T(n/2)+1
\]

Here:

- \(a=2\)
- \(b=2\)
- \(f(n)=1\)

\[
p=\log_2 2=1
\]

Since \(f(n)=O(n^{1-\epsilon})\), Case 1 applies.

\[
\boxed{T(n)=\Theta(n)}
\]

#### Example 2: Case 2

\[
T(n)=2T(n/2)+n
\]

Here:

- \(a=2\)
- \(b=2\)
- \(f(n)=n\)

\[
p=\log_2 2=1
\]

Since \(f(n)=\Theta(n)\), Case 2 applies with \(k=0\).

\[
\boxed{T(n)=\Theta(n\log n)}
\]

#### Example 3: Case 3

\[
T(n)=2T(n/2)+n^2
\]

Here:

- \(a=2\)
- \(b=2\)
- \(f(n)=n^2\)

\[
p=\log_2 2=1
\]

Since \(n^2\) grows polynomially faster than \(n\), Case 3 applies.

\[
\boxed{T(n)=\Theta(n^2)}
\]

#### Important Note

The basic Master Theorem does not directly apply to every recurrence. For example:

\[
T(n)=T(n-1)+n
\]

This recurrence is not in the standard form \(aT(n/b)+f(n)\).

## 6. Binary Search Using Divide and Conquer

**Binary Search** is a searching algorithm that repeatedly divides a sorted array into two halves to find a target element.

**Important:** Binary Search requires sorted data.

### Working

1. Find the middle element.
2. Compare the target with the middle element.
3. If equal, return its position.
4. If the target is smaller, search the left half.
5. If the target is greater, search the right half.
6. Repeat until the element is found or the search interval becomes empty.

### Example

Array:

`[10, 20, 30, 40, 50, 60, 70]`

Search element: `60`

| Step | Low | High | Mid | Middle Element | Decision |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 40 | Search right half |
| 2 | 4 | 6 | 5 | 60 | Element found |

### Pseudocode

```text
BinarySearch(A, low, high, key):

    if low > high:
        return -1

    mid = low + (high - low) / 2

    if A[mid] == key:
        return mid

    else if key < A[mid]:
        return BinarySearch(A, low, mid - 1, key)

    else:
        return BinarySearch(A, mid + 1, high, key)
```

### Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case | \(O(1)\) |
| Average Case | \(O(\log n)\) |
| Worst Case | \(O(\log n)\) |

- Recursive auxiliary space: \(O(\log n)\).
- Iterative auxiliary space: \(O(1)\).

**Recurrence Relation:**

\[
T(n)=T(n/2)+O(1)
\]

\[
\boxed{T(n)=O(\log n)}
\]

## 7. Merge Sort Using Divide and Conquer

**Merge Sort** is a stable comparison-based sorting algorithm that divides an array into two halves, sorts them recursively, and merges the sorted halves.

### Working

1. Divide the array into two halves.
2. Recursively sort both halves.
3. Merge the two sorted halves.
4. Continue until the complete array is sorted.

### Example

Original array:

`[8, 3, 6, 2]`

**Divide:**

```text
          [8, 3, 6, 2]
             /    \
          [8, 3]  [6, 2]
          /  \     /  \
         [8] [3]  [6] [2]
```

**Merge:**

```text
         [3, 8]    [2, 6]
              \    /
            [2, 3, 6, 8]
```

### Pseudocode

```text
MergeSort(A):

    if length(A) <= 1:
        return A

    divide A into left and right

    MergeSort(left)
    MergeSort(right)

    Merge(left, right)
```

### Complexity Analysis

| Case | Time Complexity |
|---|---|
| Best Case | \(O(n\log n)\) |
| Average Case | \(O(n\log n)\) |
| Worst Case | \(O(n\log n)\) |

- Auxiliary Space: \(O(n)\) for the usual array implementation.
- Stable: Yes.
- In-place: No, in the usual array implementation.

**Recurrence Relation:**

\[
T(n)=2T(n/2)+O(n)
\]

Using Master Theorem:

\[
\boxed{T(n)=O(n\log n)}
\]

## 8. Quick Sort Using Divide and Conquer

**Quick Sort** is a comparison-based sorting algorithm that selects a pivot element and partitions the array into smaller and larger elements.

### Working

1. Select a pivot element.
2. Partition the array around the pivot.
3. Place elements smaller than or equal to the pivot on one side and larger elements on the other side, according to the partition scheme.
4. Recursively sort the two partitions.

### Example

Array:

`[7, 2, 9, 4, 5]`

Choose pivot = `5`.

After partitioning, one possible arrangement is:

`[2, 4, 5, 9, 7]`

Now recursively sort the left and right partitions.

Final array:

`[2, 4, 5, 7, 9]`

### Pseudocode

```text
QuickSort(A, low, high):

    if low < high:

        pivotIndex = Partition(A, low, high)

        QuickSort(A, low, pivotIndex - 1)

        QuickSort(A, pivotIndex + 1, high)
```

### Complexity Analysis

| Case | Partition Situation | Time Complexity |
|---|---|---|
| Best Case | Nearly equal partitions | \(O(n\log n)\) |
| Average Case | Reasonably balanced partitions | \(O(n\log n)\) |
| Worst Case | Highly unbalanced partitions | \(O(n^2)\) |

- Usually in-place apart from recursion stack.
- Usually not stable.
- Auxiliary stack space: \(O(\log n)\) on average and \(O(n)\) in the worst case for recursive implementations.

**Best/Average Recurrence:**

\[
T(n)=2T(n/2)+O(n)
\]

\[
\boxed{T(n)=O(n\log n)}
\]

**Worst-Case Recurrence:**

\[
T(n)=T(n-1)+O(n)
\]

\[
\boxed{T(n)=O(n^2)}
\]

## 9. Matrix Multiplication Using Divide and Conquer

Matrix multiplication is an operation in which two compatible matrices are multiplied to produce a resultant matrix.

If matrix A has dimensions \(m\times n\) and matrix B has dimensions \(n\times p\), then the resultant matrix has dimensions:

\[
m\times p
\]

### Conventional Matrix Multiplication

For two \(n\times n\) matrices:

\[
C[i][j]=\sum_{k=1}^{n}A[i][k]\times B[k][j]
\]

Each element of the resultant matrix requires \(O(n)\) operations. Since there are \(n^2\) elements:

\[
\boxed{T(n)=O(n^3)}
\]

### Divide-and-Conquer Matrix Multiplication

Divide both matrices into four equal-sized submatrices:

\[
A=
\begin{bmatrix}
A_{11}&A_{12}\\
A_{21}&A_{22}
\end{bmatrix}
\]

\[
B=
\begin{bmatrix}
B_{11}&B_{12}\\
B_{21}&B_{22}
\end{bmatrix}
\]

The resultant matrix is:

\[
C=
\begin{bmatrix}
C_{11}&C_{12}\\
C_{21}&C_{22}
\end{bmatrix}
\]

Where:

\[
C_{11}=A_{11}B_{11}+A_{12}B_{21}
\]

\[
C_{12}=A_{11}B_{12}+A_{12}B_{22}
\]

\[
C_{21}=A_{21}B_{11}+A_{22}B_{21}
\]

\[
C_{22}=A_{21}B_{12}+A_{22}B_{22}
\]

This method performs 8 recursive matrix multiplications of size \(n/2\), along with \(O(n^2)\) addition work.

**Recurrence Relation:**

\[
T(n)=8T(n/2)+O(n^2)
\]

Using Master Theorem:

\[
p=\log_2 8=3
\]

Therefore:

\[
\boxed{T(n)=O(n^3)}
\]

### Strassen's Matrix Multiplication

**Strassen's Algorithm** is an improved divide-and-conquer matrix multiplication algorithm introduced by Volker Strassen in 1969.

It reduces the number of recursive multiplications from 8 to 7.

It uses 7 multiplication operations and additional matrix additions and subtractions.

**Recurrence Relation:**

\[
T(n)=7T(n/2)+O(n^2)
\]

Using Master Theorem:

\[
p=\log_2 7
\]

\[
\boxed{T(n)=O(n^{\log_2 7})}
\]

\[
\boxed{T(n)\approx O(n^{2.8074})}
\]

### Comparison

| Method | Recursive Multiplications | Time Complexity |
|---|---:|---|
| Conventional | Not recursive | \(O(n^3)\) |
| Standard Divide and Conquer | 8 | \(O(n^3)\) |
| Strassen's Algorithm | 7 | \(O(n^{2.8074})\) |

**Important Exam Fact:** Strassen's algorithm is asymptotically faster than conventional matrix multiplication.

Practical implementations may use conventional multiplication for smaller matrices because Strassen's method has additional overhead and numerical considerations.

## 10. Convex Hull Using Divide and Conquer

### What is Convex Hull?

A **Convex Hull** is the smallest convex polygon that contains all the given points in a two-dimensional plane.

It can be imagined as a rubber band stretched around a set of points. The boundary formed by the rubber band represents the convex hull.

### Example

Consider a set of points scattered on a plane. The points lying on the outer boundary form the convex hull. Points strictly inside the boundary are not hull vertices.

<Note: The convex hull is a geometric boundary; not every given point must be part of it.>

### Divide-and-Conquer Approach

The algorithm follows these steps:

1. Sort all points according to their x-coordinates.
2. Divide the points into left and right halves.
3. Recursively calculate the convex hull of each half.
4. Merge the two convex hulls using upper and lower common tangents.
5. Remove internal points that do not belong to the merged boundary.

### Complexity

Sorting the points requires:

\[
O(n\log n)
\]

The recursive division and merging can be performed within the same overall asymptotic bound for the standard divide-and-conquer convex hull algorithm.

\[
\boxed{T(n)=O(n\log n)}
\]

**Important:** Convex Hull is a fundamental problem in computational geometry.

### Applications of Convex Hull

- Computer graphics
- Image processing
- Pattern recognition
- Geographic information systems
- Collision detection
- Robotics

## 11. Other Applications of Divide and Conquer

| Problem | Divide-and-Conquer Idea |
|---|---|
| Binary Search | Repeatedly divide the search interval into halves |
| Merge Sort | Divide the array and merge sorted parts |
| Quick Sort | Partition around a pivot and recursively sort |
| Matrix Multiplication | Divide matrices into smaller submatrices |
| Convex Hull | Divide points into subsets and merge hulls |
| Closest Pair of Points | Divide points into two halves and compare across the dividing line |

## 12. Advantages of Divide and Conquer

1. Breaks complex problems into smaller and manageable parts.
2. Often improves algorithm efficiency.
3. Supports recursive problem-solving.
4. Can be suitable for parallel processing when subproblems are independent.
5. Provides a structured approach to algorithm design.

## 13. Disadvantages of Divide and Conquer

1. Recursive calls require additional stack memory.
2. Combining subproblem solutions may be expensive.
3. Recursion can introduce function-call overhead.
4. It may be inefficient when subproblems overlap heavily.
5. Designing the correct recurrence and merge procedure can be difficult.

**Note:** Dynamic Programming is often preferred when subproblems overlap and their results can be reused.

## 14. Divide and Conquer vs Dynamic Programming

| Basis | Divide and Conquer | Dynamic Programming |
|---|---|---|
| Approach | Divides into smaller subproblems | Solves and stores subproblem results |
| Subproblems | Often independent | Often overlapping |
| Storage | Usually does not store all results | Stores results using memoization or tabulation |
| Repeated Computation | May occur if subproblems overlap | Avoided by reusing stored results |
| Techniques | Recursion | Memoization and Tabulation |
| Examples | Merge Sort, Binary Search | Fibonacci, 0/1 Knapsack |

## 15. Important Complexity Formulas

| Recurrence | Time Complexity |
|---|---|
| \(T(n)=T(n/2)+1\) | \(O(\log n)\) |
| \(T(n)=T(n/2)+n\) | \(O(n)\) |
| \(T(n)=2T(n/2)+1\) | \(O(n)\) |
| \(T(n)=2T(n/2)+n\) | \(O(n\log n)\) |
| \(T(n)=4T(n/2)+n\) | \(O(n^2)\) |
| \(T(n)=8T(n/2)+n^2\) | \(O(n^3)\) |
| \(T(n)=7T(n/2)+n^2\) | \(O(n^{2.8074})\) |

## 16. Important Exam Facts

1. Divide and Conquer follows Divide, Conquer and Combine.
2. Binary Search is a classic Divide-and-Conquer algorithm.
3. Binary Search requires a sorted array.
4. Binary Search has worst-case time complexity \(O(\log n)\).
5. Merge Sort has \(O(n\log n)\) time complexity in all three cases.
6. Quick Sort has worst-case time complexity \(O(n^2)\).
7. Quick Sort's worst case occurs with highly unbalanced partitions.
8. Merge Sort is stable in its standard implementation.
9. Quick Sort is generally not stable.
10. Standard recursive matrix multiplication using 8 subproblems takes \(O(n^3)\).
11. Strassen's algorithm uses 7 recursive multiplications.
12. Strassen's time complexity is \(O(n^{2.8074})\).
13. Convex Hull is a computational geometry problem.
14. Standard divide-and-conquer Convex Hull algorithms achieve \(O(n\log n)\).
15. Master Theorem is used for specific recurrence forms.
16. Recursion Tree Method represents recursive calls in a tree structure.
17. A base case terminates recursive calls.
18. Divide and Conquer is useful for parallel computation when subproblems are independent.

## 17. Quick Revision

| Topic | Key Point |
|---|---|
| Divide and Conquer | Divide, Conquer, Combine |
| Recursion | Function calls itself |
| Base Case | Stops recursion |
| Recurrence Relation | Represents recursive running time |
| Master Theorem | Solves standard divide-and-conquer recurrences |
| Binary Search | \(O(\log n)\) |
| Merge Sort | \(O(n\log n)\) |
| Quick Sort | Average \(O(n\log n)\), Worst \(O(n^2)\) |
| Standard D&C Matrix Multiplication | \(O(n^3)\) |
| Strassen's Algorithm | \(O(n^{2.8074})\) |
| Convex Hull | Smallest convex polygon containing all points |
| Convex Hull D&C | \(O(n\log n)\) |

---

**The Dheeraj Academy – Making Complex Concepts Simple.**
