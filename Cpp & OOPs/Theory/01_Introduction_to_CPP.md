**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 1: Introduction to C++

## 1. Introduction to C++

C++ is a general-purpose, high-level programming language developed by **Bjarne Stroustrup** at Bell Laboratories.

It was initially developed as an extension of the C programming language and was originally called **C with Classes**.

Later, it was renamed C++.

The name C++ indicates an improvement over C. In C, the increment operator `++` increases the value by one.

### Important Facts

| Feature | Information |
|---|---|
| Language | C++ |
| Developed By | Bjarne Stroustrup |
| Development Location | Bell Laboratories |
| Initially Called | C with Classes |
| First Appeared | 1980s |
| Programming Paradigm | Multi-paradigm |
| Extension | `.cpp` |
| Standardization | ISO |
| Based On | C programming language |

### Why Is C++ Used?

C++ is used in:

- Operating Systems.
- Game Development.
- Embedded Systems.
- Desktop Applications.
- Banking Software.
- Database Systems.
- Compilers.
- System Programming.
- Competitive Programming.

---

## 2. Features of C++

C++ provides several features that make it a powerful programming language.

### 1. Object-Oriented Programming

C++ supports object-oriented programming concepts such as:

- Class
- Object
- Encapsulation
- Abstraction
- Inheritance
- Polymorphism

### 2. Platform Dependent

A compiled C++ executable is generally platform-dependent. A program may need to be recompiled for a different operating system or processor architecture.

### 3. High Performance

C++ provides high performance because it supports compiled code, direct memory manipulation and efficient resource management.

### 4. Rich Library Support

C++ provides the Standard Template Library (STL), which includes:

- Containers
- Algorithms
- Iterators
- Function objects

### 5. Function Overloading

C++ allows multiple functions to have the same name with different parameter lists.

Example:

```cpp
int add(int a, int b)
{
    return a + b;
}

float add(float a, float b)
{
    return a + b;
}
```

### 6. Operator Overloading

C++ allows operators to be redefined for user-defined types.

Example:

```cpp
class Number
{
public:
    int value;
};
```

The `+` operator can be overloaded to add two objects of this class.

### 7. Dynamic Memory Allocation

C++ supports dynamic memory allocation using:

- `new`
- `delete`

### 8. Exception Handling

C++ provides exception handling using:

- `try`
- `catch`
- `throw`

### 9. Reusability

C++ supports code reusability through inheritance, functions, templates and libraries.

### 10. Low-Level and High-Level Programming

C++ supports both high-level programming features and low-level memory operations using pointers.

---

## 3. Difference Between C and C++

C is primarily a procedural programming language, whereas C++ supports procedural as well as object-oriented programming.

### C vs C++

| C | C++ |
|---|---|
| Procedural-oriented language | Multi-paradigm language |
| Does not support classes | Supports classes |
| Does not support objects | Supports objects |
| Does not support inheritance | Supports inheritance |
| Does not support polymorphism as an OOP feature | Supports polymorphism |
| Does not support function overloading | Supports function overloading |
| Does not support operator overloading | Supports operator overloading |
| Uses `printf()` and `scanf()` for standard I/O | Commonly uses `cout` and `cin` |
| Uses `malloc()` and `free()` for dynamic memory allocation | Supports `new` and `delete` |
| Does not have built-in exception handling | Supports exception handling |
| Does not support reference variables | Supports reference variables |
| Does not have namespaces | Supports namespaces |
| Uses structures primarily for grouping data | Structures can have member functions and access control |
| Does not support templates | Supports templates |

**Important Exam Point:** C++ is not purely an object-oriented language. It supports procedural, object-oriented and generic programming.

---

## 4. Structure of a C++ Program

A C++ program generally consists of the following sections:

1. Documentation Section.
2. Preprocessor Directive Section.
3. Namespace Declaration.
4. Global Declaration Section.
5. Class Declaration Section.
6. `main()` Function.
7. User-Defined Function Section.

### Example of a C++ Program

```cpp
// Documentation Section

#include <iostream>       // Header File

using namespace std;      // Namespace Declaration

int main()                // Main Function
{
    cout << "Hello World";

    return 0;
}
```

### Explanation

| Statement | Meaning |
|---|---|
| `// Documentation Section` | Contains comments |
| `#include <iostream>` | Includes input/output library declarations |
| `using namespace std;` | Allows names from standard namespace to be used without `std::` |
| `int main()` | Starting point of program execution |
| `{ }` | Defines the body of the function |
| `cout` | Displays output |
| `return 0` | Indicates successful program termination |

### Important Points

- Execution of a hosted C++ program begins from `main()`.
- `main()` returns an integer in the standard hosted C++ program form.
- `return 0` indicates successful termination.
- Every statement generally ends with a semicolon (`;`).
- C++ is case-sensitive.

Example:

```cpp
int age;
int Age;
```

Here, `age` and `Age` are two different identifiers.

---

## 5. Tokens in C++

A **Token** is the smallest individual unit of a C++ program that has meaning to the compiler.

C++ tokens are classified into six main categories:

1. Keywords.
2. Identifiers.
3. Constants or Literals.
4. Strings.
5. Operators.
6. Punctuators or Separators.

### Example

```cpp
int age = 20;
```

Tokens:

| Token | Category |
|---|---|
| `int` | Keyword |
| `age` | Identifier |
| `=` | Operator |
| `20` | Integer Literal |
| `;` | Punctuator |

---

## 6. Keywords in C++

A **Keyword** is a reserved word that has a predefined meaning in the C++ language.

Keywords cannot be used as ordinary identifiers.

Examples:

```cpp
int
float
double
char
if
else
while
for
class
public
private
return
void
new
delete
try
catch
throw
```

### Important C++ Keywords

| Category | Keywords |
|---|---|
| Data Types | `int`, `char`, `float`, `double`, `void`, `bool` |
| Decision Making | `if`, `else`, `switch`, `case`, `default` |
| Loops | `for`, `while`, `do`, `break`, `continue` |
| OOP | `class`, `public`, `private`, `protected`, `virtual`, `friend` |
| Access and Objects | `this`, `new`, `delete`, `sizeof` |
| Exception Handling | `try`, `catch`, `throw` |
| Other | `return`, `const`, `static`, `inline`, `typedef`, `namespace` |

### Important Facts

- Keywords are reserved words.
- Keywords cannot be used as variable names.
- C++ is case-sensitive.
- `int` is a keyword, but `Int` is not the same keyword.
- Modern C++ standards have more keywords than older versions.

**Exam Tip:** `main`, `cout`, `cin` and `endl` are not C++ keywords.

---

## 7. Identifiers in C++

An **Identifier** is the name given to a variable, function, class, object, array or other user-defined entity.

Example:

```cpp
int age = 25;
```

Here, `age` is an identifier.

### Rules for Naming Identifiers

1. An identifier can contain letters, digits and underscores.
2. It must not begin with a digit.
3. It cannot contain spaces.
4. It cannot be a keyword.
5. It is case-sensitive.
6. Special characters such as `@`, `#` and `%` are not allowed in ordinary identifiers.

### Valid and Invalid Identifiers

| Identifier | Valid / Invalid | Reason |
|---|---|---|
| `age` | Valid | Contains letters |
| `_value` | Valid | Begins with underscore |
| `student1` | Valid | Digit is allowed after first character |
| `total_marks` | Valid | Underscore is allowed |
| `1student` | Invalid | Begins with digit |
| `total marks` | Invalid | Contains space |
| `float` | Invalid | Keyword |
| `total@` | Invalid | Contains special character |

**Important:** Names beginning with underscores have certain reserved-use restrictions in C++. For ordinary user-defined names, prefer meaningful names that do not begin with underscores.

---

## 8. Constants and Literals

A **Constant** is a value that does not change during program execution.

A **Literal** is a fixed value written directly in the source code.

Example:

```cpp
const int MAX = 100;
```

Here:

- `const` makes the variable read-only after initialization.
- `MAX` is the constant variable.
- `100` is an integer literal.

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
-2.75
```

**3. Character Constant**

```cpp
'A'
'b'
'9'
```

Character literals are written inside single quotation marks.

**4. String Literal**

```cpp
"Hello"
"Computer Science"
```

String literals are written inside double quotation marks.

**5. Boolean Constant**

```cpp
true
false
```

### Constant Variable Using const

```cpp
const int age = 25;
```

The value of `age` cannot be modified through ordinary assignment.

### Constant vs Variable

| Constant | Variable |
|---|---|
| Value is fixed | Value can change |
| `const` can be used to declare a constant variable | Declared without `const` for a modifiable variable |
| Cannot be modified after initialization | Can be modified |
| Example: `const int x = 10;` | Example: `int x = 10;` |

---

## 9. Variables in C++

A **Variable** is a named memory location used to store data.

Example:

```cpp
int age = 25;
```

Here:

- `int` = Data type.
- `age` = Variable name.
- `25` = Initial value.

### Variable Declaration

Declaration specifies the variable's name and type.

```cpp
int age;
```

### Variable Initialization

Initialization assigns an initial value to a variable.

```cpp
int age = 25;
```

### Multiple Variable Declaration

```cpp
int a, b, c;
```

### Multiple Variable Initialization

```cpp
int a = 10, b = 20, c = 30;
```

### Types of Variables Based on Scope

| Type | Description |
|---|---|
| Local Variable | Declared inside a function or block |
| Global Variable | Declared outside all functions |
| Static Local Variable | Retains its value between function calls |
| Instance Member | Belongs to an object |
| Static Data Member | Shared by all objects of a class |

Detailed discussion of scope, lifetime and storage duration will be covered in Chapter 2 and Chapter 5.

---

## 10. Data Types in C++

A Data Type specifies the type of data a variable can store.

C++ data types are broadly classified into:

1. Fundamental Data Types.
2. Derived Data Types.
3. User-Defined Data Types.

### 10.1 Fundamental Data Types

Fundamental data types are built into the C++ language.

| Data Type | Description | Example |
|---|---|---|
| `int` | Integer values | `int age = 20;` |
| `char` | Character values | `char ch = 'A';` |
| `float` | Single-precision floating-point | `float x = 10.5f;` |
| `double` | Double-precision floating-point | `double y = 20.55;` |
| `bool` | Boolean values | `bool flag = true;` |
| `void` | No value / no type | `void display();` |
| `wchar_t` | Wide character type | `wchar_t ch = L'A';` |
| `char16_t` | UTF-16 code unit type | `char16_t ch = u'A';` |
| `char32_t` | UTF-32 code unit type | `char32_t ch = U'A';` |

**Important:** The exact size of fundamental data types is implementation-dependent, except for certain minimum size and representation requirements defined by the C++ standard.

### 10.2 Derived Data Types

Derived data types are formed from other types.

Examples:

- Array.
- Pointer.
- Reference.
- Function.

Example:

```cpp
int arr[5];
int *ptr;
int &ref = arr[0];
```

### 10.3 User-Defined Data Types

User-defined data types are created by programmers.

Examples:

- Class.
- Structure.
- Union.
- Enumeration.

Example:

```cpp
class Student
{
public:
    int roll;
};

struct Employee
{
    int id;
};

enum Day
{
    MONDAY, TUESDAY, WEDNESDAY
};
```

### Classification Diagram

```text
                 C++ DATA TYPES
                       |
          +------------+------------+
          |            |            |
          v            v            v
     Fundamental    Derived     User-Defined
          |            |            |
      +---+---+    +---+---+    +----+----+
      |   |   |    |   |   |    |    |    |
     int char float Array Pointer Class Struct
     bool double    Reference   Union Enum
     void
```

---

## 11. Type Modifiers in C++

Type Modifiers modify the properties of certain fundamental data types.

The four commonly used type modifiers are:

1. `signed`
2. `unsigned`
3. `short`
4. `long`

### 11.1 signed

The `signed` modifier allows a type to represent negative and positive values.

Example:

```cpp
signed int x = -10;
```

### 11.2 unsigned

The `unsigned` modifier represents non-negative values.

Example:

```cpp
unsigned int x = 100;
```

### 11.3 short

The `short` modifier provides a shorter integer type.

Example:

```cpp
short int x = 10;
```

### 11.4 long

The `long` modifier provides a longer integer type or a longer floating-point type when used with `double`.

Example:

```cpp
long int x = 100000;
long long int y = 123456789;
long double z = 12.345;
```

### Common Combinations

```cpp
short int
unsigned int
signed int
long int
long long int
unsigned long int
unsigned long long int
long double
```

### Type Modifier Summary

| Modifier | Purpose |
|---|---|
| `signed` | Allows negative and positive values |
| `unsigned` | Represents non-negative values |
| `short` | Short integer type |
| `long` | Long integer or floating-point type |

### Important Exam Facts

- `unsigned int` cannot represent negative values.
- `signed int` can represent negative values.
- `long long int` is an integer type with at least 64 bits.
- `short int` has at least 16 bits.
- `sizeof(char)` is always 1 byte.
- A byte is the size of a C++ byte, which is defined as the size of `char`; it is not necessarily 8 bits on every implementation.

---

## 12. sizeof Operator

The `sizeof` operator returns the size of a type or object in bytes.

Syntax:

```cpp
sizeof(data_type);
```

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << sizeof(int);
    return 0;
}
```

### Examples

```cpp
sizeof(char)
sizeof(int)
sizeof(float)
sizeof(double)
```

### Important Points

- `sizeof` is an operator, not a function.
- It returns a value of type `size_t`.
- `sizeof(char)` is always 1.
- The exact size of `int`, `float` and `double` can vary by implementation.
- `sizeof` can be applied to data types, variables and expressions.

---

## 13. Type Conversion in C++

Type Conversion means converting a value from one data type to another.

It is mainly classified into:

1. Implicit Type Conversion.
2. Explicit Type Conversion.

### 13.1 Implicit Type Conversion

Implicit Type Conversion is automatically performed by the compiler.

It is also called:

- Automatic Type Conversion.
- Type Promotion (in applicable cases).

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    float b = a;

    cout << b;

    return 0;
}
```

Output:

```text
10
```

Here, the integer value is automatically converted into a floating-point value.

### Common Conversion Direction

```text
bool → char → int → long → long long
                         |
                         v
                       float
                         |
                         v
                       double
                         |
                         v
                    long double
```

**Note:** This is a simplified illustration, not a universal conversion ranking. Actual conversion rules depend on the types involved and the C++ standard's conversion rules.

### 13.2 Explicit Type Conversion

Explicit Type Conversion is performed deliberately by the programmer.

It is also called Type Casting.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    float x = 10.75;

    int y = (int)x;

    cout << y;

    return 0;
}
```

Output:

```text
10
```

The fractional part is discarded when converting this floating-point value to an integer.

### C++ Casting Operators

C++ provides four named casting operators:

**1. static_cast**

Used for conversions that are checked according to compile-time type rules.

Example:

```cpp
float x = 10.5;
int y = static_cast<int>(x);
```

**2. dynamic_cast**

Used mainly for safe runtime conversion within polymorphic class hierarchies.

Example:

```cpp
Derived* d = dynamic_cast<Derived*>(basePtr);
```

**3. const_cast**

Used to add or remove `const` or `volatile` qualifiers.

Example:

```cpp
const int x = 10;
int* p = const_cast<int*>(&x);
```

Modifying an object that was originally declared `const` through such a pointer causes undefined behavior.

**4. reinterpret_cast**

Used for low-level reinterpretation between certain types of pointers or pointer-related types.

Example:

```cpp
long long address = reinterpret_cast<long long>(ptr);
```

This particular conversion is platform-dependent and may not be valid on every implementation. Use only when the required low-level conversion is supported.

### C-Style Cast vs C++ Cast

| C-Style Cast | C++ Named Cast |
|---|---|
| `(int)x` | `static_cast<int>(x)` |
| Traditional casting style | Explicit named casting style |
| Less descriptive | Clearly indicates the conversion category |
| Used in C and C++ | Specific to C++ |

### Type Conversion vs Type Casting

| Type Conversion | Type Casting |
|---|---|
| General process of converting one type to another | Explicit conversion requested by programmer |
| May be implicit or explicit | Explicit |
| Can be performed automatically | Written by programmer |

---

## 14. Operators in C++

An **Operator** is a symbol that performs an operation on one or more operands.

Example:

```cpp
int c = a + b;
```

Here:

- `+` = Operator.
- `a` and `b` = Operands.

### Types of Operators in C++

1. Arithmetic Operators.
2. Relational Operators.
3. Logical Operators.
4. Assignment Operators.
5. Increment and Decrement Operators.
6. Bitwise Operators.
7. Conditional Operator.
8. Special Operators.

---

## 15. Arithmetic Operators

Arithmetic operators perform mathematical operations.

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Modulus (remainder) | `a % b` |

### Example

```cpp
int a = 10;
int b = 3;

cout << a + b << endl;
cout << a - b << endl;
cout << a * b << endl;
cout << a / b << endl;
cout << a % b << endl;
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

- `%` returns the remainder for integral operands.
- Integer division discards the fractional part.
- Division by zero is invalid for integer arithmetic.
- The `%` operator cannot be applied to floating-point operands using the built-in arithmetic operator.

---

## 16. Relational Operators

Relational operators compare two values.

They return a Boolean result: `true` or `false`.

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

By default, `bool` values are commonly displayed as:

- `true` → `1`
- `false` → `0`

Using `boolalpha` displays the words `true` and `false`.

---

## 17. Logical Operators

Logical operators are used to combine or reverse conditions.

| Operator | Meaning | Description |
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

### NOT Truth Table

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

C++ uses short-circuit evaluation for built-in logical AND and OR operators.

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

Assignment operators assign values to variables.

| Operator | Example | Equivalent Expression |
|---|---|---|
| `=` | `a = 10` | Assign 10 to a |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |
| `&=` | `a &= 5` | `a = a & 5` |
| `|=` | `a |= 5` | `a = a | 5` |
| `^=` | `a ^= 5` | `a = a ^ 5` |
| `<<=` | `a <<= 1` | `a = a << 1` |
| `>>=` | `a >>= 1` | `a = a >> 1` |

---

## 19. Increment and Decrement Operators

These operators increase or decrease a variable by one.

### Increment Operator (++)

```cpp
int a = 5;
a++;
```

Now:

```text
a = 6
```

### Decrement Operator (--)

```cpp
int a = 5;
a--;
```

Now:

```text
a = 4
```

### Types of Increment

**1. Pre-Increment**

```cpp
++a;
```

The value is incremented before it is used in the surrounding expression.

**2. Post-Increment**

```cpp
a++;
```

The original value is produced by the expression before the increment takes effect.

### Example

```cpp
int a = 5;

cout << ++a << endl;
```

Output:

```text
6
```

Another example:

```cpp
int a = 5;

cout << a++ << endl;
cout << a << endl;
```

Output:

```text
5
6
```

### Pre-Increment vs Post-Increment

| Pre-Increment | Post-Increment |
|---|---|
| `++a` | `a++` |
| Increments before producing the expression value | Produces the old value before incrementing |
| Expression result is the new value | Expression result is the old value |

### Important Exam Point

For a simple variable:

```cpp
int a = 5;
int b = ++a;
```

Result:

```text
a = 6
b = 6
```

But:

```cpp
int a = 5;
int b = a++;
```

Result:

```text
a = 6
b = 5
```

---

## 20. Bitwise Operators

Bitwise operators perform operations on individual bits of integral operands.

| Operator | Meaning |
|---|---|
| `&` | Bitwise AND |
| `|` | Bitwise OR |
| `^` | Bitwise XOR |
| `~` | Bitwise NOT |
| `<<` | Left Shift |
| `>>` | Right Shift |

### Example

Suppose:

```text
A = 5 = 0101
B = 3 = 0011
```

**1. Bitwise AND**

```text
  0101
& 0011
------
  0001
```

Result = 1.

**2. Bitwise OR**

```text
  0101
| 0011
------
  0111
```

Result = 7.

**3. Bitwise XOR**

```text
  0101
^ 0011
------
  0110
```

Result = 6.

### Bitwise Truth Table

| A | B | A & B | A \| B | A ^ B |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

### Left Shift

```cpp
int a = 5;
cout << (a << 1);
```

For this example, the result is 10.

Binary:

```text
5 = 0101
Left shift by 1 = 1010
```

### Right Shift

```cpp
int a = 8;
cout << (a >> 1);
```

Result = 4.

Binary:

```text
8 = 1000
Right shift by 1 = 0100
```

**Important:** Avoid assuming that all shift operations behave like simple multiplication or division in every situation. C++ has specific rules for signed and unsigned operands, and invalid shift counts or certain signed shifts can produce undefined behavior.

---

## 21. Conditional Operator

The conditional operator `?:` is also called the Ternary Operator.

It is used as a short form of an if-else expression.

Syntax:

```cpp
condition ? expression1 : expression2;
```

If the condition is true, `expression1` is selected; otherwise, `expression2` is selected.

Example:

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

**Important:** The conditional operator is the only built-in C++ operator that takes three operands.

---

## 22. Special Operators

Some other important C++ operators include:

| Operator | Purpose |
|---|---|
| `sizeof` | Returns size in bytes |
| `&` | Address-of operator |
| `*` | Pointer indirection operator |
| `.` | Accesses an object member |
| `->` | Accesses a member through a pointer |
| `::` | Scope resolution operator |
| `,` | Comma operator |
| `?:` | Conditional operator |
| `[]` | Array subscript operator |
| `()` | Function call operator |
| `new` | Dynamic memory allocation |
| `delete` | Releases dynamically allocated memory |

Example:

```cpp
int a = 10;
int *p = &a;

cout << *p;
```

Output:

```text
10
```

---

## 23. Operator Precedence and Associativity

Operator Precedence determines the order in which operators are evaluated in an expression.

Associativity determines the grouping direction when operators have the same precedence.

### Example

```cpp
int result = 10 + 5 * 2;
```

Multiplication has higher precedence than addition.

Therefore:

```text
10 + (5 * 2)
= 10 + 10
= 20
```

### Common Operator Precedence Table

The following table lists common operators from higher to lower precedence.

| Priority | Operators | Description | Associativity |
|---|---|---|---|
| 1 | `::` | Scope resolution | Left to right is not applicable; scope resolution groups left to right |
| 2 | `()`, `[]`, `.`, `->`, `++`, `--` | Postfix operators | Left to right |
| 3 | `++`, `--`, `!`, `~`, `+`, `-`, `*`, `&`, `sizeof`, `new`, `delete` | Unary operators | Right to left |
| 4 | `.*`, `->*` | Pointer-to-member | Left to right |
| 5 | `*`, `/`, `%` | Multiplicative | Left to right |
| 6 | `+`, `-` | Additive | Left to right |
| 7 | `<<`, `>>` | Shift | Left to right |
| 8 | `<`, `<=`, `>`, `>=` | Relational | Left to right |
| 9 | `==`, `!=` | Equality | Left to right |
| 10 | `&` | Bitwise AND | Left to right |
| 11 | `^` | Bitwise XOR | Left to right |
| 12 | `|` | Bitwise OR | Left to right |
| 13 | `&&` | Logical AND | Left to right |
| 14 | `||` | Logical OR | Left to right |
| 15 | `?:` | Conditional | Right to left |
| 16 | `=`, `+=`, `-=`, `*=`, `/=`, `%=` etc. | Assignment | Right to left |
| 17 | `,` | Comma | Left to right |

**Note:** The table is a compact revision reference. Operators in the same precedence group follow the stated associativity. Parentheses can be used to make evaluation order clear.

### Associativity Example

```cpp
int a = 10, b = 20, c = 30;

a = b = c;
```

Assignment operators have right-to-left associativity.

Therefore:

```text
a = (b = c)
```

Final values:

```text
a = 30
b = 30
c = 30
```

---

## 24. Input and Output Statements in C++

C++ uses stream-based input and output operations.

The main standard input/output objects are:

- `cin`
- `cout`
- `cerr`
- `clog`

They are declared in the `<iostream>` header.

### 24.1 cout

`cout` is used to display output on the standard output stream.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "Hello World";

    return 0;
}
```

Output:

```text
Hello World
```

The `<<` operator is called the **stream insertion operator** when used with output streams.

### 24.2 cin

`cin` is used to take input from the standard input stream.

Example:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age;

    cout << "Enter age: ";
    cin >> age;

    cout << "Age = " << age;

    return 0;
}
```

The `>>` operator is called the **stream extraction operator** when used with input streams.

### 24.3 cerr

`cerr` is used to display error messages.

Example:

```cpp
cerr << "Error occurred!";
```

It is commonly associated with the standard error stream and is not buffered in the same way as `clog` in the standard stream setup.

### 24.4 clog

`clog` is used to display diagnostic or log messages.

Example:

```cpp
clog << "Program is running";
```

### cin vs cout vs cerr vs clog

| Object | Purpose | Standard Stream |
|---|---|---|
| `cin` | Input | Standard Input |
| `cout` | Normal Output | Standard Output |
| `cerr` | Error Output | Standard Error |
| `clog` | Logging / Diagnostic Output | Standard Error |

---

## 25. endl in C++

`endl` is a manipulator used with output streams.

It performs two operations:

1. Inserts a newline character.
2. Flushes the output stream.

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

| endl | `\n` |
|---|---|
| Inserts a newline | Inserts a newline |
| Flushes the stream | Does not necessarily flush the stream |
| May have additional performance cost due to flushing | Usually more efficient when flushing is unnecessary |

**Exam Point:** `endl` inserts a newline and flushes the stream.

---

## 26. Comments in C++

Comments are statements written in a program for explanation. They are ignored by the compiler during normal program execution.

C++ supports two main types of comments.

### 26.1 Single-Line Comment

A single-line comment begins with `//`.

Example:

```cpp
// This is a single-line comment

int a = 10;
```

### 26.2 Multi-Line Comment

A multi-line comment begins with `/*` and ends with `*/`.

Example:

```cpp
/*
This is a
multi-line comment
*/

int a = 10;
```

### Single-Line vs Multi-Line Comments

| Single-Line Comment | Multi-Line Comment |
|---|---|
| Begins with `//` | Begins with `/*` |
| Continues until the end of the line | Continues until `*/` |
| Used for short explanations | Used for multiple lines |
| Cannot continue automatically to the next line | Can span multiple lines |

**Important:** Traditional C-style block comments do not nest. A `/* ... */` comment cannot contain another active `/* ... */` block comment.

---

## 27. Namespace in C++

A Namespace is a declarative region that provides a scope for identifiers such as variables, functions and classes.

It helps avoid naming conflicts.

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
    std::cout << Second::value << std::endl;

    return 0;
}
```

Output:

```text
10
20
```

### using namespace std

```cpp
using namespace std;
```

This statement allows names from the standard namespace to be used without writing `std::` every time.

Without it:

```cpp
std::cout << "Hello";
```

With it:

```cpp
cout << "Hello";
```

**Important Exam Point:** `std` is the standard namespace in C++.

---

## 28. Header Files in C++

A Header File contains declarations that can be included in a program.

The `#include` directive is used to include header files.

Examples:

| Header File | Purpose |
|---|---|
| `<iostream>` | Input and output streams |
| `<iomanip>` | Input/output formatting |
| `<cmath>` | Mathematical functions |
| `<cstring>` | C-style string functions |
| `<string>` | C++ string class |
| `<fstream>` | File handling |
| `<vector>` | Vector container |
| `<algorithm>` | Common algorithms |
| `<cstdlib>` | General utility functions |
| `<ctime>` | Date and time functions |

Example:

```cpp
#include <iostream>
#include <string>
#include <cmath>
```

**Important:** Standard C++ headers generally use angle brackets, such as `<iostream>`. User-created headers are commonly included using double quotation marks, such as `"myheader.h"`.

---

## 29. Preprocessor Directives

Preprocessor directives are instructions processed before the actual compilation stage.

They begin with the `#` symbol.

### Common Preprocessor Directives

| Directive | Purpose |
|---|---|
| `#include` | Includes a header file |
| `#define` | Defines a macro |
| `#undef` | Removes a macro definition |
| `#ifdef` | Checks whether a macro is defined |
| `#ifndef` | Checks whether a macro is not defined |
| `#if` | Conditional preprocessing |
| `#else` | Alternative preprocessing branch |
| `#elif` | Additional conditional branch |
| `#endif` | Ends a conditional preprocessing block |
| `#pragma` | Provides implementation-specific instructions |

### Example of #define

```cpp
#include <iostream>
#define PI 3.14159

using namespace std;

int main()
{
    cout << PI;

    return 0;
}
```

Output:

```text
3.14159
```

**Important:** A macro created using `#define` is handled by the preprocessor and is not the same as a typed constant variable declared using `const`.

---

## 30. Difference Between Compiler, Interpreter and Assembler

### Compiler

A Compiler translates source code into another form, commonly machine code or an intermediate representation.

Examples of C++ compilers:

- GCC (g++).
- Clang.
- Microsoft Visual C++ Compiler.

### Interpreter

An Interpreter executes a program by interpreting its instructions, often without producing a separate native executable in the traditional compiled-language workflow.

### Assembler

An Assembler translates assembly language into machine code or object code.

### Comparison

| Compiler | Interpreter | Assembler |
|---|---|---|
| Translates high-level source code | Executes or interprets program instructions | Translates assembly language |
| Commonly generates object code or executable code | May execute instructions directly | Generates machine/object code |
| Used by C++ | Common in interpreted-language implementations | Used for assembly language |

**Exam Point:** C++ is generally classified as a compiled language.

---

## 31. Compilation and Execution Process

A C++ program generally passes through the following stages:

1. Preprocessing.
2. Compilation.
3. Assembly.
4. Linking.
5. Execution.

### Compilation Process Diagram

```text
       Source Code
         (.cpp)
            |
            v
      Preprocessor
            |
            v
   Expanded Source Code
            |
            v
        Compiler
            |
            v
      Assembly Code
            |
            v
        Assembler
            |
            v
       Object Code
            |
            v
         Linker
            |
            v
      Executable File
            |
            v
        Execution
```

### Explanation

**1. Preprocessing**

Processes directives such as:

- `#include`
- `#define`
- Conditional compilation directives.

**2. Compilation**

Checks syntax and semantics and translates the source code into an intermediate or assembly representation.

**3. Assembly**

Converts assembly instructions into machine/object code.

**4. Linking**

Combines object files and required libraries to produce an executable program.

**5. Execution**

The operating system loads and runs the executable.

### Important Terms

| Term | Meaning |
|---|---|
| Source Code | Program written by programmer |
| Preprocessing | Handles preprocessor directives |
| Compiler | Translates source code |
| Assembler | Converts assembly to machine/object code |
| Object Code | Relocatable machine code |
| Linker | Combines object files and libraries |
| Executable | Program ready to run |

---

## 32. Important C++ Escape Sequences

Escape sequences are special character combinations beginning with a backslash (`\`).

| Escape Sequence | Meaning |
|---|---|
| `\n` | New Line |
| `\t` | Horizontal Tab |
| `\b` | Backspace |
| `\r` | Carriage Return |
| `\a` | Alert |
| `\\` | Backslash |
| `\'` | Single Quote |
| `\"` | Double Quote |
| `\0` | Null Character |

Example:

```cpp
cout << "Hello\nWorld";
```

Output:

```text
Hello
World
```

---

## 33. Important C++ Program Examples

### Example 1: Addition of Two Numbers

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a, b, sum;

    cout << "Enter two numbers: ";

    cin >> a >> b;

    sum = a + b;

    cout << "Sum = " << sum;

    return 0;
}
```

### Example 2: Swap Two Numbers Using a Third Variable

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    int b = 20;
    int temp;

    temp = a;
    a = b;
    b = temp;

    cout << a << " " << b;

    return 0;
}
```

Output:

```text
20 10
```

### Example 3: Find the Area of a Circle

```cpp
#include <iostream>
using namespace std;

int main()
{
    const float PI = 3.14;
    float radius = 5;

    float area = PI * radius * radius;

    cout << "Area = " << area;

    return 0;
}
```

Output:

```text
Area = 78.5
```

### Example 4: Demonstration of Data Types

```cpp
#include <iostream>
using namespace std;

int main()
{
    int age = 25;
    float marks = 85.5f;
    double salary = 45000.75;
    char grade = 'A';
    bool result = true;

    cout << age << endl;
    cout << marks << endl;
    cout << salary << endl;
    cout << grade << endl;
    cout << result << endl;

    return 0;
}
```

---

## 34. Important One-Liners for BPSC TRE 4.0

1. C++ was developed by Bjarne Stroustrup.
2. C++ was initially called C with Classes.
3. C++ was developed at Bell Laboratories.
4. C++ is a multi-paradigm programming language.
5. C++ supports procedural and object-oriented programming.
6. C++ is generally a compiled language.
7. C++ is case-sensitive.
8. Execution of a hosted C++ program begins from `main()`.
9. The standard hosted form of `main()` returns an integer.
10. `return 0` indicates successful program termination.
11. A token is the smallest meaningful unit of a program.
12. Keywords are reserved words.
13. Identifiers are names given to program entities.
14. Keywords cannot be used as ordinary identifiers.
15. C++ supports single-line and multi-line comments.
16. `//` is used for single-line comments.
17. `/* ... */` is used for block comments.
18. `int` is a fundamental data type.
19. `char` stores character values.
20. `bool` stores Boolean values.
21. `void` represents the absence of a value or type.
22. Arrays are derived data types.
23. Pointers are derived data types.
24. Classes are user-defined data types.
25. Structures are user-defined types.
26. `signed` allows negative and positive values.
27. `unsigned` represents non-negative values.
28. `short` and `long` are type modifiers.
29. `sizeof` returns size in bytes.
30. `sizeof(char)` is always 1.
31. Type conversion can be implicit or explicit.
32. Explicit type conversion is called type casting.
33. `static_cast` is a C++ named casting operator.
34. `dynamic_cast` is used in suitable polymorphic class hierarchies.
35. `const_cast` changes const or volatile qualification.
36. `reinterpret_cast` performs certain low-level conversions.
37. Arithmetic operators perform mathematical operations.
38. `%` returns the remainder for integral operands.
39. Relational operators return Boolean results.
40. `&&` represents logical AND.
41. `||` represents logical OR.
42. `!` represents logical NOT.
43. `++` is the increment operator.
44. `--` is the decrement operator.
45. `&` is the bitwise AND operator in the appropriate context.
46. `|` is the bitwise OR operator in the appropriate context.
47. `^` is the bitwise XOR operator.
48. `<<` and `>>` are shift operators in the appropriate context.
49. `?:` is the conditional or ternary operator.
50. The conditional operator takes three operands.
51. `cin` is used for standard input.
52. `cout` is used for standard output.
53. `cerr` is used for standard error output.
54. `clog` is used for diagnostic output.
55. `<<` is the stream insertion operator.
56. `>>` is the stream extraction operator.
57. `endl` inserts a newline and flushes the stream.
58. `\n` inserts a newline character.
59. `std` is the standard namespace.
60. `#include` is a preprocessor directive.
61. `#define` is used to define a macro.
62. `<iostream>` provides standard input/output stream declarations.
63. `<fstream>` provides file stream declarations.
64. `<cmath>` provides common mathematical functions.
65. The compiler translates source code.
66. The assembler translates assembly language.
67. The linker combines object files and libraries.
68. Preprocessing occurs before compilation.
69. Object code is commonly produced during the compilation and assembly process.
70. C++ supports dynamic memory allocation through `new` and `delete`.

---

## 35. Quick Revision Table

| Topic | Key Point |
|---|---|
| Developed By | Bjarne Stroustrup |
| Original Name | C with Classes |
| Development Location | Bell Laboratories |
| Programming Paradigm | Multi-paradigm |
| Main Function | Entry point of hosted program |
| Token | Smallest meaningful unit |
| Keyword | Reserved word |
| Identifier | Name of program entity |
| Constant | Fixed value |
| Variable | Named memory location |
| Fundamental Types | int, char, float, double, bool, void |
| Derived Types | Array, Pointer, Reference, Function |
| User-Defined Types | Class, Structure, Union, Enum |
| Type Modifiers | signed, unsigned, short, long |
| sizeof | Returns size in bytes |
| Implicit Conversion | Automatic conversion |
| Explicit Conversion | Programmer-requested conversion |
| Arithmetic | +, -, *, /, % |
| Relational | ==, !=, <, >, <=, >= |
| Logical | &&, \|\|, ! |
| Bitwise | &, \|, ^, ~ |
| Increment | ++ |
| Decrement | -- |
| Conditional | ?: |
| Input | cin |
| Output | cout |
| Error Output | cerr |
| Logging | clog |
| Newline + Flush | endl |
| Newline Only | \n |
| Namespace | Avoids naming conflicts |
| Preprocessor | Processes directives |
| Compiler | Translates source code |
| Assembler | Translates assembly |
| Linker | Combines object files and libraries |

---

## 36. Most Important Topics for BPSC TRE 4.0

Focus especially on these topics:

1. Introduction and Features of C++.
2. Difference Between C and C++.
3. Structure of a C++ Program.
4. Tokens and Types of Tokens.
5. Keywords and Identifiers.
6. Constants and Variables.
7. Fundamental, Derived and User-Defined Data Types.
8. Type Modifiers.
9. sizeof Operator.
10. Implicit and Explicit Type Conversion.
11. Four C++ Casting Operators.
12. Types of Operators.
13. Operator Precedence and Associativity.
14. Pre-Increment and Post-Increment.
15. Bitwise Operators and Truth Tables.
16. cin, cout, cerr and clog.
17. endl vs `\n`.
18. Comments and Escape Sequences.
19. Namespace and Header Files.
20. Preprocessor Directives.
21. Compilation and Execution Process.

**Exam Tip:** Pay special attention to data types, type conversion, operator precedence, pre-increment vs post-increment, bitwise operators and the compilation process. These topics are suitable for conceptual as well as output-based MCQs.

---


**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
