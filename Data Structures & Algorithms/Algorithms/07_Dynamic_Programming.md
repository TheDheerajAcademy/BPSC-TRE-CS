**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter-7: Dynamic Programming, Backtracking and Branch and Bound

# PART A: DYNAMIC PROGRAMMING

## 1. Introduction to Dynamic Programming

**Dynamic Programming (DP)** is an algorithm design technique used to solve complex problems by dividing them into smaller overlapping subproblems and storing their results to avoid repeated calculations.

The main idea is:

- Divide the problem into smaller subproblems.
- Solve each subproblem.
- Store the result.
- Reuse the stored result whenever required.
- Combine the results to obtain the optimal solution.

Dynamic Programming is particularly useful for optimization problems.

### Example: Fibonacci Series

The Fibonacci series is:

\[
0,1,1,2,3,5,8,13,21,\ldots
\]

Mathematical recurrence:

\[
F(n)=F(n-1)+F(n-2)
\]

Base cases:

\[
F(0)=0,\quad F(1)=1
\]

A simple recursive solution repeatedly calculates the same Fibonacci values.

For example, calculating \(F(5)\) requires calculating \(F(3)\) and \(F(2)\) multiple times.

Dynamic Programming stores previously calculated values and avoids repeated work.

### Recursive Approach vs Dynamic Programming

| Basis | Simple Recursion | Dynamic Programming |
|---|---|---|
| Calculation | May calculate the same subproblem repeatedly | Stores and reuses results |
| Memory | Usually uses recursion stack | Uses tables or memoization |
| Efficiency | Can be inefficient for overlapping subproblems | Often significantly faster |
| Approach | Recursive calls | Memoization or Tabulation |
| Example | Recursive Fibonacci | DP Fibonacci |

## 2. Properties of Dynamic Programming

Two important properties are required for the standard Dynamic Programming approach.

### 2.1 Overlapping Subproblems

A problem has overlapping subproblems when the same smaller problems are solved repeatedly.

**Example:** Fibonacci series.

\[
F(5)=F(4)+F(3)
\]

\[
F(4)=F(3)+F(2)
\]

Here, \(F(3)\) is calculated more than once in simple recursion.

Dynamic Programming stores the result of \(F(3)\) and reuses it.

### 2.2 Optimal Substructure

A problem has optimal substructure if an optimal solution to the complete problem can be constructed using optimal solutions to its smaller subproblems.

**Examples:**
- 0/1 Knapsack
- Shortest Path
- Matrix Chain Multiplication
- Resource Allocation

## 3. Approaches to Dynamic Programming

There are two major approaches:

1. Top-Down Approach (Memoization)
2. Bottom-Up Approach (Tabulation)

### 3.1 Top-Down Approach – Memoization

In this approach:

- Start with the original problem.
- Solve it recursively.
- Store the result of each solved subproblem.
- Reuse stored results when the same subproblem appears again.

Example:

```text
Fibonacci(n):

    if n <= 1:
        return n

    if memo[n] is already calculated:
        return memo[n]

    memo[n] = Fibonacci(n-1) + Fibonacci(n-2)

    return memo[n]
```

**Important:** Memoization is a top-down Dynamic Programming technique.

### 3.2 Bottom-Up Approach – Tabulation

In this approach:

- Start by solving the smallest subproblems.
- Store their results in a table.
- Use the stored results to solve larger subproblems.
- Continue until the final problem is solved.

Example:

```text
Fibonacci(n):

    dp[0] = 0
    dp[1] = 1

    for i = 2 to n:

        dp[i] = dp[i-1] + dp[i-2]

    return dp[n]
```

**Important:** Tabulation is a bottom-up Dynamic Programming technique.

### Memoization vs Tabulation

| Basis | Memoization | Tabulation |
|---|---|---|
| Approach | Top-Down | Bottom-Up |
| Technique | Recursion | Iteration |
| Storage | Stores calculated results | Stores results in a table |
| Calculation | Usually computes only required states | Usually computes all states in the chosen table |
| Recursion Stack | Required in recursive implementation | Not required |
| Performance | Has recursive function-call overhead | Often avoids recursive overhead |

## 4. Steps to Solve a Dynamic Programming Problem

1. Identify whether the problem has overlapping subproblems.
2. Identify the optimal substructure.
3. Define the DP state.
4. Formulate the recurrence relation.
5. Identify the base cases.
6. Calculate and store the subproblem results.
7. Obtain the final answer from the DP table.

## 5. 0/1 Knapsack Using Dynamic Programming

### Definition

The **0/1 Knapsack Problem** is an optimization problem in which we are given a collection of items, each having a weight and a profit.

We must select items to maximize the total profit without exceeding the capacity of the knapsack.

Each item can either be selected completely or not selected.

Fractions of items are not allowed.

### Mathematical Formulation

Maximize:

\[
\sum_{i=1}^{n}p_i x_i
\]

Subject to:

\[
\sum_{i=1}^{n}w_i x_i\leq W
\]

Where:

- \(p_i\) = Profit of item \(i\).
- \(w_i\) = Weight of item \(i\).
- \(x_i\in\{0,1\}\).
- \(W\) = Knapsack capacity.

### DP State

Let:

\[
DP[i][w]
\]

represent the maximum profit obtainable using the first \(i\) items with knapsack capacity \(w\).

### Recurrence Relation

If the weight of the current item is greater than the available capacity:

\[
DP[i][w]=DP[i-1][w]
\]

Otherwise:

\[
DP[i][w]=\max
\begin{cases}
DP[i-1][w]\\
p_i+DP[i-1][w-w_i]
\end{cases}
\]

The two choices are:

1. Do not select the item.
2. Select the item.

### Base Conditions

\[
DP[0][w]=0
\]

\[
DP[i][0]=0
\]

### Example

Knapsack capacity = 5 kg.

| Item | Weight | Profit |
|---|---:|---:|
| A | 2 kg | ₹12 |
| B | 3 kg | ₹20 |
| C | 4 kg | ₹25 |

### DP Table

| Items / Capacity | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| No item | 0 | 0 | 0 | 0 | 0 | 0 |
| A | 0 | 0 | 12 | 12 | 12 | 12 |
| A, B | 0 | 0 | 12 | 20 | 20 | 32 |
| A, B, C | 0 | 0 | 12 | 20 | 25 | 32 |

Maximum profit:

\[
\boxed{₹32}
\]

Selected items:

- Item A: Weight = 2 kg, Profit = ₹12.
- Item B: Weight = 3 kg, Profit = ₹20.

Total weight:

\[
2+3=5\text{ kg}
\]

Total profit:

\[
12+20=\boxed{₹32}
\]

### Pseudocode

```text
Knapsack(W, weights, profits, n):

    create DP table of size (n+1) x (W+1)

    for i = 0 to n:
        for w = 0 to W:

            if i == 0 or w == 0:
                DP[i][w] = 0

            else if weights[i] <= w:

                DP[i][w] = max(
                    profits[i] + DP[i-1][w-weights[i]],
                    DP[i-1][w]
                )

            else:

                DP[i][w] = DP[i-1][w]

    return DP[n][W]
```

### Complexity Analysis

| Complexity | Value |
|---|---|
| Time Complexity | \(O(nW)\) |
| Space Complexity | \(O(nW)\) |

Where:
- \(n\) = Number of items.
- \(W\) = Knapsack capacity.

**Important:** The \(O(nW)\) algorithm is pseudo-polynomial, not polynomial in the number of input bits.

## 6. All-Pairs Shortest Path Problem

### Definition

The **All-Pairs Shortest Path (APSP)** problem finds the shortest distance between every pair of vertices in a weighted graph.

Unlike Single Source Shortest Path, it calculates shortest distances for all possible source-destination pairs.

Two important algorithms related to this topic are:

1. Floyd-Warshall Algorithm
2. Warshall's Algorithm

**Important:** Floyd-Warshall finds shortest path distances, whereas Warshall's Algorithm finds the transitive closure of a directed graph.

## 7. Floyd-Warshall Algorithm

### Definition

**Floyd-Warshall Algorithm** is a Dynamic Programming algorithm used to find the shortest paths between all pairs of vertices in a weighted graph.

It supports negative edge weights but does not produce meaningful finite shortest distances when a negative-weight cycle exists.

### Characteristics

1. It solves the All-Pairs Shortest Path problem.
2. It uses Dynamic Programming.
3. It supports negative edge weights.
4. It can detect negative-weight cycles.
5. It uses an adjacency matrix.
6. Its time complexity is \(O(V^3)\).

### Basic Idea

The algorithm considers each vertex as an intermediate vertex.

For every pair of vertices \(i\) and \(j\), it checks whether travelling through an intermediate vertex \(k\) gives a shorter path.

### Recurrence Relation

\[
D^{(k)}[i][j]=
\min\left(
D^{(k-1)}[i][j],
D^{(k-1)}[i][k]+D^{(k-1)}[k][j]
\right)
\]

Where:

- \(D[i][j]\) = Shortest distance from vertex \(i\) to vertex \(j\).
- \(k\) = Intermediate vertex.

### Initialization

- Distance from a vertex to itself = 0.
- Direct edge weight = Given edge weight.
- If no direct edge exists = Infinity.

### Example

Consider the following initial distance matrix:

\[
D=
\begin{bmatrix}
0&5&\infty\\
\infty&0&3\\
2&\infty&0
\end{bmatrix}
\]

This represents:

- A → B = 5
- B → C = 3
- C → A = 2

Initially, there is no direct edge from A to C.

But the path A → B → C has cost:

\[
5+3=8
\]

After considering intermediate vertices, the final shortest distance matrix becomes:

\[
D=
\begin{bmatrix}
0&5&8\\
5&0&3\\
2&7&0
\end{bmatrix}
\]

### Pseudocode

```text
FloydWarshall(D, V):

    for k = 1 to V:

        for i = 1 to V:

            for j = 1 to V:

                D[i][j] = min(
                    D[i][j],
                    D[i][k] + D[k][j]
                )

    return D
```

### Complexity Analysis

There are three nested loops, each running \(V\) times.

Time complexity:

\[
\boxed{O(V^3)}
\]

Space complexity:

\[
\boxed{O(V^2)}
\]

### Negative Cycle Detection

After completing the algorithm, check the diagonal elements of the distance matrix.

If:

\[
D[i][i]<0
\]

for any vertex \(i\), a negative-weight cycle exists.

**Important:** Floyd-Warshall can detect negative cycles, but shortest distances involving such cycles are not finite.

## 8. Warshall's Algorithm

### Definition

**Warshall's Algorithm** is a Dynamic Programming algorithm used to calculate the transitive closure of a directed graph.

It determines whether a path exists between every pair of vertices.

### What is Transitive Closure?

The transitive closure of a directed graph represents reachability between every pair of vertices.

If a path exists from vertex \(i\) to vertex \(j\), then:

\[
T[i][j]=1
\]

Otherwise:

\[
T[i][j]=0
\]

### Example

Consider the directed graph:

```text
A ----> B ----> C
```

Initially, the adjacency matrix is:

\[
A=
\begin{bmatrix}
0&1&0\\
0&0&1\\
0&0&0
\end{bmatrix}
\]

There is a path from A to C through B.

Therefore, the transitive closure is:

\[
T=
\begin{bmatrix}
0&1&1\\
0&0&1\\
0&0&0
\end{bmatrix}
\]

### Recurrence Relation

\[
T^{(k)}[i][j]=T^{(k-1)}[i][j]
\lor
\left(T^{(k-1)}[i][k]\land T^{(k-1)}[k][j]\right)
\]

Where:

- \(\lor\) represents logical OR.
- \(\land\) represents logical AND.
- \(k\) represents the intermediate vertex.

### Pseudocode

```text
Warshall(A, V):

    T = A

    for i = 1 to V:
        T[i][i] = 1

    for k = 1 to V:

        for i = 1 to V:

            for j = 1 to V:

                T[i][j] = T[i][j] OR
                          (T[i][k] AND T[k][j])

    return T
```

### Complexity Analysis

Time complexity:

\[
\boxed{O(V^3)}
\]

Space complexity:

\[
\boxed{O(V^2)}
\]

## 9. Floyd-Warshall vs Warshall's Algorithm

| Basis | Floyd-Warshall | Warshall |
|---|---|---|
| Objective | Find shortest distances | Find reachability |
| Problem | All-Pairs Shortest Path | Transitive Closure |
| Data | Weighted distance matrix | Boolean adjacency matrix |
| Operation | Minimum and Addition | OR and AND |
| Recurrence | Minimum distance through k | Reachability through k |
| Time Complexity | \(O(V^3)\) | \(O(V^3)\) |
| Space Complexity | \(O(V^2)\) | \(O(V^2)\) |
| Output | Shortest distance matrix | Reachability matrix |

**Exam Tip:** Both algorithms use three nested loops and Dynamic Programming, but their objectives and operations are different.

## 10. Resource Allocation Problem Using Dynamic Programming

### Definition

The **Resource Allocation Problem** is an optimization problem in which a limited quantity of resources must be distributed among different activities or projects to maximize total profit or benefit.

Resources may include:

- Money
- Time
- Machines
- Workers
- Raw materials

### Example

Suppose a company has 5 units of resources and three projects.

The profit obtained from allocating different resource units is:

| Resource Units | Project A | Project B | Project C |
|---|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 1 | 5 | 4 | 6 |
| 2 | 9 | 8 | 10 |
| 3 | 12 | 11 | 13 |
| 4 | 14 | 15 | 16 |
| 5 | 15 | 18 | 19 |

We need to distribute all 5 resource units among the three projects to maximize total profit.

### DP State

Let:

\[
DP[i][r]
\]

represent the maximum profit obtainable by allocating \(r\) resource units among the first \(i\) projects.

### Recurrence Relation

\[
DP[i][r]=
\max_{0\leq x\leq r}
\left\{
DP[i-1][r-x]+P_i(x)
\right\}
\]

Where:

- \(i\) = Current project.
- \(r\) = Available resources.
- \(x\) = Resources allocated to the current project.
- \(P_i(x)\) = Profit obtained by allocating \(x\) resources to project \(i\).

### One Optimal Allocation

Allocate:

- 1 unit to Project A → Profit = 5.
- 0 units to Project B → Profit = 0.
- 4 units to Project C → Profit = 16.

Total resources:

\[
1+0+4=5
\]

Total profit:

\[
5+0+16=\boxed{21}
\]

This allocation is optimal for the given table.

### Complexity

For \(n\) projects and \(R\) resource units, the basic DP approach considers up to \(R+1\) allocations for each state.

Time complexity:

\[
O(nR^2)
\]

Space complexity:

\[
O(nR)
\]

**Note:** The exact complexity depends on the resource model and the number of possible allocation choices.

# PART B: BACKTRACKING

## 11. Introduction to Backtracking

**Backtracking** is an algorithm design technique that solves problems by building a solution step by step and abandoning a partial solution as soon as it becomes clear that it cannot lead to a valid complete solution.

It follows the principle of:

1. Make a choice.
2. Check whether the choice is valid.
3. Continue if valid.
4. Undo the choice if it does not lead to a solution.
5. Try another choice.

Backtracking is commonly implemented using recursion and Depth First Search (DFS).

### Example

Suppose we want to solve a maze.

- Move in one direction.
- If the path is valid, continue.
- If a dead end is reached, return to the previous position.
- Try another possible direction.

This process is called Backtracking.

## 12. General Algorithm of Backtracking

```text
Backtracking(solution):

    if solution is complete:

        print solution

        return

    for each possible choice:

        if choice is valid:

            make the choice

            Backtracking(solution)

            undo the choice
```

### Important Terms

| Term | Meaning |
|---|---|
| State Space Tree | Tree representing all possible choices |
| Feasible Solution | Solution satisfying all constraints |
| Promising Node | Node that may lead to a valid solution |
| Non-Promising Node | Node that cannot lead to a valid solution |
| Backtrack | Undo a choice and return to an earlier state |
| Pruning | Eliminating unnecessary search branches |

## 13. State Space Tree

A **State Space Tree** is a tree representing all possible states or combinations considered while solving a problem.

- Root node represents the initial state.
- Internal nodes represent partial solutions.
- Leaf nodes represent complete or terminal solutions.
- Branches represent possible choices.

Backtracking explores the state space tree using DFS and prunes non-promising branches.

## 14. N-Queen Problem

### Definition

The **N-Queen Problem** is a constraint satisfaction problem in which we have to place N queens on an N × N chessboard so that no two queens attack each other.

A queen can attack another queen in:

1. Same row.
2. Same column.
3. Same diagonal.

Therefore, no two queens can share the same row, column, or diagonal.

### Example: 4-Queen Problem

For a 4 × 4 chessboard, four queens must be placed without attacking each other.

One valid arrangement is:

```text
. Q . .
. . . Q
Q . . .
. . Q .
```

Here:

- Q represents a queen.
- . represents an empty square.

Queen positions:

\[
(1,2),(2,4),(3,1),(4,3)
\]

### Backtracking Approach

1. Start from the first row.
2. Place a queen in a safe column.
3. Move to the next row.
4. Check whether the position is safe.
5. If safe, place the queen.
6. If no safe position exists, remove the previously placed queen.
7. Try another column.
8. Continue until all N queens are placed.

### Pseudocode

```text
NQueen(row):

    if row == N:

        print solution

        return true

    for col = 0 to N-1:

        if IsSafe(row, col):

            place queen at (row, col)

            if NQueen(row + 1):

                return true

            remove queen from (row, col)

    return false
```

### Conditions for Safe Position

A position is safe if:

- No queen exists in the same column.
- No queen exists in the upper-left diagonal.
- No queen exists in the upper-right diagonal.

Since queens are placed row by row, checking previous rows is sufficient.

### Complexity Analysis

A simple backtracking implementation has an upper-bound search complexity of approximately:

\[
O(N!)
\]

This bound assumes that one queen is placed per row and previously used columns are excluded.

Auxiliary space:

\[
O(N)
\]

excluding the board representation and any additional solution storage.

### Important Facts

- The 4-Queen problem has exactly 2 solutions when rotations and reflections are counted as distinct arrangements.
- The 2-Queen and 3-Queen problems have no solutions.
- The 1-Queen problem has one solution.

## 15. Graph Coloring Problem

### Definition

The **Graph Coloring Problem** is the problem of assigning colors to the vertices of a graph such that no two adjacent vertices have the same color.

The objective may be to color a graph using the minimum number of colors.

### Important Terms

**Adjacent Vertices:** Two vertices connected by an edge.

**Chromatic Number:** The minimum number of colors required to color a graph so that adjacent vertices have different colors.

It is represented by:

\[
\chi(G)
\]

### Example

Consider a triangle graph:

```text
       A
      / \
     /   \
    B-----C
```

Every vertex is adjacent to the other two vertices.

Therefore, three different colors are required.

\[
\boxed{\chi(G)=3}
\]

### Backtracking Approach

1. Select a vertex.
2. Assign a valid color.
3. Move to the next vertex.
4. Check whether the color conflicts with any adjacent vertex.
5. If valid, continue.
6. If no valid color is available, backtrack.
7. Continue until all vertices are colored.

### Pseudocode

```text
GraphColoring(vertex):

    if vertex == V:

        print coloring

        return true

    for color = 1 to M:

        if IsSafe(vertex, color):

            assign color to vertex

            if GraphColoring(vertex + 1):

                return true

            remove color from vertex

    return false
```

Where:

- \(V\) = Number of vertices.
- \(M\) = Maximum number of available colors.

### Complexity Analysis

For \(V\) vertices and \(M\) colors, a simple implementation may explore:

\[
\boxed{O(M^V)}
\]

possible color assignments in the worst case.

Auxiliary space:

\[
O(V)
\]

excluding the graph representation.

### Applications

- Examination timetable scheduling.
- Register allocation in compilers.
- Frequency assignment.
- Map coloring.
- Scheduling problems.

## 16. Hamiltonian Cycle Problem

### Definition

A **Hamiltonian Cycle** is a cycle in a graph that visits every vertex exactly once and returns to the starting vertex.

### Example

Consider a graph:

```text
       A
      / \
     B   D
      \ /
       C
```

One Hamiltonian Cycle is:

\[
A\rightarrow B\rightarrow C\rightarrow D\rightarrow A
\]

All four vertices are visited exactly once before returning to A.

### Hamiltonian Path vs Hamiltonian Cycle

| Basis | Hamiltonian Path | Hamiltonian Cycle |
|---|---|---|
| Definition | Visits every vertex exactly once | Visits every vertex exactly once and returns to start |
| Return to Start | Not required | Required |
| Forms a Cycle | Not necessarily | Yes |
| Edges | Usually \(V-1\) edges | \(V\) edges for a simple cycle |

### Backtracking Approach

1. Start from a selected vertex.
2. Add an adjacent unvisited vertex.
3. Check whether the selected vertex is valid.
4. Continue until all vertices are included.
5. Check whether the last vertex is connected to the starting vertex.
6. If not, backtrack and try another vertex.

### Pseudocode

```text
Hamiltonian(pos):

    if pos == V:

        if edge(path[V-1], path[0]) exists:

            print path

            return true

        return false

    for each vertex v:

        if IsSafe(v, pos):

            path[pos] = v

            if Hamiltonian(pos + 1):

                return true

            path[pos] = NIL

    return false
```

### Complexity Analysis

The worst-case time complexity of a basic backtracking approach is:

\[
\boxed{O(V!)}
\]

Auxiliary space:

\[
O(V)
\]

excluding the graph representation.

### Applications

- Route planning.
- Scheduling.
- Circuit design.
- Combinatorial optimization.

## 17. Sum of Subsets Problem

### Definition

The **Sum of Subsets Problem** is a problem in which we are given a set of positive integers and a target sum.

We have to find all subsets whose elements add up to the given target.

### Example

Given set:

\[
S=\{5,10,12,13,15,18\}
\]

Target sum:

\[
M=30
\]

Find subsets whose sum is 30.

Possible solutions include:

\[
\{5,10,15\}
\]

\[
\{5,12,13\}
\]

\[
\{12,18\}
\]

Each of these subsets has a total sum of 30.

### Backtracking Approach

For every element, we have two choices:

1. Include the element.
2. Exclude the element.

If the current sum exceeds the target, the branch can be pruned because all remaining elements are positive.

If the current sum equals the target, a solution is found.

### Pseudocode

```text
SumOfSubsets(index, currentSum):

    if currentSum == target:

        print selected subset

        return

    if index == n:

        return

    if currentSum > target:

        return

    include S[index]

    SumOfSubsets(index + 1, currentSum + S[index])

    exclude S[index]

    SumOfSubsets(index + 1, currentSum)
```

### Complexity Analysis

For \(n\) elements, each element has two choices: include or exclude.

Worst-case time complexity:

\[
\boxed{O(2^n)}
\]

Auxiliary recursion space:

\[
O(n)
\]

### Applications

- Combinatorial optimization.
- Resource selection.
- Financial allocation.
- Subset selection problems.

# PART C: BRANCH AND BOUND

## 18. Introduction to Branch and Bound

**Branch and Bound** is an algorithm design technique used to solve optimization problems by systematically exploring possible solutions and eliminating branches that cannot produce a better solution than the best one already found.

It is commonly used for problems that involve finding an optimal solution among many possible combinations.

### Main Idea

Branch and Bound uses two major operations:

1. **Branching:** Divide the problem into smaller subproblems.
2. **Bounding:** Calculate a bound on the best possible solution obtainable from each subproblem.

If a subproblem cannot improve the current best solution, it is discarded.

### Example

Suppose we want to find the minimum-cost route among many possible routes.

Instead of exploring every possible route completely:

- Generate partial routes.
- Calculate a lower bound on the cost of completing each route.
- Discard routes whose lower bound is already greater than or equal to the best complete route found.

This reduces unnecessary search.

## 19. Important Terms in Branch and Bound

| Term | Meaning |
|---|---|
| Branching | Dividing a problem into subproblems |
| Bounding | Calculating an upper or lower bound |
| Live Node | A generated node that may still be explored |
| Dead Node | A node that will not be explored further |
| E-Node | The node currently selected for expansion |
| State Space Tree | Tree of possible solution states |
| Incumbent | Best feasible solution found so far |
| Pruning | Eliminating a node or branch |

### Types of Nodes

**1. Live Node:** A node that has been generated but not yet expanded.

**2. E-Node (Expansion Node):** A live node currently being expanded.

**3. Dead Node:** A node that has been fully explored or discarded and will not be expanded again.

## 20. Types of Branch and Bound

Common strategies include:

### 20.1 FIFO Branch and Bound

- Uses a Queue.
- Explores nodes in First-In-First-Out order.
- Similar to Breadth First Search.

### 20.2 LIFO Branch and Bound

- Uses a Stack.
- Explores the most recently generated node first.
- Similar to Depth First Search.

### 20.3 Least-Cost Branch and Bound

- Uses a Priority Queue.
- Selects the live node with the smallest lower-bound cost for minimization problems.
- Often used in optimization problems such as Travelling Salesman.

### Comparison

| Basis | FIFO | LIFO | Least-Cost |
|---|---|---|---|
| Data Structure | Queue | Stack | Priority Queue |
| Search Style | BFS-like | DFS-like | Best-bound-first |
| Node Selection | Oldest live node | Newest live node | Lowest-bound live node |
| Main Principle | Arrival order | Reverse arrival order | Bound value |

## 21. Travelling Salesman Problem (TSP)

### Definition

The **Travelling Salesman Problem (TSP)** is an optimization problem in which a salesperson must visit every city exactly once and return to the starting city while minimizing the total travelling cost.

### Objective

Find a minimum-cost Hamiltonian cycle in a weighted graph.

### Example

Suppose there are four cities:

A, B, C and D.

The salesperson must:

1. Start from A.
2. Visit B, C and D exactly once.
3. Return to A.
4. Minimize the total travel cost.

One possible route:

\[
A\rightarrow B\rightarrow C\rightarrow D\rightarrow A
\]

Total cost:

\[
C(A,B)+C(B,C)+C(C,D)+C(D,A)
\]

The best route is the one with the minimum total cost.

### Why is TSP Difficult?

For \(n\) cities, the number of possible tours can grow factorially.

If the starting city is fixed, the number of possible tours in a complete symmetric graph is:

\[
\frac{(n-1)!}{2}
\]

For a directed complete graph, fixing the starting city gives:

\[
(n-1)!
\]

This makes exhaustive search expensive for large instances.

### Branch and Bound Approach

1. Start with an initial city.
2. Generate possible next-city choices.
3. Calculate a lower bound for each partial route.
4. Select a promising live node.
5. Expand the selected node.
6. Discard branches whose lower bound cannot improve the current best tour.
7. Continue until the optimal tour is established.

### Pseudocode

```text
TSP_BranchAndBound():

    find an initial feasible tour

    bestCost = cost of initial tour

    insert initial state into priority queue

    while priority queue is not empty:

        node = remove node with minimum lower bound

        if node.lowerBound >= bestCost:

            continue

        generate possible next-city choices

        for each child:

            calculate child.lowerBound

            if child completes a valid tour:

                if child.cost < bestCost:

                    bestCost = child.cost

                    save child tour

            else if child.lowerBound < bestCost:

                insert child into priority queue

    return best tour
```

### Complexity Analysis

Branch and Bound can reduce the search space significantly, but it does not guarantee polynomial-time performance.

Worst-case time complexity remains exponential or factorial, depending on the implementation and problem representation.

For TSP, exhaustive enumeration has factorial growth.

**Important:** TSP is an NP-Hard optimization problem.

## 22. 0/1 Knapsack Using Branch and Bound

Branch and Bound can also solve the 0/1 Knapsack problem.

### Approach

For each item, create two branches:

1. Include the item.
2. Exclude the item.

Calculate an upper bound on the maximum possible profit from each branch.

If the upper bound of a branch is not greater than the best profit already found, discard that branch.

### Upper Bound

A common method is to calculate the upper bound using the Fractional Knapsack relaxation.

The fractional solution gives an optimistic upper bound because it allows fractions of remaining items.

### Example

Suppose:

| Item | Weight | Profit |
|---|---:|---:|
| A | 2 | 40 |
| B | 3 | 50 |
| C | 4 | 65 |

Knapsack capacity = 5.

Possible selections:

- A + B: Weight = 5, Profit = 90.
- A + C: Weight = 6, Not feasible.
- B + C: Weight = 7, Not feasible.

Best feasible selection:

\[
\boxed{\text{Maximum Profit}=90}
\]

Branch and Bound explores include/exclude decisions and prunes branches that cannot beat the current best profit.

### Complexity

Worst-case time complexity:

\[
O(2^n)
\]

The actual number of explored nodes may be much smaller because of bounding and pruning.

## 23. Backtracking vs Branch and Bound

| Basis | Backtracking | Branch and Bound |
|---|---|---|
| Main Objective | Find feasible solutions or all solutions | Find an optimal solution |
| Approach | Explores choices and backtracks when constraints fail | Explores choices and prunes using bounds |
| Pruning | Based on feasibility or constraints | Based on objective-function bounds |
| Search | Commonly DFS | FIFO, LIFO or Least-Cost |
| Data Structure | Usually recursion stack | Queue, Stack or Priority Queue |
| Typical Problems | N-Queen, Graph Coloring, Hamiltonian Cycle | TSP, 0/1 Knapsack |
| Optimization | Not necessarily focused on optimization | Primarily used for optimization |

**Important:** Both techniques explore a state space tree and eliminate unpromising branches, but their pruning criteria differ.

## 24. Dynamic Programming vs Backtracking vs Branch and Bound

| Basis | Dynamic Programming | Backtracking | Branch and Bound |
|---|---|---|---|
| Main Idea | Store and reuse subproblem results | Explore choices and undo invalid choices | Explore choices and prune using bounds |
| Objective | Often optimization | Feasibility or enumeration | Optimization |
| Subproblems | Usually overlapping | May or may not overlap | Usually explores a search tree |
| Storage | DP table or memoization | Recursion stack | Live-node data structure |
| Pruning | Avoids repeated calculations | Uses constraint violations | Uses objective-function bounds |
| Examples | 0/1 Knapsack, Floyd-Warshall | N-Queen, Graph Coloring | TSP, 0/1 Knapsack |

# 25. Important Complexity Comparison

| Problem / Algorithm | Technique | Time Complexity |
|---|---|---|
| Fibonacci using DP | Dynamic Programming | \(O(n)\) |
| 0/1 Knapsack | Dynamic Programming | \(O(nW)\) |
| Floyd-Warshall | Dynamic Programming | \(O(V^3)\) |
| Warshall | Dynamic Programming | \(O(V^3)\) |
| Resource Allocation | Dynamic Programming | \(O(nR^2)\) for the basic recurrence |
| N-Queen | Backtracking | \(O(N!)\) upper bound for the row-wise approach |
| Graph Coloring | Backtracking | \(O(M^V)\) |
| Hamiltonian Cycle | Backtracking | \(O(V!)\) |
| Sum of Subsets | Backtracking | \(O(2^n)\) |
| TSP | Branch and Bound | Exponential/factorial worst case |
| 0/1 Knapsack | Branch and Bound | \(O(2^n)\) worst case |

Where:

- \(n\) = Number of items or elements.
- \(W\) = Knapsack capacity.
- \(V\) = Number of vertices.
- \(M\) = Number of available colors.
- \(R\) = Number of resource units.

# 26. Important Exam Facts

1. Dynamic Programming stores and reuses subproblem results.
2. Dynamic Programming is useful for overlapping subproblems.
3. Optimal substructure is an important DP property.
4. Memoization is a Top-Down approach.
5. Tabulation is a Bottom-Up approach.
6. 0/1 Knapsack can be solved using Dynamic Programming.
7. The standard 0/1 Knapsack DP has \(O(nW)\) time complexity.
8. Floyd-Warshall solves the All-Pairs Shortest Path problem.
9. Floyd-Warshall supports negative edge weights.
10. Floyd-Warshall has \(O(V^3)\) time complexity.
11. A negative diagonal value after Floyd-Warshall indicates a negative-weight cycle.
12. Warshall's Algorithm calculates transitive closure.
13. Warshall uses logical OR and AND operations.
14. Floyd-Warshall uses minimum and addition operations.
15. Resource Allocation is an optimization problem.
16. Backtracking builds solutions incrementally.
17. Backtracking is commonly implemented using DFS.
18. N-Queen requires that no two queens attack each other.
19. Graph Coloring assigns different colors to adjacent vertices.
20. Chromatic Number is the minimum number of colors required for a proper graph coloring.
21. Hamiltonian Cycle visits every vertex exactly once and returns to the starting vertex.
22. Sum of Subsets finds subsets whose sum equals a target value.
23. Branch and Bound is primarily used for optimization problems.
24. Branch and Bound uses bounding functions to prune search branches.
25. FIFO Branch and Bound uses a Queue.
26. LIFO Branch and Bound uses a Stack.
27. Least-Cost Branch and Bound uses a Priority Queue.
28. Travelling Salesman Problem is NP-Hard.
29. TSP seeks a minimum-cost Hamiltonian cycle.
30. Branch and Bound does not guarantee polynomial-time complexity.
31. Both Backtracking and Branch and Bound use state space trees.
32. The pruning criteria of Backtracking and Branch and Bound are different.

# 27. Quick Revision

| Topic | Key Point |
|---|---|
| Dynamic Programming | Stores and reuses subproblem results |
| Overlapping Subproblems | Repeated subproblems |
| Optimal Substructure | Optimal solution contains optimal subproblem solutions |
| Memoization | Top-Down |
| Tabulation | Bottom-Up |
| 0/1 Knapsack DP | \(O(nW)\) |
| Floyd-Warshall | All-Pairs Shortest Path |
| Floyd-Warshall Complexity | \(O(V^3)\) |
| Warshall | Transitive Closure |
| Warshall Operations | OR and AND |
| Resource Allocation | Distribute limited resources optimally |
| Backtracking | Make choice, explore, undo |
| N-Queen | No two queens attack each other |
| Graph Coloring | Adjacent vertices have different colors |
| Chromatic Number | Minimum colors required |
| Hamiltonian Cycle | Visits all vertices once and returns to start |
| Sum of Subsets | Find subsets with target sum |
| Branch and Bound | Branching and bounding |
| FIFO | Queue |
| LIFO | Stack |
| Least-Cost | Priority Queue |
| TSP | Minimum-cost Hamiltonian cycle |
| TSP Complexity | Exponential/factorial worst case |

---

**The Dheeraj Academy – Making Complex Concepts Simple.**
