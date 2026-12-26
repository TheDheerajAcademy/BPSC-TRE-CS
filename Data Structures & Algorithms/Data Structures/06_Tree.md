 **The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter 6: Tree

## 1. Introduction to Tree

A **Tree** is a non-linear hierarchical data structure consisting of nodes connected by edges.

It represents hierarchical relationships between elements.

Unlike arrays, stacks and queues, a tree does not store elements sequentially.

### Real-Life Examples

1. File and folder structure.
2. Organization hierarchy.
3. Family tree.
4. HTML DOM structure.
5. Database indexing.
6. Computer directory system.

### Tree Representation

```text
              A
             / \
            B   C
           / \   \
          D   E   F
```

Here:

- A is the root node.
- B and C are children of A.
- D and E are children of B.
- F is the child of C.

---

## 2. Basic Terminology Used in Trees

Consider the following tree:

```text
              A
             / \
            B   C
           / \   \
          D   E   F
             /
            G
```

| Term | Definition | Example |
|---|---|---|
| Node | Basic element of a tree | A, B, C |
| Root | Topmost node of a tree | A |
| Edge | Connection between two nodes | A-B |
| Parent | Node having one or more children | B is parent of D and E |
| Child | Node directly below another node | D is child of B |
| Siblings | Nodes having the same parent | B and C |
| Leaf Node | Node having no children | D, G, F |
| Internal Node | Node having at least one child | A, B, C, E |
| Degree of Node | Number of children of a node | Degree of B = 2 |
| Degree of Tree | Maximum degree of any node | 2 |
| Path | Sequence of connected nodes | A-B-E-G |
| Path Length | Number of edges in a path | A-B-E-G = 3 |
| Ancestor | Any predecessor on the path from root | A and B are ancestors of G |
| Descendant | Any node below a given node | G is descendant of B |
| Depth | Number of edges from root to a node | Depth of G = 3 |
| Height of Node | Longest downward path to a leaf | Height of B = 2 |
| Height of Tree | Height of root node | 3 |
| Subtree | Tree formed by a node and its descendants | Subtree rooted at B |
| Forest | Collection of disjoint trees | Removing root creates a forest |

**Important:**

- A tree with `n` nodes has exactly `n - 1` edges.
- The root has no parent.
- Every node except the root has exactly one parent.
- A tree is a connected and acyclic structure.
- A tree with at least one node has at least one leaf node.

### Important Terminology Difference

**Depth:** Number of edges from the root to a particular node.

**Height:** Number of edges in the longest downward path from a node to a leaf.

For a tree with a single node:

- Height = 0
- Depth of root = 0

Some textbooks define height and depth using the number of nodes instead of edges. Always check the convention used in the question.

---

## 3. Binary Tree

A **Binary Tree** is a tree in which each node can have at most two children.

These children are called:

1. Left Child
2. Right Child

### Representation

```text
              A
             / \
            B   C
           / \   \
          D   E   F
```

A binary tree node contains:

- Data
- Pointer to the left child
- Pointer to the right child

### Binary Tree Node in C

```c
struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};
```

### Important Properties of Binary Tree

Assume the root is at level 0.

1. Maximum number of nodes at level `L`:

```text
2^L
```

2. Maximum number of nodes in a binary tree of height `h`:

```text
2^(h+1) - 1
```

3. Minimum number of nodes in a binary tree of height `h`:

```text
h + 1
```

4. Maximum number of leaf nodes in a binary tree of height `h`:

```text
2^h
```

5. Minimum possible height for `n` nodes:

```text
ceil(log2(n + 1)) - 1
```

6. Maximum possible height for `n` nodes:

```text
n - 1
```

These formulas assume height is measured in edges.

---

## 4. Types of Binary Trees

### A. Full Binary Tree

A **Full Binary Tree** is a binary tree in which every node has either zero or exactly two children.

A node cannot have only one child.

```text
              A
             / \
            B   C
           / \
          D   E
```

Properties:

- Every internal node has exactly two children.
- Every leaf node has zero children.
- If internal nodes = `I`, leaf nodes = `L`:

```text
L = I + 1
```

Total number of nodes:

```text
N = 2I + 1
```

### B. Complete Binary Tree

A **Complete Binary Tree** is a binary tree in which:

- All levels except possibly the last are completely filled.
- Nodes in the last level are filled from left to right.

```text
              A
             / \
            B   C
           / \  /
          D  E F
```

Important:

- There are no gaps between nodes in the last level.
- It is commonly represented using an array.
- Binary Heaps are complete binary trees.

### C. Perfect Binary Tree

A **Perfect Binary Tree** is a binary tree in which:

- Every internal node has exactly two children.
- All leaf nodes are at the same level.

```text
              A
             / \
            B   C
           / \ / \
          D  E F  G
```

Properties:

Total nodes:

```text
N = 2^(h+1) - 1
```

Leaf nodes:

```text
L = 2^h
```

Internal nodes:

```text
I = 2^h - 1
```

### D. Balanced Binary Tree

A **Balanced Binary Tree** is a binary tree in which the heights of left and right subtrees are kept sufficiently balanced according to a defined balancing rule.

For an AVL tree, the height difference between left and right subtrees of every node cannot exceed 1.

### E. Skewed Binary Tree

A skewed binary tree is a tree in which every node has only one child.

Types:

**Left Skewed Tree**

```text
        A
       /
      B
     /
    C
   /
  D
```

**Right Skewed Tree**

```text
A
 \
  B
   \
    C
     \
      D
```

A skewed binary tree behaves like a linked list.

Its height for `n` nodes is:

```text
n - 1
```

### Comparison of Binary Trees

| Type | Main Condition |
|---|---|
| Full | Every node has 0 or 2 children |
| Complete | All levels full except possibly last; last filled left to right |
| Perfect | All internal nodes have 2 children and all leaves at same level |
| Balanced | Height remains controlled according to a balancing rule |
| Skewed | Every node has only one child |

---

## 5. Strictly Binary Tree

A **Strictly Binary Tree** is a binary tree in which every non-leaf node has exactly two children.

It is also called a:

- Proper Binary Tree
- Full Binary Tree (in the common textbook terminology)

**Important:** Strictly binary tree and full binary tree generally refer to the same property in standard DSA textbooks.

---

## 6. Extended Binary Tree

An **Extended Binary Tree** is formed by replacing every NULL child pointer of a binary tree with a special external node.

It is also called a 2-tree in some textbooks.

### Example

Original tree:

```text
          A
         / \
        B   C
```

Extended tree:

```text
              A
             / \
            B   C
           / \ / \
          X  X X  X
```

Here, `X` represents an external node.

### Important Property

If:

- `I` = Number of internal nodes
- `E` = Number of external nodes

Then:

```text
E = I + 1
```

Total nodes:

```text
N = 2I + 1
```

---

## 7. Binary Tree Representation

A binary tree can be represented mainly in two ways:

1. Array Representation
2. Linked List Representation

### A. Array Representation

In array representation, tree nodes are stored in an array.

Assume the root is stored at index 0.

For a node at index `i`:

**Left Child:**

```text
2i + 1
```

**Right Child:**

```text
2i + 2
```

**Parent:**

```text
floor((i - 1) / 2)
```

### Example

```text
              A
             / \
            B   C
           / \   \
          D   E   F
```

Array representation:

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Value | A | B | C | D | E | NULL | F |

### Array Representation Using 1-Based Indexing

If the root is stored at index 1:

- Left Child = `2i`
- Right Child = `2i + 1`
- Parent = `floor(i / 2)`

### Advantages

1. Simple implementation.
2. Fast access to parent and child positions.
3. Efficient for complete binary trees.
4. Commonly used in heap implementation.

### Disadvantages

1. Wastes memory for sparse trees.
2. Difficult to represent highly skewed trees efficiently.
3. Fixed array capacity may restrict growth.

### B. Linked List Representation

In linked representation, each node contains:

- Data
- Pointer to left child
- Pointer to right child

```text
struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};
```

### Representation

```text
          +------+
          |  A   |
          +------+
          /      \
         v        v
       Left     Right
       Child    Child
```

### Advantages

1. Dynamic memory allocation.
2. No unnecessary array positions for missing children.
3. Suitable for irregular trees.
4. Insertion and deletion are flexible.

### Disadvantages

1. Extra memory is required for pointers.
2. No direct index-based access.
3. Pointer management makes implementation more complex.

### Array vs Linked Representation

| Basis | Array | Linked List |
|---|---|---|
| Memory | Contiguous array | Dynamically allocated nodes |
| Access | Index-based | Pointer-based |
| Space efficiency | Good for complete trees | Good for sparse trees |
| Insertion | May require resizing | Dynamic |
| Pointer overhead | No child pointers per node | Two child pointers per node |
| Common use | Binary Heap | BST and other tree structures |

---

## 8. Tree Traversal

**Tree Traversal** is the process of visiting every node of a tree exactly once in a particular order.

The three main Depth First Search (DFS) traversals of a binary tree are:

1. Inorder
2. Preorder
3. Postorder

Another important traversal is Level Order Traversal.

Consider the following tree:

```text
              A
             / \
            B   C
           / \ / \
          D  E F  G
```

### A. Inorder Traversal (Left, Root, Right)

Order:

1. Visit Left Subtree.
2. Visit Root.
3. Visit Right Subtree.

Formula:

```text
LEFT -> ROOT -> RIGHT
```

Output:

```text
D B E A F C G
```

### B. Preorder Traversal (Root, Left, Right)

Order:

1. Visit Root.
2. Visit Left Subtree.
3. Visit Right Subtree.

Formula:

```text
ROOT -> LEFT -> RIGHT
```

Output:

```text
A B D E C F G
```

### C. Postorder Traversal (Left, Right, Root)

Order:

1. Visit Left Subtree.
2. Visit Right Subtree.
3. Visit Root.

Formula:

```text
LEFT -> RIGHT -> ROOT
```

Output:

```text
D E B F G C A
```

### D. Level Order Traversal

In level order traversal, nodes are visited level by level from left to right.

It uses a **Queue**.

Output:

```text
A B C D E F G
```

### Comparison of Traversals

| Traversal | Order | Output |
|---|---|---|
| Inorder | Left, Root, Right | D B E A F C G |
| Preorder | Root, Left, Right | A B D E C F G |
| Postorder | Left, Right, Root | D E B F G C A |
| Level Order | Level by Level | A B C D E F G |

### Recursive Inorder Traversal in C

```c
void inorder(struct Node *root)
{
    if (root == NULL)
        return;

    inorder(root->left);
    printf("%d ", root->data);
    inorder(root->right);
}
```

### Recursive Preorder Traversal in C

```c
void preorder(struct Node *root)
{
    if (root == NULL)
        return;

    printf("%d ", root->data);
    preorder(root->left);
    preorder(root->right);
}
```

### Recursive Postorder Traversal in C

```c
void postorder(struct Node *root)
{
    if (root == NULL)
        return;

    postorder(root->left);
    postorder(root->right);
    printf("%d ", root->data);
}
```

### Level Order Traversal Using Queue

```text
1. Insert root into queue.
2. While queue is not empty:
   a. Remove front node.
   b. Visit the node.
   c. Insert its left child if present.
   d. Insert its right child if present.
```

### Complexity of Traversal

| Traversal | Time Complexity | Auxiliary Space |
|---|---|---|
| Inorder | O(n) | O(h) |
| Preorder | O(n) | O(h) |
| Postorder | O(n) | O(h) |
| Level Order | O(n) | O(w) |

Where:

- `n` = Number of nodes.
- `h` = Height of tree.
- `w` = Maximum width of tree.

For a skewed tree, recursive DFS may require O(n) stack space.

---

## 9. Constructing Binary Tree from Given Traversals

A binary tree can be constructed using traversal sequences.

### Important Rules

1. Preorder gives the root first.
2. Postorder gives the root last.
3. Inorder identifies the left and right subtrees when node values are distinct.
4. Inorder + Preorder uniquely determines a binary tree when all node values are distinct.
5. Inorder + Postorder uniquely determines a binary tree when all node values are distinct.
6. Preorder + Postorder alone does not generally determine a unique binary tree.

### A. Inorder and Preorder

Consider:

```text
Preorder: A B D E C F G
Inorder : D B E A F C G
```

Step 1: The first element of preorder is the root.

```text
Root = A
```

Step 2: Find A in inorder.

```text
D B E | A | F C G
```

Left subtree:

```text
D B E
```

Right subtree:

```text
F C G
```

Step 3: Recursively construct the left and right subtrees.

Final tree:

```text
              A
             / \
            B   C
           / \ / \
          D  E F  G
```

### B. Inorder and Postorder

Consider:

```text
Postorder: D E B F G C A
Inorder  : D B E A F C G
```

Step 1: The last element of postorder is the root.

```text
Root = A
```

Step 2: Find A in inorder.

```text
D B E | A | F C G
```

Step 3: Recursively construct the left and right subtrees.

Final tree:

```text
              A
             / \
            B   C
           / \ / \
          D  E F  G
```

---

## 10. Binary Search Tree (BST)

A **Binary Search Tree (BST)** is a binary tree in which each node follows a specific ordering property.

### BST Property

For every node:

- All values in the left subtree are smaller than the node's value.
- All values in the right subtree are greater than the node's value.
- Both left and right subtrees must also be BSTs.

Assume duplicate values are not allowed.

### Example

```text
              50
             /  \
           30    70
          / \    / \
         20 40  60  80
```

### Important Property

Inorder traversal of a BST produces values in **sorted ascending order** when distinct keys are used.

Output:

```text
20 30 40 50 60 70 80
```

---

## 11. Searching in BST

Searching in BST is performed by comparing the key with the current node.

### Algorithm

1. If root is NULL, element is not found.
2. If key equals root data, element is found.
3. If key is smaller, search the left subtree.
4. If key is greater, search the right subtree.

### Example

Search 60:

```text
              50
             /  \
           30    70
          / \    / \
         20 40  60  80
```

Steps:

```text
60 > 50 -> Move Right
60 < 70 -> Move Left
60 = 60 -> Found
```

### C Code

```c
struct Node* search(struct Node *root, int key)
{
    if (root == NULL || root->data == key)
        return root;

    if (key < root->data)
        return search(root->left, key);

    return search(root->right, key);
}
```

---

## 12. Insertion in BST

A new node is inserted at the appropriate position while maintaining the BST property.

### Algorithm

1. If the tree is empty, create a new root.
2. If the value is smaller than the current node, move left.
3. If the value is greater than the current node, move right.
4. Repeat until an empty position is found.
5. Insert the new node.

### Example

Insert:

```text
50, 30, 70, 20, 40
```

Final BST:

```text
              50
             /  \
           30    70
          / \
         20 40
```

### C Code

```c
struct Node* insert(struct Node *root, int value)
{
    if (root == NULL)
    {
        struct Node *newNode =
            (struct Node*)malloc(sizeof(struct Node));

        newNode->data = value;
        newNode->left = NULL;
        newNode->right = NULL;

        return newNode;
    }

    if (value < root->data)
        root->left = insert(root->left, value);

    else if (value > root->data)
        root->right = insert(root->right, value);

    return root;
}
```

---

## 13. Deletion in BST

Deletion in BST has three important cases.

### Case 1: Deleting a Leaf Node

A leaf node has no children.

Example: Delete 20.

Before:

```text
              50
             /  \
           30    70
          / \
         20 40
```

After:

```text
              50
             /  \
           30    70
             \
             40
```

Simply remove the node.

### Case 2: Deleting a Node with One Child

Replace the node with its only child.

Example: Delete 30.

Before:

```text
              50
             /  \
           30    70
             \
             40
```

After:

```text
              50
             /  \
           40    70
```

### Case 3: Deleting a Node with Two Children

Replace the node with either:

1. Inorder Successor (smallest value in right subtree).
2. Inorder Predecessor (largest value in left subtree).

Then delete the replacement node from its original position.

Example: Delete 50.

Before:

```text
              50
             /  \
           30    70
          / \    / \
         20 40  60  80
```

Inorder successor of 50 = 60.

After:

```text
              60
             /  \
           30    70
          / \     \
         20 40     80
```

### Important Facts

- Inorder successor = Smallest node in right subtree.
- Inorder predecessor = Largest node in left subtree.

---

## 14. Modification of Data in BST

Modification means changing the value stored in a node.

A BST must maintain its ordering property after modification.

If a node's key is changed directly, the BST property may be violated.

A safe approach is:

1. Delete the old key.
2. Insert the new key at its correct position.

---

## 15. Time Complexity of BST Operations

Let `h` be the height of the BST.

| Operation | Average Case | Worst Case |
|---|---|---|
| Searching | O(log n) | O(n) |
| Insertion | O(log n) | O(n) |
| Deletion | O(log n) | O(n) |
| Traversal | O(n) | O(n) |

**Important:**

- A balanced BST generally has height O(log n).
- A skewed BST may have height O(n).
- The worst case occurs when nodes are inserted in already sorted order.

---

## 16. Threaded Binary Tree

In an ordinary binary tree, many left and right pointers may be NULL.

A **Threaded Binary Tree** uses these NULL pointers to store links to inorder predecessor or successor nodes.

These special links are called **Threads**.

### Purpose

1. To use otherwise NULL pointers.
2. To support traversal without recursion.
3. To support traversal without an auxiliary stack.

### Types of Threaded Binary Tree

**A. Left Threaded Binary Tree**

NULL left pointers are replaced with threads to inorder predecessors.

**B. Right Threaded Binary Tree**

NULL right pointers are replaced with threads to inorder successors.

**C. Fully or Double Threaded Binary Tree**

Both left and right NULL pointers are replaced with threads where possible.

### Example

```text
              20
             /  \
           10    30
```

Inorder traversal:

```text
10 20 30
```

Possible threads:

- Right thread of 10 points to 20.
- Left thread of 30 points to 20.

### Node Structure

```c
struct Node
{
    int data;

    struct Node *left;
    struct Node *right;

    int lthread;
    int rthread;
};
```

A thread flag indicates whether the corresponding pointer represents a child link or a thread.

### Advantages

- Reduces unused NULL links.
- Inorder traversal can be performed without recursion.
- Avoids an auxiliary stack for traversal.

---

## 17. Traversing Threaded Binary Tree

In an inorder threaded binary tree:

1. Start from the leftmost node.
2. Visit the current node.
3. If the right pointer is a thread, follow it to the inorder successor.
4. Otherwise, move to the leftmost node in the right subtree.
5. Repeat until traversal is complete.

### Inorder Sequence

For:

```text
              20
             /  \
           10    30
```

Traversal:

```text
10 -> 20 -> 30
```

**Important:** Threaded trees make inorder traversal possible without recursion or an explicit stack.

---

## 18. Huffman Coding Using Binary Tree

**Huffman Coding** is a lossless data compression technique that assigns variable-length binary codes to characters based on their frequencies.

- Frequently occurring characters get shorter codes.
- Less frequently occurring characters get longer codes.
- The resulting codes are prefix-free.

### Important Terms

| Term | Meaning |
|---|---|
| Frequency | Number of occurrences of a character |
| Huffman Tree | Binary tree used to generate codes |
| Prefix-Free Code | No code is the prefix of another code |
| Compression | Reducing the number of bits required |

### Huffman Coding Algorithm

1. Create a leaf node for every character with its frequency.
2. Insert all nodes into a Min Priority Queue.
3. Remove the two nodes with the smallest frequencies.
4. Create a new internal node with frequency equal to their sum.
5. Make the two removed nodes its children.
6. Insert the new node into the priority queue.
7. Repeat until only one node remains.
8. The remaining node becomes the root of the Huffman Tree.
9. Assign 0 to the left edge and 1 to the right edge.
10. The path from root to a leaf gives the character's code.

### Example

Character frequencies:

| Character | Frequency |
|---|---:|
| A | 5 |
| B | 9 |
| C | 12 |
| D | 13 |
| E | 16 |
| F | 45 |

Repeatedly combine the two smallest frequencies:

```text
5 + 9 = 14
12 + 13 = 25
14 + 16 = 30
25 + 30 = 55
45 + 55 = 100
```

One possible Huffman tree:

```text
                 100
                /   \
              F:45   55
                    /  \
                  25    30
                 / \   /  \
               C:12 D:13 14 E:16
                         / \
                       A:5 B:9
```

Assigning 0 to left and 1 to right:

| Character | Huffman Code |
|---|---|
| F | 0 |
| C | 100 |
| D | 101 |
| A | 1100 |
| B | 1101 |
| E | 111 |

**Note:** Different tie-breaking choices can produce different valid Huffman codes with the same optimal weighted cost.

### Advantages

1. Lossless compression.
2. Frequently occurring characters use fewer bits.
3. Prefix-free codes allow unambiguous decoding.

### Applications

- File compression.
- ZIP compression.
- Multimedia compression systems.
- Data transmission.

---

## 19. AVL Tree

An **AVL Tree** is a self-balancing Binary Search Tree.

It was introduced by Adelson-Velsky and Landis.

It maintains balance after insertion and deletion through rotations.

### Balance Factor

Balance Factor (BF) is calculated as:

```text
BF = Height(Left Subtree) - Height(Right Subtree)
```

For an AVL tree, the balance factor of every node must be:

```text
-1, 0, or +1
```

If the balance factor becomes less than -1 or greater than +1, the tree becomes unbalanced and requires rotation.

### Four Types of AVL Rotations

1. LL Rotation
2. RR Rotation
3. LR Rotation
4. RL Rotation

### A. LL Rotation (Right Rotation)

Occurs when insertion takes place in the left subtree of the left child.

Before:

```text
          30
         /
        20
       /
      10
```

After right rotation:

```text
        20
       /  \
      10   30
```

### B. RR Rotation (Left Rotation)

Occurs when insertion takes place in the right subtree of the right child.

Before:

```text
      10
        \
         20
           \
            30
```

After left rotation:

```text
        20
       /  \
      10   30
```

### C. LR Rotation

Occurs when insertion takes place in the right subtree of the left child.

Before:

```text
          30
         /
        10
          \
           20
```

Steps:

1. Left rotation on node 10.
2. Right rotation on node 30.

After:

```text
        20
       /  \
      10   30
```

### D. RL Rotation

Occurs when insertion takes place in the left subtree of the right child.

Before:

```text
      10
        \
         30
        /
       20
```

Steps:

1. Right rotation on node 30.
2. Left rotation on node 10.

After:

```text
        20
       /  \
      10   30
```

### AVL Rotation Summary

| Case | Insertion Position | Rotation |
|---|---|---|
| LL | Left of Left Child | Right Rotation |
| RR | Right of Right Child | Left Rotation |
| LR | Right of Left Child | Left Rotation, then Right Rotation |
| RL | Left of Right Child | Right Rotation, then Left Rotation |

### AVL Tree Complexity

| Operation | Time Complexity |
|---|---|
| Searching | O(log n) |
| Insertion | O(log n) |
| Deletion | O(log n) |
| Traversal | O(n) |

**Important:** AVL trees maintain logarithmic height.

---

## 20. B-Tree

A **B-Tree** is a self-balancing multiway search tree commonly used in databases and file systems.

Unlike a binary tree, a B-Tree node can contain multiple keys and multiple children.

### Properties of B-Tree

For a B-Tree of order `m`:

1. A node can have at most `m` children.
2. A node can contain at most `m - 1` keys.
3. Every non-root internal node has at least `ceil(m/2)` children.
4. Every non-root node has at least `ceil(m/2) - 1` keys.
5. The root has at least one key if the tree is non-empty.
6. All leaf nodes are at the same level.
7. Keys within a node are stored in sorted order.

### Example of B-Tree

```text
              [20 | 40]
             /    |    \
            /     |     \
       [5|10] [25|30] [50|60]
```

### Operations

**Searching:**

- Search keys within the current node.
- If the key is not found, move to the appropriate child.

**Insertion:**

- Insert the key into the appropriate leaf.
- If a node overflows, split it.
- Promote the middle key to the parent.

**Deletion:**

- Delete the key while maintaining minimum occupancy.
- Borrow a key from a sibling or merge nodes when necessary.

### Applications

1. Database indexing.
2. File systems.
3. External storage indexing.
4. Large data retrieval systems.

### Complexity

Searching, insertion and deletion generally take:

```text
O(log n)
```

The height is logarithmic because each node can have multiple children.

---

## 21. B+ Tree

A **B+ Tree** is a variation of the B-Tree in which all actual data records or record pointers are stored at the leaf level.

Internal nodes contain separator keys used for navigation.

Leaf nodes are commonly linked to support sequential and range access.

### Structure

```text
                 [20 | 40]
                /    |    \
               /     |     \
       [5|10] <-> [20|30] <-> [40|50|60]
```

This is a simplified illustration of linked leaf nodes.

### Properties

1. All data records or record pointers are stored at leaf nodes.
2. Internal nodes contain search keys.
3. Leaf nodes are usually linked.
4. All leaves are at the same level.
5. Supports efficient range queries.
6. Commonly used in database indexing.

### B-Tree vs B+ Tree

| Basis | B-Tree | B+ Tree |
|---|---|---|
| Data storage | Keys and records may appear in internal and leaf nodes | Records or record pointers are stored at leaves |
| Internal nodes | May store records | Store separator keys |
| Leaf nodes | Not necessarily linked | Commonly linked |
| Search | May finish at an internal node | Reaches a leaf |
| Range queries | Less efficient generally | Efficient |
| Sequential access | Less convenient | Convenient |

---

## 22. Binary Heap

A **Binary Heap** is a complete binary tree that satisfies the heap-order property.

It is commonly used to implement Priority Queues and Heap Sort.

### Types of Binary Heap

1. Min Heap
2. Max Heap

### A. Min Heap

In a Min Heap, the parent node is smaller than or equal to its children.

The root contains the minimum element.

```text
              10
             /  \
           20    30
          / \
         40 50
```

Property:

```text
Parent <= Children
```

### B. Max Heap

In a Max Heap, the parent node is greater than or equal to its children.

The root contains the maximum element.

```text
              50
             /  \
           40    30
          / \
         10 20
```

Property:

```text
Parent >= Children
```

### Min Heap vs Max Heap

| Basis | Min Heap | Max Heap |
|---|---|---|
| Root | Minimum element | Maximum element |
| Parent-child relation | Parent <= Children | Parent >= Children |
| Priority Queue | Minimum priority value first | Maximum priority value first |
| Root deletion | Removes minimum | Removes maximum |

---

## 23. Heap Representation Using Array

A Binary Heap is commonly represented using an array.

Assume 0-based indexing.

For a node at index `i`:

**Left Child:**

```text
2i + 1
```

**Right Child:**

```text
2i + 2
```

**Parent:**

```text
floor((i - 1) / 2)
```

For 1-based indexing:

- Left Child = `2i`
- Right Child = `2i + 1`
- Parent = `floor(i / 2)`

---

## 24. Heap Operations

### A. Insertion in Heap

Insertion takes place at the next available position to maintain the complete binary tree property.

Then the inserted element is moved upward until the heap property is restored.

This process is called:

- Heapify Up
- Bubble Up
- Sift Up

### Example: Min Heap

Insert 5 into:

```text
          10
         /  \
        20   30
```

Initially insert at the next available position:

```text
          10
         /  \
        20   30
       /
      5
```

Compare 5 with its parent 20 and swap:

```text
          10
         /  \
        5    30
       /
      20
```

Compare 5 with its parent 10 and swap:

```text
           5
          / \
        10   30
       /
      20
```

The Min Heap property is restored.

### B. Deletion in Heap

In a Min Heap, deletion generally removes the root (minimum element).

Steps:

1. Remove the root.
2. Move the last element to the root.
3. Remove the last array position.
4. Compare the new root with its children.
5. Swap with the smaller child if required.
6. Continue until the heap property is restored.

This process is called:

- Heapify Down
- Bubble Down
- Sift Down

### C. Peek Operation

- Min Heap: Returns the minimum element.
- Max Heap: Returns the maximum element.

The root is returned without deletion.

---

## 25. Heap Sort

**Heap Sort** is a comparison-based sorting algorithm that uses a Binary Heap.

For ascending order, Heap Sort generally uses a Max Heap.

### Algorithm

1. Build a Max Heap from the given array.
2. Swap the root (maximum element) with the last element.
3. Reduce the heap size by one.
4. Apply heapify to restore the Max Heap property.
5. Repeat until the heap size becomes one.

### Example

Input:

```text
4, 10, 3, 5, 1
```

Build Max Heap:

```text
10, 5, 3, 4, 1
```

Repeatedly remove the maximum element and restore the heap.

Sorted output:

```text
1, 3, 4, 5, 10
```

### Heap Sort Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |

Auxiliary Space:

```text
O(1)
```

**Important Facts:**

- Heap Sort is an in-place sorting algorithm.
- Heap Sort is not stable in its standard implementation.
- Building a heap takes O(n), not O(n log n).
- Heap Sort uses O(n log n) time overall.

---

## 26. Comparison of Important Trees

| Tree | Main Property | Important Application |
|---|---|---|
| Binary Tree | At most two children | Hierarchical representation |
| BST | Left < Root < Right | Searching |
| AVL Tree | Self-balancing BST | Efficient searching |
| B-Tree | Multiway balanced search tree | Database indexing |
| B+ Tree | Records at leaf level | Database indexing and range queries |
| Min Heap | Parent <= Children | Minimum Priority Queue |
| Max Heap | Parent >= Children | Maximum Priority Queue |
| Huffman Tree | Frequency-based coding tree | Data compression |
| Threaded Tree | NULL pointers replaced by threads | Efficient traversal |

---

## 27. Complexity Comparison of Tree Operations

| Operation | BST Average | BST Worst | AVL Tree |
|---|---|---|---|
| Searching | O(log n) | O(n) | O(log n) |
| Insertion | O(log n) | O(n) | O(log n) |
| Deletion | O(log n) | O(n) | O(log n) |
| Traversal | O(n) | O(n) | O(n) |

### Heap Complexity

| Operation | Time Complexity |
|---|---|
| Find Min in Min Heap | O(1) |
| Find Max in Max Heap | O(1) |
| Insert | O(log n) |
| Delete Root | O(log n) |
| Heapify | O(log n) |
| Build Heap | O(n) |
| Heap Sort | O(n log n) |

### B-Tree and B+ Tree

Searching, insertion and deletion generally take O(log n) time, with the tree height determined by the number of keys and branching factor.

---

## 28. Important Formulas for BPSC TRE 4.0

### Binary Tree

Maximum nodes at level L:

```text
2^L
```

Maximum nodes at height h:

```text
2^(h+1) - 1
```

Maximum leaf nodes at height h:

```text
2^h
```

Minimum height for n nodes:

```text
ceil(log2(n + 1)) - 1
```

Maximum height for n nodes:

```text
n - 1
```

### Full Binary Tree

If I = Internal Nodes and L = Leaf Nodes:

```text
L = I + 1
```

Total nodes:

```text
N = 2I + 1
```

### Edges in a Tree

```text
Edges = Nodes - 1
```

### Array Representation of Binary Tree

For 0-based indexing:

```text
Left Child  = 2i + 1
Right Child = 2i + 2
Parent      = floor((i - 1) / 2)
```

For 1-based indexing:

```text
Left Child  = 2i
Right Child = 2i + 1
Parent      = floor(i / 2)
```

### AVL Balance Factor

```text
BF = Height(Left Subtree) - Height(Right Subtree)
```

Allowed balance factors:

```text
-1, 0, +1
```

### Extended Binary Tree

```text
External Nodes = Internal Nodes + 1
```

---

## 29. Important Facts for BPSC TRE 4.0

1. Tree is a non-linear hierarchical data structure.
2. A tree with n nodes has n - 1 edges.
3. The topmost node is called the root.
4. Nodes with no children are called leaf nodes.
5. A binary tree has at most two children per node.
6. A full binary tree has either zero or two children per node.
7. A complete binary tree fills the last level from left to right.
8. A perfect binary tree has all internal nodes with two children and all leaves at the same level.
9. A skewed binary tree behaves like a linked list.
10. A binary tree with height h has at most 2^(h+1) - 1 nodes.
11. Inorder traversal of a BST gives sorted order.
12. Preorder traversal follows Root-Left-Right.
13. Inorder traversal follows Left-Root-Right.
14. Postorder traversal follows Left-Right-Root.
15. Level order traversal uses a Queue.
16. DFS traversals commonly use recursion or a Stack.
17. Preorder gives the root as the first element.
18. Postorder gives the root as the last element.
19. Inorder + Preorder can uniquely determine a binary tree with distinct values.
20. Inorder + Postorder can uniquely determine a binary tree with distinct values.
21. Preorder + Postorder alone does not generally determine a unique binary tree.
22. A BST follows Left < Root < Right for distinct keys.
23. In a BST, inorder successor is the smallest node in the right subtree.
24. In a BST, inorder predecessor is the largest node in the left subtree.
25. BST deletion has three cases: leaf, one child and two children.
26. AVL Tree is a self-balancing BST.
27. AVL balance factor is -1, 0 or +1.
28. LL imbalance is corrected by right rotation.
29. RR imbalance is corrected by left rotation.
30. LR imbalance requires left rotation followed by right rotation.
31. RL imbalance requires right rotation followed by left rotation.
32. B-Tree is a multiway balanced search tree.
33. B+ Tree stores records or record pointers at leaf nodes.
34. B+ Tree leaf nodes are commonly linked.
35. Huffman Coding is a lossless compression technique.
36. Huffman Coding uses a greedy algorithm and a Min Priority Queue.
37. Threaded Binary Tree uses NULL pointers to store predecessor or successor links.
38. Binary Heap is a complete binary tree.
39. Min Heap has the minimum element at the root.
40. Max Heap has the maximum element at the root.
41. Heap Sort generally uses a Max Heap for ascending order.
42. Heap Sort is in-place but not stable in its standard implementation.
43. Building a Binary Heap takes O(n) time.
44. Heap insertion and root deletion take O(log n) time.
45. Binary Heap is commonly used to implement Priority Queue.

---

## 30. Quick Revision

| Concept | Key Point |
|---|---|
| Tree | Non-linear data structure |
| Root | Topmost node |
| Leaf | Node with no children |
| Internal Node | Node with at least one child |
| Binary Tree | At most 2 children |
| Full Binary Tree | 0 or 2 children |
| Complete Binary Tree | Last level filled left to right |
| Perfect Binary Tree | All levels completely filled |
| Skewed Tree | One child per node |
| BST | Left < Root < Right |
| Inorder | Left, Root, Right |
| Preorder | Root, Left, Right |
| Postorder | Left, Right, Root |
| Level Order | Uses Queue |
| AVL | Self-balancing BST |
| LL | Right Rotation |
| RR | Left Rotation |
| LR | Left then Right Rotation |
| RL | Right then Left Rotation |
| B-Tree | Multiway balanced search tree |
| B+ Tree | Records at leaf level |
| Threaded Tree | Uses NULL links as threads |
| Huffman Tree | Lossless compression |
| Min Heap | Minimum at root |
| Max Heap | Maximum at root |
| Heap Sort | O(n log n) |
| Build Heap | O(n) |

---

**The Dheeraj Academy | Learn • Practice • Succeed**
