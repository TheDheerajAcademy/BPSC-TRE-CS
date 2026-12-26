**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter-2: Control Statements and Functions

## 1. Control Statements in C++

Control statements are used to control the flow of execution of a program.

By default, C++ executes statements sequentially, from top to bottom. Control statements allow a program to make decisions, repeat statements, or transfer control to another part of the program.

### Types of Control Statements

1. Decision-Making Statements
2. Looping or Iteration Statements
3. Jump Statements

---

## 2. Decision-Making Statements

Decision-making statements execute different blocks of code depending on whether a condition is true or false.

### Types

- if statement
- if-else statement
- Nested if statement
- else-if ladder
- switch statement

### 2.1 if Statement

The `if` statement executes a block of code only when the given condition is true.

**Syntax:**

```cpp
if (condition)
{
    // Statements
}
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age = 20;

    if (age >= 18)
    {
        cout << "Eligible to vote";
    }

    return 0;
}
```

**Output:**

```text
Eligible to vote
```

**Important Points:**

- If the condition is true, the statements inside `if` execute.
- If the condition is false, the block is skipped.
- In C++, zero represents false and non-zero values represent true.

### 2.2 if-else Statement

The `if-else` statement executes one block when the condition is true and another block when it is false.

**Syntax:**

```cpp
if (condition)
{
    // True block
}
else
{
    // False block
}
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number = 10;

    if (number % 2 == 0)
    {
        cout << "Even Number";
    }
    else
    {
        cout << "Odd Number";
    }

    return 0;
}
```

**Output:**

```text
Even Number
```

### 2.3 Nested if Statement

An `if` statement written inside another `if` statement is called a nested if statement.

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age = 25;
    int marks = 80;

    if (age >= 18)
    {
        if (marks >= 60)
        {
            cout << "Eligible";
        }
    }

    return 0;
}
```

**Output:**

```text
Eligible
```

**Important:** Nested if statements are useful when multiple conditions must be checked in sequence.

### 2.4 else-if Ladder

The else-if ladder is used when multiple conditions need to be checked.

The first true condition executes, and the remaining conditions are skipped.

**Syntax:**

```cpp
if (condition1)
{
    // Statements
}
else if (condition2)
{
    // Statements
}
else if (condition3)
{
    // Statements
}
else
{
    // Default statements
}
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int marks = 85;

    if (marks >= 90)
    {
        cout << "Grade A+";
    }
    else if (marks >= 80)
    {
        cout << "Grade A";
    }
    else if (marks >= 70)
    {
        cout << "Grade B";
    }
    else
    {
        cout << "Grade C";
    }

    return 0;
}
```

**Output:**

```text
Grade A
```

### 2.5 switch Statement

The `switch` statement is used to select one block of code from multiple alternatives based on the value of an expression.

**Syntax:**

```cpp
switch (expression)
{
    case constant1:
        // Statements
        break;

    case constant2:
        // Statements
        break;

    default:
        // Statements
}
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int day = 2;

    switch (day)
    {
        case 1:
            cout << "Monday";
            break;

        case 2:
            cout << "Tuesday";
            break;

        case 3:
            cout << "Wednesday";
            break;

        default:
            cout << "Invalid Day";
    }

    return 0;
}
```

**Output:**

```text
Tuesday
```

### Important Rules of switch

1. The switch expression must have an integral, enumeration, or suitable integral-convertible type.
2. `case` labels must be constant expressions.
3. Duplicate case values are not allowed.
4. The `default` case is optional.
5. The `break` statement terminates the switch.
6. If `break` is omitted, execution continues into subsequent cases. This is called fall-through.
7. Multiple case labels can share the same block.
8. Traditional C++ switch statements do not directly support floating-point or string case labels.

**Example of Fall-through:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 1;

    switch (x)
    {
        case 1:
            cout << "One ";

        case 2:
            cout << "Two ";

        case 3:
            cout << "Three ";
            break;

        default:
            cout << "Default";
    }

    return 0;
}
```

**Output:**

```text
One Two Three
```

**Reason:** There is no `break` after case 1 and case 2, so execution continues into the next cases.

### Difference Between if-else and switch

| if-else | switch |
|---|---|
| Checks conditions or expressions. | Selects a case based on an expression's value. |
| Supports relational and logical conditions. | Uses constant case labels. |
| Can work with ranges. | Does not directly support ranges in case labels. |
| Supports floating-point conditions. | Traditional switch does not support floating-point case labels. |
| Suitable for complex conditions. | Suitable for multiple fixed alternatives. |
| Does not have fall-through behavior. | Fall-through occurs if break is omitted. |

---

## 3. Looping Statements in C++

Looping statements are used to execute a block of code repeatedly as long as a specified condition is satisfied.

Loops reduce code repetition and make programs more efficient.

### Types of Loops

1. for loop
2. while loop
3. do-while loop

### 3.1 for Loop

The `for` loop is generally used when the number of iterations is known in advance.

**Syntax:**

```cpp
for (initialization; condition; update)
{
    // Statements
}
```

**Working:**

1. Initialization executes only once.
2. Condition is checked.
3. If the condition is true, the loop body executes.
4. Update executes.
5. The condition is checked again.
6. The loop terminates when the condition becomes false.

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    for (int i = 1; i <= 5; i++)
    {
        cout << i << " ";
    }

    return 0;
}
```

**Output:**

```text
1 2 3 4 5
```

### 3.2 while Loop

The `while` loop executes a block of code as long as the condition is true.

It is generally used when the number of iterations is not known in advance.

**Syntax:**

```cpp
while (condition)
{
    // Statements
}
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int i = 1;

    while (i <= 5)
    {
        cout << i << " ";
        i++;
    }

    return 0;
}
```

**Output:**

```text
1 2 3 4 5
```

### 3.3 do-while Loop

The `do-while` loop executes the body at least once, even if the condition is false initially.

**Syntax:**

```cpp
do
{
    // Statements
}
while (condition);
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int i = 1;

    do
    {
        cout << i << " ";
        i++;
    }
    while (i <= 5);

    return 0;
}
```

**Output:**

```text
1 2 3 4 5
```

### Example: do-while Executes at Least Once

```cpp
#include <iostream>
using namespace std;

int main()
{
    int i = 10;

    do
    {
        cout << "Hello";
    }
    while (i < 5);

    return 0;
}
```

**Output:**

```text
Hello
```

**Reason:** The body executes before the condition is checked.

### Difference Between while and do-while

| while loop | do-while loop |
|---|---|
| Entry-controlled loop. | Exit-controlled loop. |
| Condition is checked first. | Condition is checked after execution. |
| May execute zero times. | Executes at least once. |
| Semicolon is not required after the condition. | Semicolon is required after the condition. |
| Entry condition controls execution. | Exit condition controls repetition. |

### Difference Between for, while and do-while

| Feature | for | while | do-while |
|---|---|---|---|
| Type | Entry-controlled | Entry-controlled | Exit-controlled |
| Condition checking | Before body | Before body | After body |
| Minimum execution | Zero times | Zero times | Once |
| Initialization | Usually in loop header | Usually before loop | Usually before loop |
| Update | Usually in loop header | Usually in body | Usually in body |
| Best suited for | Known iterations | Condition-based repetition | At least one execution required |

### 3.4 Nested Loops

A loop inside another loop is called a nested loop.

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    for (int i = 1; i <= 3; i++)
    {
        for (int j = 1; j <= 2; j++)
        {
            cout << i << " " << j << endl;
        }
    }

    return 0;
}
```

**Output:**

```text
1 1
1 2
2 1
2 2
3 1
3 2
```

**Important:** For every one iteration of the outer loop, the inner loop completes all its iterations.

If the outer loop executes `m` times and the inner loop executes `n` times per outer iteration, the inner statement executes `m × n` times.

---

## 4. Jump Statements in C++

Jump statements transfer control from one part of a program to another.

### Types

1. break
2. continue
3. goto
4. return

### 4.1 break Statement

The `break` statement immediately terminates the nearest enclosing loop or switch statement.

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    for (int i = 1; i <= 5; i++)
    {
        if (i == 3)
        {
            break;
        }

        cout << i << " ";
    }

    return 0;
}
```

**Output:**

```text
1 2
```

**Important Points:**

- Terminates the nearest enclosing loop.
- Can be used inside a switch statement.
- Does not directly terminate all nested loops.

### 4.2 continue Statement

The `continue` statement skips the remaining statements of the current loop iteration and proceeds to the next iteration.

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    for (int i = 1; i <= 5; i++)
    {
        if (i == 3)
        {
            continue;
        }

        cout << i << " ";
    }

    return 0;
}
```

**Output:**

```text
1 2 4 5
```

**Important:** In a `for` loop, the update expression executes after `continue`. In a `while` or `do-while` loop, control proceeds to the condition check.

### 4.3 goto Statement

The `goto` statement transfers control to a labelled statement within the same function.

**Syntax:**

```cpp
goto label;

// Statements

label:
    // Statements
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int i = 1;

    start:

    cout << i << " ";
    i++;

    if (i <= 5)
    {
        goto start;
    }

    return 0;
}
```

**Output:**

```text
1 2 3 4 5
```

**Important Points:**

- `goto` uses a label.
- It transfers control within the same function.
- It can make program logic difficult to understand.
- It is generally avoided in structured programming.
- C++ restricts jumps that would improperly enter the scope of certain initialized variables.

### 4.4 return Statement

The `return` statement terminates the execution of a function and optionally sends a value back to the calling function.

**Example:**

```cpp
#include <iostream>
using namespace std;

int add()
{
    return 10 + 20;
}

int main()
{
    cout << add();

    return 0;
}
```

**Output:**

```text
30
```

### Difference Between break, continue and goto

| break | continue | goto |
|---|---|---|
| Terminates the nearest loop or switch. | Skips the current loop iteration. | Transfers control to a label. |
| Used in loops and switch. | Used in loops. | Used within the same function. |
| Control moves outside the nearest loop or switch. | Control moves to the next iteration. | Control moves to the specified label. |

---

## 5. Functions in C++

A function is a block of code that performs a specific task.

Functions help divide a large program into smaller, reusable and manageable parts.

### Advantages of Functions

1. Code reusability.
2. Reduces code duplication.
3. Improves readability.
4. Makes debugging easier.
5. Supports modular programming.
6. Makes program maintenance easier.

### Types of Functions

1. Library Functions
2. User-Defined Functions

**Library Functions:** Predefined functions provided by C++ libraries.

Examples:

- `sqrt()` – Square root.
- `pow()` – Power.
- `strlen()` – String length.
- `toupper()` – Converts a character to uppercase.
- `abs()` – Absolute value.

**User-Defined Functions:** Functions created by programmers.

### 5.1 Function Declaration

A function declaration tells the compiler about the function name, return type and parameter types.

It is also called a function prototype.

**Syntax:**

```cpp
return_type function_name(parameter_list);
```

**Example:**

```cpp
int add(int, int);
```

### 5.2 Function Definition

A function definition contains the actual body of the function.

**Syntax:**

```cpp
return_type function_name(parameters)
{
    // Function body
}
```

**Example:**

```cpp
int add(int a, int b)
{
    return a + b;
}
```

### 5.3 Function Calling

A function call transfers control to the function so that its statements can execute.

**Example:**

```cpp
#include <iostream>
using namespace std;

int add(int a, int b)
{
    return a + b;
}

int main()
{
    int result = add(10, 20);

    cout << result;

    return 0;
}
```

**Output:**

```text
30
```

### Three Main Components of a Function

| Component | Meaning |
|---|---|
| Function Declaration | Informs the compiler about the function. |
| Function Definition | Contains the actual implementation. |
| Function Call | Invokes the function. |

### 5.4 Function Arguments and Parameters

**Parameters:** Variables declared in the function definition.

**Arguments:** Actual values supplied during a function call.

Example:

```cpp
int add(int a, int b)
{
    return a + b;
}

int main()
{
    cout << add(10, 20);
}
```

Here:

- `a` and `b` are parameters.
- `10` and `20` are arguments.

### Types of Functions Based on Arguments and Return Values

| Type | Arguments | Return Value |
|---|---|---|
| 1 | No arguments | No return value |
| 2 | Arguments | No return value |
| 3 | No arguments | Return value |
| 4 | Arguments | Return value |

**Example 1: No Arguments and No Return Value**

```cpp
void display()
{
    cout << "Hello";
}
```

**Example 2: Arguments and No Return Value**

```cpp
void add(int a, int b)
{
    cout << a + b;
}
```

**Example 3: No Arguments and Return Value**

```cpp
int getNumber()
{
    return 100;
}
```

**Example 4: Arguments and Return Value**

```cpp
int add(int a, int b)
{
    return a + b;
}
```

---

## 6. Call by Value and Call by Reference

### 6.1 Call by Value

In call by value, a copy of the actual argument is passed to the function.

Changes made to the parameter do not affect the original variable.

**Example:**

```cpp
#include <iostream>
using namespace std;

void change(int x)
{
    x = 100;
}

int main()
{
    int a = 10;

    change(a);

    cout << a;

    return 0;
}
```

**Output:**

```text
10
```

**Reason:** The function changes only the copy of `a`.

### 6.2 Call by Reference

In call by reference, a reference parameter becomes an alias of the original variable.

Changes made through the reference affect the original variable.

**Example:**

```cpp
#include <iostream>
using namespace std;

void change(int &x)
{
    x = 100;
}

int main()
{
    int a = 10;

    change(a);

    cout << a;

    return 0;
}
```

**Output:**

```text
100
```

**Reason:** `x` is a reference to `a`.

### Difference Between Call by Value and Call by Reference

| Call by Value | Call by Reference |
|---|---|
| A copy of the argument is passed. | A reference to the original variable is passed. |
| Changes do not affect the original variable. | Changes affect the original variable. |
| Uses ordinary parameters. | Uses reference parameters with `&`. |
| Separate parameter object is created. | Reference acts as an alias. |
| Useful when the original value should remain unchanged. | Useful when a function must modify the original variable. |

**Exam Note:** C++ also supports passing addresses using pointers. Pointer parameters are different from reference parameters, although both can be used to modify the original object.

---

## 7. Default Arguments

Default arguments are values automatically used when the caller does not provide corresponding arguments.

**Example:**

```cpp
#include <iostream>
using namespace std;

int add(int a, int b = 10)
{
    return a + b;
}

int main()
{
    cout << add(5) << endl;
    cout << add(5, 20);

    return 0;
}
```

**Output:**

```text
15
25
```

**Explanation:**

- `add(5)` uses the default value `10`.
- `add(5, 20)` uses the supplied value `20`.

### Rules of Default Arguments

1. Default arguments are generally specified from right to left.
2. Once a parameter has a default argument, all parameters to its right must also have default arguments.
3. Default values should not be specified again in another declaration of the same function in the same scope.
4. The caller may omit arguments for which default values are available.

**Valid Example:**

```cpp
int sum(int a, int b = 10, int c = 20);
```

**Invalid Example:**

```cpp
int sum(int a = 10, int b, int c = 20);
```

**Reason:** A parameter without a default value cannot appear to the right of a parameter with a default value in the same parameter list.

---

## 8. Inline Functions

An inline function is a function for which the compiler is requested to consider substituting the function body at the point of the call.

The purpose is to reduce function-call overhead in suitable cases.

**Syntax:**

```cpp
inline return_type function_name(parameters)
{
    // Statements
}
```

**Example:**

```cpp
#include <iostream>
using namespace std;

inline int square(int x)
{
    return x * x;
}

int main()
{
    cout << square(5);

    return 0;
}
```

**Output:**

```text
25
```

### Important Points

1. The `inline` keyword suggests inline substitution.
2. The compiler may ignore the request.
3. Inline functions are often suitable for small functions.
4. Large or complex functions may not benefit from inlining.
5. Functions defined inside a class definition are generally implicitly inline, subject to the language rules.
6. Inline does not mean that a function must be expanded at every call.

### Advantages

- May reduce function-call overhead.
- Useful for small, frequently called functions.
- Can improve performance in suitable situations.

### Disadvantages

- Excessive inlining can increase executable code size.
- It is not always beneficial for large functions.

---

## 9. Function Overloading

Function overloading means defining multiple functions with the same name but different parameter lists.

It is an example of compile-time polymorphism.

**Example:**

```cpp
#include <iostream>
using namespace std;

int add(int a, int b)
{
    return a + b;
}

float add(float a, float b)
{
    return a + b;
}

int add(int a, int b, int c)
{
    return a + b + c;
}

int main()
{
    cout << add(10, 20) << endl;
    cout << add(2.5f, 3.5f) << endl;
    cout << add(10, 20, 30);

    return 0;
}
```

**Output:**

```text
30
6
60
```

### Ways to Overload a Function

Functions can be overloaded by changing:

1. Number of parameters.
2. Types of parameters.
3. Order of parameter types.

**Example: Different Number of Parameters**

```cpp
void display(int a);
void display(int a, int b);
```

**Example: Different Types of Parameters**

```cpp
void display(int a);
void display(float a);
```

**Example: Different Order of Parameters**

```cpp
void show(int a, float b);
void show(float a, int b);
```

### Important Rules

1. Function names must be the same.
2. Parameter lists must be different.
3. Functions cannot be overloaded only by changing their return type.
4. The compiler selects the appropriate function based on the arguments.
5. Ambiguous function calls produce compilation errors.

**Invalid Example:**

```cpp
int add(int a, int b);
float add(int a, int b);
```

**Reason:** Both functions have the same parameter list. Changing only the return type is not sufficient for overloading.

### Function Overloading vs Function Overriding

| Function Overloading | Function Overriding |
|---|---|
| Same function name with different parameter lists. | Derived class redefines a base-class virtual function with a matching signature. |
| Generally occurs in the same scope or class. | Requires inheritance. |
| Compile-time polymorphism. | Commonly supports run-time polymorphism when called through a base pointer or reference. |
| Inheritance is not required. | Inheritance is required. |
| Function signatures differ. | Function signatures must match according to overriding rules. |

---

## 10. Recursion

Recursion is a process in which a function calls itself directly or indirectly.

A recursive function must have a termination condition called the base case.

### Components of Recursion

1. Base Case: Stops further recursive calls.
2. Recursive Case: Calls the function again with a smaller or simpler problem.

### Example: Factorial Using Recursion

Factorial of a number:

`n! = n × (n-1) × (n-2) × ... × 1`

Special case:

`0! = 1`

**Program:**

```cpp
#include <iostream>
using namespace std;

int factorial(int n)
{
    if (n == 0 || n == 1)
    {
        return 1;
    }

    return n * factorial(n - 1);
}

int main()
{
    cout << factorial(5);

    return 0;
}
```

**Output:**

```text
120
```

### Working of factorial(5)

```text
factorial(5)
    = 5 * factorial(4)
    = 5 * 4 * factorial(3)
    = 5 * 4 * 3 * factorial(2)
    = 5 * 4 * 3 * 2 * factorial(1)
    = 5 * 4 * 3 * 2 * 1
    = 120
```

### Types of Recursion

**1. Direct Recursion**

A function calls itself directly.

```cpp
void fun()
{
    fun();
}
```

**2. Indirect Recursion**

A function calls another function, which eventually calls the first function.

```cpp
void B();

void A()
{
    B();
}

void B()
{
    A();
}
```

### Other Common Forms

- Tail Recursion: The recursive call is the last operation performed by the function.
- Non-Tail Recursion: Some operations remain after the recursive call returns.
- Linear Recursion: Each call makes at most one recursive call.
- Tree Recursion: Each call makes multiple recursive calls.

### Advantages of Recursion

1. Makes some problems easier to express.
2. Useful in tree traversal.
3. Useful in divide-and-conquer algorithms.
4. Useful in backtracking.
5. Can make code shorter and clearer.

### Disadvantages of Recursion

1. Uses additional function-call stack memory.
2. May cause stack overflow if recursion is too deep.
3. Function-call overhead can affect performance.
4. Incorrect base cases may cause infinite recursion.

### Recursion vs Iteration

| Recursion | Iteration |
|---|---|
| Function calls itself. | Uses loops. |
| Uses function-call stack. | Usually uses less stack memory. |
| Requires a base case for termination. | Requires a loop termination condition. |
| Can be simpler for recursive problems. | Often efficient for repetitive operations. |
| May cause stack overflow. | Does not normally cause recursion-related stack overflow. |

---

## 11. Scope and Lifetime of Variables

### Scope

Scope refers to the region of a program where a variable or identifier can be accessed.

### Lifetime

Lifetime refers to the period during program execution for which an object exists.

### Types of Scope

#### 11.1 Local Variable

A variable declared inside a function or block is called a local variable.

**Example:**

```cpp
void display()
{
    int x = 10;
    cout << x;
}
```

- Scope: Within the block where it is declared.
- Lifetime: Normally until execution leaves the block.

#### 11.2 Global Variable

A variable declared outside all functions is called a global variable.

**Example:**

```cpp
#include <iostream>
using namespace std;

int x = 100;

int main()
{
    cout << x;
    return 0;
}
```

- Scope: Depends on its declaration and linkage; commonly accessible throughout the relevant source file after declaration.
- Lifetime: Generally the entire program execution.

#### 11.3 Static Local Variable

A static local variable is declared inside a function using the `static` keyword.

It retains its value between function calls.

**Example:**

```cpp
#include <iostream>
using namespace std;

void counter()
{
    static int x = 0;

    x++;

    cout << x << " ";
}

int main()
{
    counter();
    counter();
    counter();

    return 0;
}
```

**Output:**

```text
1 2 3
```

**Important Points:**

- Scope: Local to the block in which it is declared.
- Lifetime: Entire program execution.
- Initialized only once.
- Retains its value between function calls.

#### 11.4 Automatic Variable

A variable with automatic storage duration is normally created when execution enters its block and destroyed when execution leaves that block.

Local variables without `static` generally have automatic storage duration.

### Difference Between Local, Global and Static Local Variables

| Feature | Local Variable | Global Variable | Static Local Variable |
|---|---|---|---|
| Declaration | Inside a block or function | Outside all functions | Inside a block or function with `static` |
| Scope | Local block | Depends on declaration and linkage | Local block |
| Lifetime | Block execution | Entire program | Entire program |
| Retains value between calls | No | Yes | Yes |
| Default initialization | Indeterminate for ordinary uninitialized automatic scalar variables | Zero-initialized | Zero-initialized |

**Important:** An uninitialized local automatic variable of a fundamental type does not automatically become zero.

---

## 12. Important C++ Program Examples

### Program 1: Check Even or Odd

```cpp
#include <iostream>
using namespace std;

int main()
{
    int n = 12;

    if (n % 2 == 0)
    {
        cout << "Even";
    }
    else
    {
        cout << "Odd";
    }

    return 0;
}
```

**Output:**

```text
Even
```

### Program 2: Find the Largest of Three Numbers

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10, b = 20, c = 15;

    if (a >= b && a >= c)
    {
        cout << a;
    }
    else if (b >= a && b >= c)
    {
        cout << b;
    }
    else
    {
        cout << c;
    }

    return 0;
}
```

**Output:**

```text
20
```

### Program 3: Sum of First N Natural Numbers

```cpp
#include <iostream>
using namespace std;

int main()
{
    int n = 5;
    int sum = 0;

    for (int i = 1; i <= n; i++)
    {
        sum += i;
    }

    cout << sum;

    return 0;
}
```

**Output:**

```text
15
```

### Program 4: Reverse a Number

```cpp
#include <iostream>
using namespace std;

int main()
{
    int n = 1234;
    int reverse = 0;

    while (n > 0)
    {
        int digit = n % 10;

        reverse = reverse * 10 + digit;

        n = n / 10;
    }

    cout << reverse;

    return 0;
}
```

**Output:**

```text
4321
```

### Program 5: Swap Two Numbers Using Call by Reference

```cpp
#include <iostream>
using namespace std;

void swapNumbers(int &a, int &b)
{
    int temp = a;
    a = b;
    b = temp;
}

int main()
{
    int x = 10, y = 20;

    swapNumbers(x, y);

    cout << x << " " << y;

    return 0;
}
```

**Output:**

```text
20 10
```

---

## 13. Important Differences for BPSC TRE 4.0

### Entry-Controlled vs Exit-Controlled Loops

| Entry-Controlled Loop | Exit-Controlled Loop |
|---|---|
| Condition is checked before execution. | Condition is checked after execution. |
| May execute zero times. | Executes at least once. |
| for and while loops. | do-while loop. |

### Library Function vs User-Defined Function

| Library Function | User-Defined Function |
|---|---|
| Predefined in libraries. | Created by the programmer. |
| Available through suitable headers or libraries. | Must be declared or defined by the programmer. |
| Examples: `sqrt()`, `pow()`. | Examples: `add()`, `display()`. |

### Function Declaration vs Function Definition

| Declaration | Definition |
|---|---|
| Specifies function interface. | Provides function implementation. |
| Also called function prototype. | Contains the function body. |
| Often ends with a semicolon. | Contains a block of statements. |

### Function Overloading vs Default Arguments

| Function Overloading | Default Arguments |
|---|---|
| Multiple functions have the same name with different parameter lists. | A function uses predefined values for omitted arguments. |
| Compiler resolves the suitable overload. | Compiler uses the supplied or default argument values. |
| May result in ambiguous calls. | Can also cause ambiguity when combined with overloads. |

---

## 14. Important One-Liners for BPSC TRE 4.0

1. Control statements control the flow of program execution.
2. C++ provides decision-making, looping and jump statements.
3. The `if` statement executes when its condition is true.
4. The `else` block executes when the associated `if` condition is false.
5. An if statement inside another if statement is called nested if.
6. The else-if ladder is used for multiple conditions.
7. The switch statement selects a case based on an expression's value.
8. The default case in a switch statement is optional.
9. The break statement terminates the nearest enclosing loop or switch.
10. Omission of break in a switch can cause fall-through.
11. Duplicate case labels are not allowed.
12. Traditional switch statements do not support string or floating-point case labels.
13. The for loop is generally used when the number of iterations is known.
14. The while loop is an entry-controlled loop.
15. The do-while loop is an exit-controlled loop.
16. The do-while loop executes at least once.
17. A semicolon is required after the while condition of a do-while loop.
18. A loop inside another loop is called a nested loop.
19. The break statement terminates the nearest enclosing loop or switch.
20. The continue statement skips the remaining statements of the current iteration.
21. The goto statement transfers control to a label within the same function.
22. The return statement terminates a function.
23. A function is a reusable block of code.
24. A function prototype is also called a function declaration.
25. A function definition contains the actual implementation.
26. A function call invokes a function.
27. Parameters are declared in the function definition.
28. Arguments are supplied during a function call.
29. A void function does not return a value.
30. C++ supports both library and user-defined functions.
31. Call by value passes a copy of the argument.
32. Call by reference allows modification of the original variable.
33. The ampersand (`&`) is used to declare a reference parameter.
34. Default arguments provide values when arguments are omitted.
35. Default arguments are generally specified from right to left.
36. Inline functions are requested to be expanded at the point of call.
37. The compiler may ignore the inline request.
38. Function overloading is an example of compile-time polymorphism.
39. Function overloading requires different parameter lists.
40. Functions cannot be overloaded only by changing their return type.
41. Function overloading can be achieved by changing the number of parameters.
42. Function overloading can be achieved by changing parameter types.
43. Recursion occurs when a function calls itself.
44. A recursive function must have a suitable termination condition.
45. The base case stops recursive calls.
46. Direct recursion occurs when a function calls itself directly.
47. Indirect recursion occurs when functions call each other.
48. Recursion generally uses the function-call stack.
49. Tail recursion has the recursive call as the final operation.
50. Iteration uses loops to repeat statements.
51. Scope determines where an identifier can be accessed.
52. Lifetime determines how long an object exists.
53. A local variable is generally accessible within its declaring block.
54. A global variable is declared outside all functions.
55. A static local variable retains its value between function calls.
56. A static local variable has local scope and static storage duration.
57. Global variables generally exist throughout program execution.
58. Ordinary uninitialized automatic local variables of fundamental types have indeterminate values.
59. The return statement can return a value to the calling function.
60. Function overloading and recursion are important C++ programming concepts.

---

## 15. Quick Revision Table

| Topic | Important Point |
|---|---|
| if | Executes when condition is true |
| if-else | Selects between two blocks |
| Nested if | if inside another if |
| else-if ladder | Checks multiple conditions |
| switch | Selects a case based on expression value |
| break | Terminates nearest loop or switch |
| continue | Skips current iteration |
| goto | Transfers control to a label |
| for | Entry-controlled loop |
| while | Entry-controlled loop |
| do-while | Exit-controlled loop |
| Nested Loop | Loop inside another loop |
| Function | Reusable block of code |
| Prototype | Function declaration |
| Function Definition | Actual function implementation |
| Function Call | Invokes a function |
| Call by Value | Passes a copy |
| Call by Reference | Passes a reference |
| Default Argument | Supplies a value when omitted |
| Inline Function | Requests inline substitution |
| Function Overloading | Same name, different parameter lists |
| Recursion | Function calls itself |
| Base Case | Stops recursion |
| Scope | Region of accessibility |
| Lifetime | Duration of object existence |
| Static Local | Retains value between calls |

---

## 16. Important Topics for BPSC TRE 4.0

Focus especially on the following topics:

1. Difference between if-else and switch.
2. Rules of switch statements and fall-through.
3. Difference between for, while and do-while.
4. Entry-controlled vs exit-controlled loops.
5. Difference between break and continue.
6. Output-based questions on nested loops.
7. Function declaration, definition and calling.
8. Call by value vs call by reference.
9. Rules of default arguments.
10. Inline functions and their characteristics.
11. Function overloading and its rules.
12. Recursion and factorial-based problems.
13. Direct vs indirect recursion.
14. Scope and lifetime of variables.
15. Static local variables and output-based questions.

**Exam Tip:** Pay special attention to output-based questions involving loops, break, continue, switch fall-through, recursion, function overloading and static local variables. These concepts are suitable for conceptual and programming-based MCQs.

---

**The Dheeraj Academy | Making Complex Concepts Simple**
