**The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter 7: Graphs

## 1. Introduction to Graph

A **Graph** is a non-linear data structure consisting of a set of vertices (nodes) and edges (connections between vertices).

A graph is mathematically represented as:

```text
G = (V, E)
```

Where:

- `G` = Graph
- `V` = Set of Vertices
- `E` = Set of Edges

### Example

```text
       A -------- B
       |          |
       |          |
       C -------- D
```

Vertices:

```text
V = {A, B, C, D}
```

Edges:

```text
E = {(A,B), (A,C), (B,D), (C,D)}
```

### Real-Life Applications

1. Social networks.
2. Computer networks.
3. Road maps.
4. Airline routes.
5. Web page linking.
6. GPS navigation.
7. Dependency management.
8. Communication networks.

---

## 2. Basic Terminology Used with Graphs

| Term | Definition |
|---|---|
| Vertex (Node) | Fundamental element of a graph |
| Edge | Connection between two vertices |
| Adjacent Vertices | Two vertices connected by an edge |
| Incident Edge | An edge connected to a vertex |
| Degree | Number of edges incident on a vertex in an undirected graph |
| In-Degree | Number of incoming edges in a directed graph |
| Out-Degree | Number of outgoing edges in a directed graph |
| Path | Sequence of vertices connected by edges |
| Path Length | Number of edges in a path |
| Simple Path | A path in which no vertex is repeated |
| Cycle | A path that starts and ends at the same vertex |
| Self-Loop | An edge connecting a vertex to itself |
| Parallel Edges | Multiple edges connecting the same pair of vertices |
| Connected Graph | A graph in which every pair of vertices has a path between them |
| Component | A maximal connected subgraph |
| Subgraph | A graph formed from a subset of vertices and edges |
| Bridge | An edge whose removal increases the number of connected components |
| Articulation Point | A vertex whose removal increases the number of connected components |

### Example

```text
       A ----- B
       |       |
       |       |
       C ----- D
```

- Degree of A = 2
- Degree of B = 2
- Degree of C = 2
- Degree of D = 2

### Handshaking Lemma

For an undirected graph:

```text
Sum of Degrees = 2 × Number of Edges
```

Mathematically:

```text
Σ deg(v) = 2E
```

**Important:** The sum of degrees of all vertices in an undirected graph is always even.

### Directed Graph Degree Formula

For a directed graph:

```text
Sum of In-Degrees = E
Sum of Out-Degrees = E
```

Therefore:

```text
Sum of In-Degrees + Sum of Out-Degrees = 2E
```

---

## 3. Types of Graphs

### A. Undirected Graph

An **Undirected Graph** is a graph in which edges do not have any direction.

If A is connected to B, then B is also connected to A.

```text
       A -------- B
        \        /
         \      /
            C
```

Example: Two-way road connections.

### B. Directed Graph (Digraph)

A **Directed Graph** is a graph in which every edge has a specific direction.

```text
       A ------> B
       ^         |
       |         v
       C <------ D
```

Example: One-way road connections and web page links.

### C. Weighted Graph

A **Weighted Graph** is a graph in which each edge has an associated weight or cost.

```text
       A ----5---- B
        \          /
         10       3
          \      /
             C
```

Weights may represent:

- Distance.
- Cost.
- Time.
- Network delay.

### D. Unweighted Graph

An **Unweighted Graph** is a graph in which edges do not have assigned weights.

```text
       A -------- B
        \        /
         \      /
            C
```

### E. Connected Graph

An undirected graph is connected if there is a path between every pair of vertices.

```text
       A ----- B
       |       |
       C ----- D
```

### F. Disconnected Graph

A graph is disconnected if at least one pair of vertices has no path connecting them.

```text
       A ----- B       C ----- D
```

### G. Complete Graph

A **Complete Graph** is a simple undirected graph in which every pair of distinct vertices is connected by an edge.

It is represented by:

```text
Kₙ
```

Number of edges:

```text
E = n(n - 1) / 2
```

Example: Complete graph with 4 vertices.

```text
          A
         /|\
        / | \
       B--|--C
        \ | /
         \|/
          D
```

A complete graph with n vertices has:

- Degree of every vertex = n - 1
- Number of edges = n(n - 1)/2

### H. Cyclic Graph

A graph containing at least one cycle is called a cyclic graph.

```text
       A ----- B
        \     /
         \   /
           C
```

Cycle:

```text
A -> B -> C -> A
```

### I. Acyclic Graph

A graph that contains no cycles is called an acyclic graph.

Example: A tree is a connected, undirected acyclic graph.

### J. Directed Acyclic Graph (DAG)

A **DAG** is a directed graph that contains no directed cycle.

Applications:

1. Task scheduling.
2. Course prerequisite management.
3. Dependency resolution.
4. Build systems.
5. Topological sorting.

### K. Regular Graph

A graph is called a regular graph if every vertex has the same degree.

If every vertex has degree `k`, it is called a k-regular graph.

Example:

A cycle graph with 4 vertices is 2-regular.

### L. Bipartite Graph

A **Bipartite Graph** is a graph whose vertices can be divided into two disjoint sets such that every edge connects a vertex from one set to a vertex from the other set.

There are no edges between vertices belonging to the same set.

Example:

```text
Set U          Set V

 A  ---------  1
 |             |
 B  ---------  2
  \           /
   \---------3
```

**Important:** A graph is bipartite if and only if it contains no odd-length cycle.

---

## 4. Classification of Graphs

| Graph Type | Main Property |
|---|---|
| Directed Graph | Edges have direction |
| Undirected Graph | Edges have no direction |
| Weighted Graph | Edges have weights |
| Unweighted Graph | Edges have no weights |
| Connected Graph | Every pair of vertices is connected by a path |
| Disconnected Graph | At least one pair is not connected |
| Complete Graph | Every pair of distinct vertices is connected |
| Cyclic Graph | Contains a cycle |
| Acyclic Graph | Contains no cycle |
| DAG | Directed and acyclic |
| Regular Graph | All vertices have equal degree |
| Bipartite Graph | Vertices divided into two sets |

---

## 5. Graph Representation

A graph can be represented in memory using different data structures.

The three important representations are:

1. Adjacency Matrix.
2. Adjacency List.
3. Adjacency Multilist.

---

## 6. Adjacency Matrix

An **Adjacency Matrix** is a two-dimensional array used to represent the connections between vertices.

For a graph with `n` vertices, the adjacency matrix has dimensions:

```text
n × n
```

If an edge exists between two vertices, the corresponding matrix position contains 1; otherwise, it contains 0.

### Example Graph

```text
       A ----- B
       |       |
       |       |
       C ----- D
```

Vertices:

```text
A, B, C, D
```

### Adjacency Matrix

|   | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 1 | 1 | 0 |
| B | 1 | 0 | 0 | 1 |
| C | 1 | 0 | 0 | 1 |
| D | 0 | 1 | 1 | 0 |

### Important Properties

1. For an undirected graph, the adjacency matrix is symmetric.
2. For a directed graph, the matrix may not be symmetric.
3. Diagonal elements are zero in a simple graph without self-loops.
4. For an undirected simple graph, the sum of all matrix elements is `2E`.
5. For a directed graph, the sum of all matrix elements is `E` when there are no multiple edges and each edge is represented once.

### Weighted Adjacency Matrix

For a weighted graph, the matrix stores edge weights instead of only 0 and 1.

Example:

```text
       A ----5---- B
        \         /
         10      3
          \     /
             C
```

|   | A | B | C |
|---|---:|---:|---:|
| A | 0 | 5 | 10 |
| B | 5 | 0 | 3 |
| C | 10 | 3 | 0 |

Some implementations use infinity (∞) or a special value to represent the absence of an edge.

### Advantages

1. Simple representation.
2. Checking whether an edge exists takes O(1) time.
3. Suitable for dense graphs.
4. Easy to implement.

### Disadvantages

1. Requires O(V²) memory.
2. Wastes space for sparse graphs.
3. Finding all adjacent vertices requires O(V) time.

---

## 7. Adjacency List

An **Adjacency List** represents a graph using a list of adjacent vertices for every vertex.

Each vertex maintains a list of all vertices connected to it.

### Example Graph

```text
       A ----- B
       |       |
       |       |
       C ----- D
```

### Adjacency List

```text
A -> B -> C
B -> A -> D
C -> A -> D
D -> B -> C
```

### Array Representation

| Vertex | Adjacent Vertices |
|---|---|
| A | B, C |
| B | A, D |
| C | A, D |
| D | B, C |

### Important Properties

1. For an undirected graph, every edge appears in two adjacency lists.
2. For a directed graph, an edge appears in the adjacency list of its source vertex.
3. Space complexity is O(V + E).
4. Suitable for sparse graphs.

### Advantages

1. Memory efficient for sparse graphs.
2. Easy to find all adjacent vertices.
3. Easy to traverse neighbouring vertices.
4. Supports dynamic graph representation.

### Disadvantages

1. Checking whether a particular edge exists may take O(degree of vertex) time.
2. More complex than an adjacency matrix.
3. Less convenient for dense graphs when frequent edge-existence checks are required.

---

## 8. Adjacency Multilist

An **Adjacency Multilist** is a graph representation mainly used for undirected graphs.

In this representation, each edge is stored only once, but the edge node is linked to the adjacency lists of both its endpoint vertices.

### Structure

An edge node generally contains:

- Information about the two endpoint vertices.
- Edge information or weight.
- Pointer to the next edge incident on the first vertex.
- Pointer to the next edge incident on the second vertex.

### Conceptual Representation

```text
Vertex Table

A --------\
           \
B ---------- Edge Node
           /
C --------/
```

The same edge node is accessed from the adjacency structures of both endpoint vertices.

### Advantages

1. Every undirected edge is stored only once.
2. Efficient for edge insertion and deletion.
3. Useful when edge information must be maintained.
4. Both endpoints can access the same edge record.

### Disadvantages

1. Implementation is complex.
2. Pointer management is difficult.
3. Less commonly used than adjacency matrix and adjacency list.

### Adjacency Matrix vs Adjacency List vs Adjacency Multilist

| Basis | Adjacency Matrix | Adjacency List | Adjacency Multilist |
|---|---|---|---|
| Representation | 2D array | List of neighbours | Shared edge nodes |
| Space | O(V²) | O(V + E) | O(V + E) |
| Edge storage | Matrix entries | Neighbour entries | Each undirected edge stored once |
| Edge checking | O(1) | O(degree) | Depends on implementation |
| Best suited for | Dense graphs | Sparse graphs | Undirected graph edge management |
| Implementation | Simple | Moderate | Complex |

---

## 9. Sparse and Dense Graphs

### Sparse Graph

A graph is called sparse when the number of edges is relatively small compared with the maximum possible number of edges.

Adjacency List is generally preferred.

### Dense Graph

A graph is called dense when the number of edges is close to the maximum possible number of edges.

Adjacency Matrix is often preferred.

### Comparison

| Basis | Sparse Graph | Dense Graph |
|---|---|---|
| Number of edges | Relatively few | Relatively many |
| Representation | Adjacency List | Adjacency Matrix |
| Space efficiency | O(V + E) | O(V²) |
| Example | Road network with limited connections | Complete graph |

---

## 10. Graph Traversal

**Graph Traversal** is the process of visiting all reachable vertices of a graph in a systematic way.

The two major graph traversal algorithms are:

1. Depth First Search (DFS).
2. Breadth First Search (BFS).

---

## 11. Depth First Search (DFS)

**Depth First Search (DFS)** is a graph traversal algorithm that explores as far as possible along one branch before backtracking.

DFS uses:

- Stack, or
- Recursion (which internally uses the call stack).

### Example Graph

```text
          A
         / \
        B   C
       / \   \
      D   E   F
```

One possible DFS traversal starting from A:

```text
A -> B -> D -> E -> C -> F
```

The exact order depends on the order in which adjacent vertices are considered.

### DFS Algorithm

```text
DFS(vertex)

1. Mark vertex as visited.
2. Visit or print vertex.
3. For every adjacent vertex:
       If it is not visited:
           DFS(adjacent vertex).
```

### DFS Using Recursion in C

```c
#include <stdio.h>

#define MAX 10

int adj[MAX][MAX];
int visited[MAX];
int n;

void DFS(int vertex)
{
    visited[vertex] = 1;

    printf("%d ", vertex);

    for (int i = 0; i < n; i++)
    {
        if (adj[vertex][i] == 1 && !visited[i])
        {
            DFS(i);
        }
    }
}
```

### DFS Using Stack

```text
1. Create an empty stack.
2. Push the starting vertex.
3. While the stack is not empty:
       a. Pop a vertex.
       b. If it is not visited:
             Mark it visited.
             Visit it.
             Push its unvisited adjacent vertices.
```

**Note:** The order of pushing neighbours affects the traversal order.

### DFS Complexity

Using an adjacency list:

```text
Time Complexity = O(V + E)
```

Using an adjacency matrix:

```text
Time Complexity = O(V²)
```

Auxiliary space:

```text
O(V)
```

### Applications of DFS

1. Cycle detection.
2. Connected component detection.
3. Topological sorting.
4. Path finding.
5. Maze solving.
6. Backtracking problems.
7. Strongly connected components.

---

## 12. Breadth First Search (BFS)

**Breadth First Search (BFS)** is a graph traversal algorithm that visits vertices level by level.

It first visits all neighbouring vertices before moving to the next level.

BFS uses a **Queue**.

### Example Graph

```text
          A
         / \
        B   C
       / \   \
      D   E   F
```

BFS traversal starting from A:

```text
A -> B -> C -> D -> E -> F
```

### BFS Algorithm

```text
BFS(start)

1. Create an empty queue.
2. Mark start as visited.
3. Insert start into queue.

4. While queue is not empty:
       a. Remove the front vertex.
       b. Visit the vertex.
       c. For every adjacent vertex:
             If not visited:
                 Mark it visited.
                 Insert it into queue.
```

### BFS Using Queue in C

```c
#include <stdio.h>

#define MAX 10

int adj[MAX][MAX];
int visited[MAX];
int queue[MAX];
int front = 0, rear = -1;
int n;

void BFS(int start)
{
    visited[start] = 1;
    queue[++rear] = start;

    while (front <= rear)
    {
        int vertex = queue[front++];

        printf("%d ", vertex);

        for (int i = 0; i < n; i++)
        {
            if (adj[vertex][i] == 1 && !visited[i])
            {
                visited[i] = 1;
                queue[++rear] = i;
            }
        }
    }
}
```

### BFS Complexity

Using an adjacency list:

```text
Time Complexity = O(V + E)
```

Using an adjacency matrix:

```text
Time Complexity = O(V²)
```

Auxiliary space:

```text
O(V)
```

### Applications of BFS

1. Shortest path in an unweighted graph.
2. Level-order traversal.
3. Social network analysis.
4. Web crawling.
5. Network broadcasting.
6. Finding connected components.
7. Checking bipartiteness.

---

## 13. DFS vs BFS

| Basis | DFS | BFS |
|---|---|---|
| Full Form | Depth First Search | Breadth First Search |
| Approach | Goes deep first | Visits level by level |
| Data Structure | Stack | Queue |
| Implementation | Recursion or Stack | Queue |
| Backtracking | Yes | Not its basic approach |
| Shortest Path | Not guaranteed | Finds shortest path in an unweighted graph |
| Memory | Depends on graph structure | May store a wide frontier |
| Applications | Cycle detection, topological sorting | Unweighted shortest path, level traversal |
| Complexity | O(V + E) using adjacency list | O(V + E) using adjacency list |

---

## 14. Spanning Tree

A **Spanning Tree** of a connected undirected graph is a subgraph that:

1. Contains all vertices.
2. Is connected.
3. Contains no cycles.

### Example Graph

```text
       A ----- B
       | \     |
       |  \    |
       C ----- D
```

One possible spanning tree:

```text
       A ----- B
       |
       C ----- D
```

### Important Properties

For a connected undirected graph with `V` vertices:

```text
Number of Edges in Spanning Tree = V - 1
```

Other properties:

1. A spanning tree contains all vertices.
2. A spanning tree is connected.
3. A spanning tree is acyclic.
4. Removing any edge disconnects the spanning tree.
5. Adding an edge to a spanning tree creates exactly one cycle.
6. A connected graph can have more than one spanning tree.

### Number of Spanning Trees in a Complete Graph

For a complete graph with `n` vertices, the number of spanning trees is given by Cayley's Formula:

```text
n^(n - 2)
```

Example:

For K4:

```text
4^(4 - 2) = 4² = 16
```

---

## 15. Minimum Spanning Tree (MST)

A **Minimum Spanning Tree** is a spanning tree of a connected, weighted, undirected graph whose total edge weight is minimum.

### Example

Consider the following weighted graph:

```text
       A ----1---- B
       |           |
       4           2
       |           |
       C ----3---- D
```

A possible minimum spanning tree contains:

- A-B = 1
- B-D = 2
- C-D = 3

Total weight:

```text
1 + 2 + 3 = 6
```

### Properties of MST

1. Contains all vertices.
2. Contains exactly `V - 1` edges.
3. Has no cycles.
4. Has minimum possible total edge weight.
5. A connected weighted undirected graph has at least one MST.
6. If all edge weights are distinct, the MST is unique.

### Important Algorithms

1. Prim's Algorithm.
2. Kruskal's Algorithm.

---

## 16. Prim's Algorithm

**Prim's Algorithm** is a greedy algorithm used to find a Minimum Spanning Tree.

It starts from an arbitrary vertex and repeatedly adds the minimum-weight edge that connects a vertex already in the tree to a vertex outside the tree.

### Algorithm

1. Select any starting vertex.
2. Mark it as included in the MST.
3. Find the minimum-weight edge connecting an included vertex to a non-included vertex.
4. Add that edge and the new vertex to the MST.
5. Repeat until all vertices are included.

### Example

Consider:

```text
       A ----1---- B
       |           |
       4           2
       |           |
       C ----3---- D
```

Start from A.

Step 1:

Select A-B = 1.

Step 2:

Select B-D = 2.

Step 3:

Select D-C = 3.

MST:

```text
       A ----1---- B
                   |
                   2
                   |
                   D ----3---- C
```

Total cost:

```text
1 + 2 + 3 = 6
```

### Complexity

| Implementation | Time Complexity |
|---|---|
| Adjacency Matrix | O(V²) |
| Adjacency List + Binary Heap | O(E log V) |

### Important Points

- Prim's Algorithm grows one tree.
- It selects the minimum edge crossing the boundary of the current tree.
- It is a greedy algorithm.
- It is commonly suitable for dense graphs when implemented with an adjacency matrix.

---

## 17. Kruskal's Algorithm

**Kruskal's Algorithm** is a greedy algorithm used to find a Minimum Spanning Tree.

It selects edges in increasing order of weight while avoiding cycles.

### Algorithm

1. Sort all edges in ascending order of weight.
2. Select the smallest edge.
3. Check whether adding the edge creates a cycle.
4. If no cycle is created, add the edge to MST.
5. Otherwise, discard the edge.
6. Repeat until `V - 1` edges are selected.

### Example

Consider:

```text
       A ----1---- B
       |           |
       4           2
       |           |
       C ----3---- D
```

Sorted edges:

```text
A-B = 1
B-D = 2
C-D = 3
A-C = 4
```

Select:

1. A-B = 1
2. B-D = 2
3. C-D = 3

Now all four vertices are connected with three edges.

MST cost:

```text
1 + 2 + 3 = 6
```

### Disjoint Set Union (DSU)

Kruskal's Algorithm commonly uses Disjoint Set Union to detect cycles efficiently.

DSU operations:

- MAKE-SET
- FIND
- UNION

With path compression and union by rank/size, DSU operations are nearly constant amortized time.

### Complexity

```text
O(E log E)
```

This is mainly due to sorting the edges.

### Prim vs Kruskal

| Basis | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| Approach | Grows one tree | Selects edges globally |
| Edge Selection | Minimum edge connecting tree to outside vertex | Minimum available edge that does not form a cycle |
| Starting Vertex | Required | Not required |
| Cycle Detection | Avoided by selecting outside vertices | Uses DSU commonly |
| Main Data Structure | Priority Queue or Matrix | Sorting and DSU |
| Complexity | O(V²) or O(E log V) | O(E log E) |
| Suitable | Often useful for dense graphs | Often useful for sparse graphs |

---

## 18. Shortest Path Algorithms

A **Shortest Path** is a path between two vertices having the minimum total edge weight.

Important shortest path algorithms:

1. Dijkstra's Algorithm.
2. Floyd-Warshall Algorithm.

---

## 19. Dijkstra's Algorithm

**Dijkstra's Algorithm** is a greedy algorithm used to find shortest paths from one source vertex to all other vertices in a weighted graph.

### Important Condition

Dijkstra's Algorithm works correctly when all edge weights are non-negative.

It does not correctly handle negative edge weights in general.

### Algorithm

1. Set source distance to 0.
2. Set the distance of all other vertices to infinity.
3. Select the unvisited vertex having the smallest tentative distance.
4. Update distances of its adjacent vertices.
5. Mark the selected vertex as visited.
6. Repeat until all reachable vertices are processed.

### Relaxation Formula

For an edge from `u` to `v` with weight `w`:

```text
If dist[u] + w < dist[v]:

    dist[v] = dist[u] + w
```

### Example

Consider:

```text
       A ----4---- B
        \         /
         1       2
          \     /
             C
```

Find shortest distances from A.

- Distance to A = 0
- Distance to C = 1
- Distance to B = min(4, 1 + 2) = 3

Final distances:

| Vertex | Shortest Distance from A |
|---|---:|
| A | 0 |
| B | 3 |
| C | 1 |

Shortest path from A to B:

```text
A -> C -> B
```

Total cost:

```text
1 + 2 = 3
```

### Complexity

| Implementation | Time Complexity |
|---|---|
| Adjacency Matrix | O(V²) |
| Adjacency List + Binary Heap | O((V + E) log V) |

### Applications

1. GPS navigation.
2. Network routing.
3. Transportation systems.
4. Pathfinding.
5. Communication networks.

---

## 20. Floyd-Warshall Algorithm

**Floyd-Warshall Algorithm** is a dynamic programming algorithm used to find shortest paths between all pairs of vertices.

It is also called an **All-Pairs Shortest Path Algorithm**.

### Important Features

1. Finds shortest distances between every pair of vertices.
2. Supports negative edge weights.
3. Does not support negative weight cycles for meaningful shortest-path results.
4. Uses an adjacency matrix.
5. Uses dynamic programming.

### Recurrence Formula

Let `D[i][j]` represent the shortest distance from vertex i to vertex j.

The update formula is:

```text
D[i][j] = min(D[i][j],
              D[i][k] + D[k][j])
```

Here, vertex `k` is considered as an intermediate vertex.

### Algorithm

```text
1. Initialize distance matrix D.

2. For each vertex k:
       For each vertex i:
           For each vertex j:

               If D[i][k] + D[k][j] < D[i][j]:
                   D[i][j] = D[i][k] + D[k][j]

3. Return D.
```

### Initialization

- Distance from a vertex to itself = 0.
- Direct edge weight is stored for connected vertices.
- Infinity is stored when no direct edge exists.

### Complexity

Time Complexity:

```text
O(V³)
```

Space Complexity:

```text
O(V²)
```

### Dijkstra vs Floyd-Warshall

| Basis | Dijkstra | Floyd-Warshall |
|---|---|---|
| Approach | Greedy | Dynamic Programming |
| Problem | Single Source Shortest Path | All Pairs Shortest Path |
| Negative Edges | Not supported in general | Supported |
| Negative Cycles | Not applicable for standard use | Can detect negative cycles |
| Time Complexity | O(V²) or O((V+E) log V) | O(V³) |
| Representation | Matrix or adjacency list | Adjacency matrix |

**Negative Cycle Detection:** After running Floyd-Warshall, if any diagonal element `D[i][i]` becomes negative, the graph contains a negative weight cycle.

---

## 21. Topological Sorting

**Topological Sorting** is a linear ordering of vertices in a Directed Acyclic Graph (DAG) such that for every directed edge:

```text
u -> v
```

Vertex `u` appears before vertex `v` in the ordering.

### Important Conditions

1. Applicable only to Directed Acyclic Graphs (DAGs).
2. A graph with a directed cycle cannot have a topological ordering.
3. A DAG may have multiple valid topological orderings.

### Example

```text
       A ----> C
       |       |
       v       v
       B ----> D
```

One possible topological ordering:

```text
A -> B -> C -> D
```

Another valid ordering may exist depending on the graph's edges.

### Methods of Topological Sorting

1. Kahn's Algorithm (BFS-based).
2. DFS-based Algorithm.

### A. Kahn's Algorithm

Kahn's Algorithm uses the indegree of vertices and a Queue.

#### Algorithm

1. Calculate the indegree of every vertex.
2. Insert all vertices having indegree 0 into a queue.
3. Remove a vertex from the queue and add it to the result.
4. Reduce the indegree of its adjacent vertices.
5. If the indegree of an adjacent vertex becomes 0, insert it into the queue.
6. Repeat until the queue becomes empty.
7. If all vertices are processed, topological sorting is possible.
8. Otherwise, the graph contains a directed cycle.

#### Complexity

```text
O(V + E)
```

### B. DFS-Based Topological Sorting

1. Perform DFS.
2. After visiting all adjacent vertices of a node, push the node onto a stack.
3. Continue until all vertices are processed.
4. Pop the stack to obtain topological order.

Time Complexity:

```text
O(V + E)
```

### Applications

1. Course prerequisite scheduling.
2. Task scheduling.
3. Software build systems.
4. Dependency resolution.
5. Project planning.

---

## 22. Comparison of Important Graph Algorithms

| Algorithm | Purpose | Approach | Time Complexity |
|---|---|---|---|
| DFS | Graph traversal | Stack / Recursion | O(V + E) |
| BFS | Graph traversal | Queue | O(V + E) |
| Prim | Minimum Spanning Tree | Greedy | O(V²) or O(E log V) |
| Kruskal | Minimum Spanning Tree | Greedy | O(E log E) |
| Dijkstra | Single Source Shortest Path | Greedy | O(V²) or O((V+E) log V) |
| Floyd-Warshall | All Pairs Shortest Path | Dynamic Programming | O(V³) |
| Topological Sort | Ordering vertices in a DAG | BFS / DFS | O(V + E) |

---

## 23. Important Graph Formulas

### Undirected Simple Graph

Maximum number of edges:

```text
E = V(V - 1) / 2
```

For a complete graph:

```text
Kₙ = n(n - 1) / 2 edges
```

Degree of each vertex in a complete graph:

```text
Degree = n - 1
```

### Directed Simple Graph Without Self-Loops

Maximum number of edges:

```text
E = V(V - 1)
```

### Handshaking Lemma

```text
Σ deg(v) = 2E
```

### Directed Graph

```text
Σ In-Degree = E
Σ Out-Degree = E
```

### Spanning Tree

```text
Number of Edges = V - 1
```

### Complete Graph Spanning Trees

```text
Number of Spanning Trees = V^(V - 2)
```

### Graph Representation Space

Adjacency Matrix:

```text
O(V²)
```

Adjacency List:

```text
O(V + E)
```

### Graph Traversal

DFS:

```text
O(V + E)
```

BFS:

```text
O(V + E)
```

These traversal complexities assume adjacency list representation.

---

## 24. Important Facts for BPSC TRE 4.0

1. A graph consists of vertices and edges.
2. A graph is represented as G = (V, E).
3. A directed graph has directional edges.
4. An undirected graph has non-directional edges.
5. A weighted graph assigns weights to edges.
6. A complete graph connects every pair of distinct vertices.
7. A complete undirected graph with n vertices has n(n-1)/2 edges.
8. A complete directed graph without self-loops has n(n-1) edges.
9. The sum of degrees in an undirected graph equals 2E.
10. The sum of indegrees in a directed graph equals E.
11. The sum of outdegrees in a directed graph equals E.
12. An adjacency matrix requires O(V²) space.
13. An adjacency list requires O(V+E) space.
14. Adjacency matrices are generally suitable for dense graphs.
15. Adjacency lists are generally suitable for sparse graphs.
16. Adjacency matrix edge checking takes O(1) time.
17. DFS uses a Stack or recursion.
18. BFS uses a Queue.
19. BFS finds shortest paths in unweighted graphs.
20. DFS is useful for cycle detection and topological sorting.
21. A spanning tree contains all vertices and has no cycles.
22. A spanning tree of a connected graph with V vertices has V-1 edges.
23. Prim's Algorithm finds a Minimum Spanning Tree.
24. Kruskal's Algorithm finds a Minimum Spanning Tree.
25. Prim's Algorithm grows one tree.
26. Kruskal's Algorithm selects edges in increasing order of weight.
27. Kruskal's Algorithm commonly uses Disjoint Set Union.
28. Dijkstra's Algorithm finds single-source shortest paths.
29. Standard Dijkstra's Algorithm requires non-negative edge weights.
30. Floyd-Warshall finds all-pairs shortest paths.
31. Floyd-Warshall uses dynamic programming.
32. Floyd-Warshall has O(V³) time complexity.
33. A DAG is a Directed Acyclic Graph.
34. Topological Sorting is applicable only to DAGs.
35. Kahn's Algorithm uses indegree and a Queue.
36. DFS-based topological sorting uses a Stack or finishing order.
37. A connected undirected graph with no cycles is a tree.
38. A graph is bipartite if and only if it has no odd-length cycle.
39. A bridge is an edge whose removal increases the number of connected components.
40. An articulation point is a vertex whose removal increases the number of connected components.

---

## 25. Quick Revision

| Concept | Key Point |
|---|---|
| Graph | G = (V, E) |
| Vertex | Node |
| Edge | Connection |
| Directed Graph | Edges have direction |
| Undirected Graph | Edges have no direction |
| Weighted Graph | Edges have weights |
| Complete Graph | Every pair of vertices connected |
| DAG | Directed Acyclic Graph |
| Handshaking Lemma | Sum of degrees = 2E |
| Adjacency Matrix | O(V²) space |
| Adjacency List | O(V+E) space |
| Adjacency Multilist | Stores each undirected edge once |
| DFS | Uses Stack or Recursion |
| BFS | Uses Queue |
| Spanning Tree | Connected and acyclic |
| MST | Minimum total edge weight |
| Prim | Greedy MST algorithm |
| Kruskal | Greedy MST algorithm |
| DSU | Used in Kruskal |
| Dijkstra | Single-source shortest path |
| Floyd-Warshall | All-pairs shortest path |
| Topological Sorting | Ordering of DAG vertices |
| Kahn's Algorithm | Uses indegree and Queue |
| Complete Graph Edges | V(V-1)/2 |
| Spanning Tree Edges | V-1 |
| DFS/BFS | O(V+E) with adjacency list |

---

**The Dheeraj Academy | Learn • Practice • Succeed**
