**The Dheeraj Academy | Data Structures | BPSC TRE 4.0**

# Chapter 4: Stack

## 1. Introduction to Stack

A **Stack** is a linear data structure in which insertion and deletion of elements take place only at one end, called the **TOP**.

Stack follows the **LIFO (Last In, First Out)** principle.

- The element inserted last is removed first.
- Insertion operation is called **PUSH**.
- Deletion operation is called **POP**.

### Real-Life Examples

1. Stack of plates.
2. Stack of books.
3. Undo operation in text editors.
4. Browser history.
5. Function calls in programming.

### Stack Representation

```text
        TOP
         |
       +---+
       | 40 |  <-- Last inserted
       +---+
       | 30 |
       +---+
       | 20 |
       +---+
       | 10 |
       +---+
```

If we perform POP, element `40` will be removed first.

---

## 2. Stack as an Abstract Data Type (ADT)

A Stack ADT defines the operations that can be performed on a stack without specifying how they are implemented.

### Basic Stack Operations

| Operation | Description |
|---|---|
| PUSH(x) | Inserts element x at the top |
| POP() | Removes and returns the top element |
| PEEK() / TOP() | Returns the top element without removing it |
| isEmpty() | Checks whether the stack is empty |
| isFull() | Checks whether the stack is full |
| SIZE() | Returns the number of elements |

### Important Conditions

**Stack Overflow:**

Occurs when we try to insert an element into a full stack.

**Stack Underflow:**

Occurs when we try to delete an element from an empty stack.

---

## 3. Array Implementation of Stack

A stack can be implemented using an array.

Two important components are:

- `stack[]` – Stores stack elements.
- `top` – Stores the index of the top element.

Initially:

```c
top = -1;
```

This indicates that the stack is empty.

### PUSH Operation

Algorithm:

1. Check whether the stack is full.
2. If `top == MAX - 1`, report Stack Overflow.
3. Otherwise, increment `top`.
4. Insert the new element at `stack[top]`.

```c
void push(int value)
{
    if (top == MAX - 1)
    {
        printf("Stack Overflow");
    }
    else
    {
        top++;
        stack[top] = value;
    }
}
```

### POP Operation

Algorithm:

1. Check whether the stack is empty.
2. If `top == -1`, report Stack Underflow.
3. Otherwise, return `stack[top]`.
4. Decrement `top`.

```c
int pop()
{
    if (top == -1)
    {
        printf("Stack Underflow");
        return -1;
    }
    else
    {
        int value = stack[top];
        top--;
        return value;
    }
}
```

### PEEK Operation

```c
int peek()
{
    if (top == -1)
    {
        printf("Stack is Empty");
        return -1;
    }

    return stack[top];
}
```

### Complete Array Implementation in C

```c
#include <stdio.h>
#define MAX 5

int stack[MAX];
int top = -1;

void push(int value)
{
    if (top == MAX - 1)
    {
        printf("Stack Overflow\n");
    }
    else
    {
        stack[++top] = value;
        printf("%d inserted\n", value);
    }
}

int pop()
{
    if (top == -1)
    {
        printf("Stack Underflow\n");
        return -1;
    }

    return stack[top--];
}

void display()
{
    if (top == -1)
    {
        printf("Stack is Empty\n");
        return;
    }

    for (int i = top; i >= 0; i--)
    {
        printf("%d\n", stack[i]);
    }
}

int main()
{
    push(10);
    push(20);
    push(30);

    display();

    printf("Deleted: %d\n", pop());

    display();

    return 0;
}
```

### Time Complexity

| Operation | Time Complexity |
|---|---|
| PUSH | O(1) |
| POP | O(1) |
| PEEK | O(1) |
| isEmpty | O(1) |
| isFull | O(1) |
| Display | O(n) |

**Important:** Array implementation has a fixed capacity unless a dynamically resizable array is used.

---

## 4. Linked List Implementation of Stack

A stack can also be implemented using a linked list.

Each node contains:

- Data
- Pointer to the next node

The `top` pointer points to the first node of the linked list.

### Representation

```text
 TOP
  |
  v
+------+------+
|  30  |   o----> +------+------+
+------+------+  |  20  |   o----> +------+------+
                 +------+------+  |  10  | NULL |
                                  +------+------+
```

### PUSH Operation

A new node is inserted at the beginning of the linked list.

```c
void push(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    if (newNode == NULL)
    {
        printf("Memory Overflow");
        return;
    }

    newNode->data = value;
    newNode->next = top;
    top = newNode;
}
```

### POP Operation

The first node is deleted from the linked list.

```c
int pop()
{
    if (top == NULL)
    {
        printf("Stack Underflow");
        return -1;
    }

    struct Node *temp = top;
    int value = temp->data;

    top = top->next;
    free(temp);

    return value;
}
```

### Complete Linked List Implementation in C

```c
#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *top = NULL;

void push(int value)
{
    struct Node *newNode;

    newNode = (struct Node*)malloc(sizeof(struct Node));

    if (newNode == NULL)
    {
        printf("Memory Overflow\n");
        return;
    }

    newNode->data = value;
    newNode->next = top;
    top = newNode;
}

int pop()
{
    if (top == NULL)
    {
        printf("Stack Underflow\n");
        return -1;
    }

    struct Node *temp = top;
    int value = temp->data;

    top = top->next;
    free(temp);

    return value;
}

void display()
{
    struct Node *temp = top;

    while (temp != NULL)
    {
        printf("%d\n", temp->data);
        temp = temp->next;
    }
}

int main()
{
    push(10);
    push(20);
    push(30);

    display();

    printf("Deleted: %d\n", pop());

    return 0;
}
```

### Array vs Linked List Implementation of Stack

| Basis | Array | Linked List |
|---|---|---|
| Memory allocation | Usually static/fixed capacity | Dynamic |
| Memory utilization | May waste allocated space | Allocates nodes as needed |
| Size | Limited by array capacity | Limited by available memory |
| Implementation | Simple | Relatively complex |
| Extra memory | No pointer required per element | Pointer required per node |
| PUSH | O(1) | O(1) |
| POP | O(1) | O(1) |
| Overflow | When array becomes full | When memory allocation fails |

---

## 5. Applications of Stack

Stacks are widely used in computer science.

Important applications include:

1. Expression conversion.
2. Expression evaluation.
3. Parenthesis matching.
4. Function calls.
5. Recursion.
6. Backtracking.
7. Undo and Redo operations.
8. Browser history.
9. Depth First Search (DFS).
10. Reversing strings.

### Example: Reversing a String

Input:

```text
HELLO
```

Push all characters into a stack:

```text
H -> E -> L -> L -> O
```

Pop all characters:

```text
OLLEH
```

Therefore, a stack can reverse a string because it follows LIFO.

---

## 6. Expression Notations

An arithmetic expression can be represented in three major ways:

1. Infix Notation
2. Prefix Notation
3. Postfix Notation

### A. Infix Notation

In infix notation, the operator is written between operands.

Example:

```text
A + B
```

It is the commonly used mathematical notation.

### B. Prefix Notation

In prefix notation, the operator is written before operands.

Example:

```text
+ A B
```

It is also called **Polish Notation**.

### C. Postfix Notation

In postfix notation, the operator is written after operands.

Example:

```text
A B +
```

It is also called **Reverse Polish Notation (RPN)**.

### Comparison

| Notation | Operator Position | Example |
|---|---|---|
| Infix | Between operands | A + B |
| Prefix | Before operands | + A B |
| Postfix | After operands | A B + |

### More Examples

| Infix | Prefix | Postfix |
|---|---|---|
| A + B | +AB | AB+ |
| A - B | -AB | AB- |
| A * B | *AB | AB* |
| A / B | /AB | AB/ |
| (A+B)*C | *+ABC | AB+C* |
| A+B*C | +A*BC | ABC*+ |
| (A+B)/(C-D) | /+AB-CD | AB+CD-/ |

### Advantages of Prefix and Postfix

- Parentheses are generally not required to determine evaluation order.
- Operator precedence ambiguity is removed.
- They are useful in expression evaluation using stacks.
- Postfix expressions are commonly used in stack-based evaluation.

---

## 7. Operator Precedence and Associativity

Operator precedence determines which operator is evaluated first.

Associativity determines the evaluation direction when operators have equal precedence.

### Common Precedence Table

| Priority | Operator | Meaning | Associativity |
|---|---|---|---|
| Highest | `()` | Parentheses | Left to right for grouped expressions |
| 1 | `^` | Exponentiation (mathematical convention) | Right to left |
| 2 | `*`, `/`, `%` | Multiplication, Division, Modulus | Left to right |
| 3 | `+`, `-` | Addition, Subtraction | Left to right |

**Important Note:** In C programming, `^` represents bitwise XOR, not exponentiation. The table above uses `^` only as a mathematical exponentiation operator for expression-conversion examples.

### Example 1

```text
A + B * C
```

Multiplication has higher precedence.

Postfix:

```text
ABC*+
```

Prefix:

```text
+A*BC
```

### Example 2

```text
(A + B) * C
```

Parentheses have priority.

Postfix:

```text
AB+C*
```

Prefix:

```text
*+ABC
```

### Associativity Example

```text
A - B - C
```

Subtraction is left-associative.

Therefore:

```text
(A - B) - C
```

Postfix:

```text
AB-C-
```

---

## 8. Infix to Postfix Conversion

A stack is used to convert an infix expression into postfix notation.

### Rules

1. If the scanned symbol is an operand, add it directly to the output.
2. If the symbol is `(`, push it into the stack.
3. If the symbol is `)`, pop operators until `(` is found.
4. If the symbol is an operator, compare its precedence with the operator at the top of the stack.
5. Pop higher-precedence operators from the stack.
6. For equal precedence, pop when the incoming operator is left-associative.
7. Push the incoming operator.
8. After scanning the complete expression, pop all remaining operators.

### Example

Convert:

```text
A + B * C
```

| Scanned Symbol | Stack | Output |
|---|---|---|
| A | Empty | A |
| + | + | A |
| B | + | AB |
| * | + * | AB |
| C | + * | ABC |
| End | Empty | ABC*+ |

**Final Postfix Expression:**

```text
ABC*+
```

### Another Example

Convert:

```text
(A + B) * C
```

| Scanned Symbol | Stack | Output |
|---|---|---|
| ( | ( | Empty |
| A | ( | A |
| + | ( + | A |
| B | ( + | AB |
| ) | Empty | AB+ |
| * | * | AB+ |
| C | * | AB+C |
| End | Empty | AB+C* |

**Final Postfix Expression:**

```text
AB+C*
```

### Algorithm

```text
INFIX_TO_POSTFIX(expression)

1. Create an empty stack.
2. Create an empty output string.

3. Scan expression from left to right.

4. If operand:
       Add it to output.

5. If '(':
       Push it.

6. If ')':
       Pop and add operators to output
       until '(' is found.
       Remove '('.

7. If operator:
       While stack is not empty and
       top is an operator and:
       a. top has higher precedence, or
       b. both have equal precedence
          and incoming operator is left-associative:
              Pop top into output.

       Push incoming operator.

8. Pop all remaining operators into output.

9. Return output.
```

**Note:** The algorithm assumes valid expressions with correctly matched parentheses. For exponentiation, equal-precedence handling must respect right associativity.

---

## 9. Infix to Prefix Conversion

A common method to convert infix to prefix is:

1. Reverse the infix expression.
2. Interchange `(` with `)` and vice versa.
3. Convert the resulting expression into postfix.
4. Reverse the postfix expression to get prefix.

### Example

Convert:

```text
(A + B) * C
```

**Step 1: Reverse the expression**

```text
C * )B + A(
```

**Step 2: Interchange parentheses**

```text
C * (B + A)
```

**Step 3: Convert into postfix**

```text
CBA+*
```

**Step 4: Reverse the postfix expression**

```text
*+ABC
```

Final Prefix:

```text
*+ABC
```

**Important:** When using the reverse-and-convert method, associativity rules must be handled carefully, particularly for operators such as exponentiation.

---

## 10. Evaluation of Postfix Expression

A stack is used to evaluate postfix expressions.

### Rules

1. Scan the expression from left to right.
2. If the symbol is an operand, push it onto the stack.
3. If the symbol is an operator:
   - Pop the second operand.
   - Pop the first operand.
   - Perform the operation.
   - Push the result.
4. After scanning the expression, the final stack element is the answer.

**Important:** For subtraction and division, operand order matters.

If the first popped value is `B` and the second popped value is `A`, calculate:

```text
A operator B
```

### Example

Evaluate:

```text
5 3 2 * +
```

| Symbol | Operation | Stack |
|---|---|---|
| 5 | Push 5 | 5 |
| 3 | Push 3 | 5, 3 |
| 2 | Push 2 | 5, 3, 2 |
| * | 3 * 2 = 6 | 5, 6 |
| + | 5 + 6 = 11 | 11 |

**Final Answer = 11**

### Example with Subtraction

Evaluate:

```text
8 3 -
```

1. Push 8.
2. Push 3.
3. Encounter `-`.
4. Pop 3 first.
5. Pop 8 second.
6. Calculate 8 - 3.

Final Answer:

```text
5
```

### Algorithm

```text
POSTFIX_EVALUATION(expression)

1. Create an empty stack.

2. Scan expression from left to right.

3. If operand:
       Push operand onto stack.

4. If operator:
       B = POP()
       A = POP()
       result = A operator B
       PUSH(result)

5. Final answer = POP()
```

**Time Complexity:** O(n)

**Space Complexity:** O(n) in the worst case.

---

## 11. Evaluation of Prefix Expression

Prefix expressions are evaluated by scanning from right to left.

### Rules

1. Scan the expression from right to left.
2. If the symbol is an operand, push it onto the stack.
3. If the symbol is an operator:
   - Pop the first operand.
   - Pop the second operand.
   - Perform the operation.
   - Push the result.
4. The final stack element is the answer.

### Example

Evaluate:

```text
+ 5 * 3 2
```

Scan from right to left:

| Symbol | Operation | Stack |
|---|---|---|
| 2 | Push 2 | 2 |
| 3 | Push 3 | 2, 3 |
| * | 3 * 2 = 6 | 6 |
| 5 | Push 5 | 6, 5 |
| + | 5 + 6 = 11 | 11 |

Final Answer:

```text
11
```

---

## 12. Infix Expression Evaluation

Infix expressions can also be evaluated using stacks.

A common method uses two stacks:

1. Operand stack.
2. Operator stack.

### General Procedure

1. Scan the infix expression from left to right.
2. Push operands onto the operand stack.
3. Push opening parentheses onto the operator stack.
4. When an operator is encountered, process operators of higher or equal precedence according to associativity.
5. When `)` is encountered, perform operations until `(` is found.
6. At the end, process all remaining operators.

### Example

Evaluate:

```text
5 + 3 * 2
```

Multiplication has higher precedence than addition.

```text
5 + (3 * 2)
= 5 + 6
= 11
```

Final Answer:

```text
11
```

---

## 13. Parenthesis Matching Using Stack

A stack is used to check whether parentheses are balanced.

### Types of Parentheses

- `()` – Parentheses
- `{}` – Braces
- `[]` – Square brackets

### Algorithm

1. Scan the expression from left to right.
2. If an opening bracket is found, push it onto the stack.
3. If a closing bracket is found:
   - If the stack is empty, expression is unbalanced.
   - Otherwise, pop the top opening bracket.
   - Check whether the pair matches.
4. After scanning the expression:
   - If the stack is empty, expression is balanced.
   - Otherwise, it is unbalanced.

### Example 1: Balanced Expression

```text
{[()]}
```

All opening and closing brackets match correctly.

<badge color="success">Balanced</badge>

### Example 2: Unbalanced Expression

```text
{[(])}
```

The brackets do not match in the correct order.

<badge color="danger">Unbalanced</badge>

### Complexity

- Time Complexity: O(n)
- Space Complexity: O(n)

---

## 14. Iteration

Iteration is a programming technique in which a set of statements is repeatedly executed using loops.

Common iteration statements in C:

1. for loop
2. while loop
3. do-while loop

### Example: Factorial Using Iteration

```c
int factorial(int n)
{
    int fact = 1;

    for (int i = 1; i <= n; i++)
    {
        fact = fact * i;
    }

    return fact;
}
```

For n = 5:

```text
5! = 5 * 4 * 3 * 2 * 1
   = 120
```

---

## 15. Recursion

Recursion is a programming technique in which a function calls itself directly or indirectly.

A recursive function must have:

1. Base Case
2. Recursive Case

### Base Case

The condition that stops recursive calls.

### Recursive Case

The part in which the function calls itself with a smaller or simpler input.

### Example: Factorial Using Recursion

```c
int factorial(int n)
{
    if (n == 0 || n == 1)
    {
        return 1;
    }

    return n * factorial(n - 1);
}
```

For n = 5:

```text
factorial(5)
= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 120
```

### Types of Recursion

| Type | Description |
|---|---|
| Direct Recursion | A function calls itself |
| Indirect Recursion | A function calls another function that eventually calls the first function |
| Tail Recursion | Recursive call is the last operation |
| Non-Tail Recursion | Some operation remains after the recursive call |
| Linear Recursion | Each function call makes at most one recursive call |
| Tree Recursion | Each function call makes more than one recursive call |

### Direct Recursion Example

```c
void fun()
{
    fun();
}
```

This example has no base case and will continue making recursive calls until resources are exhausted.

### Indirect Recursion Example

```c
void A()
{
    B();
}

void B()
{
    A();
}
```

Function A calls B, and B calls A.

### Tail Recursion Example

```c
void print(int n)
{
    if (n == 0)
        return;

    printf("%d ", n);
    print(n - 1);
}
```

The recursive call is the last operation.

### Non-Tail Recursion Example

```c
int factorial(int n)
{
    if (n == 0)
        return 1;

    return n * factorial(n - 1);
}
```

Multiplication takes place after the recursive call returns.

---

## 16. Call Stack and Function Calls

The **Call Stack** is a memory structure used to manage function calls during program execution.

It follows the LIFO principle.

Whenever a function is called, its information is stored in a stack frame, also called an **Activation Record**.

### Stack Frame Contains

1. Function parameters.
2. Local variables.
3. Return address.
4. Saved registers.
5. Other required function-call information.

### Example

```c
void A()
{
    B();
}

void B()
{
    C();
}

void C()
{
    printf("Hello");
}
```

### Function Call Sequence

```text
A() calls B()
B() calls C()
C() executes
C() returns
B() returns
A() returns
```

### Call Stack Representation

When C is executing:

```text
       TOP
        |
   +---------+
   | C Frame |
   +---------+
   | B Frame |
   +---------+
   | A Frame |
   +---------+
```

When C returns, its stack frame is removed first.

**Important:** Recursive function calls generally create separate activation records for each active call.

---

## 17. Tail Recursion

Tail recursion occurs when the recursive call is the last operation performed by a function.

### Example

```c
void countdown(int n)
{
    if (n == 0)
        return;

    printf("%d ", n);

    countdown(n - 1);
}
```

### Tail Recursion Optimization

Some compilers can optimize tail-recursive functions by reusing the current stack frame instead of creating a new one.

This optimization is called **Tail Call Optimization (TCO)**.

**Important:** C does not guarantee that every compiler will perform tail-call optimization.

---

## 18. Removal of Recursion

Recursion can sometimes be replaced by iteration or an explicit stack.

### Methods

1. Replace recursive calls with loops.
2. Use an explicit stack to simulate recursive calls.
3. Convert tail recursion into iteration.
4. Store required intermediate values manually.

### Example: Factorial Without Recursion

Recursive version:

```c
int factorial(int n)
{
    if (n <= 1)
        return 1;

    return n * factorial(n - 1);
}
```

Iterative version:

```c
int factorial(int n)
{
    int fact = 1;

    for (int i = 1; i <= n; i++)
    {
        fact *= i;
    }

    return fact;
}
```

Both calculate the same result.

---

## 19. Binary Search Using Iteration and Recursion

Binary Search works on a **sorted array**.

It repeatedly divides the search interval into two halves.

### A. Iterative Binary Search

```c
int binarySearch(int arr[], int n, int key)
{
    int low = 0;
    int high = n - 1;

    while (low <= high)
    {
        int mid = low + (high - low) / 2;

        if (arr[mid] == key)
            return mid;

        else if (arr[mid] < key)
            low = mid + 1;

        else
            high = mid - 1;
    }

    return -1;
}
```

### B. Recursive Binary Search

```c
int binarySearch(int arr[], int low, int high, int key)
{
    if (low > high)
        return -1;

    int mid = low + (high - low) / 2;

    if (arr[mid] == key)
        return mid;

    if (arr[mid] < key)
        return binarySearch(arr, mid + 1, high, key);

    return binarySearch(arr, low, mid - 1, key);
}
```

### Complexity

| Method | Time Complexity | Auxiliary Space |
|---|---|---|
| Iterative Binary Search | O(log n) | O(1) |
| Recursive Binary Search | O(log n) | O(log n) |

---

## 20. Fibonacci Numbers Using Iteration and Recursion

The Fibonacci sequence is a sequence in which each number is the sum of the previous two numbers.

```text
0, 1, 1, 2, 3, 5, 8, 13, 21, ...
```

Mathematical definition:

```text
F(0) = 0
F(1) = 1

F(n) = F(n-1) + F(n-2)
```

### A. Recursive Fibonacci

```c
int fibonacci(int n)
{
    if (n == 0)
        return 0;

    if (n == 1)
        return 1;

    return fibonacci(n - 1) + fibonacci(n - 2);
}
```

**Time Complexity:** O(2^n) as a commonly used upper-bound estimate.

**Auxiliary Space:** O(n), due to the maximum recursion depth.

### B. Iterative Fibonacci

```c
int fibonacci(int n)
{
    int a = 0, b = 1, c;

    if (n == 0)
        return a;

    for (int i = 2; i <= n; i++)
    {
        c = a + b;
        a = b;
        b = c;
    }

    return b;
}
```

**Time Complexity:** O(n)

**Auxiliary Space:** O(1)

---

## 21. Tower of Hanoi

Tower of Hanoi is a mathematical puzzle involving three rods and n disks of different sizes.

### Rules

1. Only one disk can be moved at a time.
2. Only the top disk of a rod can be moved.
3. A larger disk cannot be placed on a smaller disk.
4. All disks must be moved from the source rod to the destination rod.

### Three Rods

- Source (A)
- Auxiliary (B)
- Destination (C)

### Recursive Algorithm

```c
void towerOfHanoi(int n, char source,
                  char auxiliary, char destination)
{
    if (n == 1)
    {
        printf("Move disk 1 from %c to %c\n",
               source, destination);
        return;
    }

    towerOfHanoi(n - 1, source,
                 destination, auxiliary);

    printf("Move disk %d from %c to %c\n",
           n, source, destination);

    towerOfHanoi(n - 1, auxiliary,
                 source, destination);
}
```

### Working for 3 Disks

The sequence of moves is:

```text
1. A -> C
2. A -> B
3. C -> B
4. A -> C
5. B -> A
6. B -> C
7. A -> C
```

Total moves = 7.

### Formula for Minimum Number of Moves

```text
T(n) = 2T(n-1) + 1
```

The closed-form solution is:

```text
T(n) = 2^n - 1
```

### Examples

| Number of Disks | Minimum Moves |
|---|---:|
| 1 | 1 |
| 2 | 3 |
| 3 | 7 |
| 4 | 15 |
| 5 | 31 |
| 6 | 63 |
| n | 2^n - 1 |

### Complexity

- Time Complexity: O(2^n)
- Auxiliary Space: O(n)

**Important:** Tower of Hanoi is a classic example of recursion.

---

## 22. Iteration vs Recursion

| Basis | Iteration | Recursion |
|---|---|---|
| Meaning | Repeated execution using loops | Function calls itself |
| Control | Loop statements | Function calls |
| Termination | Loop condition | Base condition |
| Memory | Usually less memory | Uses call stack |
| Execution speed | Usually faster | May have function-call overhead |
| Stack usage | Usually no recursive call stack | Uses call stack |
| Code | May be longer | Can be shorter and clearer |
| Risk | Infinite loop | Stack overflow |
| Best suited for | Repetitive operations | Naturally recursive problems |

### When to Use Iteration

- When performance and memory efficiency are important.
- When the problem can be solved easily using loops.
- When recursion depth may become very large.

### When to Use Recursion

- Tree traversal.
- Divide and conquer algorithms.
- Tower of Hanoi.
- Backtracking.
- Problems with naturally recursive definitions.

---

## 23. Important Complexity Summary

| Operation / Algorithm | Time Complexity | Auxiliary Space |
|---|---|---|
| Stack PUSH | O(1) | O(1) |
| Stack POP | O(1) | O(1) |
| Stack PEEK | O(1) | O(1) |
| Parenthesis Matching | O(n) | O(n) |
| Infix to Postfix | O(n) | O(n) |
| Postfix Evaluation | O(n) | O(n) |
| Iterative Binary Search | O(log n) | O(1) |
| Recursive Binary Search | O(log n) | O(log n) |
| Iterative Fibonacci | O(n) | O(1) |
| Recursive Fibonacci | O(2^n) upper bound | O(n) |
| Tower of Hanoi | O(2^n) | O(n) |

---

## 24. Important Facts for BPSC TRE 4.0

1. Stack follows LIFO (Last In, First Out).
2. Queue follows FIFO (First In, First Out).
3. Insertion in a stack is called PUSH.
4. Deletion in a stack is called POP.
5. The TOP pointer indicates the topmost element.
6. Stack Overflow occurs when insertion is attempted in a full stack.
7. Stack Underflow occurs when deletion is attempted in an empty stack.
8. Initial value of `top` in an array-based stack is generally -1.
9. Stack is used in function calls and recursion.
10. Function calls are managed using the call stack.
11. Prefix notation is also called Polish Notation.
12. Postfix notation is also called Reverse Polish Notation.
13. Infix notation places the operator between operands.
14. Prefix notation places the operator before operands.
15. Postfix notation places the operator after operands.
16. Postfix expressions are evaluated from left to right.
17. Prefix expressions are evaluated from right to left.
18. In postfix evaluation, the second popped operand is the left operand.
19. Parenthesis matching is an important application of stack.
20. Binary Search requires sorted data.
21. Recursive functions must have a suitable base case.
22. Tail recursion has the recursive call as its final operation.
23. Tower of Hanoi requires three rods.
24. Minimum moves in Tower of Hanoi = 2^n - 1.
25. Tower of Hanoi has exponential time complexity.
26. Recursive Binary Search requires O(log n) auxiliary stack space.
27. Iterative Binary Search requires O(1) auxiliary space.
28. A stack can be implemented using an array or linked list.
29. Array-based stacks have a fixed capacity unless dynamically resized.
30. Linked-list-based stacks grow dynamically subject to available memory.

---

## 25. Quick Revision

| Concept | Key Point |
|---|---|
| Stack | LIFO |
| PUSH | Insert element |
| POP | Delete top element |
| PEEK | Read top element |
| Overflow | Insertion into a full stack |
| Underflow | Deletion from an empty stack |
| Infix | Operator between operands |
| Prefix | Operator before operands |
| Postfix | Operator after operands |
| Polish Notation | Prefix |
| Reverse Polish Notation | Postfix |
| Parenthesis Matching | Stack application |
| Recursion | Function calls itself |
| Base Case | Stops recursion |
| Tail Recursion | Recursive call is the last operation |
| Call Stack | Manages function calls |
| Activation Record | Stack frame of a function |
| Tower of Hanoi | 2^n - 1 minimum moves |

---

**The Dheeraj Academy | Learn • Practice • Succeed**
