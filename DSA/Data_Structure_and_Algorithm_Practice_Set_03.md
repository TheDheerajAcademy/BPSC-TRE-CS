
# BPSC TRE 4.0 – Data Structure and Algorithm
## Practice Set – 03 

**Total Questions:** 20
**Difficulty Level:** Easy to Moderate
**Subject:** Data Structure and Algorithm

### Instructions
1. Each question carries one mark.
2. Select the correct option.
3. The answer and explanation are available after selecting/expanding the answer section.
4. Each question contains six options.
5. Both "More than one of the above" and "None of the above" are included.

---

### Q1. What is the maximum number of nodes at level L in a binary tree, assuming the root is at level 0?

- A) L
- B) 2L
- C) 2^L
- D) L²
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) 2^L**

**Explanation:** The maximum number of nodes at level L in a binary tree is 2^L. For example, level 0 has at most 1 node, level 1 has at most 2 nodes, and level 2 has at most 4 nodes.

</details>

---

### Q2. What is the maximum number of nodes in a binary tree of height h, where the root is at height 0?

- A) 2^h
- B) 2^(h+1) - 1
- C) 2h + 1
- D) h²
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) 2^(h+1) - 1**

**Explanation:** A binary tree has a maximum of 2^i nodes at level i. Therefore, the maximum total number of nodes is:

1 + 2 + 4 + ... + 2^h = 2^(h+1) - 1.

</details>

---

### Q3. Which traversal of a Binary Search Tree (BST) produces the elements in sorted ascending order?

- A) Preorder
- B) Postorder
- C) Inorder
- D) Level Order
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Inorder**

**Explanation:** Inorder traversal follows Left → Root → Right. In a Binary Search Tree, this traversal visits nodes in ascending order of their keys.

</details>

---

### Q4. Which of the following is the correct sequence for preorder traversal?

- A) Left → Root → Right
- B) Root → Left → Right
- C) Left → Right → Root
- D) Right → Root → Left
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Root → Left → Right**

**Explanation:** Preorder traversal visits the root node first, followed by the left subtree and then the right subtree. It is also known as NLR traversal.

</details>

---

### Q5. Which traversal follows the sequence Left → Right → Root?

- A) Inorder
- B) Preorder
- C) Postorder
- D) Level Order
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Postorder**

**Explanation:** Postorder traversal visits the left subtree first, then the right subtree, and finally the root node. It is also called LRN traversal.

</details>

---

### Q6. Which data structure is commonly used to perform level-order traversal of a binary tree?

- A) Stack
- B) Queue
- C) Heap
- D) Hash Table
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Queue**

**Explanation:** Level-order traversal visits nodes level by level. A queue is used to maintain the order in which nodes are processed.

</details>

---

### Q7. In a Binary Search Tree, which condition is generally followed by every node?

- A) Left subtree contains smaller keys.
- B) Right subtree contains greater keys.
- C) Both A and B.
- D) All keys must be equal.
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B.**

**Explanation:** In a standard BST with distinct keys, the left subtree contains smaller keys and the right subtree contains greater keys than the root. The same property applies recursively to each subtree.

</details>

---

### Q8. Which of the following is a self-balancing Binary Search Tree?

- A) AVL Tree
- B) Red-Black Tree
- C) Both A and B
- D) Complete Binary Tree
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B**

**Explanation:** AVL Trees and Red-Black Trees are self-balancing BSTs. They maintain balance through rotations and other structural adjustments to support efficient operations.

</details>

---

### Q9. What is the balance factor of a node in an AVL tree?

- A) Height of left subtree minus height of right subtree
- B) Number of children of a node
- C) Total number of nodes in the tree
- D) Height of the entire tree
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Height of left subtree minus height of right subtree**

**Explanation:** The balance factor of an AVL node is calculated as:

Balance Factor = Height(Left Subtree) - Height(Right Subtree)

For an AVL tree, the balance factor of every node must be -1, 0, or +1.

</details>

---

### Q10. Which rotation is required to correct an LL imbalance in an AVL tree?

- A) Left Rotation
- B) Right Rotation
- C) Left-Right Rotation
- D) Right-Left Rotation
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Right Rotation**

**Explanation:** An LL imbalance occurs when a node becomes unbalanced due to insertion in the left subtree of its left child. It is corrected using a single right rotation.

</details>

---

### Q11. Which of the following is a complete binary tree?

- A) Every node has exactly two children.
- B) All levels are completely filled except possibly the last level, which is filled from left to right.
- C) Every node has at most one child.
- D) Every leaf must be at the same level.
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B)**

**Explanation:** A complete binary tree has all levels completely filled except possibly the last level. The last level must be filled from left to right.

</details>

---

### Q12. Which of the following statements about a full binary tree is correct?

- A) Every node has either zero or two children.
- B) Every node has exactly one child.
- C) Every level must be completely filled.
- D) Every leaf must be at the same level.
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A)**

**Explanation:** In a full binary tree, every node has either zero children (leaf node) or exactly two children. A full binary tree does not necessarily have all leaves at the same level.

</details>

---

### Q13. Which data structure is commonly used to implement a binary heap?

- A) Linked List only
- B) Array
- C) Graph
- D) Stack only
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Array**

**Explanation:** A binary heap is commonly implemented using an array because it is a complete binary tree. Parent and child positions can be calculated using array indices.

For zero-based indexing:
- Left Child = 2i + 1
- Right Child = 2i + 2
- Parent = floor((i - 1)/2)

</details>

---

### Q14. In a Max Heap, which element is always present at the root?

- A) Smallest element
- B) Largest element
- C) Middle element
- D) Random element
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Largest element**

**Explanation:** In a Max Heap, every parent node is greater than or equal to its children. Therefore, the maximum element is always located at the root.

</details>

---

### Q15. What is the time complexity of inserting an element into a binary heap?

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) O(log n)**

**Explanation:** Insertion takes place at the next available position, followed by heapifying upward if necessary. Since the height of a binary heap is O(log n), insertion takes O(log n) time in the worst case.

</details>

---

### Q16. A graph consists of which of the following basic components?

- A) Vertices
- B) Edges
- C) Both A and B
- D) Only arrays
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B**

**Explanation:** A graph is a non-linear data structure consisting of vertices (nodes) and edges (connections between vertices).

</details>

---

### Q17. Which graph contains no cycles?

- A) Cyclic Graph
- B) Acyclic Graph
- C) Complete Graph
- D) Weighted Graph
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Acyclic Graph**

**Explanation:** An acyclic graph is a graph that does not contain any cycle. A tree is a connected, undirected, acyclic graph.

</details>

---

### Q18. What is the maximum number of edges in a simple undirected graph with n vertices?

- A) n
- B) n - 1
- C) n(n - 1)/2
- D) n²
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) n(n - 1)/2**

**Explanation:** In a simple undirected graph, there can be at most one edge between any two distinct vertices and no self-loops.

Therefore:

Maximum Edges = n(n - 1)/2

</details>

---

### Q19. Which algorithm is used to find the shortest path from a single source in a weighted graph with non-negative edge weights?

- A) Binary Search
- B) Dijkstra's Algorithm
- C) Bubble Sort
- D) Prim's Algorithm
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Dijkstra's Algorithm**

**Explanation:** Dijkstra's algorithm finds shortest paths from a single source to other vertices in a weighted graph, provided all edge weights are non-negative.

</details>

---

### Q20. Which of the following algorithms is used to find a Minimum Spanning Tree (MST)?

- A) Prim's Algorithm
- B) Kruskal's Algorithm
- C) Both A and B
- D) Dijkstra's Algorithm
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B**

**Explanation:** Prim's and Kruskal's algorithms are commonly used to find a Minimum Spanning Tree of a connected, weighted, undirected graph. An MST connects all vertices with the minimum possible total edge weight and contains no cycles.

</details>

---

### The Dheeraj Academy
*Learn • Practice • Succeed*

**Preparation Series:** BPSC TRE 4.0 – PGT Computer Science
