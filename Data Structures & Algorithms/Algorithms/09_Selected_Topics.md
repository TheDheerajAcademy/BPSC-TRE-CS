**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter-9: Selected Topics

## 1. Introduction to Selected Topics

Selected Topics in Design and Analysis of Algorithms cover advanced techniques used to solve complex computational problems efficiently.

This chapter includes:

1. Algebraic Computation
2. Fast Fourier Transform (FFT)
3. String Matching
4. Theory of NP-Completeness
5. Approximation Algorithms
6. Randomized Algorithms

---

# 2. Algebraic Computation

## 2.1 Definition

**Algebraic Computation** refers to computational techniques used to perform mathematical operations such as addition, subtraction, multiplication, division, polynomial evaluation, and matrix operations.

It focuses on designing efficient algorithms for mathematical problems.

Important areas include:

- Polynomial evaluation
- Polynomial multiplication
- Matrix multiplication
- Numerical computation
- Algebraic expressions
- Fast multiplication algorithms

## 2.2 Polynomial Representation

A polynomial is an algebraic expression consisting of variables, coefficients, and non-negative integer powers.

General form:

\[
P(x)=a_0+a_1x+a_2x^2+\cdots+a_nx^n
\]

Where:

- \(a_0,a_1,\ldots,a_n\) are coefficients.
- \(x\) is the variable.
- \(n\) is the degree of the polynomial.

Example:

\[
P(x)=2+3x+4x^2
\]

Here:

- Constant coefficient = 2
- Coefficient of x = 3
- Coefficient of \(x^2\) = 4
- Degree = 2

## 2.3 Polynomial Evaluation

Polynomial evaluation means calculating the value of a polynomial for a given value of its variable.

Example:

\[
P(x)=2+3x+4x^2
\]

Find \(P(2)\).

\[
P(2)=2+3(2)+4(2)^2
\]

\[
=2+6+16
\]

\[
\boxed{P(2)=24}
\]

## 2.4 Horner's Method

Horner's Method is an efficient algorithm used to evaluate a polynomial.

It reduces the number of multiplication operations compared with direct evaluation.

Given:

\[
P(x)=a_0+a_1x+a_2x^2+\cdots+a_nx^n
\]

It can be rewritten as:

\[
P(x)=a_0+x(a_1+x(a_2+\cdots+x(a_n)))
\]

### Example

Evaluate:

\[
P(x)=2+3x+4x^2
\]

At \(x=2\).

Using Horner's form:

\[
P(x)=2+x(3+4x)
\]

Substitute \(x=2\):

\[
P(2)=2+2(3+4(2))
\]

\[
=2+2(11)
\]

\[
\boxed{P(2)=24}
\]

### Pseudocode

```text
Horner(P, n, x):

    result = P[n]

    for i = n-1 down to 0:
        result = result * x + P[i]

    return result
```

### Time Complexity

\[
\boxed{O(n)}
\]

### Advantages

- Reduces the number of multiplication operations.
- Easy to implement.
- Efficient for evaluating high-degree polynomials.
- Uses constant auxiliary space in the iterative implementation.

## 2.5 Polynomial Addition

Two polynomials can be added by adding the coefficients of corresponding powers.

Example:

\[
P(x)=2+3x+4x^2
\]

\[
Q(x)=5+2x+6x^2
\]

Adding:

\[
P(x)+Q(x)
\]

\[
=(2+5)+(3+2)x+(4+6)x^2
\]

\[
\boxed{7+5x+10x^2}
\]

For two polynomials containing at most `n` coefficients:

\[
Time\ Complexity=O(n)
\]

## 2.6 Polynomial Multiplication

Polynomial multiplication involves multiplying every term of one polynomial by every term of another polynomial and combining terms with equal powers.

Example:

\[
P(x)=1+2x
\]

\[
Q(x)=3+4x
\]

Multiplication:

\[
P(x)Q(x)=(1+2x)(3+4x)
\]

\[
=3+4x+6x+8x^2
\]

\[
\boxed{3+10x+8x^2}
\]

### Complexity

For two polynomials of degree approximately `n`:

- Naive multiplication: \(O(n^2)\)
- Fast Fourier Transform-based multiplication: \(O(n\log n)\), under the standard arithmetic-operation model.

---

# 3. Fast Fourier Transform (FFT)

## 3.1 Definition

**Fast Fourier Transform (FFT)** is an efficient algorithm used to calculate the Discrete Fourier Transform (DFT) and its inverse.

FFT reduces the computational complexity of calculating the DFT from:

\[
O(n^2)
\]

to:

\[
\boxed{O(n\log n)}
\]

It is widely used in signal processing, image processing, communication systems, and polynomial multiplication.

## 3.2 Discrete Fourier Transform (DFT)

The Discrete Fourier Transform converts a sequence of values from the time or sample domain into the frequency domain.

For a sequence:

\[
x_0,x_1,x_2,\ldots,x_{n-1}
\]

The DFT is defined as:

\[
X_k=\sum_{j=0}^{n-1}x_j e^{-i2\pi jk/n}
\]

Where:

- \(X_k\) = Frequency-domain output.
- \(x_j\) = Input sequence.
- \(n\) = Number of input elements.
- \(i=\sqrt{-1}\).
- \(k\) = Frequency index.
- \(e\) = Exponential constant.

## 3.3 Inverse Discrete Fourier Transform (IDFT)

IDFT converts frequency-domain data back into the original sequence.

Formula:

\[
x_j=\frac{1}{n}\sum_{k=0}^{n-1}X_k e^{i2\pi jk/n}
\]

### Difference Between DFT and IDFT

| DFT | IDFT |
|---|---|
| Converts time/sample domain to frequency domain | Converts frequency domain to time/sample domain |
| Uses negative exponential | Uses positive exponential |
| Identifies frequency components | Reconstructs the original sequence |
| Does not normally include a \(1/n\) factor | Includes a \(1/n\) factor in the standard convention |

## 3.4 Why is FFT Required?

The direct DFT calculation requires approximately:

\[
O(n^2)
\]

operations.

For large datasets, this becomes computationally expensive.

FFT uses the divide-and-conquer technique to reduce the number of calculations.

Its complexity is:

\[
\boxed{O(n\log n)}
\]

## 3.5 Divide and Conquer Approach of FFT

FFT divides the input sequence into two smaller sequences:

1. Even-indexed elements.
2. Odd-indexed elements.

It recursively calculates the DFT of both sequences and combines their results.

For an input sequence of size `n`, where `n` is a power of two:

\[
T(n)=2T(n/2)+O(n)
\]

Using the Master Theorem:

\[
\boxed{T(n)=O(n\log n)}
\]

## 3.6 Butterfly Operation

A **Butterfly Operation** is the basic computational unit used in many FFT implementations.

It combines two input values to generate two output values.

For a typical radix-2 FFT stage:

\[
X_k=E_k+W_n^kO_k
\]

\[
X_{k+n/2}=E_k-W_n^kO_k
\]

Where:

- \(E_k\) = DFT result of even-indexed elements.
- \(O_k\) = DFT result of odd-indexed elements.
- \(W_n^k=e^{-i2\pi k/n}\) = Twiddle Factor.

## 3.7 Twiddle Factor

A Twiddle Factor is a complex constant used in FFT calculations.

Formula:

\[
W_n^k=e^{-i2\pi k/n}
\]

Using Euler's formula:

\[
e^{i\theta}=\cos\theta+i\sin\theta
\]

Twiddle factors help combine the results of smaller DFT calculations.

## 3.8 FFT vs DFT

| DFT | FFT |
|---|---|
| Mathematical transform | Efficient algorithm to calculate DFT |
| Direct computation takes \(O(n^2)\) | Standard FFT takes \(O(n\log n)\) |
| More calculations for large inputs | Fewer calculations for large inputs |
| Suitable for small input sizes | Suitable for large input sizes |

## 3.9 Applications of FFT

1. Digital signal processing.
2. Audio processing.
3. Image processing.
4. Speech recognition.
5. Communication systems.
6. Spectrum analysis.
7. Polynomial multiplication.
8. Scientific computing.

**Important Exam Facts:**

- FFT stands for Fast Fourier Transform.
- FFT efficiently computes DFT.
- Direct DFT takes \(O(n^2)\) time.
- Standard FFT takes \(O(n\log n)\) time.
- FFT commonly uses divide and conquer.
- Even and odd indexed elements are processed separately in radix-2 FFT.
- Twiddle factors are complex numbers.
- Butterfly operations combine intermediate results.

---

# 4. String Matching

## 4.1 Definition

**String Matching** is the process of finding the occurrence of a pattern within a given text.

It is an important problem in computer science and is widely used in text editors, search engines, and information retrieval systems.

Example:

Text:

```text
ABABABCABAB
```

Pattern:

```text
ABC
```

The pattern occurs in the text starting at index 4, using zero-based indexing.

## 4.2 Basic Terminology

| Term | Meaning |
|---|---|
| Text (T) | Main string in which searching is performed |
| Pattern (P) | String to be searched |
| Text Length (n) | Number of characters in the text |
| Pattern Length (m) | Number of characters in the pattern |
| Match | Successful occurrence of the pattern |

## 4.3 Naive String Matching Algorithm

The Naive String Matching algorithm checks the pattern at every possible position in the text.

### Working

1. Align the pattern with the beginning of the text.
2. Compare pattern characters with text characters.
3. If all characters match, report the position.
4. Otherwise, shift the pattern by one position.
5. Repeat until all possible positions are checked.

### Example

Text:

```text
AABAACAADAABAABA
```

Pattern:

```text
AABA
```

The algorithm checks the pattern at each possible position.

It finds occurrences at:

- Index 0
- Index 9
- Index 12

### Pseudocode

```text
NaiveStringMatching(T, P):

    n = length(T)
    m = length(P)

    for i = 0 to n-m:

        j = 0

        while j < m AND T[i+j] == P[j]:
            j = j + 1

        if j == m:
            print "Pattern found at index", i
```

### Time Complexity

Best case:

\[
O(n)
\]

Worst case:

\[
O((n-m+1)m)=O(nm)
\]

Space Complexity:

\[
O(1)
\]

## 4.4 Rabin-Karp Algorithm

**Rabin-Karp Algorithm** is a string-matching algorithm that uses hashing to search for a pattern in a text.

It compares the hash value of the pattern with the hash value of each text window.

### Working

1. Calculate the hash value of the pattern.
2. Calculate the hash value of the first text window.
3. Compare both hash values.
4. If the hash values match, verify the actual characters.
5. Calculate the hash value of the next window using a rolling hash.
6. Repeat until all windows are checked.

**Rolling Hash:** A technique used to calculate the next window's hash efficiently from the previous window's hash.

### Important Concept: Hash Collision

A hash collision occurs when two different strings produce the same hash value.

Therefore, character-by-character verification is required when hash values match.

### Time Complexity

| Case | Time Complexity |
|---|---|
| Best / Expected with effective hashing | \(O(n+m)\) |
| Worst Case | \(O(nm)\) |

The worst case occurs when many hash collisions require repeated character verification.

## 4.5 Knuth-Morris-Pratt (KMP) Algorithm

**KMP Algorithm** is an efficient string-matching algorithm that avoids unnecessary character comparisons.

It uses an auxiliary array called the **LPS Array**.

LPS stands for:

**Longest Proper Prefix which is also a Suffix.**

### Proper Prefix

A prefix of a string that is not equal to the entire string.

### Suffix

A substring that ends at the last character of the string.

### Example of LPS Array

Consider the pattern:

```text
ABABC
```

Its LPS array is:

```text
Pattern: A B A B C
LPS:     0 0 1 2 0
```

Explanation:

| Substring | Longest Proper Prefix Also a Suffix | LPS |
|---|---|---:|
| A | None | 0 |
| AB | None | 0 |
| ABA | A | 1 |
| ABAB | AB | 2 |
| ABABC | None | 0 |

### Working of KMP

1. Preprocess the pattern to construct the LPS array.
2. Compare text and pattern characters.
3. If characters match, move both pointers forward.
4. If a mismatch occurs, use the LPS value to shift the pattern intelligently.
5. Avoid rechecking characters that are already known to match.

### Time Complexity

LPS construction:

\[
O(m)
\]

Pattern searching:

\[
O(n)
\]

Total:

\[
\boxed{O(n+m)}
\]

Space Complexity:

\[
O(m)
\]

## 4.6 Boyer-Moore Algorithm

**Boyer-Moore Algorithm** is a string-matching algorithm that compares the pattern with the text from right to left.

It uses two important heuristics:

1. Bad Character Rule.
2. Good Suffix Rule.

### A. Bad Character Rule

When a mismatch occurs, the pattern is shifted based on the mismatched text character and its position in the pattern.

### B. Good Suffix Rule

When a suffix of the pattern has matched, the pattern is shifted to align another occurrence of that suffix or a suitable prefix.

### Advantages

- Can skip multiple text positions.
- Often performs very well in practical text searching.
- Especially useful for relatively long patterns.

### Complexity

The exact complexity depends on the variant and preprocessing. The commonly taught full Boyer-Moore algorithm has linear worst-case search time with suitable implementation, while simpler variants may have different bounds.

## 4.7 Comparison of String Matching Algorithms

| Algorithm | Main Technique | Time Complexity |
|---|---|---|
| Naive | Checks every possible alignment | \(O(nm)\) worst case |
| Rabin-Karp | Hashing and rolling hash | \(O(nm)\) worst case |
| KMP | LPS array | \(O(n+m)\) |
| Boyer-Moore | Bad character and good suffix rules | Often sublinear in practice; linear worst-case for the full algorithm |

## 4.8 Applications of String Matching

1. Search engines.
2. Text editors.
3. Plagiarism detection.
4. DNA sequence analysis.
5. Spell checking.
6. Information retrieval.
7. Data validation.
8. Pattern recognition.

**Important Exam Facts:**

- Naive string matching checks every possible alignment.
- Rabin-Karp uses hashing.
- Hash collision means different strings have the same hash.
- KMP uses the LPS array.
- LPS means Longest Proper Prefix which is also a Suffix.
- KMP takes \(O(n+m)\) time.
- Boyer-Moore compares characters from right to left.
- Boyer-Moore uses bad character and good suffix heuristics.

---

# 5. Theory of NP-Completeness

## 5.1 Introduction

Computational problems are classified according to the resources required to solve them.

Important complexity classes include:

- P
- NP
- NP-Hard
- NP-Complete

These classes help determine whether a problem can be solved efficiently or whether only efficient verification is known.

## 5.2 Class P

**P (Polynomial Time)** is the class of decision problems that can be solved by a deterministic algorithm in polynomial time.

Examples of polynomial time complexities:

\[
O(n),\ O(n^2),\ O(n^3),\ O(n\log n)
\]

Examples of problems in P:

- Graph connectivity.
- Shortest path decision problems.
- Minimum spanning tree decision problems.
- Sorting-related decision problems.

## 5.3 Class NP

**NP (Nondeterministic Polynomial Time)** is the class of decision problems whose proposed solutions can be verified in polynomial time by a deterministic algorithm.

In simple words:

A problem belongs to NP if a given candidate solution can be checked efficiently.

Examples:

- Boolean Satisfiability (SAT).
- Hamiltonian Cycle decision problem.
- Travelling Salesman decision problem.
- Clique decision problem.
- Subset Sum decision problem.

**Important:** NP does not mean Non-Polynomial. It means Nondeterministic Polynomial Time.

## 5.4 Class NP-Hard

A problem is called **NP-Hard** if every problem in NP can be reduced to it in polynomial time.

Important points:

1. An NP-Hard problem is at least as hard as every problem in NP.
2. It does not have to belong to NP.
3. It may be an optimization problem.
4. Its solution may not be verifiable in polynomial time under the usual decision-problem definition.

Examples:

- Travelling Salesman optimization problem.
- Certain scheduling optimization problems.
- General optimization versions of NP-Complete problems.

## 5.5 Class NP-Complete

A problem is called **NP-Complete** if:

1. It belongs to NP.
2. It is NP-Hard.

Therefore:

\[
\boxed{NP\text{-Complete}=NP\cap NP\text{-Hard}}
\]

Examples:

- SAT.
- 3-SAT.
- Clique decision problem.
- Vertex Cover decision problem.
- Hamiltonian Cycle decision problem.
- Subset Sum decision problem.
- Travelling Salesman decision problem.

## 5.6 Relationship Between P, NP, NP-Hard and NP-Complete

```text
                 NP-Hard
              ______________
             /              \
            /   NP           \
           /  _________       \
          |  /         \      |
          | |     P     |     |
          | |           |     |
          |  \_________/      |
           \   NP-Complete   /
            \______________/
```

Conceptually:

- \(P \subseteq NP\)
- \(NP\text{-Complete} \subseteq NP\)
- \(NP\text{-Complete} \subseteq NP\text{-Hard}\)
- NP-Hard problems may exist outside NP.

The diagram is illustrative; it does not establish whether P and NP are equal.

## 5.7 P vs NP

The P vs NP problem asks:

**If a solution to a problem can be verified in polynomial time, can that solution also be found in polynomial time?**

Mathematically:

\[
\boxed{P\stackrel{?}{=}NP}
\]

The question remains an unsolved problem in computer science.

Two possibilities:

### Case 1: P = NP

Every problem whose solution can be verified in polynomial time can also be solved in polynomial time.

### Case 2: P ≠ NP

Some problems can be verified in polynomial time but cannot be solved in polynomial time by deterministic algorithms.

No proof has established either possibility.

## 5.8 Polynomial-Time Reduction

A **Polynomial-Time Reduction** is a technique used to transform one problem into another in polynomial time.

It is written as:

\[
A\leq_p B
\]

This means problem A can be reduced to problem B in polynomial time.

It indicates that if B can be solved efficiently, then A can also be solved efficiently.

### Importance

Polynomial-time reduction is used to prove that a problem is NP-Hard or NP-Complete.

### Steps to Prove NP-Completeness

To prove that a problem B is NP-Complete:

1. Show that B belongs to NP.
2. Select a known NP-Complete problem A.
3. Prove that \(A\leq_p B\).
4. Conclude that B is NP-Hard.
5. Since B is both NP and NP-Hard, B is NP-Complete.

**Important:** The reduction direction matters. To prove B is NP-Hard, reduce a known NP-Hard or NP-Complete problem A to B, not the reverse.

## 5.9 NP-Hard vs NP-Complete

| NP-Hard | NP-Complete |
|---|---|
| At least as hard as every problem in NP | Both NP-Hard and in NP |
| Need not belong to NP | Must belong to NP |
| May be an optimization problem | Usually discussed as a decision problem |
| May not have polynomial-time verifiable certificates | Has polynomial-time verifiable certificates |
| Every NP-Complete problem is NP-Hard | Every NP-Complete problem is NP-Hard |

## 5.10 Decision Problem vs Optimization Problem

| Decision Problem | Optimization Problem |
|---|---|
| Has Yes/No output | Finds the best possible solution |
| Example: Is there a TSP tour of cost at most K? | Example: Find the minimum-cost TSP tour |
| Used in P and NP classifications | Often associated with NP-Hard optimization problems |

## 5.11 Important NP-Complete Problems

| Problem | Description |
|---|---|
| SAT | Determines whether a Boolean formula is satisfiable |
| 3-SAT | SAT where each clause has three literals |
| Clique | Determines whether a graph contains a clique of size at least k |
| Vertex Cover | Determines whether a vertex cover of size at most k exists |
| Hamiltonian Cycle | Determines whether a graph has a cycle visiting every vertex exactly once |
| Subset Sum | Determines whether a subset has a specified sum |
| TSP Decision | Determines whether a tour exists with cost at most k |

**Important Exam Facts:**

- P contains problems solvable in polynomial time.
- NP contains problems whose solutions can be verified in polynomial time.
- Every problem in P is also in NP.
- NP-Hard problems need not belong to NP.
- NP-Complete problems are both NP and NP-Hard.
- SAT was the first problem proven NP-Complete (Cook-Levin Theorem).
- P vs NP remains unsolved.
- Polynomial-time reduction is used to prove NP-Completeness.

---

# 6. Approximation Algorithms

## 6.1 Definition

An **Approximation Algorithm** is an algorithm that finds a solution close to the optimal solution in polynomial time for an optimization problem.

It is useful when finding an exact optimal solution is computationally expensive, especially for NP-Hard problems.

## 6.2 Need for Approximation Algorithms

Some optimization problems are very difficult to solve exactly for large inputs.

For example:

- Travelling Salesman Problem.
- Set Cover Problem.
- Vertex Cover Problem.
- Knapsack Problem.

Approximation algorithms provide solutions that are guaranteed to be within a specified range of the optimal solution.

## 6.3 Approximation Ratio

The **Approximation Ratio** measures how close an algorithm's solution is to the optimal solution.

For a minimization problem:

\[
\frac{C}{C^*}\leq \rho
\]

For a maximization problem:

\[
\frac{C^*}{C}\leq \rho
\]

Where:

- C = Cost or value of the approximate solution.
- \(C^*\) = Cost or value of the optimal solution.
- \(\rho\) = Approximation ratio, where \(\rho\geq1\).

For minimization, a smaller solution cost is better.

For maximization, a larger solution value is better.

## 6.4 Example

Suppose:

- Optimal solution cost = 100
- Approximate solution cost = 120

For a minimization problem:

\[
Approximation\ Ratio=\frac{120}{100}
\]

\[
\boxed{1.2}
\]

This means the approximate solution is at most 1.2 times the optimal cost for this particular instance.

## 6.5 Types of Approximation Algorithms

### A. Constant-Factor Approximation

An algorithm has a constant approximation ratio if its ratio is bounded by a constant independent of input size.

Example:

\[
\rho=2
\]

### B. Polynomial-Time Approximation Scheme (PTAS)

A PTAS is an algorithm that, for any fixed \(\epsilon>0\), produces a solution within a factor of \(1+\epsilon\) for a minimization problem in polynomial time with respect to input size.

The running time may depend heavily on \(1/\epsilon\).

### C. Fully Polynomial-Time Approximation Scheme (FPTAS)

An FPTAS is an approximation scheme whose running time is polynomial in both:

- Input size.
- \(1/\epsilon\).

It provides stronger running-time guarantees than a general PTAS.

## 6.6 PTAS vs FPTAS

| PTAS | FPTAS |
|---|---|
| Polynomial time for each fixed \(\epsilon\) | Polynomial time in input size and \(1/\epsilon\) |
| Running time may be exponential in \(1/\epsilon\) | Running time is polynomial in \(1/\epsilon\) |
| Less restrictive | More restrictive |
| Includes algorithms that may not be fully polynomial | Is a special type of PTAS |

## 6.7 Example: 2-Approximation for Vertex Cover

A Vertex Cover is a set of vertices such that every edge in the graph has at least one endpoint in the selected set.

A simple 2-approximation algorithm works as follows:

1. Start with an empty vertex cover.
2. Select any uncovered edge \((u,v)\).
3. Add both u and v to the vertex cover.
4. Remove all edges incident to u or v.
5. Repeat until no edges remain.

The algorithm provides a vertex cover whose size is at most twice the size of an optimal vertex cover.

Therefore:

\[
\boxed{Approximation\ Ratio=2}
\]

## 6.8 Applications

1. Travelling Salesman Problem.
2. Vertex Cover.
3. Set Cover.
4. Scheduling.
5. Network design.
6. Resource allocation.
7. Combinatorial optimization.

**Important Exam Facts:**

- Approximation algorithms are used for difficult optimization problems.
- They provide near-optimal solutions.
- Approximation ratio measures solution quality.
- PTAS means Polynomial-Time Approximation Scheme.
- FPTAS means Fully Polynomial-Time Approximation Scheme.
- Every FPTAS is a PTAS, but every PTAS is not necessarily an FPTAS.
- A 2-approximation algorithm guarantees a solution within a factor of 2 of the optimum, using the standard ratio definition.

---

# 7. Randomized Algorithms

## 7.1 Definition

A **Randomized Algorithm** is an algorithm that uses random choices during its execution to influence its behavior or output.

Its performance may vary depending on the random choices made.

Randomized algorithms are useful for solving problems efficiently and simplifying algorithm design.

## 7.2 Characteristics

1. Uses random numbers or random choices.
2. Running time may vary between executions.
3. May provide probabilistic guarantees.
4. Can be useful for avoiding consistently poor input-dependent behavior.
5. Often simpler than deterministic alternatives.

## 7.3 Types of Randomized Algorithms

There are two major types:

1. Las Vegas Algorithms.
2. Monte Carlo Algorithms.

## 7.4 Las Vegas Algorithms

A **Las Vegas Algorithm** always produces a correct result, but its running time depends on random choices.

Characteristics:

- Always produces the correct answer.
- Running time is random.
- Expected running time is often analyzed.

### Example: Randomized Quick Sort

Randomized Quick Sort selects a pivot randomly.

It always sorts the input correctly, but the running time depends on the selected pivots.

Expected time complexity:

\[
\boxed{O(n\log n)}
\]

Worst-case time complexity:

\[
\boxed{O(n^2)}
\]

## 7.5 Monte Carlo Algorithms

A **Monte Carlo Algorithm** has a bounded or predictable running time but may produce an incorrect result with a small probability.

Characteristics:

- Running time is generally bounded.
- Result may be incorrect with some probability.
- Error probability can often be reduced by repeating the algorithm.

### Example

Randomized primality testing algorithms, such as the Miller-Rabin test, can report a composite number correctly or identify a probable prime with a small probability of error.

## 7.6 Las Vegas vs Monte Carlo

| Las Vegas | Monte Carlo |
|---|---|
| Always produces the correct answer | May produce an incorrect answer with some probability |
| Running time is random | Running time is generally bounded |
| Correctness is guaranteed | Correctness is probabilistic |
| Example: Randomized Quick Sort | Example: Miller-Rabin primality test |

## 7.7 Randomized Quick Sort

Randomized Quick Sort is a variation of Quick Sort in which the pivot is selected randomly.

### Working

1. Select a random pivot.
2. Partition the array around the pivot.
3. Place smaller elements on one side.
4. Place larger elements on the other side.
5. Recursively sort both partitions.

### Time Complexity

| Case | Time Complexity |
|---|---|
| Best Case | \(O(n\log n)\) |
| Expected Case | \(O(n\log n)\) |
| Worst Case | \(O(n^2)\) |

Random pivot selection makes consistently poor partitions less likely, but it does not eliminate the worst case.

## 7.8 Advantages of Randomized Algorithms

- Often simple to implement.
- Can perform efficiently on average.
- Randomization can reduce sensitivity to input arrangements.
- Useful in large-scale computational problems.
- Helpful in probabilistic and statistical applications.

## 7.9 Disadvantages

- Running time may vary.
- Some algorithms may produce incorrect answers with small probability.
- Results may differ between executions.
- Analysis may require probability theory.

## 7.10 Applications

1. Randomized Quick Sort.
2. Primality testing.
3. Hashing.
4. Computational geometry.
5. Graph algorithms.
6. Sampling and statistical computation.
7. Cryptography.

**Important Exam Facts:**

- Randomized algorithms use random choices.
- Las Vegas algorithms always produce correct answers.
- Monte Carlo algorithms may produce incorrect answers with a small probability.
- Randomized Quick Sort is a Las Vegas algorithm.
- Expected time complexity of Randomized Quick Sort is \(O(n\log n)\).
- Worst-case time complexity remains \(O(n^2)\).
- Miller-Rabin is a probabilistic primality test.

---

# 8. Important Complexity Comparison

| Algorithm / Technique | Time Complexity |
|---|---|
| Horner's Method | \(O(n)\) |
| Naive Polynomial Multiplication | \(O(n^2)\) |
| FFT | \(O(n\log n)\) |
| Direct DFT | \(O(n^2)\) |
| Naive String Matching | \(O(nm)\) worst case |
| Rabin-Karp | \(O(nm)\) worst case |
| KMP | \(O(n+m)\) |
| KMP LPS Construction | \(O(m)\) |
| Randomized Quick Sort | \(O(n\log n)\) expected |
| Randomized Quick Sort Worst Case | \(O(n^2)\) |

Where:

- `n` = Text length, sequence length, or input size as applicable.
- `m` = Pattern length.

---

# 9. Important Exam Facts – Quick Revision

1. Horner's Method is used for polynomial evaluation.
2. Horner's Method takes \(O(n)\) time.
3. Naive polynomial multiplication takes \(O(n^2)\) time.
4. FFT stands for Fast Fourier Transform.
5. FFT efficiently computes the Discrete Fourier Transform.
6. Direct DFT takes \(O(n^2)\) time.
7. Standard FFT takes \(O(n\log n)\) time.
8. FFT uses divide and conquer.
9. Twiddle factors are complex constants.
10. Butterfly operations combine intermediate FFT results.
11. String Matching searches for a pattern inside a text.
12. Naive String Matching takes \(O(nm)\) worst-case time.
13. Rabin-Karp uses hashing.
14. KMP uses the LPS array.
15. LPS means Longest Proper Prefix which is also a Suffix.
16. KMP takes \(O(n+m)\) time.
17. Boyer-Moore compares pattern characters from right to left.
18. Boyer-Moore uses bad character and good suffix rules.
19. P is the class of problems solvable in polynomial time.
20. NP is the class of problems whose solutions can be verified in polynomial time.
21. Every problem in P belongs to NP.
22. NP-Hard problems need not belong to NP.
23. NP-Complete problems belong to both NP and NP-Hard.
24. SAT was the first problem proven NP-Complete.
25. P vs NP is an unsolved problem.
26. Polynomial-time reduction is used to prove NP-Completeness.
27. Approximation algorithms provide near-optimal solutions.
28. Approximation ratio measures the quality of an approximate solution.
29. PTAS means Polynomial-Time Approximation Scheme.
30. FPTAS means Fully Polynomial-Time Approximation Scheme.
31. Every FPTAS is a PTAS.
32. Las Vegas algorithms always produce correct answers.
33. Monte Carlo algorithms may produce incorrect answers with some probability.
34. Randomized Quick Sort is a Las Vegas algorithm.
35. Expected time complexity of Randomized Quick Sort is \(O(n\log n)\).
36. Worst-case time complexity of Randomized Quick Sort is \(O(n^2)\).

---

# 10. Quick Revision Table

| Topic | Key Concept |
|---|---|
| Algebraic Computation | Efficient mathematical computation |
| Horner's Method | Polynomial evaluation in \(O(n)\) |
| DFT | Converts sample-domain data into frequency-domain data |
| FFT | Efficient DFT computation in \(O(n\log n)\) |
| String Matching | Finds a pattern inside a text |
| Naive Matching | Checks every possible alignment |
| Rabin-Karp | Uses hashing |
| KMP | Uses LPS array |
| Boyer-Moore | Uses bad character and good suffix rules |
| P | Polynomial-time solvable problems |
| NP | Polynomial-time verifiable decision problems |
| NP-Hard | At least as hard as every problem in NP |
| NP-Complete | Both NP and NP-Hard |
| Approximation Algorithm | Finds near-optimal solutions |
| PTAS | Polynomial-Time Approximation Scheme |
| FPTAS | Fully Polynomial-Time Approximation Scheme |
| Las Vegas | Always correct, random running time |
| Monte Carlo | Bounded running time, possible error |

---

# 11. Complete DAA Syllabus – Chapter Overview

| Chapter | Name |
|---|---|
| Chapter-1 | Introduction |
| Chapter-2 | Sorting and Order Statistics |
| Chapter-3 | Divide and Conquer |
| Chapter-4 | Greedy Methods |
| Chapter-5 | Minimum Spanning Trees |
| Chapter-6 | Single Source Shortest Paths |
| Chapter-7 | Dynamic Programming, Backtracking and Branch and Bound |
| Chapter-8 | Advanced Data Structures |
| Chapter-9 | Selected Topics |

---


**The Dheeraj Academy | Learn Concepts, Practice Questions, Achieve Excellence!**
