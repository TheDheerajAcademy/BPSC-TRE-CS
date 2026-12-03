
# BPSC TRE 4.0 – Data Structure and Algorithm
## Practice Set – 05 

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

### Q1. What is hashing in data structures?

- A) A technique for sorting elements
- B) A technique for mapping keys to table indices
- C) A technique for traversing trees
- D) A technique for reversing arrays
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) A technique for mapping keys to table indices**

**Explanation:** Hashing is a technique that maps a key to an index in a hash table using a hash function. It enables efficient insertion, deletion and searching.

</details>

---

### Q2. What is a collision in hashing?

- A) When two keys generate the same hash table index
- B) When a hash table becomes empty
- C) When an element is deleted
- D) When a sorting algorithm fails
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) When two keys generate the same hash table index**

**Explanation:** A collision occurs when two or more different keys are mapped to the same hash table location by a hash function.

</details>

---

### Q3. Which of the following techniques is used to resolve collisions in hashing?

- A) Linear Probing
- B) Quadratic Probing
- C) Separate Chaining
- D) All of the above

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Linear Probing, Quadratic Probing and Separate Chaining are commonly used collision-resolution techniques in hash tables.

</details>

---

### Q4. Which collision-resolution technique stores multiple elements at the same index using a linked list or another collection?

- A) Linear Probing
- B) Quadratic Probing
- C) Separate Chaining
- D) Binary Search
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Separate Chaining**

**Explanation:** Separate Chaining handles collisions by maintaining a collection, commonly a linked list, at each hash table index. Multiple keys mapped to the same index are stored in that collection.

</details>

---

### Q5. What is the average-case time complexity of searching in a well-designed hash table?

- A) O(1)
- B) O(n)
- C) O(log n)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) O(1)**

**Explanation:** A well-designed hash table with a good hash function and controlled load factor provides average-case O(1) search time. In the worst case, searching may take O(n) time.

</details>

---

### Q6. What is the load factor of a hash table?

- A) Number of empty slots
- B) Ratio of stored elements to total table capacity
- C) Total number of collisions
- D) Number of hash functions used
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Ratio of stored elements to total table capacity**

**Explanation:** The load factor is calculated as:

Load Factor (α) = Number of stored elements / Total number of table slots

A higher load factor generally increases the possibility of collisions.

</details>

---

### Q7. Which data structure is commonly used to implement a Disjoint Set (Union-Find) data structure?

- A) Array
- B) Tree-based parent representation
- C) Linked List only
- D) Both A and B
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) Both A and B**

**Explanation:** Disjoint Set Union (DSU) is commonly implemented using an array-based parent representation of a forest of trees. It supports two main operations: FIND and UNION.

</details>

---

### Q8. Which of the following techniques is used to optimise the Union-Find data structure?

- A) Path Compression
- B) Union by Rank
- C) Both A and B
- D) Bubble Sorting
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B**

**Explanation:** Path Compression reduces the height of trees during FIND operations, while Union by Rank attaches the shorter tree below the taller tree. Both techniques improve the efficiency of Union-Find.

</details>

---

### Q9. Which algorithmic technique solves a problem by dividing it into smaller independent subproblems?

- A) Greedy Method
- B) Divide and Conquer
- C) Brute Force
- D) Linear Search
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Divide and Conquer**

**Explanation:** Divide and Conquer breaks a problem into smaller subproblems, solves them recursively and combines their results. Merge Sort and Quick Sort are examples.

</details>

---

### Q10. Which of the following algorithms uses the Greedy approach?

- A) Prim's Algorithm
- B) Kruskal's Algorithm
- C) Dijkstra's Algorithm (with non-negative edge weights)
- D) All of the above

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Prim's, Kruskal's and Dijkstra's algorithms use greedy choices to construct their solutions. Dijkstra's algorithm requires non-negative edge weights.

</details>

---

### Q11. What is the main idea behind the Greedy algorithm?

- A) Always select the locally optimal choice at each step
- B) Try every possible solution
- C) Divide the problem into equal halves
- D) Store all possible answers in an array
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Always select the locally optimal choice at each step**

**Explanation:** A Greedy algorithm makes the best local choice at every step with the aim of obtaining a globally optimal solution. However, greedy choices do not guarantee an optimal solution for every problem.

</details>

---

### Q12. Which of the following is an application of Dynamic Programming?

- A) Fibonacci Number Calculation
- B) 0/1 Knapsack Problem
- C) Longest Common Subsequence
- D) All of the above

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Dynamic Programming is used in problems with overlapping subproblems and optimal substructure. Fibonacci calculation, 0/1 Knapsack and Longest Common Subsequence are common examples.

</details>

---

### Q13. Which of the following is a key characteristic of Dynamic Programming?

- A) Overlapping Subproblems
- B) Optimal Substructure
- C) Both A and B
- D) Random selection of solutions
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B**

**Explanation:** Dynamic Programming is generally applicable when a problem has overlapping subproblems and optimal substructure. It stores previously computed results to avoid repeated calculations.

</details>

---

### Q14. Which technique solves a problem by storing the results of previously solved subproblems?

- A) Memoization
- B) Linear Search
- C) Bubble Sort
- D) Traversal
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Memoization**

**Explanation:** Memoization is a top-down Dynamic Programming technique that stores the results of previously computed subproblems and reuses them when needed.

</details>

---

### Q15. Which of the following is the bottom-up approach of Dynamic Programming?

- A) Recursion only
- B) Tabulation
- C) Backtracking
- D) Linear Search
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Tabulation**

**Explanation:** Tabulation is a bottom-up Dynamic Programming technique. It solves smaller subproblems first and stores their results in a table to solve larger problems.

</details>

---

### Q16. Which algorithmic technique explores possible solutions and goes back when a solution path cannot lead to a valid answer?

- A) Greedy
- B) Backtracking
- C) Binary Search
- D) Hashing
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Backtracking**

**Explanation:** Backtracking explores possible choices and abandons a path when it violates the problem's constraints or cannot produce a valid solution. N-Queens and Sudoku are common examples.

</details>

---

### Q17. Which of the following problems can be solved using Backtracking?

- A) N-Queens Problem
- B) Sudoku Solver
- C) Maze Solving
- D) All of the above

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Backtracking is useful for constraint-based problems such as N-Queens, Sudoku and maze solving. It explores possible solutions and backtracks when necessary.

</details>

---

### Q18. What is the primary purpose of a Trie data structure?

- A) Efficient storage and searching of strings
- B) Sorting numerical arrays only
- C) Implementing a stack
- D) Finding the minimum spanning tree
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Efficient storage and searching of strings**

**Explanation:** A Trie is a tree-based data structure used to store strings efficiently. It is especially useful for prefix searching, autocomplete systems and dictionary applications.

</details>

---

### Q19. Which data structure is particularly suitable for implementing an LRU (Least Recently Used) cache efficiently?

- A) Doubly Linked List and Hash Map
- B) Stack only
- C) Queue only
- D) Binary Search Tree only
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Doubly Linked List and Hash Map**

**Explanation:** An LRU cache commonly combines a Hash Map and a Doubly Linked List. The Hash Map provides average O(1) access, while the linked list supports efficient removal and rearrangement of recently used elements.

</details>

---

### Q20. Which of the following statements about algorithm analysis is correct?

- A) Time complexity measures the growth of running time with input size.
- B) Space complexity measures the memory requirements of an algorithm.
- C) Big-O notation describes an asymptotic upper bound.
- D) All of the above.

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:**
- Time Complexity describes how an algorithm's running time grows with input size.
- Space Complexity describes its memory requirements.
- Big-O notation expresses an asymptotic upper bound.

Therefore, all three statements are correct.

</details>

---


### The Dheeraj Academy
*Learn • Practice • Succeed*

**Preparation Series:** BPSC TRE 4.0 – PGT Computer Science
