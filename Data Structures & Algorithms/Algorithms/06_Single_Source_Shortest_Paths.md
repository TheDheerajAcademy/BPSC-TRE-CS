**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter-6: Single Source Shortest Paths

## 1. Introduction to Shortest Path Problem

The **Shortest Path Problem** is a graph problem in which we find a path between two vertices such that the sum of the weights of its edges is minimum.

A graph may contain:
- Vertices (Nodes)
- Edges (Connections)
- Edge Weights (Cost or Distance)

### Example

Consider the following weighted graph:

```text
        4
    A ------ B
    |        |
  2 |        | 5
    |        |
    C ------ D
        3
```

Suppose we want to find the shortest path from A to D.

Possible paths:

**Path 1:**

A → B → D

\[
4+5=9
\]

**Path 2:**

A → C → D

\[
2+3=5
\]

Therefore:

\[
\boxed{\text{Shortest Distance}=5}
\]

Shortest path:

A → C → D

## 2. Types of Shortest Path Problems

Shortest Path Problems are commonly classified into the following types:

### 2.1 Single Source Shortest Path (SSSP)

Find the shortest paths from one source vertex to all other vertices in a graph.

**Example:** Find the shortest distance from vertex A to every other vertex.

### 2.2 Single Destination Shortest Path

Find the shortest paths from every vertex to one particular destination vertex.

### 2.3 Single Pair Shortest Path

Find the shortest path between one specified pair of vertices.

### 2.4 All Pairs Shortest Path (APSP)

Find the shortest paths between every possible pair of vertices.

**Important:** Dijkstra's and Bellman-Ford algorithms are commonly used for Single Source Shortest Path problems.

Floyd-Warshall is used for All Pairs Shortest Path problems and is covered in the Dynamic Programming chapter.

## 3. Important Terms

| Term | Meaning |
|---|---|
| Source Vertex | Starting vertex |
| Destination Vertex | Target vertex |
| Path | Sequence of connected vertices |
| Path Weight | Sum of edge weights along a path |
| Shortest Path | Path having minimum total weight |
| Relaxation | Updating a distance when a shorter path is found |
| Negative Edge | Edge having a negative weight |
| Negative Cycle | Cycle whose total edge weight is negative |
| Distance Array | Stores the currently known shortest distances |

## 4. Relaxation Technique

**Relaxation** is the process of updating the shortest known distance to a vertex when a shorter path is discovered.

Suppose we have an edge:

\[
u\rightarrow v
\]

With weight \(w(u,v)\).

The relaxation condition is:

\[
d[v]>d[u]+w(u,v)
\]

If this condition is true, update:

\[
\boxed{d[v]=d[u]+w(u,v)}
\]

Where:
- \(d[u]\) = Current distance to vertex u.
- \(d[v]\) = Current distance to vertex v.
- \(w(u,v)\) = Weight of edge from u to v.

### Example

Suppose:

\[
d[A]=4
\]

\[
w(A,B)=3
\]

Current distance to B:

\[
d[B]=10
\]

New possible distance:

\[
4+3=7
\]

Since 7 is less than 10:

\[
d[B]=7
\]

Therefore, the distance to B is updated from 10 to 7.

**Important:** Relaxation is a fundamental operation in shortest path algorithms.

# 5. Dijkstra's Algorithm

## 5.1 Definition

**Dijkstra's Algorithm** is a Greedy Algorithm used to find the shortest paths from a single source vertex to all other reachable vertices in a weighted graph with non-negative edge weights.

It was developed by **Edsger W. Dijkstra in 1956**.

### Important Characteristics

1. It is a Greedy Algorithm.
2. It solves the Single Source Shortest Path problem.
3. It requires non-negative edge weights.
4. It uses the relaxation technique.
5. It repeatedly selects the unvisited vertex with the smallest tentative distance.
6. It can be implemented using a Min-Priority Queue.

## 5.2 Working of Dijkstra's Algorithm

1. Initialize the source distance to 0.
2. Initialize all other vertex distances to infinity.
3. Select the unvisited vertex having the minimum tentative distance.
4. Mark the selected vertex as finalized.
5. Relax all outgoing edges from that vertex.
6. Update distances if shorter paths are found.
7. Repeat until all reachable vertices are finalized or the priority queue becomes empty.

## 5.3 Example

Consider the following weighted graph:

```text
          4
      A ------- B
      | \       |
    2 |  \ 1    | 5
      |   \     |
      C ------- D
          3
```

Edges:

| Edge | Weight |
|---|---:|
| A-B | 4 |
| A-C | 2 |
| A-D | 1 |
| B-D | 5 |
| C-D | 3 |

Find the shortest distances from source vertex A.

### Step 1: Initialization

| Vertex | Distance from A |
|---|---:|
| A | 0 |
| B | ∞ |
| C | ∞ |
| D | ∞ |

### Step 2: Select A

A has the minimum distance 0.

Relax its outgoing edges:

- A → B = 4
- A → C = 2
- A → D = 1

Updated distances:

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | 4 |
| C | 2 |
| D | 1 |

### Step 3: Select D

D has the minimum tentative distance 1.

Relax D → B:

\[
1+5=6
\]

Current distance of B = 4.

Since 6 is greater than 4, no update is required.

Relax D → C:

\[
1+3=4
\]

Current distance of C = 2.

No update is required.

### Step 4: Select C

C has the minimum tentative distance 2.

Relax C → D:

\[
2+3=5
\]

Current distance of D = 1.

No update is required.

### Step 5: Select B

B has the remaining tentative distance 4.

The algorithm is complete.

### Final Shortest Distances

| Vertex | Shortest Distance from A | Shortest Path |
|---|---:|---|
| A | 0 | A |
| B | 4 | A → B |
| C | 2 | A → C |
| D | 1 | A → D |

## 5.4 Pseudocode of Dijkstra's Algorithm

```text
Dijkstra(G, source):

    for each vertex v:

        distance[v] = infinity

        visited[v] = false

        parent[v] = NIL

    distance[source] = 0

    while there is an unvisited reachable vertex:

        u = unvisited vertex with minimum distance

        visited[u] = true

        for each neighbor v of u:

            if visited[v] == false:

                if distance[u] + weight(u, v) < distance[v]:

                    distance[v] = distance[u] + weight(u, v)

                    parent[v] = u

    return distance, parent
```

## 5.5 Complexity Analysis of Dijkstra's Algorithm

Time complexity depends on the graph representation and data structure.

| Implementation | Time Complexity |
|---|---|
| Adjacency Matrix | \(O(V^2)\) |
| Adjacency List + Binary Min-Heap | \(O((V+E)\log V)\) |
| Adjacency List + Fibonacci Heap | \(O(E+V\log V)\) |

Where:
- \(V\) = Number of vertices.
- \(E\) = Number of edges.

For a simple connected graph, the Binary Heap implementation is often expressed as:

\[
\boxed{O(E\log V)}
\]

## 5.6 Limitations of Dijkstra's Algorithm

1. It does not work correctly in general when negative-weight edges are present.
2. It cannot correctly handle reachable negative-weight cycles.
3. It requires careful implementation of the priority queue and distance updates.
4. It may be less suitable than simpler alternatives for some small or dense graph representations.

**Important Exam Fact:** Dijkstra's Algorithm is not suitable for graphs containing negative edge weights.

# 6. Bellman-Ford Algorithm

## 6.1 Definition

**Bellman-Ford Algorithm** is a Single Source Shortest Path algorithm that calculates the shortest distances from a source vertex to all other reachable vertices.

Unlike Dijkstra's Algorithm, Bellman-Ford can handle negative edge weights.

It can also detect reachable negative-weight cycles.

### Important Characteristics

1. It solves the Single Source Shortest Path problem.
2. It supports negative edge weights.
3. It can detect reachable negative-weight cycles.
4. It uses repeated edge relaxation.
5. It is based on Dynamic Programming principles.
6. It is generally slower than Dijkstra's Algorithm on graphs with non-negative weights.

## 6.2 Working of Bellman-Ford Algorithm

1. Initialize the source distance to 0.
2. Initialize all other distances to infinity.
3. Relax every edge in the graph.
4. Repeat the relaxation process \(V-1\) times.
5. Perform one additional pass over all edges.
6. If any distance can still be reduced, a reachable negative-weight cycle exists.

### Why \(V-1\) Iterations?

A simple shortest path in a graph with \(V\) vertices can contain at most \(V-1\) edges.

A simple path does not repeat vertices.

Therefore, after \(V-1\) complete passes over all edges, all shortest distances should have been found if no reachable negative-weight cycle exists.

## 6.3 Example

Consider the following directed weighted graph:

```text
       4
   A ------> B
   |         |
  5|        -2|
   |         |
   v         v
   C <------ D
       3
```

Edges:

| Edge | Weight |
|---|---:|
| A → B | 4 |
| A → C | 5 |
| B → D | -2 |
| D → C | 3 |

Find shortest distances from source A.

### Step 1: Initialization

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | ∞ |
| C | ∞ |
| D | ∞ |

### Step 2: First Pass

Relax all edges:

**A → B**

\[
0+4=4
\]

Distance of B = 4.

**A → C**

\[
0+5=5
\]

Distance of C = 5.

**B → D**

\[
4+(-2)=2
\]

Distance of D = 2.

**D → C**

\[
2+3=5
\]

Distance of C remains 5.

Updated distances:

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | 4 |
| C | 5 |
| D | 2 |

Further passes do not improve any distance.

### Step 3: Negative Cycle Detection

Perform one additional pass over all edges.

If no edge can further reduce a distance, no reachable negative-weight cycle exists.

### Final Result

| Vertex | Shortest Distance from A |
|---|---:|
| A | 0 |
| B | 4 |
| C | 5 |
| D | 2 |

## 6.4 Pseudocode of Bellman-Ford Algorithm

```text
BellmanFord(G, source):

    for each vertex v:

        distance[v] = infinity

        parent[v] = NIL

    distance[source] = 0

    repeat V-1 times:

        for each edge (u, v) with weight w:

            if distance[u] != infinity:

                if distance[u] + w < distance[v]:

                    distance[v] = distance[u] + w

                    parent[v] = u

    for each edge (u, v) with weight w:

        if distance[u] != infinity:

            if distance[u] + w < distance[v]:

                return "Reachable negative-weight cycle exists"

    return distance, parent
```

**Note:** An implementation may stop early if a complete pass makes no distance updates.

## 6.5 Complexity Analysis of Bellman-Ford

The algorithm relaxes all edges \(V-1\) times and performs one additional pass for cycle detection.

Time complexity:

\[
O((V-1)E+E)
\]

Therefore:

\[
\boxed{O(VE)}
\]

Auxiliary space for distance and parent arrays:

\[
O(V)
\]

## 6.6 Negative Weight Cycle

A **Negative Weight Cycle** is a cycle whose total edge weight is negative.

### Example

Consider a cycle:

A → B → C → A

Edge weights:

- A → B = 2
- B → C = -5
- C → A = 1

Total cycle weight:

\[
2+(-5)+1=-2
\]

Since the total weight is negative, it is a negative-weight cycle.

### Why is a Negative Cycle Important?

If a negative-weight cycle is reachable from the source, we can travel around that cycle repeatedly and keep reducing the path cost.

Therefore, a finite shortest path does not exist for vertices reachable from that cycle.

**Important:** Bellman-Ford detects a negative cycle only if it is reachable from the given source when using the standard single-source initialization.

# 7. Dijkstra's vs Bellman-Ford Algorithm

| Basis | Dijkstra's Algorithm | Bellman-Ford Algorithm |
|---|---|---|
| Type | Greedy | Dynamic Programming based |
| Problem | Single Source Shortest Path | Single Source Shortest Path |
| Negative Edges | Not supported in general | Supported |
| Negative Cycle Detection | No | Yes |
| Main Operation | Select minimum-distance vertex and relax edges | Repeatedly relax all edges |
| Iterations | Depends on vertices and priority queue | \(V-1\) complete passes |
| Time Complexity | \(O(V^2)\) or \(O(E\log V)\) | \(O(VE)\) |
| Speed | Generally faster for non-negative weights | Generally slower |
| Suitable for | Non-negative weighted graphs | Graphs with positive or negative edges |

## 8. Dijkstra vs Bellman-Ford: Example of Negative Edges

Consider:

```text
A ---- 2 ----> B
 \             ^
  \            |
   5          -4
    \          |
     v         C
```

Edges:

- A → B = 2
- A → C = 5
- C → B = -4

Possible paths from A to B:

Direct path:

\[
A\rightarrow B=2
\]

Indirect path:

\[
A\rightarrow C\rightarrow B
\]

\[
5+(-4)=1
\]

Actual shortest distance:

\[
\boxed{1}
\]

Dijkstra's Algorithm may finalize B with distance 2 before processing C, so it can return an incorrect result.

Bellman-Ford correctly handles the negative edge and finds distance 1.

## 9. Applications of Shortest Path Algorithms

1. GPS navigation systems.
2. Road network planning.
3. Computer network routing.
4. Communication networks.
5. Transportation systems.
6. Robotics and path planning.
7. Network analysis.
8. Logistics and delivery optimization.

## 10. Important Differences: MST vs Shortest Path

| Basis | Minimum Spanning Tree | Shortest Path |
|---|---|---|
| Objective | Minimize total weight of selected edges | Minimize distance from a source |
| Algorithms | Prim's and Kruskal's | Dijkstra's and Bellman-Ford |
| Source Vertex | Not required | Required for SSSP |
| Result | Spanning tree | Shortest path distances and predecessor paths |
| Edge Count | \(V-1\) for a connected graph | Depends on the paths and reachable vertices |
| Negative Edges | Can be handled by MST algorithms | Depends on the shortest path algorithm |

## 11. Important Exam Facts

1. Dijkstra's Algorithm was developed by Edsger W. Dijkstra in 1956.
2. Dijkstra's Algorithm is a Greedy Algorithm.
3. Bellman-Ford is a Single Source Shortest Path algorithm.
4. Dijkstra's Algorithm requires non-negative edge weights.
5. Bellman-Ford supports negative edge weights.
6. Bellman-Ford can detect reachable negative-weight cycles.
7. Relaxation is used in both algorithms.
8. Dijkstra repeatedly selects the vertex with minimum tentative distance.
9. Bellman-Ford relaxes all edges repeatedly.
10. Bellman-Ford performs \(V-1\) complete relaxation passes.
11. One additional pass is used for negative cycle detection.
12. A simple path in a graph with \(V\) vertices contains at most \(V-1\) edges.
13. Dijkstra with an adjacency matrix takes \(O(V^2)\).
14. Dijkstra with a Binary Min-Heap takes \(O((V+E)\log V)\).
15. Bellman-Ford takes \(O(VE)\) time.
16. A negative-weight cycle has a negative total edge weight.
17. A reachable negative-weight cycle prevents a finite shortest path for vertices reachable from that cycle.
18. Dijkstra's Algorithm is generally faster than Bellman-Ford when all edge weights are non-negative.
19. Floyd-Warshall is an All Pairs Shortest Path algorithm.
20. Dijkstra and Bellman-Ford solve Single Source Shortest Path problems.

## 12. Quick Revision

| Topic | Key Point |
|---|---|
| SSSP | Shortest paths from one source to all other vertices |
| Dijkstra | Greedy Algorithm |
| Dijkstra Developer | Edsger W. Dijkstra |
| Dijkstra Year | 1956 |
| Dijkstra Edge Weights | Non-negative |
| Dijkstra Matrix Complexity | \(O(V^2)\) |
| Dijkstra Heap Complexity | \(O((V+E)\log V)\) |
| Bellman-Ford | Supports negative edge weights |
| Bellman-Ford Passes | \(V-1\) |
| Bellman-Ford Complexity | \(O(VE)\) |
| Relaxation | Updates a distance if a shorter path is found |
| Negative Cycle | Cycle with negative total weight |
| Negative Cycle Detection | Additional Bellman-Ford pass |
| APSP | All Pairs Shortest Path |
| Floyd-Warshall | All Pairs Shortest Path algorithm |

---

**The Dheeraj Academy – Making Complex Concepts Simple.**
