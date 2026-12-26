**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter-3: Arrays, Pointers and Strings

## 1. Introduction to Arrays

An array is a collection of elements of the same data type stored in contiguous memory locations.

Each element is accessed using an index.

### Characteristics of Arrays

1. Stores multiple values of the same data type.
2. Elements are stored in contiguous memory locations.
3. Array indexing starts from `0` in C++.
4. Array size is generally fixed after declaration for a built-in array.
5. Elements can be accessed directly using their index.
6. Array elements are accessed using constant-time indexing.

### Array Declaration

**Syntax:**

```cpp
data_type array_name[size];
```

**Example:**

```cpp
int marks[5];
```

This creates an integer array capable of storing five elements.

### Array Initialization

```cpp
int marks[5] = {80, 85, 90, 75, 95};
```

Array elements:

| Index | Value |
|---:|---:|
| 0 | 80 |
| 1 | 85 |
| 2 | 90 |
| 3 | 75 |
| 4 | 95 |

**Accessing Array Elements:**

```cpp
cout << marks[0];
```

Output:

```text
80
```

### Partial Initialization

```cpp
int a[5] = {10, 20};
```

The remaining elements are initialized to zero.

Array:

```text
10 20 0 0 0
```

### Size Inference

```cpp
int a[] = {10, 20, 30, 40};
```

The compiler automatically determines the size as 4.

---

## 2. One-Dimensional Array

A one-dimensional array stores elements in a single sequence.

**Syntax:**

```cpp
data_type array_name[size];
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int arr[5] = {10, 20, 30, 40, 50};

    for (int i = 0; i < 5; i++)
    {
        cout << arr[i] << " ";
    }

    return 0;
}
```

**Output:**

```text
10 20 30 40 50
```

### Memory Representation

```text
Index:    0     1     2     3     4
        +-----+-----+-----+-----+-----+
Array:  | 10  | 20  | 30  | 40  | 50  |
        +-----+-----+-----+-----+-----+
```

### Address Calculation

For a one-dimensional array:

`Address of A[i] = Base Address + (i × Size of Each Element)`

Where:

- Base Address = Address of the first element.
- i = Index of the element.
- Element size = Memory occupied by one element.

**Example:**

Suppose:

- Base address = 1000
- Integer size = 4 bytes
- Index = 3

Address of A[3]:

`1000 + (3 × 4) = 1012`

<text weight="semibold">Important:</text> Array indexing begins at zero, so the address of A[0] is the base address.

---

## 3. Two-Dimensional Array

A two-dimensional array stores elements in rows and columns.

It is commonly used to represent matrices and tables.

**Syntax:**

```cpp
data_type array_name[rows][columns];
```

**Example:**

```cpp
int matrix[2][3] =
{
    {10, 20, 30},
    {40, 50, 60}
};
```

### Matrix Representation

```text
       Column
        0    1    2
      +----+----+----+
Row 0 | 10 | 20 | 30 |
      +----+----+----+
Row 1 | 40 | 50 | 60 |
      +----+----+----+
```

### Accessing Elements

```cpp
cout << matrix[1][2];
```

Output:

```text
60
```

### Program: Display a 2D Array

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a[2][3] =
    {
        {1, 2, 3},
        {4, 5, 6}
    };

    for (int i = 0; i < 2; i++)
    {
        for (int j = 0; j < 3; j++)
        {
            cout << a[i][j] << " ";
        }

        cout << endl;
    }

    return 0;
}
```

**Output:**

```text
1 2 3
4 5 6
```

### Row-Major Order

C++ stores built-in multidimensional arrays in row-major order.

All elements of the first row are stored before the elements of the second row.

For example:

```text
1  2  3  4  5  6
```

### Address Calculation in Row-Major Order

For a two-dimensional array A with `N` columns:

`Address of A[i][j] = Base Address + [(i × N) + j] × Element Size`

**Example:**

Suppose:

- Base address = 1000
- Array size = 3 × 4
- Element size = 4 bytes
- Find the address of A[2][1].

`Address = 1000 + [(2 × 4) + 1] × 4`

`= 1000 + 9 × 4`

`= 1036`

### Column-Major Order

In column-major order, elements of the first column are stored first, followed by elements of the second column.

C++ built-in multidimensional arrays use row-major order, not column-major order.

**Address Formula:**

For an array with `M` rows:

`Address of A[i][j] = Base Address + [(j × M) + i] × Element Size`

---

## 4. Multidimensional Arrays

An array having more than two dimensions is called a multidimensional array.

**Example:**

```cpp
int a[2][3][4];
```

This array contains:

`2 × 3 × 4 = 24 elements`

### Declaration

```cpp
int arr[2][2][3] =
{
    {
        {1, 2, 3},
        {4, 5, 6}
    },
    {
        {7, 8, 9},
        {10, 11, 12}
    }
};
```

### Accessing Elements

```cpp
cout << arr[1][0][2];
```

Output:

```text
9
```

---

## 5. Array Operations

Common operations performed on arrays include:

1. Traversal
2. Insertion
3. Deletion
4. Searching
5. Sorting
6. Updating

### 5.1 Traversal

Visiting each element of an array is called traversal.

```cpp
int a[4] = {10, 20, 30, 40};

for (int i = 0; i < 4; i++)
{
    cout << a[i] << " ";
}
```

### 5.2 Insertion

Insertion means adding an element at a particular position.

In a fixed-size array, existing elements may need to be shifted to make space.

### 5.3 Deletion

Deletion means removing an element from a particular position.

After deletion, subsequent elements may need to be shifted left.

### 5.4 Searching

Searching means finding the location of a particular element.

Common searching techniques:

- Linear Search
- Binary Search

**Linear Search:** Checks elements one by one.

Time Complexity: O(n)

**Binary Search:** Repeatedly divides the search interval into two halves.

Time Complexity: O(log n)

**Important:** Binary search requires the data to be sorted.

### 5.5 Sorting

Sorting means arranging elements in ascending or descending order.

Common sorting algorithms:

- Bubble Sort
- Selection Sort
- Insertion Sort
- Merge Sort
- Quick Sort

### Time Complexity of Common Array Operations

| Operation | Time Complexity |
|---|---|
| Access by index | O(1) |
| Traversal | O(n) |
| Linear Search | O(n) |
| Binary Search | O(log n) |
| Insertion at beginning | O(n) |
| Deletion at beginning | O(n) |
| Update by index | O(1) |

---

## 6. Character Arrays

A character array is an array that stores characters.

**Example:**

```cpp
char name[6] = {'D', 'H', 'E', 'E', 'R', 'J'};
```

A character array can also store a null-terminated C-style string.

**Example:**

```cpp
char name[7] = "Dheerj";
```

The null character `'\0'` is automatically added at the end.

### Important Points

1. Character arrays store characters.
2. A C-style string is terminated by the null character `'\0'`.
3. The null character marks the end of the string.
4. The null character is different from the character `'0'`.
5. The size of the array must include space for the null terminator.

### Example

```cpp
char str[] = "Hello";
```

Memory representation:

```text
+---+---+---+---+---+----+
| H | e | l | l | o | \0 |
+---+---+---+---+---+----+
```

Total array size = 6 bytes, assuming one byte per `char`.

---

## 7. Strings in C++

A string is a sequence of characters.

C++ provides two common ways to represent strings:

1. C-style strings
2. `std::string` class

### 7.1 C-Style Strings

A C-style string is a character array terminated by `'\0'`.

**Example:**

```cpp
char name[] = "Dheeraj";
```

### 7.2 C++ String Class

C++ provides the `string` class through the `<string>` header.

**Example:**

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string name = "Dheeraj";

    cout << name;

    return 0;
}
```

**Output:**

```text
Dheeraj
```

### Difference Between Character Array and String Class

| Character Array | String Class |
|---|---|
| Stores characters in an array. | Uses the `std::string` class. |
| C-style strings require null termination. | Manages string length automatically. |
| Size is fixed for a built-in array. | Can grow or shrink dynamically. |
| Requires functions such as `strcpy()` and `strlen()` for common operations. | Provides member functions such as `length()`, `size()` and `append()`. |
| Declared using `char`. | Declared using `string`. |

### Common String Operations

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string s1 = "Hello";
    string s2 = "World";

    cout << s1 + " " + s2;

    return 0;
}
```

**Output:**

```text
Hello World
```

### Important String Functions and Methods

| Function / Method | Purpose |
|---|---|
| `length()` | Returns the number of characters. |
| `size()` | Returns the number of characters. |
| `empty()` | Checks whether the string is empty. |
| `append()` | Adds characters at the end. |
| `insert()` | Inserts characters at a position. |
| `erase()` | Removes characters. |
| `replace()` | Replaces part of a string. |
| `substr()` | Returns a substring. |
| `find()` | Finds a substring or character. |
| `compare()` | Compares strings. |
| `clear()` | Removes all characters. |
| `at()` | Accesses a character with bounds checking. |

### Example: String Methods

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string s = "Computer";

    cout << s.length() << endl;
    cout << s.substr(0, 3) << endl;
    cout << s.find("put");

    return 0;
}
```

**Output:**

```text
8
Com
3
```

### Input Using cin and getline()

`cin` normally reads a string only up to the first whitespace character.

```cpp
string name;
cin >> name;
```

`getline()` reads a complete line, including spaces.

```cpp
string name;
getline(cin, name);
```

**Example:**

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string name;

    getline(cin, name);

    cout << name;

    return 0;
}
```

Input:

```text
Dheeraj Kumar
```

Output:

```text
Dheeraj Kumar
```

**Important:** If `getline()` follows a formatted input operation such as `cin >> age`, the leftover newline may need to be consumed using `cin.ignore()`.

---

## 8. String Handling Functions in C++

C-style string handling functions are provided mainly through the `<cstring>` header.

### Important Functions

| Function | Description |
|---|---|
| `strlen()` | Returns the length of a C-style string, excluding `'\0'`. |
| `strcpy()` | Copies one C-style string into another. |
| `strcat()` | Appends one C-style string to another. |
| `strcmp()` | Compares two C-style strings. |
| `strncpy()` | Copies up to a specified number of characters. |
| `strncat()` | Appends up to a specified number of characters. |
| `strncmp()` | Compares up to a specified number of characters. |

### 8.1 strlen()

Returns the length of a C-style string, excluding the null character.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
    char str[] = "Hello";

    cout << strlen(str);

    return 0;
}
```

**Output:**

```text
5
```

### 8.2 strcpy()

Copies the source string into the destination array.

```cpp
char source[] = "Hello";
char destination[10];

strcpy(destination, source);
```

The destination must have enough space for the complete string, including `'\0'`.

### 8.3 strcat()

Appends the source string to the destination string.

```cpp
char a[20] = "Hello ";
char b[] = "World";

strcat(a, b);
```

Result:

```text
Hello World
```

### 8.4 strcmp()

Compares two C-style strings lexicographically.

```cpp
strcmp("Hello", "Hello");
```

Return value:

- `0` if both strings are equal.
- Negative value if the first string is lexicographically smaller.
- Positive value if the first string is lexicographically greater.

**Important:** Do not assume that `strcmp()` always returns exactly `-1`, `0` or `1`. Only the sign of a non-zero result matters.

---

## 9. Pointers in C++

A pointer is a variable that stores the memory address of another object or function.

Pointers are important in dynamic memory allocation, arrays, functions and data structures.

### Pointer Declaration

**Syntax:**

```cpp
data_type *pointer_name;
```

**Example:**

```cpp
int *ptr;
```

Here, `ptr` is a pointer to an integer.

### Address-of Operator (&)

The address-of operator `&` returns the memory address of an object.

### Dereference Operator (*)

The dereference operator `*` accesses the object pointed to by a pointer.

### Example

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    int *ptr = &x;

    cout << x << endl;
    cout << &x << endl;
    cout << ptr << endl;
    cout << *ptr << endl;

    return 0;
}
```

**Explanation:**

- `x` gives the value of the variable.
- `&x` gives its memory address.
- `ptr` stores the address of `x`.
- `*ptr` gives the value stored at that address.

### Pointer Representation

```text
Variable x
+---------+
|   10    |
+---------+
    1000
      ^
      |
Pointer ptr
+---------+
|  1000   |
+---------+
```

### Important Points

1. A pointer stores an address.
2. `&` is the address-of operator.
3. `*` is the dereference operator when used with a pointer.
4. A pointer must point to a suitable object before it is dereferenced.
5. An uninitialized pointer may contain an indeterminate value.
6. Dereferencing an invalid or null pointer causes undefined behavior.

---

## 10. Types of Pointers

### 10.1 Null Pointer

A null pointer does not point to a valid object or function.

**Example:**

```cpp
int *ptr = nullptr;
```

`nullptr` is the C++ null pointer literal.

### 10.2 Void Pointer

A void pointer is a generic object pointer that can hold the address of an object of any type.

**Example:**

```cpp
int x = 10;

void *ptr = &x;
```

A void pointer cannot be directly dereferenced. It must first be converted to an appropriate pointer type.

```cpp
cout << *static_cast<int*>(ptr);
```

Output:

```text
10
```

### 10.3 Wild Pointer

An uninitialized pointer is commonly called a wild pointer.

**Example:**

```cpp
int *ptr;
```

Using or dereferencing such a pointer without initialization is unsafe.

### 10.4 Dangling Pointer

A dangling pointer is a pointer that refers to an object whose lifetime has ended.

Example:

```cpp
int *ptr = new int(10);

delete ptr;

// ptr is now dangling.
ptr = nullptr;
```

### 10.5 Constant Pointer

A constant pointer cannot be made to point to another address after initialization.

```cpp
int a = 10;
int b = 20;

int *const ptr = &a;
```

The pointer itself is constant, but the pointed-to value can be modified.

### 10.6 Pointer to Constant

A pointer to constant cannot be used to modify the pointed-to object through that pointer.

```cpp
int a = 10;

const int *ptr = &a;
```

The pointer can be made to point elsewhere, but the value cannot be modified through `ptr`.

### Difference Between Constant Pointer and Pointer to Constant

| Constant Pointer | Pointer to Constant |
|---|---|
| Pointer address cannot change. | Pointed-to value cannot be modified through the pointer. |
| `int *const ptr` | `const int *ptr` |
| Pointer itself is constant. | Data is treated as constant through the pointer. |

---

## 11. Pointer Arithmetic

Pointer arithmetic means performing arithmetic operations on pointers.

C++ supports certain arithmetic operations on pointers, mainly when they refer to elements of the same array.

### Common Pointer Arithmetic Operations

1. Increment (`++`)
2. Decrement (`--`)
3. Addition of an integer (`+`)
4. Subtraction of an integer (`-`)
5. Subtraction of two pointers into the same array.

### Example

```cpp
#include <iostream>
using namespace std;

int main()
{
    int arr[3] = {10, 20, 30};

    int *ptr = arr;

    cout << *ptr << endl;

    ptr++;

    cout << *ptr << endl;

    return 0;
}
```

**Output:**

```text
10
20
```

### How Pointer Increment Works

Suppose an integer occupies 4 bytes.

If the pointer initially stores address 1000:

| Operation | Address |
|---|---:|
| `ptr` | 1000 |
| `ptr++` | 1004 |
| `ptr++` | 1008 |

**Important:** Pointer increment advances by the size of the pointed-to type, not necessarily by one byte.

### Pointer Arithmetic Rules

- Adding an integer to a pointer is allowed within the same array and its one-past-the-end position.
- Subtracting an integer from a pointer is allowed within the same array and its one-past-the-end position.
- Subtracting two pointers is valid when both point into the same array or one past it.
- Adding two pointers is not allowed.
- Multiplication and division of pointers are not allowed.
- Dereferencing a one-past-the-end pointer is invalid.

---

## 12. Pointer to Pointer

A pointer to pointer is a pointer that stores the address of another pointer.

It is also called a double pointer.

**Syntax:**

```cpp
data_type **pointer_name;
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    int *p = &x;

    int **q = &p;

    cout << x << endl;
    cout << *p << endl;
    cout << **q << endl;

    return 0;
}
```

**Output:**

```text
10
10
10
```

### Representation

```text
        +------+
q ----> |  p   |
        +------+
            |
            v
        +------+
p ----> |  x   |
        +------+
            |
            v
        +------+
x ----> |  10  |
        +------+
```

**Important:**

- `p` is a pointer to an integer.
- `q` is a pointer to a pointer to an integer.
- `*q` gives the value of pointer `p`.
- `**q` gives the value of variable `x`.

---

## 13. Pointers and Arrays

The name of a built-in array can be converted to a pointer to its first element in most expressions.

**Example:**

```cpp
int arr[3] = {10, 20, 30};

int *ptr = arr;
```

Here, `ptr` points to `arr[0]`.

### Relationship Between Arrays and Pointers

For an array `arr`:

`arr[i]` is equivalent to `*(arr + i)`

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int arr[3] = {10, 20, 30};

    cout << arr[1] << endl;
    cout << *(arr + 1);

    return 0;
}
```

**Output:**

```text
20
20
```

### Important Difference Between Array and Pointer

| Array | Pointer |
|---|---|
| Represents an array object containing elements. | Stores an address. |
| Built-in array size is fixed. | Pointer can point to different objects of a compatible type. |
| Array name is not a modifiable lvalue. | Pointer variable can be modified. |
| `sizeof(array)` gives the total size of the array in bytes when it is an actual array expression. | `sizeof(pointer)` gives the size of the pointer itself. |
| Array cannot be assigned as a whole using ordinary assignment. | Pointer variables can be assigned. |

**Important Exam Point:**

```cpp
int arr[5];
int *ptr = arr;
```

- `sizeof(arr)` gives the total size of all five integers.
- `sizeof(ptr)` gives the size of the pointer.

These sizes are not necessarily equal.

---

## 14. Pointers and Functions

Pointers can be passed to functions to allow a function to modify the original object.

### Example: Call by Address Using Pointers

```cpp
#include <iostream>
using namespace std;

void change(int *p)
{
    *p = 100;
}

int main()
{
    int x = 10;

    change(&x);

    cout << x;

    return 0;
}
```

**Output:**

```text
100
```

**Explanation:**

- `&x` passes the address of `x`.
- `p` stores that address.
- `*p = 100` modifies the original variable.

### Function Returning a Pointer

A function can return a pointer, provided the returned pointer refers to an object that remains valid.

**Important:** Never return the address of a non-static local variable because its lifetime ends when the function returns.

---

## 15. Dynamic Memory Allocation

Dynamic memory allocation means allocating memory during program execution.

C++ provides the following operators:

1. `new`
2. `delete`
3. `new[]`
4. `delete[]`

Dynamic allocation generally uses the free store, commonly called the heap in practical discussions.

### 15.1 new Operator

The `new` operator dynamically allocates memory and returns a pointer to the allocated object.

**Syntax:**

```cpp
pointer = new data_type;
```

**Example:**

```cpp
int *ptr = new int;

*ptr = 100;

cout << *ptr;

delete ptr;
```

**Output:**

```text
100
```

### 15.2 delete Operator

The `delete` operator destroys an object created using single-object `new` and releases its allocated storage.

**Example:**

```cpp
int *ptr = new int(50);

cout << *ptr;

delete ptr;

ptr = nullptr;
```

### 15.3 Dynamic Array Allocation

The `new[]` operator allocates an array dynamically.

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int *arr = new int[5];

    for (int i = 0; i < 5; i++)
    {
        arr[i] = i + 1;
    }

    for (int i = 0; i < 5; i++)
    {
        cout << arr[i] << " ";
    }

    delete[] arr;

    return 0;
}
```

**Output:**

```text
1 2 3 4 5
```

### Difference Between new and delete

| new | delete |
|---|---|
| Allocates memory. | Releases memory and destroys the object. |
| Returns a pointer. | Does not return a value. |
| Used for dynamic allocation. | Used for deallocation. |
| Calls the constructor for class objects. | Calls the destructor for class objects. |

### Difference Between new and new[]

| new | new[] |
|---|---|
| Allocates a single object. | Allocates an array of objects. |
| Uses `delete`. | Uses `delete[]`. |
| Example: `new int` | Example: `new int[5]` |

**Important Rules:**

1. Memory allocated using `new` must be released using `delete`.
2. Memory allocated using `new[]` must be released using `delete[]`.
3. Do not use `delete` for memory allocated with `new[]`.
4. Do not use `delete[]` for memory allocated with single-object `new`.
5. Failing to release dynamically allocated memory can cause a memory leak.
6. Accessing an object after its lifetime ends can cause undefined behavior.

---

## 16. References in C++

A reference is an alias or another name for an existing variable.

A reference must be initialized when it is declared.

**Syntax:**

```cpp
data_type &reference_name = variable;
```

**Example:**

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 10;

    int &ref = x;

    ref = 50;

    cout << x;

    return 0;
}
```

**Output:**

```text
50
```

**Explanation:** `ref` is another name for `x`. Changing `ref` changes `x`.

### Characteristics of References

1. A reference must be initialized at declaration.
2. A reference acts as an alias.
3. A reference cannot be reseated to refer to another object after initialization.
4. Modifying a non-const reference modifies the original variable.
5. A reference is not a separate object in the same sense as a pointer variable.

### Types of References

#### 16.1 Lvalue Reference

An lvalue reference is declared using `&`.

```cpp
int x = 10;
int &ref = x;
```

A non-const lvalue reference generally binds to a suitable lvalue.

#### 16.2 Const Reference

A const reference cannot be used to modify the referred object.

```cpp
int x = 10;

const int &ref = x;
```

A const reference can also bind to a temporary value.

```cpp
const int &ref = 100;
```

#### 16.3 Rvalue Reference

An rvalue reference is declared using `&&`.

It can bind to suitable temporary or rvalue expressions.

```cpp
int &&ref = 100;
```

Rvalue references are important in move semantics.

---

## 17. Difference Between Pointer and Reference

| Pointer | Reference |
|---|---|
| Stores an address. | Acts as an alias for an existing object. |
| Can be declared without initialization, although using it before initialization is unsafe. | Must be initialized at declaration. |
| Can be reassigned to point to another object. | Cannot be reseated after initialization. |
| Can be null. | An ordinary reference is expected to refer to a valid object. |
| Uses `*` for dereferencing. | Used directly like the referred variable. |
| Supports pointer arithmetic in appropriate cases. | Does not support pointer arithmetic. |
| Can point to different objects over time. | Continues to refer to the same object. |

---

## 18. Important Memory Concepts

### Stack Memory

Stack memory is commonly used for function-call management and automatic local variables.

Characteristics:

- Automatic allocation and deallocation.
- Stores function-call information.
- Usually managed automatically.
- Deep recursion can cause stack overflow.

### Heap / Free Store

Dynamic memory allocation is commonly associated with the heap or free store.

Characteristics:

- Memory is allocated dynamically.
- Allocation can occur during program execution.
- In manual memory management, the programmer must release memory.
- Memory leaks can occur if allocated memory is not released.

### Difference Between Stack and Heap

| Stack | Heap |
|---|---|
| Commonly stores automatic local variables and function-call information. | Commonly used for dynamic memory allocation. |
| Managed automatically. | Manual allocation and deallocation may be required. |
| Usually has limited capacity. | Usually offers a larger allocation area. |
| Allocation is generally fast. | Allocation has additional management overhead. |
| Lifetime is generally tied to block or function execution. | Lifetime is controlled by allocation and deallocation or resource-management mechanisms. |

**Note:** Exact memory organization is implementation-dependent. The C++ language standard specifies storage duration and object lifetime rather than requiring a particular physical stack or heap layout.

---

## 19. Important Differences for BPSC TRE 4.0

### Array vs String

| Array | String |
|---|---|
| Stores elements of the same data type. | Stores a sequence of characters. |
| Can store integers, floats, characters, etc. | Stores characters. |
| Built-in array size is fixed. | `std::string` can change size dynamically. |
| Uses indexes for access. | Uses indexes and string member functions. |

### C-Style String vs C++ String

| C-Style String | C++ String |
|---|---|
| Character array terminated by `'\0'`. | Object of `std::string`. |
| Requires `<cstring>` for common C string functions. | Requires `<string>`. |
| Uses functions such as `strlen()`. | Uses methods such as `length()`. |
| Manual capacity management is important. | Manages its own storage. |

### Null Pointer vs Void Pointer

| Null Pointer | Void Pointer |
|---|---|
| Does not point to a valid object or function. | Generic object pointer type. |
| Can be represented by `nullptr`. | Declared using `void*`. |
| Cannot be dereferenced. | Must be converted to a suitable pointer type before dereferencing. |

### new vs malloc()

| new | malloc() |
|---|---|
| C++ operator. | C library function. |
| Allocates memory and constructs objects. | Allocates raw storage without calling constructors. |
| Returns a typed pointer. | Returns `void*`. |
| Throws `std::bad_alloc` on failure by default. | Returns a null pointer on failure. |
| Released using `delete`. | Released using `free()`. |

**Important:** Do not mix `new` with `free()` or `malloc()` with `delete`.

---

## 20. Important One-Liners for BPSC TRE 4.0

1. An array is a collection of elements of the same data type.
2. Array elements are stored in contiguous memory locations.
3. Array indexing in C++ starts from zero.
4. The first element of an array is accessed using index 0.
5. The last element of an array of size n is accessed using index n-1.
6. A one-dimensional array stores elements in a single sequence.
7. A two-dimensional array is commonly used to represent a matrix.
8. C++ stores built-in multidimensional arrays in row-major order.
9. A multidimensional array has more than one dimension.
10. Array indexing provides constant-time access.
11. Insertion at the beginning of an array generally requires shifting elements.
12. Linear search has O(n) time complexity.
13. Binary search has O(log n) time complexity.
14. Binary search requires sorted data.
15. A character array stores characters.
16. A C-style string ends with the null character `'\0'`.
17. The null character is different from the character `'0'`.
18. The `std::string` class is provided through the `<string>` header.
19. `strlen()` returns the length excluding the null character.
20. `strcpy()` copies one C-style string into another.
21. `strcat()` concatenates two C-style strings.
22. `strcmp()` compares two C-style strings.
23. C-style string functions are provided mainly through `<cstring>`.
24. `getline()` can read a complete line containing spaces.
25. `cin >> string` normally reads only up to whitespace.
26. A pointer stores the address of an object or function.
27. The address-of operator is `&`.
28. The dereference operator is `*`.
29. A pointer to an integer is declared using `int *ptr`.
30. `nullptr` represents a null pointer.
31. A void pointer is declared using `void*`.
32. A void pointer cannot be directly dereferenced.
33. An uninitialized pointer is commonly called a wild pointer.
34. A dangling pointer refers to an object whose lifetime has ended.
35. A pointer to pointer is declared using `**`.
36. Pointer arithmetic depends on the size of the pointed-to type.
37. Adding two pointers is not allowed.
38. Pointer subtraction is valid for pointers into the same array or one past it.
39. An array name can convert to a pointer to its first element in most expressions.
40. `arr[i]` is equivalent to `*(arr + i)`.
41. The `sizeof` operator gives the total size of an actual array expression.
42. A pointer can be passed to a function to modify an original object.
43. Dynamic memory allocation occurs during program execution.
44. The `new` operator allocates memory dynamically.
45. The `delete` operator releases storage allocated by single-object `new`.
46. The `new[]` operator allocates an array dynamically.
47. The `delete[]` operator releases an array allocated using `new[]`.
48. A memory leak occurs when allocated memory is no longer properly managed or released.
49. A reference is another name for an existing object.
50. A reference must be initialized when declared.
51. A reference cannot be reseated after initialization.
52. A pointer can be null, whereas an ordinary reference is expected to refer to a valid object.
53. A const reference cannot modify the referred object through that reference.
54. An rvalue reference is declared using `&&`.
55. Stack memory is commonly associated with automatic storage and function calls.
56. Dynamic allocation is commonly associated with the heap or free store.
57. `new` calls constructors for dynamically created class objects.
58. `delete` calls the destructor for a dynamically allocated class object.
59. `malloc()` does not call constructors.
60. `new` and `delete` must be used in matching pairs, as must `new[]` and `delete[]`.

---

## 21. Quick Revision Table

| Topic | Important Point |
|---|---|
| Array | Collection of same-type elements |
| Indexing | Starts from 0 |
| 1D Array | Single sequence |
| 2D Array | Rows and columns |
| Multidimensional Array | More than one dimension |
| Row-Major Order | Row-wise storage |
| Character Array | Stores characters |
| C-Style String | Ends with `'\0'` |
| `std::string` | C++ string class |
| `strlen()` | Finds C-string length |
| `strcpy()` | Copies C-style string |
| `strcat()` | Concatenates C-style strings |
| Pointer | Stores an address |
| `&` | Address-of operator |
| `*` | Dereference operator |
| `nullptr` | Null pointer literal |
| `void*` | Generic object pointer |
| Double Pointer | Pointer to pointer |
| Pointer Arithmetic | Address changes according to type size |
| `new` | Dynamic allocation of one object |
| `delete` | Releases single-object allocation |
| `new[]` | Dynamic array allocation |
| `delete[]` | Releases array allocation |
| Reference | Alias of an object |
| `&&` | Rvalue reference declaration |
| Stack | Automatic storage and function calls |
| Heap / Free Store | Dynamic allocation |

---

## 22. Important Topics for BPSC TRE 4.0

Focus especially on the following topics:

1. One-dimensional and two-dimensional arrays.
2. Row-major and column-major order.
3. Address calculation of array elements.
4. Array indexing and memory representation.
5. Linear search vs binary search.
6. Character arrays and null termination.
7. C-style strings vs `std::string`.
8. String functions: `strlen()`, `strcpy()`, `strcat()` and `strcmp()`.
9. Pointer declaration and dereferencing.
10. Types of pointers.
11. Pointer arithmetic.
12. Pointer to pointer.
13. Relationship between arrays and pointers.
14. Pointers and functions.
15. Dynamic memory allocation using `new` and `delete`.
16. Difference between `new` and `malloc()`.
17. Pointer vs reference.
18. Constant pointer vs pointer to constant.
19. Stack vs heap memory.
20. Memory leaks and dangling pointers.

**Exam Tip:** Practice address-calculation problems, pointer output questions, string-function questions and dynamic-memory allocation questions. These topics are especially useful for conceptual and programming-based MCQs.

---

**The Dheeraj Academy | Making Complex Concepts Simple**
