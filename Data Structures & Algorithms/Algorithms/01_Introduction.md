**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter 1: Introduction

## 1. Introduction to Algorithms

An **Algorithm** is a finite sequence of well-defined instructions used to solve a particular problem or perform a specific task.

An algorithm takes input, processes it and produces the required output.

### Example: Algorithm to Add Two Numbers

**Input:** Two numbers A and B.

**Output:** Sum of A and B.

```text
Algorithm: Add_Two_Numbers

1. Start
2. Read A and B
3. Sum = A + B
4. Print Sum
5. Stop
```

If A = 10 and B = 20:

`Sum = 10 + 20 = 30`

### Characteristics of an Algorithm

A good algorithm generally has the following characteristics:

| Characteristic | Description |
|---|---|
| Input | An algorithm may accept zero or more inputs. |
| Output | It must produce at least one output. |
| Definiteness | Every instruction must be clear and unambiguous. |
| Finiteness | It must terminate after a finite number of steps. |
| Effectiveness | Each operation must be basic and executable in finite time. |
| Correctness | It must produce the correct result for valid inputs. |
| Generality | It should solve all valid instances of the intended problem. |

**Important Exam Facts:**
- An algorithm must terminate after a finite number of steps.
- Definiteness means instructions must be unambiguous.
- Effectiveness means each operation must be executable.
- An algorithm can have zero or more inputs.
- An algorithm must produce at least one output.

---

## 2. Algorithm vs Program

An algorithm is a logical step-by-step solution to a problem, whereas a program is the implementation of that solution using a programming language.

| Basis | Algorithm | Program |
|---|---|---|
| Meaning | Step-by-step problem-solving procedure | Implementation of an algorithm |
| Language | Language-independent | Written in a programming language |
| Representation | Pseudocode, flowchart or plain language | Source code |
| Execution | Not directly executable | Executed by a computer |
| Dependency | Independent of programming language | Depends on programming language and environment |
| Purpose | Describes the solution | Performs the solution |

---

## 3. Algorithm Analysis

Algorithm Analysis is the process of evaluating an algorithm to determine how efficiently it uses computational resources.

It mainly focuses on:

1. Time Complexity
2. Space Complexity

The main objective is to select an efficient algorithm for solving a particular problem.

### Why Do We Analyse Algorithms?

- To compare different algorithms.
- To estimate execution time.
- To measure memory requirements.
- To understand performance for large inputs.
- To select an efficient solution.
- To identify performance bottlenecks.

**Example:**

Suppose two algorithms solve the same problem:

- Algorithm A takes approximately n operations.
- Algorithm B takes approximately n² operations.

For large input sizes, Algorithm A generally performs better.

---

## 4. Analysing Algorithms

Algorithm analysis can be performed using two major approaches.

### 4.1 A Priori Analysis

A Priori Analysis is the theoretical analysis of an algorithm performed before its actual execution.

It estimates the efficiency of an algorithm by studying its instructions and mathematical behaviour.

**Characteristics:**
- Performed before implementation or execution.
- Independent of machine hardware.
- Independent of programming language.
- Uses mathematical calculations.
- Generally expressed using asymptotic notations.

### 4.2 A Posteriori Analysis

A Posteriori Analysis is the practical analysis of an algorithm performed after implementation and execution.

It measures actual performance using a computer.

**Characteristics:**
- Performed after implementation.
- Depends on hardware and software.
- Depends on programming language and compiler.
- Uses actual execution time and memory consumption.
- Results may vary across different systems.

### Difference Between A Priori and A Posteriori Analysis

| Basis | A Priori Analysis | A Posteriori Analysis |
|---|---|---|
| Meaning | Theoretical analysis | Experimental analysis |
| Time | Before execution | After execution |
| Method | Mathematical calculation | Practical measurement |
| Hardware Dependency | No | Yes |
| Language Dependency | No | Generally yes |
| Result | Estimated performance | Actual measured performance |

**Important:** A Priori analysis is theoretical, whereas A Posteriori analysis is experimental.

---

## 5. Efficiency of an Algorithm

Algorithm Efficiency refers to the amount of computational resources required by an algorithm to solve a problem.

The two major resources are:

1. Time
2. Space

### Types of Algorithm Efficiency

**1. Time Efficiency**

It measures how much time or how many computational operations an algorithm requires.

**2. Space Efficiency**

It measures how much memory an algorithm requires during execution.

An efficient algorithm generally tries to minimize both time and space requirements, although a trade-off may exist.

---

## 6. Time Complexity

Time Complexity is the amount of time an algorithm takes as a function of the input size.

In theoretical analysis, it is generally measured by counting the number of basic operations rather than measuring actual clock time.

It is represented using asymptotic notations such as:

- Big-O
- Big-Omega
- Big-Theta

### Example 1: Constant Time

```c
int a = 10;
printf("%d", a);
```

The number of operations does not depend on the input size.

**Time Complexity: O(1)**

### Example 2: Linear Time

```c
for (int i = 0; i < n; i++) {
    printf("%d", i);
}
```

The loop executes n times.

**Time Complexity: O(n)**

### Example 3: Quadratic Time

```c
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        printf("%d %d", i, j);
    }
}
```

The outer loop executes n times, and the inner loop executes n times for every outer iteration.

Total operations:

`n × n = n²`

**Time Complexity: O(n²)**

### Example 4: Logarithmic Time

```c
while (n > 1) {
    n = n / 2;
}
```

The value of n is divided by 2 in each iteration.

**Time Complexity: O(log n)**

### Example 5: Nested Loops with Different Limits

```c
for (int i = 0; i < n; i++) {
    for (int j = 0; j < i; j++) {
        printf("*");
    }
}
```

Total operations:

`0 + 1 + 2 + ... + (n-1)`

Using the arithmetic series formula:

`n(n-1)/2`

Therefore:

**Time Complexity: O(n²)**

---

## 7. Space Complexity

Space Complexity is the total amount of memory required by an algorithm as a function of input size.

It includes memory used for:

1. Input storage.
2. Variables and data structures.
3. Auxiliary memory.
4. Function calls and recursion stack.

### Components of Space Complexity

**1. Fixed Part**

The memory required for components that do not depend on input size.

Examples:
- Constants
- Fixed-size variables
- Program instructions
- Fixed-size data structures

**2. Variable Part**

The memory requirement that depends on input size.

Examples:
- Dynamic arrays
- Recursion stack
- Dynamic memory allocation
- Variable-sized data structures

### Example 1: O(1) Space Complexity

```c
int sum(int a, int b) {
    int result = a + b;
    return result;
}
```

Only a fixed number of variables are used.

**Auxiliary Space: O(1)**

### Example 2: O(n) Space Complexity

```c
int arr[n];

for (int i = 0; i < n; i++) {
    arr[i] = i;
}
```

The array requires memory proportional to n.

**Space Complexity: O(n)**

### Example 3: Recursive Function

```c
int factorial(int n) {
    if (n <= 1)
        return 1;

    return n * factorial(n - 1);
}
```

Each recursive call creates a stack frame.

For input n, the maximum recursion depth is proportional to n.

**Auxiliary Space: O(n)**

### Time Complexity vs Space Complexity

| Basis | Time Complexity | Space Complexity |
|---|---|---|
| Meaning | Measures computational time growth | Measures memory growth |
| Focus | Number of operations | Memory requirement |
| Unit | Operation count (theoretical) | Memory units or asymptotic growth |
| Objective | Reduce execution work | Reduce memory usage |

**Important:** Auxiliary Space refers to the extra memory used by an algorithm, excluding the memory occupied by the input itself.

---

## 8. Best Case, Average Case and Worst Case Analysis

The performance of an algorithm may depend on the nature and arrangement of input data.

There are three common cases of algorithm analysis.

### 8.1 Best Case

The minimum number of operations required for any input of a given size.

**Example: Linear Search**

If the search element is at the first position, only one comparison is required.

Best-case complexity:

`O(1)`

### 8.2 Average Case

The expected number of operations over inputs of a given size, based on an assumed input distribution.

**Example: Linear Search**

For a successful search in an array of n elements, assuming the key is equally likely to be at any position:

Average comparisons:

`(n + 1) / 2`

Average-case complexity:

`O(n)`

### 8.3 Worst Case

The maximum number of operations required for any input of a given size.

**Example: Linear Search**

If the element is at the last position or is not present, n comparisons may be required.

Worst-case complexity:

`O(n)`

### Comparison

| Case | Meaning | Linear Search |
|---|---|---|
| Best Case | Minimum operations | O(1) |
| Average Case | Expected operations | O(n) |
| Worst Case | Maximum operations | O(n) |

**Important Exam Facts:**
- Best case represents the minimum work.
- Average case represents expected work under an input distribution.
- Worst case represents the maximum work.
- Worst-case analysis is commonly used because it provides an upper bound on performance.

---

## 9. Asymptotic Notations

Asymptotic Notations are mathematical tools used to describe the growth rate of an algorithm's time or space requirement as input size increases.

They help compare algorithms without depending on:
- Hardware.
- Programming language.
- Compiler.
- Exact execution time.

The three major asymptotic notations are:

1. Big-O Notation: O
2. Big-Omega Notation: Ω
3. Big-Theta Notation: Θ

### 9.1 Big-O Notation – Upper Bound

Big-O notation represents an asymptotic upper bound on the growth of a function.

It is commonly used to express the worst-case growth of an algorithm.

**Formal Definition:**

A function f(n) belongs to O(g(n)) if there exist positive constants c and n₀ such that:

`0 ≤ f(n) ≤ c × g(n)` for all `n ≥ n₀`.

**Example:**

`f(n) = 3n² + 5n + 2`

For sufficiently large n, the n² term dominates.

Therefore:

`f(n) = O(n²)`

### 9.2 Big-Omega Notation – Lower Bound

Big-Omega notation represents an asymptotic lower bound on the growth of a function.

**Formal Definition:**

A function f(n) belongs to Ω(g(n)) if there exist positive constants c and n₀ such that:

`0 ≤ c × g(n) ≤ f(n)` for all `n ≥ n₀`.

**Example:**

`f(n) = 3n² + 5n + 2`

Therefore:

`f(n) = Ω(n²)`

### 9.3 Big-Theta Notation – Tight Bound

Big-Theta notation represents an asymptotically tight bound.

It means that a function is bounded both above and below by constant multiples of another function.

**Formal Definition:**

A function f(n) belongs to Θ(g(n)) if there exist positive constants c₁, c₂ and n₀ such that:

`0 ≤ c₁ × g(n) ≤ f(n) ≤ c₂ × g(n)` for all `n ≥ n₀`.

**Example:**

`f(n) = 3n² + 5n + 2`

Therefore:

`f(n) = Θ(n²)`

### Comparison of Asymptotic Notations

| Notation | Meaning | Bound |
|---|---|---|
| Big-O (O) | Upper Bound | Asymptotic upper bound |
| Big-Omega (Ω) | Lower Bound | Asymptotic lower bound |
| Big-Theta (Θ) | Tight Bound | Both upper and lower bound |

### Visual Understanding

```text
Big-O:       f(n) is at or below c × g(n)

Big-Omega:   f(n) is at or above c × g(n)

Big-Theta:   f(n) is between c1 × g(n)
             and c2 × g(n)
```

### Important Relationship

If:

`f(n) = Θ(g(n))`

Then:

`f(n) = O(g(n))`

And:

`f(n) = Ω(g(n))`

However, the reverse is not necessarily true.

**Important Exam Facts:**
- Big-O represents an upper bound.
- Big-Omega represents a lower bound.
- Big-Theta represents a tight bound.
- Θ(g(n)) implies both O(g(n)) and Ω(g(n)).
- Big-O does not always mean worst case; it is a mathematical upper bound.
- Big-Omega does not always mean best case; it is a mathematical lower bound.

---

## 10. Common Orders of Growth

Different algorithms have different growth rates.

The following table shows common time complexities in increasing order of growth.

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | Array element access |
| O(log n) | Logarithmic | Binary Search |
| O(n) | Linear | Linear Search |
| O(n log n) | Linearithmic | Merge Sort, Heap Sort |
| O(n²) | Quadratic | Bubble Sort, Selection Sort |
| O(n³) | Cubic | Basic Matrix Multiplication |
| O(2ⁿ) | Exponential | Some recursive subset algorithms |
| O(n!) | Factorial | Brute-force permutation-based TSP |

### Order of Growth

```text
O(1)
  <
O(log n)
  <
O(n)
  <
O(n log n)
  <
O(n²)
  <
O(n³)
  <
O(2ⁿ)
  <
O(n!)
```

**Important:** This is the usual order of growth for sufficiently large n.

---

## 11. Rules for Calculating Time Complexity

### Rule 1: Ignore Constant Terms

`T(n) = 5`

Complexity:

`O(1)`

### Rule 2: Ignore Constant Multipliers

`T(n) = 5n`

Complexity:

`O(n)`

### Rule 3: Consider the Highest-Order Term

`T(n) = 4n² + 3n + 10`

Complexity:

`O(n²)`

### Rule 4: Sequential Statements

For statements executed one after another, add their complexities.

Example:

```c
for (int i = 0; i < n; i++) {
    printf("%d", i);
}

for (int j = 0; j < n; j++) {
    printf("%d", j);
}
```

Total:

`O(n) + O(n) = O(2n) = O(n)`

### Rule 5: Nested Loops

For two independent nested loops, multiply their iteration counts.

Example:

```c
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        printf("*");
    }
}
```

Complexity:

`O(n × n) = O(n²)`

### Rule 6: Consecutive Halving or Doubling

If the input size is repeatedly divided or multiplied by a constant factor, the complexity is generally logarithmic.

Example:

```c
while (n > 1) {
    n = n / 2;
}
```

Complexity:

`O(log n)`

---

## 12. Growth of Functions

Growth of Functions describes how the time or space requirement of an algorithm increases as the input size increases.

It is an important concept for comparing algorithm efficiency.

### Example

Consider three algorithms:

- Algorithm A: O(n)
- Algorithm B: O(n²)
- Algorithm C: O(log n)

For small inputs, their performance may be similar. For large inputs, their growth rates become significantly different.

### Example Comparison

| n | log₂ n | n | n² |
|---:|---:|---:|---:|
| 10 | 3.32 | 10 | 100 |
| 100 | 6.64 | 100 | 10,000 |
| 1,000 | 9.97 | 1,000 | 1,000,000 |
| 10,000 | 13.29 | 10,000 | 100,000,000 |

### Key Observations

1. Constant functions do not grow with input size.
2. Logarithmic functions grow very slowly.
3. Linear functions grow proportionally to input size.
4. Quadratic functions grow much faster than linear functions.
5. Exponential functions grow extremely rapidly.

**Important:** Algorithms with lower growth rates are generally preferred for large input sizes, provided other practical factors are comparable.

---

## 13. Time-Space Trade-off

Time-Space Trade-off is a technique in which an algorithm uses more memory to reduce execution time, or uses less memory at the cost of increased execution time.

In many problems, time and space requirements can be balanced according to the application's needs.

### Example 1: Lookup Table

Suppose a program repeatedly calculates the square of numbers.

**Without Lookup Table:**
- Calculate the square whenever required.
- Uses less extra memory.
- Requires repeated computation.

**With Lookup Table:**
- Store previously calculated squares.
- Requires additional memory.
- Provides faster lookup.

### Example 2: Memoization

Memoization stores the results of previously solved subproblems to avoid repeated calculations.

It is commonly used in Dynamic Programming.

### Example 3: Hashing

Hash tables use additional memory to provide expected O(1) search, insertion and deletion under suitable assumptions.

### Comparison

| Approach | Time Requirement | Space Requirement |
|---|---|---|
| More memory usage | Often decreases | Increases |
| Less memory usage | May increase | Decreases |

**Important:** Time-Space Trade-off means improving one resource may require sacrificing another.

---

## 14. Performance Measurements

Performance Measurement is the process of evaluating an algorithm or program based on its execution behaviour and resource consumption.

Common performance measures include:

### 14.1 Execution Time

The actual time required by a program to complete execution.

It can be measured using a clock or benchmarking tools.

### 14.2 Number of Operations

The number of basic operations performed by an algorithm.

Examples:
- Comparisons
- Assignments
- Arithmetic operations
- Loop iterations

### 14.3 Memory Usage

The amount of memory required during execution.

### 14.4 Throughput

The number of tasks or operations completed per unit of time.

### 14.5 Response Time

The time taken by a system to respond to a particular request.

### 14.6 Scalability

The ability of an algorithm or system to maintain acceptable performance as the input size or workload increases.

### Theoretical vs Experimental Performance Measurement

| Basis | Theoretical Analysis | Experimental Measurement |
|---|---|---|
| Method | Mathematical analysis | Actual execution |
| Hardware | Independent | Dependent |
| Result | Asymptotic growth | Measured performance |
| Main Focus | Growth with input size | Real-world execution |

---

## 15. Algorithm Complexity Analysis: Solved Examples

### Example 1: Find the Complexity

```c
for (int i = 0; i < n; i++) {
    printf("%d", i);
}
```

**Solution:**

The loop executes n times.

Therefore:

`T(n) = n`

**Answer: O(n)**

### Example 2: Nested Loop

```c
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        printf("*");
    }
}
```

**Solution:**

Outer loop = n times.

Inner loop = n times.

Total operations:

`T(n) = n × n = n²`

**Answer: O(n²)**

### Example 3: Logarithmic Loop

```c
for (int i = 1; i < n; i = i * 2) {
    printf("%d", i);
}
```

**Solution:**

Values of i:

`1, 2, 4, 8, 16, ...`

After k iterations:

`2^k ≈ n`

Therefore:

`k ≈ log₂ n`

**Answer: O(log n)**

### Example 4: Consecutive Loops

```c
for (int i = 0; i < n; i++) {
    printf("%d", i);
}

for (int j = 0; j < n * n; j++) {
    printf("%d", j);
}
```

**Solution:**

First loop:

`O(n)`

Second loop:

`O(n²)`

Total:

`O(n + n²) = O(n²)`

**Answer: O(n²)**

### Example 5: Triangular Nested Loop

```c
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= i; j++) {
        printf("*");
    }
}
```

**Solution:**

Total operations:

`1 + 2 + 3 + ... + n`

Using the sum formula:

`n(n + 1) / 2`

Ignoring lower-order terms and constants:

**Answer: O(n²)**

### Example 6: Independent Nested Loops

```c
for (int i = 0; i < n; i++) {
    printf("*");
}

for (int j = 0; j < n; j++) {
    for (int k = 0; k < n; k++) {
        printf("#");
    }
}
```

**Solution:**

First loop = O(n)

Nested loops = O(n²)

Total:

`O(n + n²) = O(n²)`

**Answer: O(n²)**

---

## 16. Important Mathematical Formulas

| Concept | Formula |
|---|---|
| Sum of first n natural numbers | n(n + 1) / 2 |
| Sum of squares | n(n + 1)(2n + 1) / 6 |
| Sum of cubes | [n(n + 1) / 2]² |
| Logarithm Rule | logₐ(n) = log(n) / log(a) |
| Binary Search Levels | O(log₂ n) |
| Arithmetic Series | n(a + l) / 2 |
| Geometric Series | a(rⁿ - 1) / (r - 1), for r ≠ 1 |

---

## 17. Important Facts for BPSC TRE 4.0

1. An algorithm is a finite sequence of well-defined instructions.
2. Definiteness means every instruction must be unambiguous.
3. Finiteness means an algorithm must terminate.
4. Effectiveness means each operation must be executable.
5. A Priori analysis is theoretical.
6. A Posteriori analysis is experimental.
7. Time Complexity measures the growth of computational work.
8. Space Complexity measures memory requirements.
9. Auxiliary Space means extra memory used by an algorithm.
10. Big-O represents an asymptotic upper bound.
11. Big-Omega represents an asymptotic lower bound.
12. Big-Theta represents a tight asymptotic bound.
13. O(1) represents constant complexity.
14. O(log n) represents logarithmic complexity.
15. O(n) represents linear complexity.
16. O(n log n) represents linearithmic complexity.
17. O(n²) represents quadratic complexity.
18. Binary Search has O(log n) worst-case time complexity.
19. Linear Search has O(n) worst-case time complexity.
20. Time-Space Trade-off balances time and memory requirements.
21. Memoization stores results of previously solved subproblems.
22. Growth of Functions helps compare algorithm efficiency.
23. Worst-case analysis provides an upper bound on the operations required for inputs of a given size.
24. Constants and lower-order terms are ignored in asymptotic analysis.
25. Theoretical analysis is generally independent of hardware and programming language.

---

## 18. Quick Revision Table

| Topic | Key Point |
|---|---|
| Algorithm | Finite sequence of instructions |
| Definiteness | Clear and unambiguous instructions |
| Finiteness | Must terminate |
| Effectiveness | Operations must be executable |
| A Priori | Theoretical analysis |
| A Posteriori | Experimental analysis |
| Time Complexity | Computational work |
| Space Complexity | Memory requirement |
| Auxiliary Space | Extra memory used |
| Best Case | Minimum operations |
| Average Case | Expected operations |
| Worst Case | Maximum operations |
| Big-O | Upper bound |
| Big-Omega | Lower bound |
| Big-Theta | Tight bound |
| Time-Space Trade-off | Balance between time and memory |
| Growth of Functions | Rate of increase in resource usage |
| Performance Measurement | Evaluation of execution behaviour |

---

**The Dheeraj Academy | Learn • Practice • Achieve**
