
# BPSC TRE 4.0 – Data Structure and Algorithm
## Practice Set – 01 (Easy to Moderate)

**Total Questions:** 20  
**Difficulty Level:** Easy to Moderate  
**Subject:** Data Structure and Algorithm

### Instructions
1. Each question carries one mark.
2. Select the correct option.
3. The correct answer and explanation will be displayed after selecting an option.
4. Each question has six options.
5. "More than one of the above" and "None of the above" are included.

---

### Q1. Which data structure follows the LIFO (Last In, First Out) principle?

- A) Queue
- B) Stack
- C) Linked List
- D) Tree
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Stack**

**Explanation:** A stack follows the LIFO principle, meaning the last element inserted is the first element removed. The main operations are PUSH (insertion) and POP (deletion).

</details>

---

### Q2. Which of the following data structures follows the FIFO (First In, First Out) principle?

- A) Stack
- B) Queue
- C) Graph
- D) Binary Tree
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Queue**

**Explanation:** A queue follows the FIFO principle. The element inserted first is removed first. Insertion takes place at the rear, while deletion takes place at the front.

</details>

---

### Q3. What is the time complexity of accessing an element at a specific index in an array?

- A) O(1)
- B) O(n)
- C) O(log n)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) O(1)**

**Explanation:** Arrays provide direct access to elements using their index. Therefore, accessing an element takes constant time, O(1).

</details>

---

### Q4. Which of the following is a linear data structure?

- A) Graph
- B) Tree
- C) Stack
- D) Both A and B
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Stack**

**Explanation:** A stack is a linear data structure because its elements are arranged sequentially. Trees and graphs are non-linear data structures.

</details>

---

### Q5. Which operation is performed to insert an element into a stack?

- A) Enqueue
- B) Dequeue
- C) Push
- D) Pop
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Push**

**Explanation:** PUSH is used to insert an element into a stack, whereas POP is used to remove the topmost element.

</details>

---

### Q6. Which of the following is the correct time complexity of binary search in a sorted array?

- A) O(n)
- B) O(log n)
- C) O(n²)
- D) O(1)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) O(log n)**

**Explanation:** Binary search repeatedly divides the search interval into two halves. Therefore, its time complexity is O(log n). The array must be sorted.

</details>

---

### Q7. Which data structure is generally used in the implementation of recursion?

- A) Queue
- B) Stack
- C) Graph
- D) Heap
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Stack**

**Explanation:** Recursion uses the system call stack to store function calls, local variables, and return addresses. Each recursive call creates a new stack frame.

</details>

---

### Q8. What is the worst-case time complexity of linear search in an array of n elements?

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n log n)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(n)**

**Explanation:** In the worst case, linear search checks every element before finding the target or determining that it is absent. Hence, its time complexity is O(n).

</details>

---

### Q9. Which of the following sorting algorithms generally has O(n²) worst-case time complexity?

- A) Bubble Sort
- B) Selection Sort
- C) Insertion Sort
- D) All of the above
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Bubble Sort, Selection Sort, and Insertion Sort all have O(n²) worst-case time complexity.

</details>

---

### Q10. Which of the following is an example of a non-linear data structure?

- A) Array
- B) Stack
- C) Queue
- D) Tree
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) Tree**

**Explanation:** A tree is a non-linear data structure because its elements are organised hierarchically through parent-child relationships.

</details>

---

### Q11. What is the maximum number of children a node can have in a binary tree?

- A) 1
- B) 2
- C) 3
- D) 4
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) 2**

**Explanation:** In a binary tree, each node can have at most two children, commonly called the left child and right child.

</details>

---

### Q12. Which traversal technique visits the root node before its left and right subtrees?

- A) Inorder
- B) Postorder
- C) Preorder
- D) Level Order
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Preorder**

**Explanation:** Preorder traversal follows the sequence Root → Left → Right (NLR).

</details>

---

### Q13. Which data structure is used in Breadth-First Search (BFS)?

- A) Stack
- B) Queue
- C) Heap
- D) Array only
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Queue**

**Explanation:** BFS uses a queue to visit vertices level by level. It explores all adjacent vertices before moving to the next level.

</details>

---

### Q14. Which data structure is commonly used in Depth-First Search (DFS)?

- A) Queue
- B) Stack
- C) Priority Queue
- D) Circular Queue
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Stack**

**Explanation:** DFS uses a stack to explore a path as deeply as possible before backtracking. It can also be implemented using recursion.

</details>

---

### Q15. What is the time complexity of inserting a node at the beginning of a singly linked list?

- A) O(1)
- B) O(n)
- C) O(log n)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) O(1)**

**Explanation:** Insertion at the beginning requires updating the new node's next pointer and the head pointer. No traversal is required, so the time complexity is O(1).

</details>

---

### Q16. Which of the following sorting algorithms is stable in its standard implementation?

- A) Merge Sort
- B) Bubble Sort
- C) Insertion Sort
- D) All of the above
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Merge Sort, Bubble Sort, and Insertion Sort are stable in their standard implementations. A stable sorting algorithm preserves the relative order of equal elements.

</details>

---

### Q17. What is the average-case time complexity of Quick Sort?

- A) O(n)
- B) O(n²)
- C) O(n log n)
- D) O(log n)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(n log n)**

**Explanation:** Quick Sort generally divides the array into partitions around a pivot. Its average-case time complexity is O(n log n), while its worst-case complexity is O(n²).

</details>

---

### Q18. Which of the following is a self-balancing binary search tree?

- A) AVL Tree
- B) Red-Black Tree
- C) Both A and B
- D) Binary Heap
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B**

**Explanation:** AVL Trees and Red-Black Trees are self-balancing binary search trees. They maintain balance to ensure efficient searching, insertion, and deletion.

</details>

---

### Q19. What is the time complexity of inserting an element into a binary search tree in the average case?

- A) O(1)
- B) O(log n)
- C) O(n²)
- D) O(n log n)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) O(log n)**

**Explanation:** In an average, reasonably balanced Binary Search Tree (BST), insertion takes O(log n) time. In the worst case, an unbalanced BST may require O(n) time.

</details>

---

### Q20. Which of the following statements about a circular queue is correct?

- A) The last position is connected to the first position.
- B) It helps utilise unused spaces in a linear queue.
- C) It follows the FIFO principle.
- D) All of the above.
- E) More than one of the above.
- F) None of the above.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** A circular queue connects its last position to its first position logically. It follows FIFO and allows efficient reuse of available spaces.

</details>

---

### The Dheeraj Academy
*Learn • Practice • Succeed*

**Preparation Series:** BPSC TRE 4.0 – PGT Computer Science
