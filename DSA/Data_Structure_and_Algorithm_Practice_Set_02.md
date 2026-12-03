
# BPSC TRE 4.0 – Data Structure and Algorithm
## Practice Set – 02 

**Total Questions:** 20
**Difficulty Level:** Easy to Moderate
**Subject:** Data Structure and Algorithm

### Instructions
1. Each question carries one mark.
2. Select the correct option.
3. The answer and explanation are available immediately after selecting/expanding the answer section.
4. Each question contains six options.
5. Both "More than one of the above" and "None of the above" are included.

---

### Q1. What is the time complexity of inserting an element at the beginning of an array (assuming elements need to be shifted)?

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n log n)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(n)**

**Explanation:** Inserting an element at the beginning of an array requires shifting existing elements one position to the right to create space. Therefore, the time complexity is O(n).

</details>

---

### Q2. Which of the following is a disadvantage of an array?

- A) Fixed size in a traditional static array
- B) Insertion and deletion may require shifting elements
- C) Requires contiguous memory allocation
- D) All of the above

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Traditional static arrays have fixed capacity, require contiguous memory allocation, and may require shifting elements during insertion and deletion.

</details>

---

### Q3. Which pointer stores the address of the first node in a linked list?

- A) Tail
- B) Head
- C) Top
- D) Rear
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Head**

**Explanation:** The head pointer stores the address of the first node of a linked list. If the list is empty, the head pointer is generally NULL.

</details>

---

### Q4. Which of the following linked lists allows traversal in both forward and backward directions?

- A) Singly Linked List
- B) Circular Singly Linked List
- C) Doubly Linked List
- D) Linear Linked List
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Doubly Linked List**

**Explanation:** A doubly linked list contains two pointers in each node: one pointing to the previous node and another pointing to the next node. Therefore, traversal is possible in both directions.

</details>

---

### Q5. What is the time complexity of searching for an element in an unsorted singly linked list containing n elements?

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(n)**

**Explanation:** In an unsorted singly linked list, elements are checked sequentially. In the worst case, all n nodes must be traversed.

</details>

---

### Q6. Which of the following operations is not directly supported in a singly linked list without traversal?

- A) Insertion at the beginning
- B) Deletion at the beginning
- C) Accessing the first node
- D) Accessing the last node (without maintaining a tail pointer)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) Accessing the last node (without maintaining a tail pointer)**

**Explanation:** In a singly linked list, accessing the last node requires traversing the list from the head if a tail pointer is not maintained.

</details>

---

### Q7. Which data structure is most suitable for checking balanced parentheses in an expression?

- A) Queue
- B) Stack
- C) Graph
- D) Hash Table
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Stack**

**Explanation:** A stack is used to check balanced parentheses. Opening brackets are pushed onto the stack, and matching closing brackets pop them from the stack.

</details>

---

### Q8. What is the condition for stack overflow in an array-based stack?

- A) TOP = -1
- B) TOP = MAX - 1
- C) TOP = 0
- D) TOP = 1
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) TOP = MAX - 1**

**Explanation:** In a conventional array-based stack with zero-based indexing, the stack is full when TOP reaches MAX - 1. Attempting another push operation causes stack overflow.

</details>

---

### Q9. What is the condition for stack underflow?

- A) Stack is full
- B) Stack is empty
- C) Stack contains one element
- D) Stack contains two elements
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Stack is empty**

**Explanation:** Stack underflow occurs when a POP operation is performed on an empty stack. In a conventional array implementation, the empty condition is TOP = -1.

</details>

---

### Q10. Which of the following is an application of a stack?

- A) Function call management
- B) Expression evaluation
- C) Parentheses matching
- D) All of the above

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Stacks are widely used in function calls, recursion, expression evaluation, syntax parsing and parentheses matching.

</details>

---

### Q11. Which operation is used to insert an element into a queue?

- A) Push
- B) Pop
- C) Enqueue
- D) Dequeue
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Enqueue**

**Explanation:** Enqueue is the insertion operation in a queue. A new element is added at the rear end.

</details>

---

### Q12. Which operation removes an element from a queue?

- A) Push
- B) Pop
- C) Enqueue
- D) Dequeue
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) Dequeue**

**Explanation:** Dequeue removes an element from the front of a queue. A queue follows the FIFO principle.

</details>

---

### Q13. Which of the following is an application of a queue?

- A) CPU scheduling
- B) Printer scheduling
- C) Breadth-First Search
- D) All of the above

- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Queues are used in CPU scheduling, printer management, BFS traversal and various resource-sharing systems.

</details>

---

### Q14. In a circular queue of size N, what is the next position after index N-1?

- A) N
- B) N-1
- C) 0
- D) -1
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) 0**

**Explanation:** A circular queue connects its last index back to index 0. The next position is calculated using:

**(index + 1) % N**

For index N-1, the result is 0.

</details>

---

### Q15. Which of the following data structures is used to implement a priority queue efficiently?

- A) Binary Heap
- B) Stack
- C) Singly Linked List only
- D) Array only
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Binary Heap**

**Explanation:** A binary heap is a commonly used implementation of a priority queue. It supports efficient insertion and removal of the highest- or lowest-priority element.

</details>

---

### Q16. Which of the following statements about a circular linked list is correct?

- A) The last node points to NULL.
- B) The last node points to the first node.
- C) It cannot be traversed.
- D) It must contain exactly two nodes.
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) The last node points to the first node.**

**Explanation:** In a circular linked list, the last node points back to the first node instead of pointing to NULL. This creates a circular structure.

</details>

---

### Q17. Which of the following is the correct postfix expression for the infix expression A + B * C?

- A) AB+C*
- B) ABC*+
- C) +A*BC
- D) ABC+*
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) ABC*+**

**Explanation:** Multiplication has higher precedence than addition.

First, evaluate B * C, giving BC*.

Then add A, giving ABC*+.

</details>

---

### Q18. Which of the following is true about a deque (Double Ended Queue)?

- A) Insertion is possible only at the front.
- B) Deletion is possible only at the rear.
- C) Insertion and deletion are possible at both ends.
- D) It follows only the LIFO principle.
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Insertion and deletion are possible at both ends.**

**Explanation:** A deque allows insertion and deletion at both the front and rear ends. It is called a Double Ended Queue.

</details>

---

### Q19. If a stack is implemented using a linked list, where is insertion generally performed for O(1) time complexity?

- A) At the beginning
- B) At the middle
- C) At the end after traversal
- D) At a random position
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) At the beginning**

**Explanation:** A linked-list-based stack generally uses the head node as the top. Insertion at the beginning requires only pointer updates and takes O(1) time.

</details>

---

### Q20. Which of the following statements about arrays and linked lists is correct?

- A) Arrays provide constant-time random access.
- B) Linked lists require contiguous memory allocation.
- C) Insertion at the beginning of an array generally requires shifting elements.
- D) Both A and C are correct.
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) Both A and C are correct.**

**Explanation:** Arrays support O(1) random access using indices. Insertion at the beginning generally requires shifting elements. Linked lists do not require contiguous memory allocation.

</details>

---


### The Dheeraj Academy
*Learn • Practice • Succeed*

**Preparation Series:** BPSC TRE 4.0 – PGT Computer Science
