
# 📘 BPSC TRE 4.0 – PGT Computer Science
## Data Structure and Algorithm – Practice Set 01

**Difficulty:** Easy to Moderate  
**Total Questions:** 20  
**Topic:** Data Structure and Algorithm

---

### Q1. Which of the following data structures follows the LIFO principle?

A. Queue  
B. Stack  
C. Linked List  
D. Tree  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: B. Stack**

**Explanation:**  
Stack follows the LIFO (Last In, First Out) principle. The element inserted last is removed first. The two main operations are PUSH and POP.

</details>

---

### Q2. Which of the following operations is performed at the beginning of a stack?

A. Enqueue  
B. Dequeue  
C. Push  
D. Traverse  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: C. Push**

**Explanation:**  
PUSH is used to insert an element into a stack, while POP removes the topmost element.

</details>

---

### Q3. Which data structure follows the FIFO principle?

A. Stack  
B. Queue  
C. Binary Tree  
D. Graph  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: B. Queue**

**Explanation:**  
Queue follows FIFO (First In, First Out). The element inserted first is removed first. Insertion takes place at the rear, and deletion takes place at the front.

</details>

---

### Q4. What is the time complexity of accessing an element in an array using its index?

A. O(n)  
B. O(log n)  
C. O(1)  
D. O(n²)  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: C. O(1)**

**Explanation:**  
Arrays support direct access through indexing. Therefore, accessing an element using its index takes constant time, O(1).

</details>

---

### Q5. Which of the following is a linear data structure?

A. Stack  
B. Queue  
C. Linked List  
D. All of the above  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**  
Stack, Queue, and Linked List are linear data structures because their elements are arranged sequentially.

</details>

---

### Q6. In a singly linked list, each node contains:

A. Only data  
B. Data and a pointer to the next node  
C. Two pointers only  
D. Data and two pointers  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: B. Data and a pointer to the next node**

**Explanation:**  
A singly linked list node consists of two parts: data and a pointer that stores the address of the next node.

</details>

---

### Q7. Which of the following searching algorithms requires sorted data for its standard implementation?

A. Linear Search  
B. Binary Search  
C. Sequential Search  
D. None of the above  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: B. Binary Search**

**Explanation:**  
Binary Search works on sorted data. It repeatedly divides the search interval into two halves, giving a time complexity of O(log n).

</details>

---

### Q8. What is the worst-case time complexity of Linear Search?

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: C. O(n)**

**Explanation:**  
In the worst case, Linear Search checks every element before finding the target or concluding that it is absent.

</details>

---

### Q9. Which sorting algorithm generally performs well on small datasets and nearly sorted arrays?

A. Insertion Sort  
B. Selection Sort  
C. Heap Sort  
D. Quick Sort  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: A. Insertion Sort**

**Explanation:**  
Insertion Sort is efficient for small and nearly sorted datasets. Its best-case time complexity is O(n), while its worst-case complexity is O(n²).

</details>

---

### Q10. What is the worst-case time complexity of Bubble Sort?

A. O(n)  
B. O(log n)  
C. O(n²)  
D. O(n log n)  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: C. O(n²)**

**Explanation:**  
Bubble Sort repeatedly compares adjacent elements and swaps them if they are in the wrong order. Its worst-case time complexity is O(n²).

</details>

---

### Q11. Which traversal technique visits the root node first in a binary tree?

A. Inorder  
B. Preorder  
C. Postorder  
D. Level Order  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: B. Preorder**

**Explanation:**  
Preorder traversal follows the sequence:

Root → Left Subtree → Right Subtree.

Inorder: Left → Root → Right.  
Postorder: Left → Right → Root.

</details>

---

### Q12. Which data structure is commonly used to implement recursion?

A. Queue  
B. Stack  
C. Graph  
D. Array only  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: B. Stack**

**Explanation:**  
Recursion uses the call stack to store function calls, local variables, and return addresses. Each recursive call creates a new stack frame.

</details>

---

### Q13. What is the maximum number of nodes at level L of a binary tree, considering the root is at level 0?

A. 2L  
B. 2L + 1  
C. 2^L  
D. L²  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: C. 2^L**

**Explanation:**  
In a binary tree, the maximum number of nodes at level L is 2^L.

For example:
- Level 0 = 1 node
- Level 1 = 2 nodes
- Level 2 = 4 nodes
- Level 3 = 8 nodes

</details>

---

### Q14. Which of the following is a non-linear data structure?

A. Array  
B. Stack  
C. Queue  
D. Tree  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: D. Tree**

**Explanation:**  
A tree is a non-linear hierarchical data structure in which nodes are connected through edges.

</details>

---

### Q15. Which data structure is commonly used in Breadth First Search (BFS)?

A. Stack  
B. Queue  
C. Priority Queue  
D. Linked List only  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: B. Queue**

**Explanation:**  
BFS uses a queue to visit vertices level by level. It first visits the neighbouring vertices before moving to the next level.

</details>

---

### Q16. What is the average-case time complexity of Quick Sort?

A. O(n)  
B. O(n²)  
C. O(n log n)  
D. O(log n)  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: C. O(n log n)**

**Explanation:**  
Quick Sort uses the divide-and-conquer approach. Its average-case time complexity is O(n log n), while its worst-case complexity is O(n²).

</details>

---

### Q17. Which of the following statements about a circular queue is correct?

A. The last position is connected logically to the first position.  
B. It follows LIFO.  
C. It does not support deletion.  
D. None of the above.  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: A. The last position is connected logically to the first position.**

**Explanation:**  
A circular queue connects the last position back to the first position. This allows efficient reuse of vacant spaces in the queue.

</details>

---

### Q18. Which of the following algorithms uses the divide-and-conquer technique?

A. Merge Sort  
B. Quick Sort  
C. Binary Search  
D. More than one of the above  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:**  
Merge Sort, Quick Sort, and Binary Search all use the divide-and-conquer approach.

- Merge Sort divides the array and merges sorted subarrays.
- Quick Sort partitions the array around a pivot.
- Binary Search repeatedly divides the search space into halves.

</details>

---

### Q19. Which of the following is true about a Binary Search Tree (BST)?

A. The left subtree contains smaller values than the root.  
B. The right subtree contains larger values than the root.  
C. Both A and B  
D. None of the above  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: C. Both A and B**

**Explanation:**  
In a standard Binary Search Tree, values in the left subtree are smaller than the root, while values in the right subtree are larger. This property applies recursively to every node.

</details>

---

### Q20. Which of the following statements about data structures is correct?

A. Array elements are stored in contiguous memory locations in the standard array representation.  
B. A stack follows FIFO.  
C. A queue follows LIFO.  
D. None of the above.  

<details>
<summary>✅ Show Answer & Explanation</summary>

**Correct Answer: A. Array elements are stored in contiguous memory locations in the standard array representation.**

**Explanation:**  
Array elements are stored in contiguous memory locations. A stack follows LIFO, whereas a queue follows FIFO.

</details>

---


**Important Topics Covered:**
- Arrays and Linked Lists
- Stack and Queue
- Searching Algorithms
- Sorting Algorithms
- Binary Trees and BST
- Tree Traversal
- Graph Traversal (BFS)
- Time Complexity
- Divide and Conquer


### The Dheeraj Academy
*Learn • Practise • Succeed*
