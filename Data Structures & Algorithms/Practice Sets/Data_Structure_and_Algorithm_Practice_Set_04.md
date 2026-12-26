
# BPSC TRE 4.0 – Data Structure and Algorithm
## Practice Set – 04 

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

### Q1. Which searching algorithm requires the input data to be sorted?

- A) Linear Search
- B) Binary Search
- C) Sequential Search
- D) Hash Search
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Binary Search**

**Explanation:** Binary Search requires sorted data. It repeatedly divides the search interval into two halves to locate the target element efficiently.

</details>

---

### Q2. What is the best-case time complexity of Linear Search?

- A) O(n)
- B) O(log n)
- C) O(1)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(1)**

**Explanation:** The best case occurs when the required element is found at the first position. Only one comparison is needed.

</details>

---

### Q3. What is the worst-case time complexity of Binary Search?

- A) O(n)
- B) O(log n)
- C) O(n log n)
- D) O(1)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) O(log n)**

**Explanation:** Binary Search reduces the search space by half in every iteration. Therefore, its worst-case time complexity is O(log n).

</details>

---

### Q4. Which sorting algorithm repeatedly compares adjacent elements and swaps them if they are in the wrong order?

- A) Selection Sort
- B) Merge Sort
- C) Bubble Sort
- D) Quick Sort
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Bubble Sort**

**Explanation:** Bubble Sort compares adjacent elements and swaps them when necessary. After each pass, the largest unsorted element moves towards its correct position.

</details>

---

### Q5. Which sorting algorithm repeatedly selects the minimum element from the unsorted portion?

- A) Bubble Sort
- B) Selection Sort
- C) Insertion Sort
- D) Merge Sort
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Selection Sort**

**Explanation:** Selection Sort finds the smallest element in the unsorted portion and places it at the beginning of that portion. This process continues until the array is sorted.

</details>

---

### Q6. What is the worst-case time complexity of Merge Sort?

- A) O(n)
- B) O(n²)
- C) O(n log n)
- D) O(log n)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(n log n)**

**Explanation:** Merge Sort follows the Divide and Conquer approach. It divides the array into smaller parts, sorts them recursively and merges them. Its best, average and worst-case time complexities are O(n log n).

</details>

---

### Q7. Which of the following sorting algorithms uses the Divide and Conquer technique?

- A) Merge Sort
- B) Quick Sort
- C) Both A and B
- D) Selection Sort
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Both A and B**

**Explanation:** Merge Sort and Quick Sort use the Divide and Conquer approach. They divide a problem into smaller subproblems and combine or process their results.

</details>

---

### Q8. What is the worst-case time complexity of Quick Sort?

- A) O(n)
- B) O(log n)
- C) O(n log n)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) O(n²)**

**Explanation:** Quick Sort has O(n²) worst-case complexity when partitions are highly unbalanced, such as repeatedly producing one empty partition and one partition of size n-1.

</details>

---

### Q9. Which of the following sorting algorithms is generally considered an in-place sorting algorithm?

- A) Heap Sort
- B) Selection Sort
- C) Insertion Sort
- D) All of the above
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:** Heap Sort, Selection Sort and Insertion Sort can all be implemented as in-place sorting algorithms, requiring only a small amount of auxiliary memory.

</details>

---

### Q10. Which sorting algorithm is particularly efficient for small or nearly sorted arrays?

- A) Insertion Sort
- B) Heap Sort
- C) Selection Sort
- D) Quick Sort in every case
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Insertion Sort**

**Explanation:** Insertion Sort performs efficiently on small and nearly sorted datasets. Its best-case time complexity is O(n), when the input is already sorted.

</details>

---

### Q11. What does Big-O notation represent?

- A) Lower bound
- B) Upper bound
- C) Exact running time in seconds
- D) Average memory usage only
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Upper bound**

**Explanation:** Big-O notation describes an asymptotic upper bound on the growth rate of an algorithm's time or space requirements. It is commonly used to express worst-case complexity.

</details>

---

### Q12. Which asymptotic notation represents a lower bound?

- A) Big-O (O)
- B) Big-Omega (Ω)
- C) Big-Theta (Θ)
- D) Big-Delta (Δ)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B) Big-Omega (Ω)**

**Explanation:** Big-Omega notation represents an asymptotic lower bound on the growth rate of a function.

</details>

---

### Q13. Which asymptotic notation represents a tight bound?

- A) O
- B) Ω
- C) Θ
- D) All of the above
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) Θ**

**Explanation:** Big-Theta notation represents a tight asymptotic bound. It provides both an upper and a lower bound on the growth rate.

</details>

---

### Q14. Arrange the following time complexities in increasing order of growth rate.

- A) O(1), O(log n), O(n), O(n log n), O(n²)
- B) O(n²), O(n), O(log n), O(1), O(n log n)
- C) O(log n), O(1), O(n²), O(n), O(n log n)
- D) O(n), O(1), O(log n), O(n²), O(n log n)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A)**

**Explanation:** The increasing order of common time complexities is:

O(1) < O(log n) < O(n) < O(n log n) < O(n²)

An algorithm with a lower growth rate generally scales better for large inputs.

</details>

---

### Q15. What is the time complexity of the following loop?

```c
for(int i = 0; i < n; i++) {
    printf("%d", i);
}
```

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(n)**

**Explanation:** The loop executes n times. Each iteration performs a constant-time operation. Therefore, the overall time complexity is O(n).

</details>

---

### Q16. What is the time complexity of the following nested loop?

```c
for(int i = 0; i < n; i++) {
    for(int j = 0; j < n; j++) {
        printf("%d", i + j);
    }
}
```

- A) O(n)
- B) O(log n)
- C) O(n²)
- D) O(n log n)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(n²)**

**Explanation:** The outer loop executes n times, and the inner loop also executes n times for each outer iteration.

Total executions = n × n = n².

Therefore, the time complexity is O(n²).

</details>

---

### Q17. What is the time complexity of the following loop?

```c
for(int i = 1; i < n; i = i * 2) {
    printf("%d", i);
}
```

- A) O(n)
- B) O(n²)
- C) O(log n)
- D) O(1)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(log n)**

**Explanation:** The loop variable doubles during every iteration:

1, 2, 4, 8, 16, ...

The number of iterations required to reach n is approximately log₂ n. Therefore, the time complexity is O(log n).

</details>

---

### Q18. What is the auxiliary space complexity of an iterative Binary Search algorithm?

- A) O(n)
- B) O(log n)
- C) O(1)
- D) O(n²)
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C) O(1)**

**Explanation:** Iterative Binary Search uses a fixed number of variables, such as low, high and mid. Therefore, its auxiliary space complexity is O(1).

Note: Recursive Binary Search requires O(log n) auxiliary space due to the recursion call stack.

</details>

---

### Q19. Which algorithmic design technique solves a problem by combining solutions of smaller subproblems?

- A) Divide and Conquer
- B) Linear Search
- C) Brute Force only
- D) Sequential Access
- E) More than one of the above
- F) None of the above

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A) Divide and Conquer**

**Explanation:** Divide and Conquer divides a problem into smaller subproblems, solves them recursively and combines their results to obtain the final solution. Merge Sort is a common example.

</details>

---

### Q20. Which of the following statements about sorting algorithms is correct?

- A) Merge Sort has O(n log n) worst-case time complexity.
- B) Bubble Sort has O(n²) worst-case time complexity.
- C) Selection Sort has O(n²) worst-case time complexity.
- D) All of the above.
- E) More than one of the above.
- F) None of the above.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D) All of the above**

**Explanation:**
- Merge Sort: O(n log n) worst-case time complexity.
- Bubble Sort: O(n²) worst-case time complexity.
- Selection Sort: O(n²) worst-case time complexity.

Therefore, all three statements are correct.

</details>

---


### The Dheeraj Academy
*Learn • Practice • Succeed*

**Preparation Series:** BPSC TRE 4.0 – PGT Computer Science
