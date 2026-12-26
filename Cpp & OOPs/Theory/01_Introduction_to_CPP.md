**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter-1: Introduction to C++

## 1. Introduction to C++

C++ is a general-purpose, high-level programming language developed by **Bjarne Stroustrup** at Bell Laboratories.

It was developed as an extension of the C programming language and was initially called **C with Classes**.

Later, it was renamed C++ in 1983.

C++ supports both procedural programming and object-oriented programming.

### Important Facts

- Developer: Bjarne Stroustrup
- Developed at: Bell Laboratories
- Initial name: C with Classes
- Renamed to C++: 1983
- Programming paradigm: Multi-paradigm
- Extension of: C language
- File extension: `.cpp`
- Standard input stream: `cin`
- Standard output stream: `cout`

### Why is C++ Called C++?

The `++` operator is an increment operator in C and C++.

Therefore, C++ represents an improved version of C.

---

## 2. Features of C++

C++ provides several features that make it useful for system software, application development and competitive programming.

### Important Features

**1. Object-Oriented Programming**

C++ supports classes and objects.

**2. Encapsulation**

It combines data and functions into a single unit called a class.

**3. Data Abstraction**

It hides unnecessary implementation details and exposes essential information.

**4. Inheritance**

It allows one class to acquire the properties and behaviours of another class.

**5. Polymorphism**

It allows the same interface or function name to behave differently in different situations.

**6. Function Overloading**

Multiple functions can have the same name with different parameter lists.

**7. Operator Overloading**

Operators can be given special meanings for user-defined types.

**8. Dynamic Memory Allocation**

Memory can be allocated and released at runtime using `new` and `delete`.

**9. Portability**

C++ programs can be compiled on different platforms, subject to platform-specific dependencies.

**10. Reusability**

Existing code can be reused through functions, classes, inheritance and templates.

**11. Exception Handling**

C++ supports handling runtime errors using `try`, `catch` and `throw`.

**12. Standard Template Library (STL)**

STL provides ready-made containers, algorithms and iterators.

### Other Features

- High performance
- Rich library support
- Strong type checking
- Supports pointers
- Supports references
- Supports generic programming
- Supports procedural programming
- Supports object-oriented programming

---

## 3. Difference Between C and C++

C and C++ are related programming languages, but they have several differences.

| C | C++ |
|---|---|
| Procedural programming language | Multi-paradigm programming language |
| Developed by Dennis Ritchie | Developed by Bjarne Stroustrup |
| Developed at Bell Labs | Developed at Bell Labs |
| Does not support classes | Supports classes |
| Does not support inheritance | Supports inheritance |
| Does not support function overloading | Supports function overloading |
| Does not support operator overloading | Supports operator overloading |
| Uses `printf()` and `scanf()` for common I/O | Uses `cout` and `cin` |
| Does not have references as a language feature | Supports references |
| Does not have built-in exception handling | Supports exception handling |
| Does not have templates | Supports templates |
| Uses `malloc()` and `free()` for dynamic memory | Supports `new` and `delete` |
| Uses structures mainly for grouping data | Structures can also contain member functions |
| No namespaces | Supports namespaces |

### Important Points

1. C is primarily procedural.
2. C++ supports procedural and object-oriented programming.
3. C++ supports function overloading.
4. C++ supports operator overloading.
5. C++ supports inheritance and polymorphism.
6. C++ supports both pointers and references.

**Exam Point:** C++ is not purely an object-oriented language because it also supports procedural programming.

---

## 4. Structure of a C++ Program

A C++ program generally contains the following parts:

1. Documentation section
2. Preprocessor directives
3. Namespace declaration
4. Global declarations
5. Class declarations (if required)
6. `main()` function
7. Program statements
8. User-defined functions

### Example of a C++ Program

```cpp
// Documentation Section

#include <iostream>
using namespace std;

// Main Function
int main()
{
    cout << "Hello, World!";

    return 0;
}
```

### Explanation

| Statement | Purpose |
|---|---|
| `// Documentation Section` | Comment |
| `#include <iostream>` | Includes input/output stream declarations |
| `using namespace std;` | Allows names from `std` to be used without prefix |
| `int main()` | Main function |
| `{ }` | Defines a block |
| `cout` | Displays output |
| `return 0;` | Indicates successful program termination |

### Output

```text
Hello, World!
```

### Important Points

- Execution of a standard hosted C++ program begins at `main()`.
- `main()` generally returns an integer.
- `return 0` indicates successful termination.
- Statements generally end with a semicolon (`;`).
- C++ is case-sensitive.
- `Main`, `MAIN` and `main` are different identifiers.

### Another Example

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    int b = 20;

    int sum = a + b;

    cout << "Sum = " << sum;

    return 0;
}
```

Output:

```text
Sum = 30
```

---

## 5. Tokens in C++

A token is the smallest individual unit of a C++ program that has meaning to the compiler.

### Types of Tokens

C++ tokens are commonly classified into the following categories:

1. Keywords
2. Identifiers
3. Constants / Literals
4. Operators
5. Punctuators / Separators

### Example

```cpp
int a = 10;
```

Tokens:

| Token | Category |
|---|---|
| `int` | Keyword |
| `a` | Identifier |
| `=` | Operator |
| `10` | Integer literal |
| `;` | Punctuator |

---

## 6. Keywords in C++

Keywords are reserved words that have predefined meanings in the C++ language.

They cannot be used as ordinary identifiers.

### Examples of C++ Keywords

| Category | Keywords |
|---|---|
| Data Types | `int`, `char`, `float`, `double`, `void`, `bool` |
| Decision Making | `if`, `else`, `switch`, `case`, `default` |
| Loops | `for`, `while`, `do`, `break`, `continue` |
| Class and Objects | `class`, `public`, `private`, `protected`, `this` |
| Inheritance | `virtual`, `friend`, `public`, `protected`, `private` |
| Access and Storage | `static`, `extern`, `auto`, `register`, `mutable` |
| Exception Handling | `try`, `catch`, `throw` |
| Type Conversion | `const_cast`, `static_cast`, `dynamic_cast`, `reinterpret_cast` |
| Memory Management | `new`, `delete` |
| Other | `return`, `sizeof`, `namespace`, `using`, `template` |

### Important Points

- Keywords have predefined meanings.
- Keywords cannot be used as variable names.
- `int`, `class`, `return` and `while` are keywords.
- `main`, `sum` and `total` are not keywords.

**Exam Point:** The C++ keyword set has expanded across language standards. Avoid memorizing an outdated fixed keyword count unless a question specifies a particular standard.

---

## 7. Identifiers

Identifiers are names given to program elements such as variables, functions, classes and objects.

### Rules for Identifiers

1. An identifier can contain letters, digits and underscores.
2. It must not begin with a digit.
3. It cannot contain spaces.
4. It cannot be a C++ keyword.
5. C++ identifiers are case-sensitive.
6. Special characters such as `@`, `#` and `%` are not permitted in ordinary identifiers.
7. An underscore can be used at the beginning of an identifier, but some underscore naming patterns are reserved for the implementation.

### Valid Identifiers

```cpp
int age;
int total_marks;
int student1;
int _value;
```

### Invalid Identifiers

```cpp
int 1student;     // Starts with a digit
int total marks;  // Contains a space
int class;        // Keyword
int total@marks;  // Contains an invalid character
```

### Case Sensitivity

```cpp
int age = 20;
int Age = 25;
int AGE = 30;
```

All three are different identifiers.

**Exam Point:** C++ is a case-sensitive language.

---

## 8. Constants in C++

A constant is a value that does not change during program execution.

### Types of Constants

**1. Integer Constant**

```cpp
10
-25
1000
```

**2. Floating-Point Constant**

```cpp
10.5
3.14
-5.75
```

**3. Character Constant**

A character constant is written inside single quotation marks.

```cpp
'A'
'B'
'5'
```

**4. String Literal**

A string literal is written inside double quotation marks.

```cpp
"Hello"
"Computer Science"
```

**5. Boolean Constant**

```cpp
true
false
```

**6. Null Pointer Constant**

```cpp
nullptr
```

`nullptr` represents a null pointer value in modern C++.

### Using const Keyword

The `const` keyword is used to declare an object whose value cannot be modified through that object after initialization.

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int MAX = 100;

    cout << MAX;

    return 0;
}
```

Output:

```text
100
```

The following statement is invalid:

```cpp
MAX = 200;
```

### const vs #define

| const | #define |
|---|---|
| Used for defining constant objects | Used for defining macros |
| Handled by compiler | Handled by preprocessor |
| Has a data type | Does not have a C++ object type |
| Follows scope rules | Macro replacement is not governed by ordinary block scope |
| Can be checked by type system | Textual substitution |

Example:

```cpp
const int x = 10;

#define MAX 100
```

**Exam Point:** `const` is a C++ keyword, whereas `#define` is a preprocessor directive.

---

## 9. Variables in C++

A variable is a named memory location used to store data.

The value of a variable can change during program execution, subject to its type and qualifiers.

### Syntax

```cpp
data_type variable_name;
```

### Example

```cpp
int age = 25;
float salary = 25000.50;
char grade = 'A';
```

### Variable Declaration

```cpp
int a;
```

### Variable Initialization

```cpp
int a = 10;
```

### Multiple Variable Declaration

```cpp
int a = 10, b = 20, c = 30;
```

### Types of Variables by Scope / Storage

| Type | Description |
|---|---|
| Local Variable | Declared inside a function or block |
| Global Variable | Declared outside all functions |
| Static Local Variable | Retains its value between function calls |
| Member Variable | Declared inside a class |
| Instance Variable | Common informal name for non-static object data member |

Example:

```cpp
#include <iostream>
using namespace std;

int globalVar = 100;

int main()
{
    int localVar = 50;

    cout << globalVar << endl;
    cout << localVar;

    return 0;
}
```

Output:

```text
100
50
```

---

## 10. Data Types in C++

A data type specifies the kind of value a variable can store.

C++ data types are commonly classified into three categories:

1. Fundamental / Built-in Data Types
2. Derived Data Types
3. User-Defined Data Types

### 10.1 Fundamental Data Types

| Data Type | Purpose |
|---|---|
| `int` | Integer values |
| `char` | Character values |
| `float` | Single-precision floating-point values |
| `double` | Double-precision floating-point values |
| `bool` | Boolean values |
| `void` | Represents absence of a value |
| `wchar_t` | Wide character type |

Modern C++ also provides character types such as `char8_t`, `char16_t` and `char32_t`.

### 10.2 Derived Data Types

Derived types are created from other types.

Examples:

- Array
- Pointer
- Reference
- Function

```cpp
int arr[5];
int *ptr;
int &ref = arr[0];
```

### 10.3 User-Defined Data Types

User-defined types are created by programmers.

Examples:

- Class
- Structure
- Union
- Enumeration
- Type alias

```cpp
class Student
{
};

struct Employee
{
};

union Data
{
    int x;
    float y;
};

enum Color
{
    RED, GREEN, BLUE
};
```

### Classification Diagram

```text
                 C++ Data Types
                       |
        -------------------------------
        |              |              |
    Fundamental     Derived      User-Defined
        |              |              |
    int, char       Array          Class
    float           Pointer        Structure
    double          Reference      Union
    bool            Function       Enumeration
    void
```

---

## 11. Size of Fundamental Data Types

The size of a data type depends on the compiler, platform and implementation.

The C++ standard specifies minimum ranges and relationships for several types, but it does not require every implementation to use the same size.

Common sizes on many modern systems:

| Data Type | Common Size |
|---|---:|
| `char` | 1 byte |
| `bool` | 1 byte |
| `short int` | 2 bytes |
| `int` | 4 bytes |
| `long int` | 4 or 8 bytes |
| `long long int` | 8 bytes |
| `float` | 4 bytes |
| `double` | 8 bytes |
| `long double` | 8, 12 or 16 bytes |

### sizeof Operator

The `sizeof` operator returns the size of an object or type in bytes.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << sizeof(int) << endl;
    cout << sizeof(char) << endl;
    cout << sizeof(double);

    return 0;
}
```

Output on a common implementation:

```text
4
1
8
```

**Important:** These output values are implementation-dependent.

---

## 12. Type Modifiers in C++

Type modifiers change the range or characteristics of certain fundamental data types.

### Main Type Modifiers

1. `signed`
2. `unsigned`
3. `short`
4. `long`

### Examples

```cpp
short int a;
long int b;
long long int c;
unsigned int d;
signed int e;
long double f;
```

### Type Modifier Table

| Type | Meaning |
|---|---|
| `short int` | Short integer type |
| `long int` | Long integer type |
| `long long int` | Extended integer type |
| `unsigned int` | Non-negative integer type |
| `signed int` | Signed integer type |
| `long double` | Extended floating-point type |

### Signed vs Unsigned

| Signed | Unsigned |
|---|---|
| Represents negative and positive values | Represents non-negative values |
| Uses a sign representation | Does not represent negative values |
| Example: `signed int` | Example: `unsigned int` |

For an n-bit unsigned integer:

Range = 0 to (2^n - 1)

For a typical n-bit signed two's-complement integer:

Range = -2^(n-1) to (2^(n-1) - 1)

Example for an 8-bit type:

- Unsigned range: 0 to 255
- Signed two's-complement range: -128 to 127

**Exam Point:** `unsigned` increases the positive range compared with a same-width signed integer type.

---

## 13. Type Conversion in C++

Type conversion means converting a value from one data type to another.

There are two major categories:

1. Implicit Type Conversion
2. Explicit Type Conversion

### 13.1 Implicit Type Conversion

Implicit conversion is performed automatically by the compiler.

It is also known as automatic type conversion.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    double b = a;

    cout << b;

    return 0;
}
```

Output:

```text
10
```

Here, the integer value is converted into a double value.

### Example of Implicit Conversion

```cpp
int a = 10;
float b = 5.5;

float result = a + b;
```

The integer value is converted to floating-point type during the arithmetic operation.

### 13.2 Explicit Type Conversion

Explicit conversion is performed by the programmer.

It is also called type casting.

Example using C-style casting:

```cpp
double x = 10.75;

int y = (int)x;
```

Output value:

```text
10
```

The fractional part is discarded.

### C++ Functional-Style Cast

```cpp
double x = 10.75;

int y = int(x);
```

### C++ Named Casts

| Cast | Purpose |
|---|---|
| `static_cast` | Performs well-defined compile-time conversions |
| `dynamic_cast` | Performs checked conversions in polymorphic class hierarchies |
| `const_cast` | Adds or removes cv-qualification |
| `reinterpret_cast` | Performs low-level reinterpretation of types |

Example:

```cpp
double x = 10.75;

int y = static_cast<int>(x);
```

### Implicit vs Explicit Conversion

| Implicit Conversion | Explicit Conversion |
|---|---|
| Performed automatically | Performed by programmer |
| No cast syntax is required | Cast syntax is required |
| Also called automatic conversion | Also called type casting |
| Example: `double x = 10;` | Example: `int x = static_cast<int>(10.5);` |

**Exam Point:** Converting a floating-point value to an integer discards the fractional part; it does not round to the nearest integer.

---

## 14. Operators in C++

An operator is a symbol that performs an operation on one or more operands.

Example:

```cpp
int c = a + b;
```

Here:
- `a` and `b` are operands.
- `+` is an operator.

### Types of Operators in C++

1. Arithmetic Operators
2. Relational Operators
3. Logical Operators
4. Assignment Operators
5. Increment and Decrement Operators
6. Bitwise Operators
7. Conditional Operator
8. Special Operators

---

## 15. Arithmetic Operators

Arithmetic operators are used to perform mathematical operations.

| Operator | Name | Example |
|---|---|---|
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Modulus | `a % b` |

### Example

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    int b = 3;

    cout << a + b << endl;
    cout << a - b << endl;
    cout << a * b << endl;
    cout << a / b << endl;
    cout << a % b << endl;

    return 0;
}
```

Output:

```text
13
7
30
3
1
```

### Important Points

- Integer division discards the fractional part.
- Modulus `%` returns the remainder for integral operands.
- Division by zero is invalid for integer division.
- The `%` operator is used with integral operands.

---

## 16. Relational Operators

Relational operators compare two values and return a Boolean result.

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

Example:

```cpp
int a = 10;
int b = 20;

cout << (a < b);
```

Output:

```text
1
```

In a normal stream output, `1` represents true and `0` represents false unless Boolean formatting is changed.

---

## 17. Logical Operators

Logical operators are used to combine or reverse Boolean conditions.

| Operator | Name | Meaning |
|---|---|---|
| `&&` | Logical AND | True when both conditions are true |
| `||` | Logical OR | True when at least one condition is true |
| `!` | Logical NOT | Reverses the Boolean value |

### Truth Table

| A | B | A && B | A \|\| B |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

### NOT Operator

| A | !A |
|---|---|
| 0 | 1 |
| 1 | 0 |

### Example

```cpp
int age = 25;

cout << (age >= 18 && age <= 60);
```

Output:

```text
1
```

### Short-Circuit Evaluation

C++ supports short-circuit evaluation for built-in logical operators.

**Logical AND (`&&`):**

If the first condition is false, the second condition is not evaluated.

**Logical OR (`||`):**

If the first condition is true, the second condition is not evaluated.

Example:

```cpp
int a = 0;

if (a != 0 && 10 / a > 1)
{
    cout << "True";
}
```

The second condition is not evaluated because the first condition is false.

---

## 18. Assignment Operators

Assignment operators are used to assign values to variables.

| Operator | Example | Equivalent Expression |
|---|---|---|
| `=` | `a = 5` | Assign 5 to a |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |

Example:

```cpp
int a = 10;

a += 5;

cout << a;
```

Output:

```text
15
```

**Exam Point:** The assignment operator `=` and equality operator `==` are different.

---

## 19. Increment and Decrement Operators

Increment and decrement operators increase or decrease the value of a variable by one.

### Increment Operator (++)

```cpp
int a = 10;

a++;

cout << a;
```

Output:

```text
11
```

### Decrement Operator (--)

```cpp
int a = 10;

a--;

cout << a;
```

Output:

```text
9
```

### Pre-Increment vs Post-Increment

**Pre-Increment:**

The variable is incremented before its value is used.

```cpp
int a = 5;
int b = ++a;
```

Result:

```text
a = 6
b = 6
```

**Post-Increment:**

The old value is used first, then the variable is incremented.

```cpp
int a = 5;
int b = a++;
```

Result:

```text
a = 6
b = 5
```

### Comparison

| Pre-Increment | Post-Increment |
|---|---|
| `++a` | `a++` |
| Increments before producing the value | Produces the old value before incrementing |
| Example: `b = ++a` | Example: `b = a++` |

The same distinction applies to pre-decrement and post-decrement.

---

## 20. Bitwise Operators

Bitwise operators perform operations on individual bits of integral operands.

| Operator | Name | Purpose |
|---|---|---|
| `&` | Bitwise AND | AND operation on bits |
| `\|` | Bitwise OR | OR operation on bits |
| `^` | Bitwise XOR | XOR operation on bits |
| `~` | Bitwise NOT | Inverts bits |
| `<<` | Left Shift | Shifts bits to the left |
| `>>` | Right Shift | Shifts bits to the right |

### Example

Consider:

```text
A = 5 = 0101
B = 3 = 0011
```

**Bitwise AND**

```text
  0101
& 0011
------
  0001
```

Result = 1

**Bitwise OR**

```text
  0101
| 0011
------
  0111
```

Result = 7

**Bitwise XOR**

```text
  0101
^ 0011
------
  0110
```

Result = 6

### Shift Operators

For a non-negative integer in a suitable range, a left shift by one position commonly corresponds to multiplication by 2.

Example:

```text
5 = 0101

5 << 1 = 1010 = 10
```

**Important:** Shift operations have rules and limitations involving operand types and bit widths. Do not assume that every shift is equivalent to ordinary multiplication or division in all cases.

---

## 21. Conditional Operator (Ternary Operator)

The conditional operator is also known as the ternary operator because it uses three operands.

Syntax:

```cpp
condition ? expression1 : expression2;
```

If the condition is true, `expression1` is selected. Otherwise, `expression2` is selected.

### Example

```cpp
int a = 10;
int b = 20;

int max = (a > b) ? a : b;

cout << max;
```

Output:

```text
20
```

### if-else vs Conditional Operator

| if-else | Conditional Operator |
|---|---|
| Control statement | Operator |
| Supports multiple statements in branches | Produces a selected expression |
| Uses `if` and `else` | Uses `?` and `:` |
| Suitable for complex decisions | Suitable for simple conditional expressions |

---

## 22. Special Operators in C++

Some operators have special purposes in C++.

| Operator | Purpose |
|---|---|
| `sizeof` | Returns size in bytes |
| `&` | Address-of operator |
| `*` | Pointer dereference operator |
| `::` | Scope resolution operator |
| `.` | Accesses a member through an object |
| `->` | Accesses a member through a pointer |
| `[]` | Array subscript |
| `()` | Function call |
| `new` | Allocates dynamic memory |
| `delete` | Releases dynamically allocated memory |
| `,` | Comma operator |
| `typeid` | Provides runtime type information |

### Example of sizeof

```cpp
int a = 10;

cout << sizeof(a);
```

Output on a common implementation:

```text
4
```

### Example of Address-of (&)

```cpp
int a = 10;

cout << &a;
```

It displays the memory address of `a`.

### Example of Dereference (*)

```cpp
int a = 10;
int *p = &a;

cout << *p;
```

Output:

```text
10
```

### Scope Resolution Operator (::)

The scope resolution operator is used to identify a name belonging to a particular scope.

Example:

```cpp
#include <iostream>
using namespace std;

int x = 100;

int main()
{
    int x = 50;

    cout << x << endl;
    cout << ::x;

    return 0;
}
```

Output:

```text
50
100
```

Here, `::x` refers to the global variable.

---

## 23. Operator Precedence and Associativity

Operator precedence determines the order in which operators are grouped in an expression.

Associativity determines the grouping direction when operators have the same precedence.

### Important Operator Precedence Table

The following table lists commonly used operators from higher to lower precedence.

| Precedence | Operators | Associativity |
|---:|---|---|
| 1 | `::` | Left to right (scope qualification rules) |
| 2 | `()`, `[]`, `.`, `->`, postfix `++`, postfix `--` | Left to right |
| 3 | Prefix `++`, prefix `--`, `!`, `~`, unary `+`, unary `-`, `*`, `&`, `sizeof`, `new`, `delete` | Right to left |
| 4 | `.*`, `->*` | Left to right |
| 5 | `*`, `/`, `%` | Left to right |
| 6 | `+`, `-` | Left to right |
| 7 | `<<`, `>>` | Left to right |
| 8 | `<`, `<=`, `>`, `>=` | Left to right |
| 9 | `==`, `!=` | Left to right |
| 10 | `&` | Left to right |
| 11 | `^` | Left to right |
| 12 | `\|` | Left to right |
| 13 | `&&` | Left to right |
| 14 | `\|\|` | Left to right |
| 15 | `?:` | Right to left |
| 16 | `=`, `+=`, `-=`, `*=`, `/=`, `%=` and other assignment operators | Right to left |
| 17 | `,` | Left to right |

### Example 1

```cpp
int result = 10 + 5 * 2;
```

Multiplication has higher precedence than addition.

Calculation:

```text
= 10 + (5 * 2)
= 10 + 10
= 20
```

### Example 2

```cpp
int result = (10 + 5) * 2;
```

Calculation:

```text
= 15 * 2
= 30
```

### Example 3: Associativity

```cpp
int a = 10, b = 20, c = 30;

int result = a - b - c;
```

Subtraction has left-to-right associativity.

```text
= (a - b) - c
= (10 - 20) - 30
= -40
```

### Important Exam Points

- `*`, `/` and `%` have higher precedence than `+` and `-`.
- Relational operators have higher precedence than logical AND.
- Logical AND (`&&`) has higher precedence than logical OR (`||`).
- Assignment operators have right-to-left associativity.
- Parentheses can be used to control grouping.
- Operator precedence does not necessarily determine the order in which operands are evaluated.

---

## 24. Input and Output Statements in C++

C++ provides input and output operations through the standard input/output stream library.

The header file `<iostream>` provides declarations for common stream objects.

### Important Stream Objects

| Stream Object | Purpose |
|---|---|
| `cin` | Standard input |
| `cout` | Standard output |
| `cerr` | Standard error output, generally unbuffered |
| `clog` | Standard logging/error output, generally buffered |

### 24.1 cin

`cin` is used to take input from the standard input stream.

It uses the extraction operator `>>`.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age;

    cout << "Enter your age: ";
    cin >> age;

    cout << "Age = " << age;

    return 0;
}
```

Sample Input:

```text
25
```

Output:

```text
Enter your age: 25
Age = 25
```

### 24.2 cout

`cout` is used to display output on the standard output stream.

It uses the insertion operator `<<`.

Example:

```cpp
cout << "Hello C++";
```

Output:

```text
Hello C++
```

### 24.3 endl

`endl` is a stream manipulator that inserts a newline and flushes the output stream.

Example:

```cpp
cout << "Hello" << endl;
cout << "World";
```

Output:

```text
Hello
World
```

### endl vs '\n'

| endl | '\n' |
|---|---|
| Inserts a newline | Inserts a newline |
| Flushes the stream | Does not itself flush the stream |
| May have additional performance cost due to flushing | Often preferred when flushing is unnecessary |

### 24.4 cerr

`cerr` is used to display error messages.

Example:

```cpp
cerr << "Error occurred!";
```

### 24.5 clog

`clog` is used for logging and error messages.

Example:

```cpp
clog << "Program execution started.";
```

### Input and Output Operators

| Operator | Name | Purpose |
|---|---|---|
| `>>` | Extraction Operator | Takes input |
| `<<` | Insertion Operator | Displays output |

**Exam Point:** `cin` uses `>>`, whereas `cout` uses `<<`.

---

## 25. Comments in C++

Comments are non-executable statements used to explain the code.

The compiler ignores comments during normal program execution.

### Types of Comments

**1. Single-Line Comment**

Uses `//`.

```cpp
// This is a single-line comment

int a = 10;
```

**2. Multi-Line Comment**

Uses `/* */`.

```cpp
/*
This is a
multi-line comment
*/

int a = 10;
```

### Difference

| Single-Line Comment | Multi-Line Comment |
|---|---|
| Starts with `//` | Starts with `/*` |
| Continues to the end of the line | Ends with `*/` |
| Used for short explanations | Used for longer explanations |

**Exam Point:** Standard C++ comments do not nest. A `/* ... */` comment ends at the first matching `*/`.

---

## 26. Important C++ Header Files

Header files provide declarations for library features.

| Header File | Purpose |
|---|---|
| `<iostream>` | Input and output streams |
| `<iomanip>` | Input/output formatting |
| `<string>` | String class |
| `<cmath>` | Mathematical functions |
| `<cstdlib>` | General utilities |
| `<cstring>` | C-style string functions |
| `<cstdio>` | C-style input/output |
| `<fstream>` | File handling |
| `<vector>` | Dynamic array container |
| `<algorithm>` | Common algorithms |
| `<map>` | Map container |
| `<set>` | Set container |
| `<stack>` | Stack container |
| `<queue>` | Queue and priority queue containers |

Example:

```cpp
#include <iostream>
#include <cmath>
#include <string>

using namespace std;

int main()
{
    cout << sqrt(25);

    return 0;
}
```

Output:

```text
5
```

---

## 27. Namespace in C++

A namespace is a declarative region that provides a scope for identifiers.

It helps prevent naming conflicts.

### Example

```cpp
#include <iostream>

namespace First
{
    int value = 10;
}

namespace Second
{
    int value = 20;
}

int main()
{
    std::cout << First::value << std::endl;
    std::cout << Second::value;

    return 0;
}
```

Output:

```text
10
20
```

### std Namespace

The C++ Standard Library places many of its names inside the `std` namespace.

Examples:

- `std::cout`
- `std::cin`
- `std::string`
- `std::vector`

### using namespace std;

This directive allows names from the `std` namespace to be used without writing `std::` repeatedly.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "Hello";
    return 0;
}
```

**Exam Point:** `std` is a namespace, not a header file.

---

## 28. Important Differences and Concepts

### Keyword vs Identifier

| Keyword | Identifier |
|---|---|
| Reserved word | User-defined name |
| Has predefined meaning | Names a program element |
| Cannot be used as an ordinary identifier | Must follow identifier rules |
| Example: `int` | Example: `total` |

### Variable vs Constant

| Variable | Constant |
|---|---|
| Value can change | Value cannot be modified through the constant object |
| Declared normally | Commonly declared using `const` |
| Example: `int a = 10;` | Example: `const int a = 10;` |

### Declaration vs Initialization

| Declaration | Initialization |
|---|---|
| Introduces a variable and its type | Gives an initial value to a variable |
| Example: `int a;` | Example: `int a = 10;` |

### Compiler vs Interpreter

| Compiler | Interpreter |
|---|---|
| Translates source code into another form, commonly machine code or object code | Executes or processes program instructions through an interpreter |
| Commonly produces an executable or object file | May execute without producing a separate native executable |
| C++ is commonly compiled | Some languages commonly use interpreters |

**Important:** Modern programming language implementations may combine compilation, interpretation and just-in-time compilation.

---

## 29. Important Output-Based Examples

### Example 1: Integer Division

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    int b = 3;

    cout << a / b;

    return 0;
}
```

Output:

```text
3
```

Explanation: Both operands are integers, so the fractional part is discarded.

### Example 2: Type Conversion

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 5;
    double b = 2;

    cout << a / b;

    return 0;
}
```

Output:

```text
2.5
```

Explanation: The integer operand is converted to double for the division.

### Example 3: Pre-Increment

```cpp
int a = 5;

cout << ++a;
```

Output:

```text
6
```

### Example 4: Post-Increment

```cpp
int a = 5;

cout << a++;
```

Output:

```text
5
```

After the statement, `a` becomes 6.

### Example 5: Logical Operators

```cpp
int a = 10;
int b = 20;

cout << (a < b && b > 15);
```

Output:

```text
1
```

### Example 6: Scope Resolution

```cpp
#include <iostream>
using namespace std;

int a = 100;

int main()
{
    int a = 50;

    cout << a << endl;
    cout << ::a;

    return 0;
}
```

Output:

```text
50
100
```

### Example 7: Modulus Operator

```cpp
int a = 17;
int b = 5;

cout << a % b;
```

Output:

```text
2
```

### Example 8: Conditional Operator

```cpp
int a = 15;
int b = 10;

int result = (a > b) ? a : b;

cout << result;
```

Output:

```text
15
```

---

## 30. Important One-Liners for BPSC TRE 4.0

1. C++ was developed by Bjarne Stroustrup.
2. C++ was developed at Bell Laboratories.
3. The initial name of C++ was C with Classes.
4. C++ was renamed in 1983.
5. C++ is an extension of C.
6. C++ is a multi-paradigm programming language.
7. C++ supports procedural programming.
8. C++ supports object-oriented programming.
9. C++ is a case-sensitive language.
10. The standard entry point of a hosted C++ program is `main()`.
11. The extension commonly used for C++ source files is `.cpp`.
12. The `#include` directive is a preprocessor directive.
13. `<iostream>` is used for input and output streams.
14. `cin` is the standard input stream object.
15. `cout` is the standard output stream object.
16. `cerr` is commonly used for error output.
17. `clog` is commonly used for logging.
18. `>>` is called the extraction operator.
19. `<<` is called the insertion operator.
20. `endl` inserts a newline and flushes the stream.
21. `//` represents a single-line comment.
22. `/* */` represents a multi-line comment.
23. A token is the smallest meaningful unit of a program.
24. Keywords are reserved words.
25. Identifiers are user-defined names.
26. C++ identifiers are case-sensitive.
27. An identifier cannot begin with a digit.
28. `int`, `float` and `char` are fundamental data types.
29. Array and pointer are derived types.
30. Class, structure and union are user-defined types.
31. `bool` represents Boolean values.
32. `void` represents the absence of a value or type.
33. `sizeof` returns size in bytes.
34. `signed` and `unsigned` are type modifiers.
35. `short` and `long` are type modifiers.
36. Implicit conversion is performed automatically.
37. Explicit conversion is performed by the programmer.
38. Type casting is a form of explicit type conversion.
39. `static_cast` is a C++ named cast.
40. `dynamic_cast` is used for checked conversions in polymorphic class hierarchies.
41. `const_cast` changes cv-qualification.
42. `reinterpret_cast` performs low-level type reinterpretation.
43. `+`, `-`, `*`, `/` and `%` are arithmetic operators.
44. `==` is the equality operator.
45. `=` is the assignment operator.
46. `&&` represents logical AND.
47. `||` represents logical OR.
48. `!` represents logical NOT.
49. `&` represents bitwise AND when used as a binary operator.
50. `^` represents bitwise XOR.
51. `<<` and `>>` are bitwise shift operators for integral operands.
52. `++` is the increment operator.
53. `--` is the decrement operator.
54. The conditional operator is `?:`.
55. The conditional operator is also called the ternary operator.
56. `::` is the scope resolution operator.
57. `new` allocates dynamic memory.
58. `delete` releases dynamically allocated memory.
59. `endl` flushes the output stream.
60. C++ supports namespaces.
61. `std` is the standard library namespace.
62. `const` is a keyword.
63. `#define` is a preprocessor directive.
64. Integer division discards the fractional part.
65. Modulus returns the remainder for integral operands.
66. Assignment operators have right-to-left associativity.
67. Multiplication has higher precedence than addition.
68. `main()` generally returns an integer.
69. `return 0` indicates successful program termination.
70. C++ supports both pointers and references.

---

## 31. Quick Revision Table

| Topic | Important Fact |
|---|---|
| Developer of C++ | Bjarne Stroustrup |
| Initial Name | C with Classes |
| Year Renamed | 1983 |
| Programming Paradigm | Multi-paradigm |
| Main Function | `main()` |
| Header File for I/O | `<iostream>` |
| Standard Input | `cin` |
| Standard Output | `cout` |
| Extraction Operator | `>>` |
| Insertion Operator | `<<` |
| Newline and Flush | `endl` |
| Single-Line Comment | `//` |
| Multi-Line Comment | `/* */` |
| Reserved Words | Keywords |
| User-Defined Names | Identifiers |
| Size Operator | `sizeof` |
| Scope Resolution | `::` |
| Dynamic Allocation | `new` |
| Dynamic Deallocation | `delete` |
| Logical AND | `&&` |
| Logical OR | `||` |
| Logical NOT | `!` |
| Bitwise AND | `&` |
| Bitwise OR | `\|` |
| Bitwise XOR | `^` |
| Conditional Operator | `?:` |
| Explicit Cast | `static_cast`, etc. |
| Standard Namespace | `std` |

---

## 32. Most Important Topics for BPSC TRE 4.0

Give special attention to the following topics:

1. Features of C++.
2. Difference between C and C++.
3. Structure of a C++ program.
4. Tokens and their types.
5. Keywords and identifiers.
6. Constants and variables.
7. Fundamental, derived and user-defined data types.
8. Type modifiers.
9. Implicit and explicit type conversion.
10. C++ named casts.
11. Arithmetic, relational and logical operators.
12. Bitwise operators and truth tables.
13. Pre-increment and post-increment.
14. Operator precedence and associativity.
15. `cin`, `cout`, `cerr`, `clog` and `endl`.
16. Scope resolution operator.
17. `sizeof` operator.
18. Namespace and `std`.
19. Output-based questions on operators and type conversion.

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
