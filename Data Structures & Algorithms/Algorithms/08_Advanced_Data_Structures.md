**The Dheeraj Academy | Design and Analysis of Algorithms | BPSC TRE 4.0**

# Chapter-8: Advanced Data Structures

## 1. Introduction to Advanced Data Structures

Advanced data structures are specialized structures designed to perform operations such as searching, insertion, deletion, and merging efficiently.

They are used to solve complex computational problems and improve algorithm performance.

### Important Advanced Data Structures

1. Red-Black Trees
2. B-Trees
3. Binomial Heaps
4. Fibonacci Heaps
5. Tries
6. Skip Lists
7. Activity Networks
8. Connected Components

---

# 2. Red-Black Trees

## 2.1 Definition

A **Red-Black Tree** is a self-balancing Binary Search Tree (BST) in which each node contains an additional color attribute: either Red or Black.

It maintains balance through **recoloring and rotations** during insertion and deletion.

The height of a Red-Black Tree remains logarithmic, making searching, insertion, and deletion efficient.

## 2.2 Properties of Red-Black Trees

A Red-Black Tree follows these five properties:

1. Every node is either Red or Black.
2. The root node is always Black.
3. Every NIL (null/leaf sentinel) node is Black.
4. If a node is Red, both its children must be Black. Therefore, two consecutive Red nodes are not allowed.
5. Every path from a node to its descendant NIL nodes contains the same number of Black nodes.

**Black Height:** The number of Black nodes on a path from a node to a descendant NIL node, following a consistent counting convention.

## 2.3 Example

```text
             20(B)
            /     \
         10(R)    30(R)
         /  \      /  \
       NIL  NIL  NIL  NIL
```

Here:

- Root node 20 is Black.
- Nodes 10 and 30 are Red.
- Every NIL node is Black.
- No Red node has a Red child.
- Every root-to-NIL path has the same number of Black nodes.

## 2.4 Height of a Red-Black Tree

The height of a Red-Black Tree with `n` internal nodes is bounded by:

\[
h \leq 2\log_2(n+1)
\]

Therefore, its height is always \(O(\log n)\).

This guarantees efficient operations.

## 2.5 Rotations in Red-Black Trees

Rotations are used to restore balance while preserving the Binary Search Tree property.

There are two basic rotations:

### A. Left Rotation

A left rotation is performed when a node is rotated towards the left and its right child moves upward.

Before rotation:

```text
       X
        \
         Y
        / \
       A   B
```

After left rotation:

```text
         Y
        / \
       X   B
        \
         A
```

### B. Right Rotation

A right rotation is performed when a node is rotated towards the right and its left child moves upward.

Before rotation:

```text
         Y
        /
       X
      / \
     A   B
```

After right rotation:

```text
       X
      / \
     A   Y
        /
       B
```

## 2.6 Insertion in a Red-Black Tree

The insertion process follows these steps:

1. Insert the new node using normal BST insertion.
2. Color the newly inserted node Red.
3. Check whether Red-Black Tree properties are violated.
4. Correct violations using recoloring and rotations.
5. Ensure that the root remains Black.

### Important Insertion Cases

**Case 1: Parent is Black**

- No violation occurs.
- No rotation or recoloring is required.

**Case 2: Parent and Uncle are Red**

- Recolor the parent and uncle as Black.
- Recolor the grandparent as Red.
- Continue checking from the grandparent.

**Case 3: Parent is Red and Uncle is Black**

- Perform suitable rotations.
- Recolor the affected nodes.
- The required rotation depends on the configuration.

The four configurations are:

| Configuration | Required Rotation |
|---|---|
| Left-Left (LL) | Right Rotation |
| Right-Right (RR) | Left Rotation |
| Left-Right (LR) | Left Rotation followed by Right Rotation |
| Right-Left (RL) | Right Rotation followed by Left Rotation |

## 2.7 Deletion in a Red-Black Tree

Deletion starts with the normal BST deletion process.

However, deleting a Black node may violate the Black Height property.

The tree is rebalanced using:

- Recoloring
- Left rotation
- Right rotation
- Fix-up operations

Deletion is more complicated than insertion because several cases must be handled to restore the Red-Black properties.

## 2.8 Time Complexity

| Operation | Time Complexity |
|---|---|
| Search | \(O(\log n)\) |
| Insertion | \(O(\log n)\) |
| Deletion | \(O(\log n)\) |
| Minimum | \(O(\log n)\) |
| Maximum | \(O(\log n)\) |

## 2.9 Red-Black Tree vs AVL Tree

| Red-Black Tree | AVL Tree |
|---|---|
| Uses Red and Black colors | Uses Balance Factor |
| Less strictly balanced | More strictly balanced |
| Height is \(O(\log n)\) | Height is \(O(\log n)\) |
| Generally fewer rotations during updates | May require more rotations during updates |
| Suitable for frequent insertion and deletion | Often suitable for search-intensive applications |

**Important Exam Facts:**

- Red-Black Tree is a self-balancing BST.
- A Red node cannot have a Red child.
- The root is always Black.
- NIL nodes are Black.
- Maximum height is bounded by \(2\log_2(n+1)\).
- Recoloring and rotations maintain balance.

---

# 3. B-Trees

## 3.1 Definition

A **B-Tree** is a self-balancing multiway search tree in which one node can contain multiple keys and have multiple children.

Unlike a Binary Search Tree, a B-Tree can have more than two children.

It is widely used in:

- Database indexing
- File systems
- Disk-based storage
- Large-scale data management

## 3.2 Properties of a B-Tree

For a B-Tree of order `m`, using the maximum-children convention:

1. Every node can have at most `m` children.
2. Every node can contain at most `m - 1` keys.
3. Every non-root internal node must have at least \(\lceil m/2\rceil\) children.
4. Every non-root node must contain at least \(\lceil m/2\rceil-1\) keys.
5. The root must have at least two children if it is not a leaf.
6. All leaf nodes appear at the same level.
7. Keys inside each node are stored in sorted order.

**Note:** Some textbooks define B-Trees using minimum degree `t` instead of order `m`. Always check the convention used in a question.

## 3.3 Example of a B-Tree

```text
                  [30 | 60]
                 /    |    \
                /     |     \
          [10|20] [40|50] [70|80]
```

Explanation:

- Root contains keys 30 and 60.
- Values smaller than 30 are stored in the left child.
- Values between 30 and 60 are stored in the middle child.
- Values greater than 60 are stored in the right child.
- All leaf nodes are at the same level.

## 3.4 Searching in a B-Tree

Searching is performed by comparing the target key with keys in the current node.

Steps:

1. Start from the root.
2. Compare the target key with the keys in the node.
3. If the key matches, searching is successful.
4. Otherwise, follow the appropriate child pointer.
5. Repeat until the key is found or a leaf is reached.

**Time Complexity:** \(O(\log n)\) in terms of tree height for a balanced B-Tree, with the cost of searching within each node depending on its number of keys and implementation.

## 3.5 Insertion in a B-Tree

Insertion follows these steps:

1. Find the appropriate leaf node.
2. Insert the new key in sorted order.
3. If the node does not overflow, stop.
4. If overflow occurs, split the node.
5. Promote the median key to the parent.
6. If the parent overflows, split it as well.
7. If the root splits, create a new root.

### Example

Suppose a B-Tree node can contain a maximum of three keys.

Insert:

```text
10, 20, 30
```

The node becomes:

```text
[10 | 20 | 30]
```

Now insert 40. The node overflows:

```text
[10 | 20 | 30 | 40]
```

A split is required. The exact promoted key depends on the B-Tree convention and split procedure.

## 3.6 Deletion in a B-Tree

Deletion involves maintaining the minimum number of keys in every non-root node.

Important operations:

- Borrowing a key from a sibling.
- Merging two nodes.
- Replacing an internal key with its predecessor or successor.
- Adjusting the root when necessary.

## 3.7 Time Complexity

| Operation | Time Complexity |
|---|---|
| Search | \(O(\log n)\) |
| Insertion | \(O(\log n)\) |
| Deletion | \(O(\log n)\) |
| Traversal | \(O(n)\) |

The logarithmic height makes B-Trees efficient for large datasets.

## 3.8 Applications of B-Trees

1. Database indexing.
2. File system indexing.
3. Disk-based data storage.
4. Efficient searching in large datasets.
5. Database management systems.

## 3.9 B-Tree vs Binary Search Tree

| B-Tree | Binary Search Tree |
|---|---|
| Multiway search tree | Each node has at most two children |
| Multiple keys per node | Usually one key per node |
| Always height-balanced | May become skewed |
| All leaves are at the same level | Leaves may be at different levels |
| Suitable for disk-based storage | Commonly used for in-memory searching |

## 3.10 B-Tree vs B+ Tree

| B-Tree | B+ Tree |
|---|---|
| Keys and records may be stored in internal and leaf nodes | Records are stored at leaf level |
| Searching may finish at an internal node | Data record search reaches a leaf |
| Leaf nodes need not be linked | Leaf nodes are generally linked |
| Sequential range search is less convenient | Efficient for range queries |

**Important Exam Facts:**

- B-Tree is a balanced multiway search tree.
- All leaf nodes are at the same level.
- A node can contain multiple keys.
- B-Trees are commonly used in database indexing and file systems.
- Splitting is used during insertion.
- Borrowing and merging are used during deletion.

---

# 4. Binomial Heaps

## 4.1 Definition

A **Binomial Heap** is a collection of Binomial Trees that satisfy the heap-order property.

It is mainly used to implement priority queues efficiently.

A Binomial Heap supports operations such as:

- Insertion
- Finding the minimum
- Extracting the minimum
- Merging two heaps
- Decreasing a key
- Deleting a node

## 4.2 Binomial Tree

A Binomial Tree is a recursively defined tree.

It is represented by \(B_k\), where `k` is the degree of the tree.

### Properties of Binomial Trees

| Tree | Number of Nodes | Height | Root Degree |
|---|---:|---:|---:|
| \(B_0\) | 1 | 0 | 0 |
| \(B_1\) | 2 | 1 | 1 |
| \(B_2\) | 4 | 2 | 2 |
| \(B_3\) | 8 | 3 | 3 |
| \(B_4\) | 16 | 4 | 4 |

General formulas:

\[
Number\ of\ Nodes = 2^k
\]

\[
Height = k
\]

\[
Degree = k
\]

## 4.3 Structure of Binomial Trees

A Binomial Tree \(B_0\) contains one node.

A Binomial Tree \(B_1\) is formed by linking two \(B_0\) trees.

A Binomial Tree \(B_2\) is formed by linking two \(B_1\) trees.

Similarly, a Binomial Tree \(B_k\) is formed by linking two \(B_{k-1}\) trees.

## 4.4 Properties of a Binomial Heap

1. It consists of a collection of Binomial Trees.
2. Each tree satisfies the heap-order property.
3. In a min-binomial heap, the parent key is smaller than or equal to its children's keys.
4. No two trees have the same degree.
5. The root list is generally maintained in increasing order of degree.

## 4.5 Operations on Binomial Heaps

### A. Make Heap

Creates an empty Binomial Heap.

### B. Insertion

1. Create a new heap containing one node.
2. Merge it with the existing heap.
3. Link trees of equal degree when required.

### C. Find Minimum

Compare the roots of all Binomial Trees.

The smallest root is the minimum element.

### D. Union / Merge

Combines two Binomial Heaps.

Steps:

1. Merge their root lists in increasing order of degree.
2. Check for trees having equal degrees.
3. Link equal-degree trees.
4. Maintain the heap-order property.

### E. Extract Minimum

1. Find the minimum root.
2. Remove that root.
3. Reverse the list of its children to obtain the proper degree order.
4. Merge the resulting heap with the remaining heap.

### F. Decrease Key

1. Reduce the selected node's key.
2. Compare it with its parent.
3. Swap keys upward if the heap-order property is violated.
4. Continue until the property is restored.

## 4.6 Time Complexity

| Operation | Time Complexity |
|---|---|
| Make Heap | \(O(1)\) |
| Find Minimum | \(O(\log n)\) |
| Insert | \(O(\log n)\) worst case |
| Union / Merge | \(O(\log n)\) |
| Extract Minimum | \(O(\log n)\) |
| Decrease Key | \(O(\log n)\) |
| Delete | \(O(\log n)\) |

A maintained pointer to the minimum root can make finding the minimum \(O(1)\).

## 4.7 Applications

- Priority queue implementation.
- Graph algorithms.
- Prim's Minimum Spanning Tree algorithm.
- Efficient merging of heaps.

**Important Exam Facts:**

- A Binomial Heap is a collection of Binomial Trees.
- No two trees have the same degree.
- A Binomial Tree \(B_k\) contains \(2^k\) nodes.
- Height of \(B_k\) is `k`.
- Union operation takes \(O(\log n)\) time.

---

# 5. Fibonacci Heaps

## 5.1 Definition

A **Fibonacci Heap** is a collection of heap-ordered trees designed to provide efficient amortized time complexity for priority queue operations.

It uses a lazy approach: trees are not immediately consolidated after every insertion or merge.

It is particularly useful in graph algorithms.

## 5.2 Properties of Fibonacci Heaps

1. It consists of a collection of heap-ordered trees.
2. Each tree satisfies the heap-order property.
3. The root list is generally maintained as a circular doubly linked list.
4. Each node may have multiple children.
5. A pointer to the minimum node is maintained.
6. Trees are consolidated mainly during the extract-min operation.
7. It uses marking and cascading cuts during decrease-key operations.

## 5.3 Important Operations

### A. Insert

- Create a new single-node tree.
- Add it to the root list.
- Update the minimum pointer if necessary.

### B. Find Minimum

The minimum pointer directly identifies the minimum element.

### C. Union / Meld

- Join the root lists of two Fibonacci Heaps.
- Update the minimum pointer.

### D. Extract Minimum

1. Remove the minimum root.
2. Add its children to the root list.
3. Consolidate trees having the same degree.
4. Update the minimum pointer.

### E. Decrease Key

1. Reduce the selected node's key.
2. If the heap-order property is violated, cut the node from its parent.
3. Move the cut node to the root list.
4. Perform cascading cuts when required.
5. Update the minimum pointer.

### F. Delete

Delete a node by reducing its key to negative infinity in a min-heap and then extracting the minimum.

## 5.4 Amortized Time Complexity

| Operation | Amortized Time Complexity |
|---|---|
| Make Heap | \(O(1)\) |
| Find Minimum | \(O(1)\) |
| Insert | \(O(1)\) |
| Union / Meld | \(O(1)\) |
| Extract Minimum | \(O(\log n)\) |
| Decrease Key | \(O(1)\) |
| Delete | \(O(\log n)\) |

**Amortized Analysis:** It studies the average cost per operation over a sequence of operations, even when some individual operations are expensive.

## 5.5 Binomial Heap vs Fibonacci Heap

| Binomial Heap | Fibonacci Heap |
|---|---|
| Collection of Binomial Trees | Collection of heap-ordered trees |
| Trees are consolidated during merging | Consolidation is delayed |
| Insert: \(O(\log n)\) worst case | Insert: \(O(1)\) amortized |
| Decrease Key: \(O(\log n)\) | Decrease Key: \(O(1)\) amortized |
| Extract Min: \(O(\log n)\) | Extract Min: \(O(\log n)\) amortized |
| Union: \(O(\log n)\) | Meld: \(O(1)\) amortized |

## 5.6 Applications

- Dijkstra's shortest path algorithm.
- Prim's Minimum Spanning Tree algorithm.
- Priority queue implementation.
- Algorithms requiring frequent decrease-key operations.

**Important Exam Facts:**

- Fibonacci Heap provides \(O(1)\) amortized insertion.
- Decrease-key takes \(O(1)\) amortized time.
- Extract-min takes \(O(\log n)\) amortized time.
- It uses lazy consolidation.
- It is useful in Dijkstra's and Prim's algorithms.

---

# 6. Tries

## 6.1 Definition

A **Trie** is a tree-based data structure used to store and search strings efficiently.

It is also known as a Prefix Tree.

Each path from the root represents a sequence of characters.

A special marker is used to indicate the end of a complete word.

## 6.2 Example

Consider the following words:

```text
CAR
CAT
CARE
```

A Trie can represent them as:

```text
                 Root
                   |
                   C
                   |
                   A
                  / \
                 R   T*
                 |
                 E*
```

Here:

- `CAR` is represented by the path C → A → R.
- `CAT` is represented by the path C → A → T.
- `CARE` is represented by the path C → A → R → E.
- `*` represents the end of a complete word.

## 6.3 Operations on Tries

### A. Insertion

1. Start from the root.
2. Read the word character by character.
3. Follow the existing character edge if available.
4. Create a new node if the edge does not exist.
5. Mark the final node as the end of a word.

### B. Searching

1. Start from the root.
2. Follow the character sequence.
3. If any character path is missing, the word does not exist.
4. If the complete path exists and the final node is marked as the end of a word, the word exists.

### C. Deletion

1. Find the complete word.
2. Remove its end-of-word marker.
3. Delete unnecessary nodes that are not shared by other words.
4. Preserve nodes required by other words.

## 6.4 Time Complexity

Let `L` be the length of the string.

| Operation | Time Complexity |
|---|---|
| Search | \(O(L)\) |
| Insertion | \(O(L)\) |
| Deletion | \(O(L)\) |
| Prefix Search | \(O(L)\) |

The complexity is independent of the total number of stored words, assuming direct child access is efficient.

## 6.5 Applications of Tries

1. Dictionary implementation.
2. Auto-complete suggestions.
3. Spell checking.
4. Prefix searching.
5. IP routing.
6. Search engines.
7. Word prediction.

## 6.6 Advantages

- Fast prefix searching.
- Efficient string retrieval.
- Shared prefixes are stored only once.
- Useful for dictionary-based applications.

## 6.7 Disadvantages

- Can consume a large amount of memory.
- Nodes may contain many child pointers.
- Sparse tries may waste memory.

## 6.8 Trie vs Hash Table

| Trie | Hash Table |
|---|---|
| Tree-based structure | Hash-based structure |
| Supports prefix searching | Does not naturally support prefix searching |
| Search takes \(O(L)\) | Expected search can be \(O(L)\) for string hashing plus table lookup |
| Maintains character paths | Uses hash values |
| Useful for autocomplete | Useful for exact-key lookup |

**Important Exam Facts:**

- Trie is also called a Prefix Tree.
- It is used for string searching.
- Search, insertion, and deletion take \(O(L)\) time.
- It is useful for autocomplete and spell checking.
- Common prefixes are shared.

---

# 7. Skip Lists

## 7.1 Definition

A **Skip List** is a probabilistic data structure used for efficient searching, insertion, and deletion.

It consists of multiple levels of linked lists.

Higher levels contain fewer elements and allow the search process to skip several nodes.

## 7.2 Structure of Skip Lists

A Skip List contains:

- Level 0: Contains all elements.
- Level 1: Contains a subset of elements.
- Level 2: Contains a smaller subset.
- Higher levels: Contain progressively fewer elements.

Example:

```text
Level 2:  HEAD --------------------> 30 ------> NIL

Level 1:  HEAD --------> 10 ------> 30 ------> NIL

Level 0:  HEAD -> 5 -> 10 -> 20 -> 30 -> 40 -> NIL
```

## 7.3 Searching in a Skip List

Steps:

1. Start from the highest level.
2. Move forward while the next value is smaller than the target.
3. If the next value is greater than the target, move down one level.
4. Repeat until level 0 is reached.
5. Check whether the target exists.

## 7.4 Insertion in a Skip List

1. Search for the appropriate position.
2. Generate a random level for the new node.
3. Insert the node into all levels assigned to it.
4. Update the forward pointers.

## 7.5 Deletion in a Skip List

1. Search for the target node.
2. Find its predecessor at every level where it appears.
3. Update the forward pointers to bypass the target.
4. Remove the node.

## 7.6 Time Complexity

| Operation | Expected Time | Worst-Case Time |
|---|---|---|
| Search | \(O(\log n)\) | \(O(n)\) |
| Insertion | \(O(\log n)\) | \(O(n)\) |
| Deletion | \(O(\log n)\) | \(O(n)\) |

Expected space complexity:

\[
O(n)
\]

## 7.7 Advantages

- Simple implementation compared with many balanced trees.
- Expected logarithmic search time.
- Efficient insertion and deletion.
- Does not require complex tree rotations.

## 7.8 Disadvantages

- Performance depends on random level generation.
- Worst-case search time is \(O(n)\).
- Requires additional pointers.

## 7.9 Skip List vs Balanced BST

| Skip List | Balanced BST |
|---|---|
| Uses multiple linked-list levels | Uses a tree structure |
| Uses randomization | Uses balancing rules |
| Expected \(O(\log n)\) operations | Guaranteed \(O(\log n)\) operations |
| Worst-case search is \(O(n)\) | Worst-case search is \(O(\log n)\) |
| Easier to implement in many cases | May require rotations and rebalancing |

**Important Exam Facts:**

- Skip List is a probabilistic data structure.
- It uses multiple levels of linked lists.
- Expected search complexity is \(O(\log n)\).
- Worst-case search complexity is \(O(n)\).
- Randomization determines the levels of nodes.

---

# 8. Activity Networks

## 8.1 Definition

An **Activity Network** is a directed graph used to represent activities and their dependencies in a project.

It is used in project planning, scheduling, and management.

Activity networks help determine:

- Order of activities.
- Dependencies among activities.
- Project completion time.
- Critical activities.
- Slack or float time.

## 8.2 Basic Terminology

| Term | Meaning |
|---|---|
| Activity | A task or job that consumes time and resources |
| Event | A point representing the beginning or completion of activities |
| Predecessor | An activity that must be completed before another activity |
| Successor | An activity that follows another activity |
| Duration | Time required to complete an activity |
| Critical Path | Longest-duration path through the project network |
| Slack | Time by which an activity can be delayed without delaying the project, under the relevant scheduling assumptions |

## 8.3 Types of Activity Networks

### A. Activity on Arrow (AOA)

In AOA:

- Activities are represented by arrows.
- Events are represented by nodes.
- Arrows show the direction of activity.

Example:

```text
(1) -------- A --------> (2)
```

Here, A represents an activity.

### B. Activity on Node (AON)

In AON:

- Activities are represented by nodes.
- Arrows represent dependencies between activities.

Example:

```text
[A] --------> [B] --------> [C]
```

Here, B can start only after A is completed, and C can start only after B is completed.

## 8.4 Critical Path Method (CPM)

**Critical Path Method (CPM)** is a project scheduling technique used to identify the longest-duration path in a project network.

The critical path determines the minimum possible project completion time when the activity durations and dependencies are fixed.

### Important Terms

**Earliest Start Time (ES):** Earliest time an activity can begin.

**Earliest Finish Time (EF):**

\[
EF = ES + Duration
\]

**Latest Finish Time (LF):** Latest time an activity can finish without delaying the project.

**Latest Start Time (LS):**

\[
LS = LF - Duration
\]

**Total Float:**

\[
Total\ Float = LS - ES
\]

Or:

\[
Total\ Float = LF - EF
\]

An activity on the critical path generally has zero total float.

## 8.5 Forward Pass

The forward pass calculates the earliest start and finish times.

For an activity:

\[
EF = ES + Duration
\]

For an activity with multiple predecessors:

\[
ES = \max(EF\ of\ all\ predecessors)
\]

The earliest completion time of the final project activity gives the project duration.

## 8.6 Backward Pass

The backward pass calculates the latest finish and start times.

For an activity:

\[
LS = LF - Duration
\]

For an activity with multiple successors:

\[
LF = \min(LS\ of\ all\ successors)
\]

## 8.7 Example of Critical Path

Consider the following project activities:

| Activity | Duration | Predecessor |
|---|---:|---|
| A | 3 | None |
| B | 4 | A |
| C | 2 | A |
| D | 5 | B |
| E | 3 | C |
| F | 2 | D, E |

Possible paths:

**Path 1:**

\[
A \rightarrow B \rightarrow D \rightarrow F
\]

\[
=3+4+5+2=14
\]

**Path 2:**

\[
A \rightarrow C \rightarrow E \rightarrow F
\]

\[
=3+2+3+2=10
\]

Therefore:

\[
\boxed{Critical\ Path = A-B-D-F}
\]

\[
\boxed{Project\ Duration = 14\ Units}
\]

## 8.8 PERT (Program Evaluation and Review Technique)

PERT is a project scheduling technique used when activity durations are uncertain.

It uses three time estimates:

- Optimistic Time (a): Minimum expected time.
- Most Likely Time (m): Most probable time.
- Pessimistic Time (b): Maximum expected time.

### Expected Time Formula

\[
t_e = \frac{a+4m+b}{6}
\]

### Variance Formula

\[
Variance = \left(\frac{b-a}{6}\right)^2
\]

### Example

Suppose:

- Optimistic time = 2 days
- Most likely time = 4 days
- Pessimistic time = 8 days

Expected time:

\[
t_e = \frac{2+4(4)+8}{6}
\]

\[
=\frac{26}{6}
\]

\[
\boxed{4.33\ Days}
\]

Variance:

\[
\left(\frac{8-2}{6}\right)^2
=1
\]

## 8.9 CPM vs PERT

| CPM | PERT |
|---|---|
| Critical Path Method | Program Evaluation and Review Technique |
| Uses a single duration estimate per activity | Uses three time estimates |
| Generally used when durations are relatively predictable | Useful when durations are uncertain |
| Focuses on scheduling and time-cost trade-offs | Focuses on scheduling under uncertainty |
| Common in construction and production projects | Common in research and development projects |

**Important Exam Facts:**

- Critical Path is the longest-duration path.
- Project duration is determined by the critical path.
- Critical activities have zero total float.
- CPM generally uses one time estimate.
- PERT uses optimistic, most likely, and pessimistic estimates.
- AOA represents activities using arrows.
- AON represents activities using nodes.

---

# 9. Connected Components

## 9.1 Definition

A **Connected Component** of an undirected graph is a maximal connected subgraph.

A connected graph contains exactly one connected component.

A disconnected graph contains two or more connected components.

## 9.2 Example

Consider the following graph:

```text
Component 1:

A ----- B
|       |
C ----- D


Component 2:

E ----- F
```

The graph contains two connected components:

1. Component 1: A, B, C, D
2. Component 2: E, F

There is no path connecting the two components.

## 9.3 Properties

1. Every vertex belongs to exactly one connected component.
2. Every pair of vertices within a component has a path between them.
3. No vertex in one component has a path to a vertex in another component.
4. A connected graph has exactly one connected component.
5. An isolated vertex forms a component by itself.

## 9.4 Finding Connected Components Using DFS

Depth First Search (DFS) can be used to identify connected components.

Algorithm:

1. Mark all vertices as unvisited.
2. Start DFS from an unvisited vertex.
3. Mark all reachable vertices as visited.
4. All vertices reached in that DFS belong to one component.
5. Repeat DFS from another unvisited vertex.
6. Count the number of DFS traversals started.

### Pseudocode

```text
count = 0

for each vertex v:
    if v is not visited:
        DFS(v)
        count = count + 1

return count
```

## 9.5 Finding Connected Components Using BFS

Breadth First Search can also be used.

Steps:

1. Mark all vertices as unvisited.
2. Select an unvisited vertex.
3. Start BFS using a queue.
4. Mark every reachable vertex as visited.
5. Count one component.
6. Repeat until all vertices are visited.

## 9.6 Time Complexity

Using an adjacency list:

\[
\boxed{O(V+E)}
\]

Where:

- V = Number of vertices.
- E = Number of edges.

Using an adjacency matrix, the traversal may take:

\[
O(V^2)
\]

## 9.7 Connected Components vs Strongly Connected Components

| Connected Components | Strongly Connected Components |
|---|---|
| Defined for undirected graphs | Defined for directed graphs |
| Every pair of vertices has an undirected path between them | Every pair of vertices has directed paths in both directions |
| Can be found using DFS or BFS | Commonly found using Kosaraju's or Tarjan's algorithm |
| A connected component is maximal | An SCC is maximal |

### Strongly Connected Components (SCC)

A Strongly Connected Component is a maximal set of vertices in a directed graph where every vertex is reachable from every other vertex.

Important algorithms:

- Kosaraju's Algorithm: \(O(V+E)\)
- Tarjan's Algorithm: \(O(V+E)\)

**Important Exam Facts:**

- Connected components are generally discussed in undirected graphs.
- DFS and BFS can find connected components.
- A connected graph has exactly one connected component.
- An isolated vertex forms one component.
- DFS-based component detection takes \(O(V+E)\) with an adjacency list.
- Kosaraju's and Tarjan's algorithms find strongly connected components.

---

# 10. Important Complexity Comparison

| Data Structure | Search | Insertion | Deletion |
|---|---|---|---|
| Red-Black Tree | \(O(\log n)\) | \(O(\log n)\) | \(O(\log n)\) |
| B-Tree | \(O(\log n)\) | \(O(\log n)\) | \(O(\log n)\) |
| Binomial Heap | \(O(n)\) for arbitrary key search | \(O(\log n)\) | \(O(\log n)\) for delete by known node |
| Fibonacci Heap | \(O(n)\) for arbitrary key search | \(O(1)\) amortized | \(O(\log n)\) amortized for delete by known node |
| Trie | \(O(L)\) | \(O(L)\) | \(O(L)\) |
| Skip List | \(O(\log n)\) expected | \(O(\log n)\) expected | \(O(\log n)\) expected |

**Note:** Heap search is not generally logarithmic. The logarithmic heap operations apply to priority-queue operations such as finding or extracting the minimum, not arbitrary-key searching.

---

# 11. Important Exam Facts – Quick Revision

1. Red-Black Tree is a self-balancing Binary Search Tree.
2. The root of a Red-Black Tree is always Black.
3. A Red node cannot have a Red child.
4. Height of a Red-Black Tree is at most \(2\log_2(n+1)\).
5. AVL Trees are more strictly balanced than Red-Black Trees.
6. B-Tree is a balanced multiway search tree.
7. All leaf nodes of a B-Tree are at the same level.
8. B-Trees are commonly used in database indexing.
9. B-Tree insertion uses splitting.
10. B-Tree deletion may use borrowing and merging.
11. A Binomial Heap contains a collection of Binomial Trees.
12. A Binomial Tree \(B_k\) contains \(2^k\) nodes.
13. Height of a Binomial Tree \(B_k\) is `k`.
14. No two trees in a Binomial Heap have the same degree.
15. Fibonacci Heap uses lazy consolidation.
16. Fibonacci Heap insertion takes \(O(1)\) amortized time.
17. Fibonacci Heap decrease-key takes \(O(1)\) amortized time.
18. Fibonacci Heap extract-min takes \(O(\log n)\) amortized time.
19. Trie is also known as a Prefix Tree.
20. Trie is useful for autocomplete and dictionary searching.
21. Trie operations take \(O(L)\) time, where L is the string length.
22. Skip List is a probabilistic data structure.
23. Expected search complexity of a Skip List is \(O(\log n)\).
24. Worst-case search complexity of a Skip List is \(O(n)\).
25. Activity Networks are used in project scheduling.
26. CPM stands for Critical Path Method.
27. PERT stands for Program Evaluation and Review Technique.
28. The critical path is the longest-duration path in a project network.
29. Critical activities generally have zero total float.
30. PERT uses three time estimates: optimistic, most likely, and pessimistic.
31. DFS and BFS can be used to find connected components.
32. A connected graph has exactly one connected component.
33. Kosaraju's and Tarjan's algorithms find strongly connected components.
34. Connected component detection using DFS takes \(O(V+E)\) with an adjacency list.

---

# 12. Quick Revision Table

| Topic | Key Concept |
|---|---|
| Red-Black Tree | Self-balancing BST using colors |
| B-Tree | Balanced multiway search tree |
| Binomial Heap | Collection of Binomial Trees |
| Fibonacci Heap | Lazy consolidation and efficient amortized operations |
| Trie | Prefix-based string searching |
| Skip List | Probabilistic multi-level linked list |
| Activity Network | Project scheduling and dependencies |
| CPM | Critical path and project duration |
| PERT | Scheduling under uncertain activity durations |
| Connected Components | Maximal connected subgraphs |
| DFS | Used for connected component detection |
| Kosaraju's Algorithm | Strongly connected components |
| Tarjan's Algorithm | Strongly connected components |

---

**The Dheeraj Academy | Learn Concepts, Practice Questions, Achieve Excellence!**
