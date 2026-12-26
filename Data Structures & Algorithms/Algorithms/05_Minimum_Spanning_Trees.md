**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter-5: Minimum Spanning Trees (MST)

## 1. Introduction to Spanning Tree

A **Spanning Tree** of a connected, undirected graph is a subgraph that:

1. Contains all the vertices of the original graph.
2. Is connected.
3. Contains no cycle.

In simple words, a spanning tree connects all vertices of a graph without forming any cycle.

### Example

Consider a graph having four vertices:

```text
       A
      / \
     B---C
      \ /
       D
```

One possible spanning tree is:

```text
       A
      / \
     B   C
          \
           D
```

All four vertices are connected, and no cycle exists.

### Important Properties of Spanning Tree

1. A spanning tree contains all vertices of the original graph.
2. A spanning tree is always connected.
3. A spanning tree contains no cycle.
4. A spanning tree with \(V\) vertices contains exactly \(V-1\) edges.
5. Removing any edge from a spanning tree disconnects it.
6. Adding any new edge to a spanning tree creates exactly one cycle.
7. A connected graph can have more than one spanning tree.

Where \(V\) represents the number of vertices.

## 2. Minimum Spanning Tree (MST)

A **Minimum Spanning Tree** is a spanning tree of a connected, weighted, undirected graph whose total edge weight is minimum among all possible spanning trees.

### Example

Consider the following weighted graph:

```text
          10
      A ------- B
      | \       |
    6 |  \ 15   | 5
      |   \     |
      C ------- D
          4
```

Edges and weights:

| Edge | Weight |
|---|---:|
| A-B | 10 |
| A-C | 6 |
| A-D | 15 |
| B-D | 5 |
| C-D | 4 |

The minimum spanning tree selects:

- C-D = 4
- B-D = 5
- A-C = 6

Total weight:

\[
4+5+6=15
\]

Therefore:

\[
\boxed{\text{MST Weight}=15}
\]

### Applications of MST

- Designing computer networks.
- Connecting cities using minimum cable length.
- Electrical power distribution.
- Road network planning.
- Water pipeline network design.
- Telecommunications infrastructure.

## 3. Properties of Minimum Spanning Tree

### 3.1 Number of Edges

For a connected graph with \(V\) vertices:

\[
\boxed{E=V-1}
\]

Where \(E\) is the number of edges in the spanning tree.

### 3.2 No Cycle

An MST never contains a cycle.

### 3.3 Minimum Total Weight

Among all possible spanning trees, an MST has the minimum total edge weight.

### 3.4 Multiple MSTs

A graph may have more than one MST if some edge weights are equal.

### 3.5 Unique MST

If all edge weights in a connected graph are distinct, the MST is unique.

## 4. Important Terms

| Term | Meaning |
|---|---|
| Vertex | A node of a graph |
| Edge | Connection between two vertices |
| Weighted Graph | Graph in which edges have weights |
| Connected Graph | A path exists between every pair of vertices |
| Cycle | A closed path |
| Spanning Tree | Connected, cycle-free subgraph containing all vertices |
| MST | Spanning tree with minimum total edge weight |
| Cut | A partition of vertices into two non-empty sets |
| Cut Edge | An edge connecting vertices across a cut |

## 5. Algorithms for Minimum Spanning Tree

Two important algorithms used to find MST are:

1. Prim's Algorithm
2. Kruskal's Algorithm

Both are Greedy Algorithms.

## 6. Prim's Algorithm

### Definition

**Prim's Algorithm** is a greedy algorithm used to find the Minimum Spanning Tree of a connected, weighted, undirected graph.

It starts from an arbitrary vertex and repeatedly selects the minimum-weight edge that connects a vertex already in the MST to a vertex outside the MST.

### Working of Prim's Algorithm

1. Select any vertex as the starting vertex.
2. Mark it as included in the MST.
3. Find the minimum-weight edge connecting the current MST to a vertex outside it.
4. Add that edge and the new vertex to the MST.
5. Repeat until all vertices are included.

**Important:** Prim's Algorithm never selects an edge that connects two vertices already in the MST.

### Example

Consider the following graph:

```text
          2
      A ------- B
      | \       |
    6 |  \ 3    | 5
      |   \     |
      C ------- D
          4
```

Edges:

| Edge | Weight |
|---|---:|
| A-B | 2 |
| A-C | 6 |
| A-D | 3 |
| B-D | 5 |
| C-D | 4 |

Start from vertex A.

**Step 1:** Select A.

Current MST vertices: A.

**Step 2:** Select the minimum edge connected to A.

A-B = 2

Current MST vertices: A, B.

**Step 3:** Select the minimum edge connecting the current MST to an outside vertex.

A-D = 3

Current MST vertices: A, B, D.

**Step 4:** Select the minimum edge connecting the current MST to the remaining vertex.

D-C = 4

Current MST vertices: A, B, C, D.

### Final MST

Selected edges:

| Edge | Weight |
|---|---:|
| A-B | 2 |
| A-D | 3 |
| D-C | 4 |

Total MST weight:

\[
2+3+4=9
\]

\[
\boxed{\text{Minimum Cost}=9}
\]

### Pseudocode

```text
Prim(G):

    select an arbitrary starting vertex

    mark starting vertex as included

    MST = empty

    while MST contains fewer than V-1 edges:

        find the minimum-weight edge (u, v)

        where u is included in MST
        and v is not included in MST

        add edge (u, v) to MST

        mark v as included

    return MST
```

### Complexity Analysis of Prim's Algorithm

The complexity depends on the graph representation and data structure.

| Implementation | Time Complexity |
|---|---|
| Adjacency Matrix | \(O(V^2)\) |
| Adjacency List + Binary Min-Heap | \(O((V+E)\log V)\) |
| Fibonacci Heap | \(O(E+V\log V)\) |

Where:
- \(V\) = Number of vertices.
- \(E\) = Number of edges.

### Advantages

1. Easy to understand.
2. Efficient for dense graphs using an adjacency matrix.
3. Can be implemented using a priority queue.
4. Builds one connected tree from a starting vertex.

### Disadvantages

1. Requires a connected graph to produce a spanning tree of all vertices.
2. The basic algorithm is not as convenient as Kruskal's for processing edges independently.
3. Its performance depends on the selected data structure.

## 7. Kruskal's Algorithm

### Definition

**Kruskal's Algorithm** is a greedy algorithm used to find the Minimum Spanning Tree of a connected, weighted, undirected graph.

It sorts all edges in increasing order of weight and repeatedly selects the smallest edge that does not form a cycle.

### Working of Kruskal's Algorithm

1. Sort all edges in increasing order of weight.
2. Initially, consider each vertex as a separate component.
3. Select the edge with the smallest weight.
4. Check whether adding the edge creates a cycle.
5. If it does not create a cycle, include it in the MST.
6. If it creates a cycle, discard it.
7. Repeat until \(V-1\) edges have been selected.

### Example

Consider the following graph:

```text
          2
      A ------- B
      | \       |
    6 |  \ 3    | 5
      |   \     |
      C ------- D
          4
```

Edges:

| Edge | Weight |
|---|---:|
| A-B | 2 |
| A-C | 6 |
| A-D | 3 |
| B-D | 5 |
| C-D | 4 |

### Step 1: Sort Edges

| Order | Edge | Weight |
|---|---|---:|
| 1 | A-B | 2 |
| 2 | A-D | 3 |
| 3 | C-D | 4 |
| 4 | B-D | 5 |
| 5 | A-C | 6 |

### Step 2: Select Edges

- Select A-B = 2. No cycle.
- Select A-D = 3. No cycle.
- Select C-D = 4. No cycle.
- Now all four vertices are connected using three edges.

Stop because:

\[
V-1=4-1=3
\]

### Final MST

| Edge | Weight |
|---|---:|
| A-B | 2 |
| A-D | 3 |
| C-D | 4 |

Total weight:

\[
2+3+4=9
\]

\[
\boxed{\text{Minimum Cost}=9}
\]

### Pseudocode

```text
Kruskal(G):

    MST = empty

    sort all edges in increasing order of weight

    create a separate set for each vertex

    for each edge (u, v) in sorted order:

        if Find(u) != Find(v):

            add (u, v) to MST

            Union(u, v)

        if MST contains V-1 edges:

            break

    return MST
```

### Cycle Detection in Kruskal's Algorithm

Kruskal's Algorithm commonly uses the **Disjoint Set Union (DSU)** data structure, also called Union-Find.

It supports two important operations:

**1. Find(x):** Determines the representative of the set containing element x.

**2. Union(x, y):** Combines the two sets containing x and y.

If:

\[
Find(u)=Find(v)
\]

Then u and v are already in the same connected component. Adding the edge between them creates a cycle.

If:

\[
Find(u)\neq Find(v)
\]

The edge can be selected safely, and the two components are merged.

### Optimizations of Union-Find

1. Path Compression
2. Union by Rank
3. Union by Size

With these optimizations, the amortized time per operation is nearly constant:

\[
O(\alpha(V))
\]

Here, \(\alpha(V)\) is the inverse Ackermann function.

### Complexity Analysis of Kruskal's Algorithm

| Operation | Complexity |
|---|---|
| Sorting Edges | \(O(E\log E)\) |
| Union-Find Operations | Nearly \(O(E\alpha(V))\) |
| Overall | \(O(E\log E)\) |

Since \(E\leq V^2\), sorting can also be expressed as \(O(E\log V)\) for a simple graph.

### Advantages

1. Simple edge-based approach.
2. Efficient for sparse graphs.
3. Uses Disjoint Set Union for cycle detection.
4. Does not require starting from a particular vertex.

### Disadvantages

1. Requires sorting all edges.
2. Cycle detection is necessary.
3. Sorting can be costly for very large edge sets.

## 8. Prim's Algorithm vs Kruskal's Algorithm

| Basis | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| Approach | Vertex-based growth | Edge-based selection |
| Strategy | Selects minimum edge connecting tree to outside vertex | Selects minimum edge that does not form a cycle |
| Starting Point | Starts from any vertex | No starting vertex required |
| Edge Selection | From current MST boundary | From globally sorted edges |
| Cycle Detection | Avoided by maintaining included vertices | Uses Disjoint Set Union |
| Data Structure | Priority Queue / Adjacency Matrix | Sorting + Union-Find |
| Best Suitability | Often suitable for dense graphs | Often suitable for sparse graphs |
| Common Complexity | \(O(V^2)\) or \(O(E\log V)\) | \(O(E\log E)\) |
| Graph Type | Connected, undirected, weighted | Connected, undirected, weighted |

**Important:** Both algorithms produce a Minimum Spanning Tree when applied correctly to a connected, weighted, undirected graph.

## 9. Prim's vs Kruskal's: Important Conceptual Difference

Suppose a graph contains multiple disconnected components.

- Prim's Algorithm starting from one vertex finds an MST of that vertex's connected component.
- Kruskal's Algorithm can produce a Minimum Spanning Forest, which contains a minimum spanning tree for each connected component.

A **Minimum Spanning Forest** is a collection of spanning trees covering all connected components of a graph.

## 10. Important MST Properties

### 10.1 Cut Property

For any cut of a weighted graph, a minimum-weight edge crossing that cut is safe to include in some MST.

If the minimum crossing edge is unique, it belongs to every MST.

### 10.2 Cycle Property

If an edge is the unique maximum-weight edge in a cycle, it cannot belong to any MST.

### 10.3 Spanning Tree Edge Count

For a graph with \(V\) vertices:

\[
\boxed{V-1\text{ edges}}
\]

### 10.4 Number of Possible Spanning Trees

A complete graph with \(n\) labelled vertices has:

\[
\boxed{n^{n-2}}
\]

possible spanning trees.

This is known as **Cayley's Formula**.

Examples:

| Complete Graph | Number of Spanning Trees |
|---|---:|
| \(K_2\) | 1 |
| \(K_3\) | 3 |
| \(K_4\) | 16 |
| \(K_5\) | 125 |

## 11. MST vs Shortest Path Tree

These two concepts are different.

| Basis | Minimum Spanning Tree | Shortest Path Tree |
|---|---|---|
| Objective | Minimize total weight of selected edges | Minimize distance from a source vertex |
| Starting Vertex | Not required | Requires a source vertex |
| Main Algorithms | Prim's, Kruskal's | Dijkstra's, Bellman-Ford |
| Total Edge Weight | Minimum among spanning trees | Not necessarily minimum |
| Distance | Does not guarantee shortest paths from a source | Guarantees shortest paths from the source when the algorithm's assumptions hold |

**Important:** An MST does not necessarily provide the shortest path between every pair of vertices.

## 12. Applications of Minimum Spanning Tree

1. Computer network design.
2. Telephone network construction.
3. Electrical wiring.
4. Road and railway planning.
5. Water supply networks.
6. Clustering and data analysis.
7. Designing communication infrastructure.

## 13. Important Exam Facts

1. MST stands for Minimum Spanning Tree.
2. MST is defined for weighted, undirected graphs.
3. A spanning tree contains all vertices.
4. A spanning tree is connected and acyclic.
5. A spanning tree with \(V\) vertices has exactly \(V-1\) edges.
6. Every tree is connected and contains no cycle.
7. A connected graph can have multiple spanning trees.
8. An MST has minimum total edge weight.
9. Both Prim's and Kruskal's algorithms are Greedy Algorithms.
10. Prim's Algorithm grows a single tree from a starting vertex.
11. Kruskal's Algorithm sorts edges in increasing order of weight.
12. Prim's Algorithm uses a priority queue in its efficient implementation.
13. Kruskal's Algorithm uses Disjoint Set Union.
14. Union-Find supports Find and Union operations.
15. Path Compression improves the performance of Find.
16. Union by Rank or Size improves Union operations.
17. Prim's adjacency-matrix implementation takes \(O(V^2)\).
18. Kruskal's algorithm takes \(O(E\log E)\).
19. A connected graph with distinct edge weights has a unique MST.
20. A disconnected graph has no spanning tree covering all vertices.
21. Kruskal's Algorithm can find a Minimum Spanning Forest.
22. An MST is not the same as a Shortest Path Tree.
23. A complete graph \(K_n\) has \(n^{n-2}\) spanning trees.

## 14. Quick Revision

| Topic | Key Point |
|---|---|
| Spanning Tree | Connected, acyclic subgraph containing all vertices |
| MST | Spanning tree with minimum total weight |
| Number of MST Edges | \(V-1\) |
| Prim's Algorithm | Vertex-based greedy algorithm |
| Kruskal's Algorithm | Edge-based greedy algorithm |
| Prim's Data Structure | Priority Queue |
| Kruskal's Data Structure | Disjoint Set Union |
| Find Operation | Finds set representative |
| Union Operation | Combines two sets |
| Path Compression | Optimizes Find |
| Prim's Matrix Complexity | \(O(V^2)\) |
| Prim's Heap Complexity | \(O(E\log V)\) |
| Kruskal's Complexity | \(O(E\log E)\) |
| Cayley's Formula | \(n^{n-2}\) |
| Cut Property | Minimum crossing edge is safe |
| Cycle Property | Unique maximum edge in a cycle is excluded from every MST |

---

**The Dheeraj Academy – Making Complex Concepts Simple.**
