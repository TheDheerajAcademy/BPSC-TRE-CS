**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter-4: Greedy Methods

## 1. Introduction to Greedy Method

The **Greedy Method** is an algorithm design technique that builds a solution step by step by selecting the locally best option at each stage.

It makes the best possible choice at the current moment, hoping to obtain a globally optimal solution.

Once a choice is made, it is generally not reconsidered.

### Example

Suppose we want to make an amount of ₹18 using the minimum number of coins, with denominations:

₹10, ₹5, ₹2, ₹1

Greedy approach:

- Select ₹10 → Remaining ₹8
- Select ₹5 → Remaining ₹3
- Select ₹2 → Remaining ₹1
- Select ₹1 → Remaining ₹0

Final answer:

₹10 + ₹5 + ₹2 + ₹1 = ₹18

Total coins = 4.

**Important:** Greedy algorithms do not always produce an optimal solution for every problem. Their correctness depends on the properties of the problem.

## 2. Characteristics of Greedy Algorithms

1. They construct solutions incrementally.
2. They select the locally optimal choice at each step.
3. They generally do not reconsider previous choices.
4. They are often simple and efficient.
5. They require a suitable greedy-choice property to guarantee optimality.

### General Greedy Algorithm

```text
GreedyAlgorithm(problem):

    solution = empty

    while solution is not complete:

        select the best available candidate

        if candidate is feasible:
            add candidate to solution

    return solution
```

## 3. Properties of Greedy Method

Two important properties are required for a greedy algorithm to guarantee an optimal solution.

### 3.1 Greedy-Choice Property

A problem has the greedy-choice property if a globally optimal solution can be obtained by making a locally optimal choice first.

In simple words, choosing the best option at the current step should not prevent us from obtaining an optimal final solution.

**Examples:**
- Fractional Knapsack
- Activity Selection
- Huffman Coding
- Minimum Spanning Tree algorithms

### 3.2 Optimal Substructure

A problem has optimal substructure if an optimal solution to the complete problem contains optimal solutions to its subproblems.

**Example:**

In the Minimum Spanning Tree problem, after selecting a suitable edge, the remaining problem can be solved optimally for the remaining vertices.

## 4. General Steps of Greedy Method

1. Identify the candidates.
2. Define a selection criterion.
3. Select the locally best candidate.
4. Check whether the candidate is feasible.
5. Include the candidate if it does not violate constraints.
6. Repeat until the solution is complete.

## 5. Fractional Knapsack Problem

### Definition

The **Knapsack Problem** is an optimization problem in which we have a knapsack with limited capacity and a collection of items. Each item has a weight and a profit.

The objective is to maximize the total profit without exceeding the capacity of the knapsack.

### Types of Knapsack Problems

1. Fractional Knapsack
2. 0/1 Knapsack

### 5.1 Fractional Knapsack

In Fractional Knapsack, we are allowed to take a fraction of an item.

The greedy approach selects items according to their profit-to-weight ratio.

\[
\text{Profit-to-Weight Ratio}=\frac{P_i}{W_i}
\]

Where:
- \(P_i\) = Profit of item \(i\)
- \(W_i\) = Weight of item \(i\)

### Example

Knapsack capacity = 50 kg.

| Item | Weight | Profit | Profit/Weight |
|---|---:|---:|---:|
| A | 10 kg | ₹60 | 6 |
| B | 20 kg | ₹100 | 5 |
| C | 30 kg | ₹120 | 4 |

### Step 1: Sort by Profit/Weight Ratio

| Item | Ratio |
|---|---:|
| A | 6 |
| B | 5 |
| C | 4 |

Selection order: A → B → C.

### Step 2: Select Items

- Take complete item A: Weight = 10 kg, Profit = ₹60.
- Take complete item B: Weight = 20 kg, Profit = ₹100.
- Remaining capacity = 20 kg.
- Take 20 kg out of 30 kg of item C.

Fraction of item C:

\[
\frac{20}{30}=\frac{2}{3}
\]

Profit from item C:

\[
120\times\frac{2}{3}=80
\]

### Final Result

\[
\text{Total Profit}=60+100+80
\]

\[
\boxed{\text{Maximum Profit}=₹240}
\]

Total weight = 50 kg.

### Pseudocode

```text
FractionalKnapsack(items, capacity):

    sort items in descending order of profit/weight ratio

    totalProfit = 0

    for each item in items:

        if item.weight <= capacity:

            take the complete item

            capacity = capacity - item.weight

            totalProfit += item.profit

        else:

            fraction = capacity / item.weight

            totalProfit += fraction * item.profit

            break

    return totalProfit
```

### Complexity Analysis

Let \(n\) be the number of items.

- Sorting items: \(O(n\log n)\)
- Selecting items: \(O(n)\)

Overall time complexity:

\[
\boxed{O(n\log n)}
\]

Auxiliary space depends on the sorting algorithm and implementation.

### 5.2 0/1 Knapsack Problem

In 0/1 Knapsack, an item must either be selected completely or not selected at all.

Fractions of items are not allowed.

Each item has two possible choices:

- 1 = Select the item.
- 0 = Do not select the item.

**Important:** The standard 0/1 Knapsack problem is generally solved using Dynamic Programming, not the simple greedy profit-to-weight ratio method.

### Example

Knapsack capacity = 50 kg.

| Item | Weight | Profit | Ratio |
|---|---:|---:|---:|
| A | 10 | 60 | 6 |
| B | 20 | 100 | 5 |
| C | 30 | 120 | 4 |

Greedy selection by ratio:

- Select A: Weight = 10, Profit = 60.
- Select B: Weight = 20, Profit = 100.
- Remaining capacity = 20.
- Item C cannot be selected completely.

Greedy profit = ₹160.

But the optimal 0/1 selection is:

- Select B and C.
- Total weight = 20 + 30 = 50.
- Total profit = 100 + 120 = ₹220.

Therefore:

\[
\boxed{\text{Optimal Profit}=₹220}
\]

This demonstrates that the greedy ratio approach does not always give an optimal solution for 0/1 Knapsack.

### Fractional vs 0/1 Knapsack

| Basis | Fractional Knapsack | 0/1 Knapsack |
|---|---|---|
| Item Selection | Fractions allowed | Complete item or nothing |
| Greedy Method | Gives optimal solution | Not always optimal |
| Common Approach | Greedy | Dynamic Programming |
| Selection | Based on profit/weight ratio | Consider all valid combinations or DP states |
| Complexity | \(O(n\log n)\) | DP: \(O(nW)\) |
| Problem Type | Continuous selection | Discrete selection |

Here, \(W\) represents the knapsack capacity. The \(O(nW)\) Dynamic Programming algorithm is pseudo-polynomial because its complexity depends on the numeric value of capacity.

## 6. Huffman Coding Algorithm

### Definition

**Huffman Coding** is a lossless data compression algorithm that assigns variable-length binary codes to characters based on their frequencies.

- Characters with higher frequencies receive shorter codes.
- Characters with lower frequencies receive longer codes.

It was developed by **David A. Huffman in 1952**.

### Important Properties

1. It is a greedy algorithm.
2. It uses a Binary Tree.
3. It produces prefix-free codes.
4. It is used for lossless data compression.
5. Frequently occurring characters generally receive shorter codes.

### What is Prefix-Free Code?

A code is prefix-free if no code assigned to one character is the prefix of the code assigned to another character.

**Example:**

| Character | Code |
|---|---|
| A | 0 |
| B | 10 |
| C | 110 |
| D | 111 |

Here, no character's code is the prefix of another character's code.

This property makes decoding unambiguous.

### Working of Huffman Coding

1. Calculate the frequency of each character.
2. Create a leaf node for each character.
3. Insert all nodes into a Min-Priority Queue.
4. Remove the two nodes with the smallest frequencies.
5. Create a new internal node with their combined frequency.
6. Insert the new node back into the priority queue.
7. Repeat until only one node remains.
8. Assign 0 to the left edge and 1 to the right edge.
9. The path from root to leaf gives the Huffman code.

### Example

Consider the following characters and frequencies:

| Character | Frequency |
|---|---:|
| A | 5 |
| B | 9 |
| C | 12 |
| D | 13 |
| E | 16 |
| F | 45 |

### Step 1: Select Two Minimum Frequencies

Select A = 5 and B = 9.

Combine:

\[
5+9=14
\]

### Step 2: Insert the New Node

Remaining frequencies:

12, 13, 14, 16, 45.

Select C = 12 and D = 13.

Combine:

\[
12+13=25
\]

### Step 3: Repeat

Select 14 and 16.

\[
14+16=30
\]

Remaining frequencies:

25, 30, 45.

Select 25 and 30.

\[
25+30=55
\]

Remaining frequencies:

45, 55.

Combine:

\[
45+55=100
\]

The final Huffman tree has root frequency 100.

### One Possible Huffman Code

| Character | Frequency | Huffman Code | Code Length |
|---|---:|---|---:|
| A | 5 | 1100 | 4 |
| B | 9 | 1101 | 4 |
| C | 12 | 100 | 3 |
| D | 13 | 101 | 3 |
| E | 16 | 111 | 3 |
| F | 45 | 0 | 1 |

**Note:** The exact bit patterns may differ depending on how equal-frequency nodes and left/right children are handled. The total weighted path length remains optimal.

### Calculating Total Bits

\[
\text{Total Bits}=\sum f_i\times l_i
\]

Where:
- \(f_i\) = Frequency of character.
- \(l_i\) = Length of its Huffman code.

\[
=(5\times4)+(9\times4)+(12\times3)
\]

\[
+(13\times3)+(16\times3)+(45\times1)
\]

\[
=20+36+36+39+48+45
\]

\[
\boxed{224\text{ bits}}
\]

If all six characters were represented using fixed-length binary codes, each would require 3 bits.

Total fixed-length bits:

\[
100\times3=300\text{ bits}
\]

Thus, Huffman Coding requires 224 bits for the encoded symbols, excluding the additional overhead of storing or transmitting the code tree.

### Pseudocode

```text
HuffmanCoding(characters, frequencies):

    create a leaf node for each character

    insert all nodes into a Min-Priority Queue

    while queue contains more than one node:

        left = extract minimum node

        right = extract minimum node

        create a new internal node

        newNode.frequency = left.frequency + right.frequency

        newNode.left = left

        newNode.right = right

        insert newNode into queue

    return the remaining node as root
```

### Complexity Analysis

Let \(n\) be the number of distinct characters.

Using a Min-Priority Queue implemented with a Binary Heap:

- Building the initial heap: \(O(n)\)
- Repeatedly extracting two minimum nodes and inserting one combined node: \(O(n\log n)\)

Overall:

\[
\boxed{O(n\log n)}
\]

### Applications of Huffman Coding

- File compression
- ZIP compression
- JPEG encoding (in its entropy-coding stage)
- Data transmission
- Lossless compression systems

## 7. Optimal Reliability Allocation

### Introduction

Optimal Reliability Allocation is an optimization problem in which reliability must be distributed among different components of a system to maximize the overall reliability while satisfying a limited resource or cost constraint.

A system may contain several components. The reliability of the complete system depends on the reliability of its individual components and how they are connected.

### Basic Reliability Concepts

**Reliability:** The probability that a system or component performs its required function without failure for a specified period under stated conditions.

**Series System:** All components must work for the entire system to work.

For independent components:

\[
R_s=R_1\times R_2\times \cdots \times R_n
\]

**Parallel System:** The system works if at least one component works.

For independent components:

\[
R_p=1-\prod_{i=1}^{n}(1-R_i)
\]

### Example: Parallel Components

Suppose two independent components have reliability:

\[
R_1=0.9,\quad R_2=0.8
\]

The overall reliability of the parallel system is:

\[
R_p=1-(1-0.9)(1-0.8)
\]

\[
=1-(0.1\times0.2)
\]

\[
\boxed{R_p=0.98}
\]

### Reliability Allocation Problem

Suppose we have a limited budget and different options for improving component reliability.

The objective is to select the combination of reliability improvements that maximizes overall system reliability without exceeding the available budget.

A general mathematical formulation is:

\[
\text{Maximize } R_{\text{system}}
\]

Subject to:

\[
\sum_{i=1}^{n}c_i(x_i)\leq C
\]

Where:

- \(x_i\) = Selected reliability level for component \(i\).
- \(c_i(x_i)\) = Cost of achieving that reliability.
- \(C\) = Total available budget.

### Greedy Approach

A greedy strategy may select the reliability improvement that gives the greatest increase in reliability per unit cost.

\[
\text{Efficiency}=
\frac{\text{Increase in Reliability}}{\text{Additional Cost}}
\]

However, this is a possible heuristic, not a universal guarantee of optimality. Whether it is correct depends on the mathematical structure of the reliability allocation problem.

**Important:** Reliability allocation problems may also be solved using Dynamic Programming or other optimization methods when a simple greedy-choice property does not hold.

## 8. Greedy Method vs Dynamic Programming

| Basis | Greedy Method | Dynamic Programming |
|---|---|---|
| Decision | Makes a locally optimal choice | Evaluates and stores subproblem solutions |
| Previous Choices | Usually not reconsidered | Stored results are reused |
| Subproblems | Often independent | Often overlapping |
| Optimality | Depends on greedy-choice property | Guaranteed when the DP recurrence correctly models the problem |
| Memory | Usually less | Often requires more memory |
| Examples | Fractional Knapsack, Huffman Coding | 0/1 Knapsack, Matrix Chain Multiplication |

## 9. Applications of Greedy Algorithms

| Algorithm / Problem | Greedy Strategy |
|---|---|
| Fractional Knapsack | Select highest profit-to-weight ratio |
| Huffman Coding | Combine two minimum-frequency nodes |
| Prim's Algorithm | Select minimum-weight edge connecting the tree to a new vertex |
| Kruskal's Algorithm | Select minimum-weight edge that does not form a cycle |
| Dijkstra's Algorithm | Select the unvisited vertex with minimum tentative distance |
| Activity Selection | Select the compatible activity with earliest finishing time |
| Job Sequencing | Schedule jobs to maximize profit within deadlines |

**Note:** Dijkstra's algorithm requires non-negative edge weights.

## 10. Advantages of Greedy Method

1. Easy to understand and implement.
2. Often provides efficient solutions.
3. Usually requires less memory than Dynamic Programming.
4. Useful for optimization problems.
5. Can produce optimal solutions when the required properties hold.

## 11. Disadvantages of Greedy Method

1. Does not always produce a globally optimal solution.
2. A locally optimal choice may lead to a poor final solution.
3. Previous choices are generally not reconsidered.
4. Proving correctness can be difficult.
5. A greedy strategy must be designed carefully for each problem.

## 12. Important Exam Facts

1. Greedy Method selects the locally optimal choice at each step.
2. Greedy algorithms construct solutions incrementally.
3. Greedy-choice property is important for proving greedy optimality.
4. Optimal substructure means optimal solutions contain optimal subproblem solutions.
5. Fractional Knapsack is optimally solved using the Greedy Method.
6. 0/1 Knapsack is commonly solved using Dynamic Programming.
7. In Fractional Knapsack, selection is based on profit-to-weight ratio.
8. Huffman Coding was developed by David A. Huffman in 1952.
9. Huffman Coding is a lossless compression algorithm.
10. Huffman Codes are prefix-free.
11. Huffman Coding uses a Binary Tree.
12. A Min-Priority Queue is used in the standard Huffman algorithm.
13. Huffman Coding combines the two minimum-frequency nodes at each step.
14. Huffman Coding has \(O(n\log n)\) time complexity using a Binary Heap.
15. In a series system, all components must work.
16. In a parallel system, at least one component must work.
17. Greedy algorithms do not always guarantee an optimal solution.
18. The standard profit-to-weight greedy strategy fails for some 0/1 Knapsack instances.

## 13. Quick Revision

| Topic | Key Point |
|---|---|
| Greedy Method | Locally optimal choice |
| Greedy-Choice Property | Local optimum can lead to global optimum |
| Optimal Substructure | Optimal solution contains optimal subproblem solutions |
| Fractional Knapsack | Greedy |
| 0/1 Knapsack | Dynamic Programming |
| Profit/Weight Ratio | \(P_i/W_i\) |
| Huffman Coding | Lossless compression |
| Huffman Developer | David A. Huffman |
| Huffman Year | 1952 |
| Huffman Data Structure | Min-Priority Queue |
| Huffman Code | Prefix-free |
| Huffman Complexity | \(O(n\log n)\) |
| Series Reliability | Product of component reliabilities |
| Parallel Reliability | \(1-\prod(1-R_i)\) |

---

**The Dheeraj Academy – Making Complex Concepts Simple.**
